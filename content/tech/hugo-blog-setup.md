---
title: "用 Hugo + PaperMod 搭一个自动部署的博客"
date: 2026-12-21T15:00:00+08:00
draft: false
summary: "选型思路、踩过的坑，以及 push 即发布的部署流程。"
tags: ["Hugo", "PaperMod", "GitHub Actions"]
categories: ["建站"]
ShowToc: true
TocOpen: false
---

## 为什么选 Hugo

写博客的核心诉求就一个：**用 Markdown 写，push 完能看**。在这个前提下比较了几个方案：

| 方案 | 依赖 | 构建速度 | 结论 |
|---|---|---|---|
| Hugo | 单文件二进制，无 Node 依赖 | 极快 | 选它 |
| Astro | npm 依赖多 | 中等 | 视觉更现代，但更重 |
| Hexo | npm | 慢 | 中文资料多，维护一般 |

Hugo 最吸引我的一点是**不需要 Node**——少一整层依赖，就少一整层出问题的机会。

## 目录结构与 section

文章按 section 分目录存放，每个 section 会成为独立的栏目：

```
content/
├── tech/        → /tech/        技术
├── reading/     → /reading/     读书
└── posts/       → /posts/       随笔
```

新建文章：

```bash
hugo new content tech/some-topic.md
```

## 踩过的三个坑

### 1. 日期写成未来时间，文章直接消失

Hugo 默认跳过 `date` 在未来的内容。示例文章日期写成 20:00，而当时是 19:48，结果**文章和 about 页都没被构建**，页面文件根本不存在。

```yaml
# 这样写当天不会被构建
date: 2026-12-22T20:00:00+08:00
```

改成过去的时间就好了。

### 2. Pages 被自动开成了 legacy 模式

仓库名叫 `用户名.github.io` 时，GitHub 会自动开启 Pages，但用的是 legacy 模式——它按 Jekyll 去构建 main 分支根目录。必须改成 workflow 模式：

```bash
gh api -X PUT repos/OWNER/REPO/pages -f build_type=workflow
```

### 3. `languageCode` 已经废弃

Hugo 0.158 起用 `locale` 取代：

```toml
# 旧写法（会报警告）
languageCode = "zh-cn"
# 新写法
locale = "zh-CN"
```

## 部署流程

GitHub Actions 在每次 push 到 main 时自动构建并发布，约 30 秒完成。需要的权限少一个都会失败：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

---

整套下来，写文章的体验就是：`hugo new` → 写 → `git push` → 等半分钟在线。
