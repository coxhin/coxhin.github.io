# 写作与论文更新

## 发布文章

在 `_posts/` 新建 `YYYY-MM-DD-short-title.md`。下面是一个研究笔记的例子。

```yaml
---
layout: post
title: "怎样判断一个补丁在旧版本中仍然有效？"
description: "记录一次回移实验的思路和还没解决的问题。"
lang: zh
section: research
theme: sustainability
in_progress: true
paper_url: https://arxiv.org/abs/2512.01396
---
```

在第二条 `---` 后面空一行，直接写 Markdown 正文。建议用 `##` 标记小节。页面会自动显示标题。文章地址为 `/blog/YYYY/MM/DD/short-title/`，发布后保留文件名和日期即可保持链接稳定。

- `section: research` 是研究随笔。写生活文章用 `section: life`。
- 研究随笔可以加上 `theme`，让它同时出现在首页 Research 的对应主题下。可选值为 `verification`、`alignment`、`reliability`、`sustainability`。省略这个字段时，文章仍会在首页 Writing 中展示。
- Life 页面按时间列出 `section: life` 的文章。音乐介绍和首页共用 `_includes/music.html`。
- `in_progress: true` 表示研究仍在进行，文章会公开显示。研究结束时删除这一行即可，原链接不变。
- 尚未准备发布时，可用 `published: false` 让 Jekyll 跳过这篇文章。公开仓库里的源文件仍然可见，私密内容请留在本地。
- 英文文章可省略 `lang`。简介、论文链接都可以省略。设置 `toc: true` 后，浏览器会根据二至四级标题生成可折叠的目录。
- 日期默认取自文件名。首页 Writing 展示最新三篇文章，早期文章可展开查看。原来的 `/blog/` 链接会转到这里。

## 更新动态

将新动态加在 `_data/news.yml` 顶部，按月份由新到旧排列。用 `month` 填写月份，如 `"2026-10"`，用 `text` 写正文。用 `[BackportBench][backportbench]` 这样的 Markdown 引用，可以自动链接到 `_data/publications.yml` 中同一 `id` 的论文。首页显示前三条，News 按年份展示全部动态。

## 添加论文

页眉的 Publications 指向 `/publications/`，列出 `_data/publications.yml` 中的全部论文。首页 Research 也从这里读取论文，另外还会展示对应主题的研究随笔和进行中的工作。在对应研究方向下按展示顺序插入一条论文记录即可。

- `id` 是论文的唯一标识，建议用小写英文和连字符，如 `dont-guess`。论文发表后更新 `venue` 和 `url` 时保留原来的 `id`。
- `theme` 填 `_data/topics.yml` 中对应方向的 `id`，如 `alignment`。
- `venue` 填会议或预印本平台和年份，`title` 填论文全名，`url` 填论文链接。按署名顺序将所有作者写成一个 `authors` 字符串，用英文逗号和空格分隔。与 `_config.yml` 中 `author.name` 一致的姓名会自动加粗。
- 首页展示的论文用 `summary` 写一两句英文导读。可选的 `deck` 用于补充一句简短说明，`code` 和 `data` 分别链接到代码和数据。

## 更新研究方向

`_data/topics.yml` 的记录顺序决定研究方向的展示顺序。每个方向有唯一的 `id`、名称 `name` 和引导问题 `question`。首页简介的四个关键词通过这些 `id` 跳转。修改 `id` 或设置 `archive_only: true` 时，记得同步调整 `index.html` 里的链接。

要在首页预告正在进行的研究，在对应方向下添加 `wip`，填写标题 `title` 和简短说明 `caption`。有了公开论文后，删除这段 `wip`，再把论文加入 `_data/publications.yml`。
