# Notion 作为文章宿主的操作细节

这份文档是 `article-polish` 的参考实现之一。主 SKILL.md 里的流程跟平台无关，这里只放 Notion 特有的工具调用、参数约束和踩过的坑。换用别的平台（语雀、飞书文档、自建博客后台）时，替换这一份即可。

## 工具面

- 读页面、写内容的工具名以当前环境的 Notion MCP 为准，常见是 `notion_fetch`（读）和 `notion_update_page` / `update_content` / `replace_content`（写）。
- 工具不在初始工具列表里时，先 `tool_search` 拿真实 schema 再调用；延迟加载环境（如 `execute_defer_tool`）要按返回的参数结构构造请求，不要凭记忆拼参数。
- **写之前先读一次规范**：Notion MCP 通常提供 `notion://docs/enhanced-markdown-spec` 之类的内置文档，规定了它认识的 markdown 子集（代码块、引用、图片、加粗、嵌套列表的写法）。不读这一份，写进去的语法很容易变成纯文本。

## 骨架来自数据库模板时

用数据库模板建新页：`notion_create_pages` 传 `template_id`（模板页 id），新页会**异步**填充模板骨架（问候、社群引导、前言、写在最后、尾图）。

顺序必须是：创建 → 等待并 fetch 确认骨架真实结构 → 把正文经 `update_content` 填到「前言」与「写在最后」之间 → 标题用 `update_properties` 写入 `Name`（建议格式 `[YYYYMMDD]-<标题>`，方便排序）。

不要创建完页面就立刻按想象中的骨架写正文，异步填充可能还没完成。

## 六个高频坑

1. **`update_content` / `insert_content` 必须带 `page_id`**，漏了会报 `params invalid error`。
2. **正文里不要出现英文双引号**（如 `"Visual Studio Code"`），校验会拒。改成单引号 `'Visual Studio Code'` 或全角引号。
   - 这条只针对正文文本。`<image src="file-upload://...">`、`<embed>` 这类标签里的引号是结构化语法，必须保留，不会触发。
3. **改完要回读**。简单精确替换可以跳过，结构性改动、多段编辑、图片位置调整必须 fetch 回读，确认内容和嵌套层级都对。
4. **保留原有图片地址与锚点**。原文里的 `![](https://prod-files-secure...)` 和 `#notion_record` 这类锚点，不要顺手删。
5. **图片插在列表项之间会打断自动编号**，后面的项会从 1 重新开始。配图优先放段落之间或列表之后。
6. **用含图片 block 的 `old_str` 做 `update_content` 会 400**（`No matches found`）——图片 block 的换行和形态与 fetch 返回的不完全一致。要移图就改用 `replace_content` 整段重排，把图挪到列表之后，恢复连续编号。

## 图片托管三步的 Notion 版

外部图片不能直接贴进页面（短链会失效），必须变成 `notion-file-block://...` 的托管引用。

1. **本地下载**：`curl -sSL -o <本地路径> <图片URL>`，存到项目目录独立文件夹。校验文件头（PNG `89 50 4E 47`、JPEG `FF D8 FF`）。
2. **换上传地址**：调 `notion_create_file_upload`，入参给 `filename`（如 `nerd-font-symbols.png`），拿到 `upload_url` 和 `upload_headers.authorization`。
   - `content_type` / `filename` 必须和真实格式一致。先用 `file` 命令确认（内容是 JPEG 就命名 `.jpg`），否则报 `content type does not match`；不一致时重命名后重新创建上传任务。
3. **上传**：`curl -X POST <upload_url> -H "Authorization: Bearer <token>" -F "file=@<本地路径>"`。响应里的 `suggested_markdown` 形如 `<image src="file-upload://<uuid>"></image>`，这就是要写进页面的引用。
4. **替换**：`update_content`（带 `page_id`）把 `![标题](外部URL)` 逐条换成上面的 image 引用。完成后 fetch 回读，确认变成 `prod-files-secure.s3...` 这类 Notion 自己的地址。

关键约束：

- 上传 URL 和 token 是**一次性、逐文件**的，每张图单独调用、单独上传，不能复用上一张的 token。
- 文件走 `file` 表单字段上传。拿到 `file-upload://` 引用后要尽快写入页面，临时窗口约 1 小时。
- 一批多图可以先并行 `notion_create_file_upload` 拿到各自的 URL/token，再批量上传、批量替换。

## 摘要字段

摘要存在数据库属性里，用 `update_properties` 写入，字段名按各自数据库（常见是「摘要」）。字数上限 120 字，写完用能数字符长度的工具核一遍（Notion MCP 里可用 `calculator` 的 `StringLength[...]`），超了砍。
