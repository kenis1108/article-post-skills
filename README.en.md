# article-post-skills

An agent skill for the **post-production** of blog and WeChat Official Account articles: finishing the body, stripping the AI voice, then writing the summary, title and cover image.

[中文](README.md) | English

---

## What it solves

Writing an article isn't the tiring part. What's tiring is everything after the outline exists: the body is half written; you finish it and it reads like a machine wrote it; the summary field is empty; and ten minutes before publishing you start thinking about a title and grab a random cover.

This skill turns those four chores into a repeatable sequence, built on one rule: **only touch what is meant to be touched**. Wording the author already changed, existing images, page anchors — none of it gets rewritten.

## One paragraph, before and after

From `article-polish/examples/before-after.md`.

**Before**

> 首先，我们需要了解 ripgrep 的基本定位。ripgrep 是一个基于 Rust 实现的行搜索工具，它默认会递归搜索当前目录，并且自动遵循 `.gitignore` 规则。其次，相较于 grep，ripgrep 在绝大多数场景下具有更高的性能表现。综上所述，ripgrep 是一个非常值得使用的工具。

**After**

> ripgrep 干的活儿很单一：在一堆文件里找一行字。用 Rust 写的，快是它的招牌——同一个目录，grep 要扫两秒，它基本是回车就有结果。
>
> 省心的部分是它默认就懂事：自动往子目录里钻，还会跳过 `.gitignore` 里写的那堆东西。所以 `node_modules` 和编译产物不用手动排除，它自己就不进去。

What went away: connectors like "first / second / in conclusion" and vague praise. What went in: a concrete number and a plain-language explanation.

## The five steps

| Step | What happens | Hard rule |
|---|---|---|
| 1 Read | Read the current page; state the skeleton, existing links, what the body is missing | Work from the latest version, never from last time's structure |
| 2 Verify | Check every product name, command, path and capability claim | Unverified means unwritten; a default path is not the only path |
| 3 Rewrite | Drop template phrasing, add analogies, explain every term | **No second person**; keep paragraphs short |
| 4 Fill structure | Related links, interaction prompt, keep the footer image | Only what was asked for |
| 5 Summary | What it is + what the piece explains + key points + a real takeaway | **≤120 characters**, count before delivering |

Images follow a separate fixed path: download externally, upload into the article platform's own storage, then replace the body references. Third-party CDN short links are never used directly — they break outside the platform they came from.

Titles and covers are **delivered, not written back** by default: 5–10 title candidates grouped by angle, plus a 2.35:1 cover (the WeChat header ratio, not 21:9), with every rendered character checked against the prompt. They only get written into the page when explicitly asked.

## Layout

```
article-post-skills/
└── article-polish/
    ├── SKILL.md                         # main workflow, platform-agnostic
    ├── references/
    │   ├── notion-workflow.md           # Notion tool calls, six recurring pitfalls, image hosting
    │   └── publishing-checklist.md      # title angles, summary template, cover prompt
    ├── templates/
    │   └── article-skeleton.md          # six-block skeleton with placeholders
    └── examples/
        └── before-after.md              # two rewrite pairs
```

`SKILL.md` is not tied to any platform. Everything Notion-specific lives in `references/notion-workflow.md` — swap that one file for Yuque, Lark Docs or a self-hosted CMS.

## Using it

Drop the `article-polish/` folder into your project's skills directory, or point the agent at `SKILL.md`. Then just talk:

- "Finish this article from the intro, don't touch the skeleton"
- "It reads like AI wrote it — rewrite the body, no second person"
- "Write the summary, under 120 characters"
- "Give me some title options and a header image"

## Limits

- The author's opinions and conclusions stay; only the wording changes.
- No invented first-hand experience.
- No padding to hit a word count.
- Platform quirks (Notion's markdown subset, image block behaviour) stay in `references/`, never in the main flow.

## Also in this series

[video-post-skills](https://github.com/kenis1108/video-post-skills) — voiceover written to the picture, cloned narration audio, burned-in subtitles for an already-edited video.

## License

MIT, see [LICENSE](LICENSE).
