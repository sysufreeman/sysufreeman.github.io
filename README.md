# Freeman's Blog

个人博客，基于 **Hugo + PaperMod**，托管在 **GitHub Pages**。

- 线上地址：<https://sysufreeman.github.io/>
- 主题：[PaperMod](https://github.com/adityatelange/hugo-PaperMod)（已直接放在 `themes/PaperMod`，不需要额外拉取）

---

## 日常写文章

文章按栏目（section）分目录存放：

| 目录 | 栏目 | URL |
|---|---|---|
| `content/tech/` | 技术 | `/tech/` |
| `content/reading/` | 读书 | `/reading/` |
| `content/posts/` | 随笔 | `/posts/` |

```bash
# 1. 新建文章（选一个栏目目录，会自动带上 front matter）
hugo new content tech/my-new-post.md

# 2. 写内容
$EDITOR content/tech/my-new-post.md

# 3. 本地预览（-D 表示连草稿一起显示）
hugo server -D
# 打开 http://localhost:1313

# 4. 发布：push 即上线
git add .
git commit -m "新文章：xxx"
git push
```

推送后等 1～2 分钟，GitHub Actions 会自动构建并部署。

**注意**：`date` 不要写成未来的时间点，否则 Hugo 会跳过这篇文章（默认不构建未来内容）。

### 新增一个栏目

1. 建目录 + 栏目页：`content/<目录名>/_index.md`（写 `title` 和 `description`）
2. `hugo.toml` 里把目录名加进 `mainSections`，否则首页和归档不会显示
3. `hugo.toml` 的 `[[menu.main]]` 里加一条导航

> 栏目 URL 就是目录名，所以目录名建议用英文小写（`tech`），中文名放在 `_index.md` 的 `title` 里。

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
│   ├── tech/              # 栏目：技术
│   │   ├── _index.md      #   栏目标题/描述
│   │   └── *.md           #   文章
│   ├── reading/           # 栏目：读书
│   ├── posts/             # 栏目：随笔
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
| 自定义样式 | 新建 `assets/css/extended/*.css`（PaperMod 会自动加载） |
| 评论区 | `hugo.toml` → `[params.giscus]`，模板在 `layouts/_partials/comments.html` |

---

## 评论系统

用 [giscus](https://giscus.app/)，基于本仓库的 **GitHub Discussions**，免费、无广告、不用管服务器。

- 全站默认开启评论（`hugo.toml` 里 `[params] comments = true`）
- 某篇不想开评论：front matter 写 `comments: false`
- 文章 ↔ discussion 按 **URL 路径**匹配（`mapping = "pathname"`），改了文章 URL 会变成新的一条讨论
- 评论区主题跟随站点亮/暗切换自动同步

**必须做的一步**：在仓库上安装 giscus 应用，否则评论区会报 "giscus is not installed on this repository"。

1. 打开 <https://github.com/apps/giscus> → 点 **Install**
2. 选择账号 `sysufreeman`
3. 选 **Only select repositories** → 勾 `sysufreeman/sysufreeman.github.io`
4. 点 **Install**

> 配置键名必须是**小写**（`repoid`、`categoryid`），因为 Hugo 会把所有配置键转成小写。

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
