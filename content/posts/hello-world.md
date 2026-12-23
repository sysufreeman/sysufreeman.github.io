---
title: "Hello, World —— 博客开张了"
date: 2026-12-20T10:00:00+08:00
draft: false
summary: "这套博客的使用手册：怎么写文章、常用命令、推送失败的排查办法。"
tags: ["Hugo", "PaperMod", "GitHub Pages"]
categories: ["建站"]
ShowToc: true
TocOpen: true
---

这篇文章就是这份博客的使用手册。

## 这套博客是怎么工作的

整个流程只有三步：

1. 在本机用 Markdown 写文章
2. `git push` 到 GitHub
3. GitHub Actions 自动编译并发布到 GitHub Pages

不需要在本地手动编译，也不用提交生成的网页文件 —— 推代码即发布。

## 技术栈

| 环节 | 选择 |
|---|---|
| 生成器 | Hugo |
| 主题 | PaperMod（暗色模式、搜索、归档开箱即用） |
| 托管 | GitHub Pages |
| 自动部署 | GitHub Actions |
| 评论 | giscus（基于 GitHub Discussions） |

## 目录结构

文章按栏目（section）分目录存放，**目录名决定 URL**：

| 目录 | 栏目 | URL |
|---|---|---|
| `content/tech/` | 技术 | `/tech/` |
| `content/tech/notes/` | 笔记（技术下方下拉） | `/tech/notes/` |
| `content/reading/` | 读书 | `/reading/` |
| `content/reading/notes/` | 读书笔记（读书下方下拉） | `/reading/notes/` |
| `content/posts/` | 随笔 | `/posts/` |

每个栏目下的 `_index.md` 定义该栏目的标题和描述，例如 `content/tech/_index.md`。

## 怎么写一篇新文章

### 1. 新建

```bash
cd /Users/freeman/Freeman_blog

# 选一个栏目，文件名就是 URL 里的路径
hugo new content tech/某个技术话题.md       # 技术
hugo new content reading/某本书.md         # 读书
hugo new content posts/随手记.md           # 随笔
hugo new content tech/notes/某个笔记.md     # 技术 → 笔记（子栏目）
```

会自动带上 front matter 模板。

### 2. 写内容

```yaml
---
title: "文章标题"
date: 2026-12-20T10:00:00+08:00
draft: false          # true = 不发布，只在本地 hugo server -D 时可见
summary: "列表页显示的摘要"
tags: ["标签1", "标签2"]
categories: ["分类"]
ShowToc: true         # 是否显示目录
TocOpen: true         # 目录是否默认展开（侧边栏里建议开，手机上可点一下收起）
comments: false       # 可选：关掉这篇文章的评论区
---
```

> **注意**：`date` 不要写成未来的时间点。Hugo 默认跳过未来日期的内容，文章会**直接不出现在构建结果里**（表现就是写完推上去，线上什么都没有）。

### 3. 本地预览

```bash
hugo server -D
```

打开 <http://localhost:1313>。`-D` 表示连草稿也一起显示。保存文件后页面自动刷新。

也可以只跑一次完整构建，确认没报错（可选）：

```bash
hugo --gc --minify
```

### 4. 发布

```bash
git add .
git commit -m "新文章：xxx"
git push
```

等 30 秒左右 Actions 跑完就上线了。

查看部署状态：

```bash
gh run list --limit 3
```

## 推送出错的解决办法

### `Error in the HTTP2 framing layer`

git 的 HTTP/2 连接不稳定。强制用 HTTP/1.1：

```bash
git -c http.version=HTTP/1.1 push
```

### `Failed to connect to github.com port 443` / `Empty reply from server` / `Recv failure: Operation timed out`

网络抖动，直接重试即可。也可以写成循环重试：

```bash
for i in 1 2 3 4 5; do
  git -c http.version=HTTP/1.1 push && break
  sleep 10
done
```

### `Bad credentials`，或 gh 提示 token 过期

gh 的登录令牌过期了，刷新一下：

```bash
gh auth refresh -h github.com
```

### `failed to store: -1`

无害提示（凭据写不进 keychain）。**推送本身是成功的**，不用管。

### 推送成功但线上没变化

先看 Pages 模式是不是 `workflow`：

```bash
gh api repos/sysufreeman/sysufreeman.github.io/pages
```

`build_type` 必须是 `workflow`。如果是 `legacy`（会把 main 分支当 Jekyll 站点），改成：

```bash
gh api -X PUT repos/sysufreeman/sysufreeman.github.io/pages -f build_type=workflow
```

> Actions 里那条 `pages build and deployment` 的**失败记录**是早期 legacy 模式留下的，可以忽略，现在不会再触发。

## 常见改动位置

| 想改什么 | 改哪里 |
|---|---|
| 博客标题 | `hugo.toml` → `title` |
| 首页自我介绍 / 头像 | `hugo.toml` → `[params.homeInfoParams]` |
| 导航菜单（含下拉） | `hugo.toml` → `[[menu.main]]` |
| 评论区 | `hugo.toml` → `[params.giscus]` |
| 亮/暗色默认 | `hugo.toml` → `defaultTheme` |
| 自定义样式 | 新建 `assets/css/extended/*.css`（PaperMod 自动加载） |

### 加一个下拉菜单项

```toml
[[menu.main]]
  identifier = "tech-some"    # 必须唯一
  name = "显示文字"
  url = "/tech/some/"
  parent = "tech"             # 挂到「技术」下面；读书是 "reading"
  weight = 2                  # 下拉里的排序，小的在前
```

对应的 `content/tech/some/_index.md` 也要建，否则链接是 404。

## Markdown 支持

- 标题、表格、列表、引用块 ✅
- 代码块（带复制按钮）✅
- 行内代码 `like this` ✅
- 目录自动生成，宽屏下固定在**右侧边栏**，点进小节后还能继续跳转（靠 `ShowToc: true`）✅

> 引用块长这样，可以用来强调观点。

## 待办

- [x] 加评论系统（giscus）
- [x] 首页头像
- [x] 导航下拉菜单
- [ ] 配置自定义域名
- [ ] favicon

---

后续会慢慢补充。欢迎常来。
