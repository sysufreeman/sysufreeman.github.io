---
title: "Hello, World —— 博客开张了"
date: 2026-12-20T10:00:00+08:00
draft: false
summary: "第一篇博文：这套博客是怎么搭起来的，以及以后怎么写新文章。"
tags: ["Hugo", "PaperMod", "GitHub Pages"]
categories: ["建站"]
ShowToc: true
TocOpen: false
---

这篇文章本身就是一份使用说明。

## 这套博客是怎么工作的

整个流程只有三步：

1. 在本机用 Markdown 写文章
2. `git push` 到 GitHub
3. GitHub Actions 自动把站点编译好并发布到 GitHub Pages

也就是说，**你不需要在本地手动编译**，也不需要把生成的网页文件提交上去。推代码即发布。

## 技术栈

| 环节 | 选择 |
|---|---|
| 生成器 | Hugo（单文件二进制，构建极快） |
| 主题 | PaperMod（暗色模式、搜索、归档开箱即用） |
| 托管 | GitHub Pages |
| 自动部署 | GitHub Actions |

## 以后怎么写新文章

在项目根目录执行：

```bash
hugo new content posts/my-new-post.md
```

然后用任意编辑器打开 `content/posts/my-new-post.md` 写内容，写完：

```bash
git add .
git commit -m "新文章：我的第一篇随笔"
git push
```

等一两分钟，GitHub Actions 跑完，线上就能看到了。

## 本地预览

写的时候想看效果，运行：

```bash
hugo server -D
```

然后打开 <http://localhost:1313>。`-D` 表示连草稿（draft）也一起显示。保存文件后页面会自动刷新。

## 这篇博文用到的 Markdown 能力

- 标题、表格、列表 ✅
- 代码块带复制按钮 ✅
- 行内代码 `like this` ✅
- 引用块 ✅

> 引用块长这样。可以用来强调观点。

## 待办

- [ ] 加评论系统（giscus 基于 GitHub Discussions，免费）
- [ ] 配置自定义域名
- [ ] 放一个头像到 `static/`

---

后续会慢慢补充。欢迎常来。
