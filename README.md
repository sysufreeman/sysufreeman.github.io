# Freeman's Blog

个人博客，基于 **Hugo + PaperMod**，托管在 **GitHub Pages**。

- 线上地址：<https://sysufreeman.github.io/>
- 主题：[PaperMod](https://github.com/adityatelange/hugo-PaperMod)（已直接放在 `themes/PaperMod`，不需要额外拉取）

---

## 日常写文章

```bash
# 1. 新建文章（会自动带上 front matter）
hugo new content posts/my-new-post.md

# 2. 写内容
$EDITOR content/posts/my-new-post.md

# 3. 本地预览（-D 表示连草稿一起显示）
hugo server -D
# 打开 http://localhost:1313

# 4. 发布：push 即上线
git add .
git commit -m "新文章：xxx"
git push
```

推送后等 1～2 分钟，GitHub Actions 会自动构建并部署。

---

## 文章 front matter 说明

```yaml
---
title: "文章标题"
date: 2026-12-22T20:00:00+08:00
draft: false          # 改成 true 就不会被发布
summary: "列表页显示的摘要"
tags: ["Hugo", "建站"]
categories: ["技术"]
ShowToc: true         # 是否显示目录
TocOpen: false        # 目录是否默认展开
---
```

> **注意**：`draft: false` 才会发布。写成 `true` 就只在本地 `hugo server -D` 时可见，不会被推到线上。

---

## 目录结构

```
.
├── hugo.toml              # 全站配置（标题、菜单、主题参数）
├── archetypes/            # 新建文章时的模板
├── content/
│   ├── posts/             # 文章都放这里
│   ├── about.md           # 「关于」页
│   ├── archives.md        # 「归档」页（layout: archives）
│   └── search.md          # 「搜索」页（layout: search）
├── themes/PaperMod/       # 主题（已随仓库一起提交）
├── static/                # 静态文件（图片、favicon 等，原样复制到站点根目录）
└── .github/workflows/
    └── hugo.yaml          # 自动部署配置
```

---

## 常见改动

| 想改什么 | 改哪里 |
|---|---|
| 博客标题 | `hugo.toml` → `title` |
| 首页自我介绍 | `hugo.toml` → `[params.homeInfoParams]` |
| 顶部导航菜单 | `hugo.toml` → `[[menu.main]]` |
| 默认亮/暗色 | `hugo.toml` → `defaultTheme`（`auto`/`light`/`dark`） |
| 每页文章数 | `hugo.toml` → `[pagination] pagerSize` |
| 社交图标 | `hugo.toml` → `[[params.socialIcons]]` |
| 自定义样式 | 新建 `assets/css/extended/custom.css`（PaperMod 会自动加载） |

---

## 部署依赖

仓库的 `Settings → Pages → Source` 必须是 **GitHub Actions**（不是 "Deploy from a branch"）。

Workflow 需要这三个权限，已在 `.github/workflows/hugo.yaml` 里写好：

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

---

## 更新主题

主题文件是直接提交进仓库的（不是 git submodule），更新时重新下载覆盖即可：

```bash
curl -L https://codeload.github.com/adityatelange/hugo-PaperMod/tar.gz/refs/heads/master -o /tmp/pm.tar.gz
rm -rf themes/PaperMod && mkdir -p themes/PaperMod
tar -xzf /tmp/pm.tar.gz -C themes/PaperMod --strip-components=1
git add themes/PaperMod && git commit -m "chore: 更新 PaperMod 主题"
```

---

## 本地环境

- 安装 Hugo：`brew install hugo`
- 验证：`hugo version`（本项目在 v0.172.4 下验证通过）
