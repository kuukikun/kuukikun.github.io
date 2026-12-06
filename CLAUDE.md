# CLAUDE.md — 空気喫茶店（个人博客 · Astro）

> 给 Claude Code 阅读（本地或云端会话都适用）。
> 与我对话用**中文**；代码、标识符、文件名、提交信息用英文。

## 0. 概况

- 线上：https://kuukikun.github.io/ ；仓库：`kuukikun/kuukikun.github.io`
- **源码分支是 `main`**：推送到 `main` = 自动构建并公开上线（约 1–2 分钟）。
- `master` 是旧 Hexo 站的构建产物，仅作备份。**不要在 `master` 上工作、提交或推送。**
- 技术栈：Astro 6 · Content Collections · `astro:assets` 图片优化 · TypeScript · 原生 CSS。
- Node `>=22.12`（见 `.nvmrc` / `package.json` engines），包管理器 npm（已提交 `package-lock.json`）。
- 部署：`.github/workflows/deploy.yml`（官方 `withastro/action`，Node 22），GitHub Pages 来源 = GitHub Actions。

## 1. 常用命令

```bash
npm install
npm run dev      # 本地预览 http://localhost:4321/ （草稿也会显示）
npm run build    # 推送前必须通过（schema / 图片路径写错会在这里报错）
npm run preview  # 预览构建产物
```

## 2. 目录速览

| 路径 | 作用 |
|---|---|
| `src/content/posts/` | 全部文章。随笔 = 单个 `.md`；摄影日记或带图随笔 = 文件夹 `slug/index.md` + 图片 |
| `src/content.config.ts` | 文章 schema（见第 3 节） |
| `src/data/excerpts.ts` | 首页轮换片单（取自豆列「我最爱的影视」 https://www.douban.com/doulist/162152438/ ） |
| `src/components/Sidebar.astro` | 侧栏：品牌「空気喫茶店」、导语、导航 INTRO/ESSAYS/PHOTOS/ABOUT、近况；移动端「横线+圆点」开合开关 |
| `src/components/BaseHead.astro` | `<head>`：标题、描述、Google Fonts（Noto Serif SC/JP） |
| `src/components/PostListItem.astro` / `Tag.astro` | 列表行（日期+标签+标题+摘要，PHOTO 缩略图在右）/ ESSAY·PHOTO 胶囊标签 |
| `src/layouts/BaseLayout.astro` | 默认 = 侧栏两栏（首页/列表/INTRO/ABOUT）；`reading` 模式 = 文章页（顶栏导航 + 居中阅读列） |
| `src/pages/index.astro` | 首页：轮换片单 + 最近三篇 + MORE → `/archive/` |
| `src/pages/intro.astro` | 长自述（末尾落款） |
| `src/pages/about.astro` | 关于：近况 / 途中 / 联系 |
| `src/pages/archive.astro` | 全部文章（随笔+摄影按时间倒序） |
| `src/pages/essays/`、`photos/` | 按类型的列表 |
| `src/pages/posts/[...slug].astro` | 文章详情：右侧目录（h2/h3）+ scroll-spy 高亮；摄影日记渲染图集 |
| `src/styles/global.css` | 设计 token、排版、纸张颗粒、入场动画 |
| `design_handoff_home_redesign/` | 首页改版的设计交接稿（参考用） |

## 3. 写 / 改文章

文件名（或文件夹名）就是网址 slug：`/posts/<slug>/`，**用英文或拼音**，别用中文和空格。

```markdown
---
type: essay            # essay（随笔）或 photo（摄影日记）
title: 文章标题
date: 2026-06-07 14:30:00   # 用实际写作时间（补录旧文保持原日期）
summary: 一句话摘要，显示在列表里。
tags: []
lang: zh               # zh 或 ja
draft: false           # true = 草稿：不进任何列表，也不进生产构建（仅本地 dev 可见）
---
正文……（## / ### 小标题会自动进入文章页右侧目录）
```

摄影日记额外字段：`cover: ./01.jpg`，`gallery:` 为 `- src / alt / caption` 列表（caption 写「地点 · 器材」，器材：Fujifilm X-M5、DJI Pocket 3、iPhone 17 Pro）。

**图片**：放在文章文件夹里，用相对路径（`./01.jpg`，正文用 `![说明](./01.jpg)`），由 `astro:assets` 自动压缩、转 webp、多尺寸。**不要放 `public/`，不用外部图床**。原图建议长边 ≤ 2500px。

首页「最近三篇」与各列表都由文章数据自动生成，不需要手改。

## 4. 设计约定（改前先说明理由）

- Token（`global.css`）：`--bg #f5f1ea` 暖纸、`--ink #36322d`、`--ink-soft #544f48`、`--muted #a7a094`、`--faint #c4bdb0`、`--line #e4ded2`、`--accent #bf5b30` 赭石红（另有 `--accent-ink` / `--accent-soft` / `--accent-tint`）。
- 赭石红只用于：品牌、链接/hover、当前导航（7px 圆点）、TOC 当前项、`::selection`、旋钮鼠标指针、`MORE →`、`← HOME` 胶囊、引号「」。
- 字体：中日文衬线 Noto Serif SC/JP（Google Fonts 加载，保证手机端统一）；UI 小字 Inter。
- 布局：侧栏 282px / 间距 74px / 容器 1080px；移动端断点 760px。
- 动画只用淡入/轻微位移，并尊重 `prefers-reduced-motion`；尽量零运行时 JS（现有的小脚本：首页轮换、移动端导航开关、文章页 scroll-spy）。
- 不擅自改 schema 或 token；要改先说明理由。

## 5. 工作约定

- 页面 / 设计 / 结构改动：**先给方案、等我确认再动手**。
- 推送 `main` 就是公开发布：**我要求发布时再 push**；push 前 `npm run build` 必须通过。
- 提交信息用英文、粒度小。
- 不要提交：`写作指南.md`（本地私有）、`clone_blog/`（旧 Hexo 源）、`.claude/`（已在 `.gitignore`）。
- 每次完成后用一段话告诉我「做了什么 / 线上何时生效 / 还有什么待定」。
