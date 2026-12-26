# DZPMX

[个人作品集与技术笔记](https://dzpmx.github.io/) 使用 GitHub Pages、Jekyll 和 [Hux Blog](https://github.com/Huxpro/huxpro.github.io) 主题。

## 写文章

在 `_posts` 中添加 `YYYY-MM-DD-文章名称.md`，或直接编辑对应的 Markdown。上传到 `main` 后，GitHub Pages 会自动发布；到仓库 **Actions** 查看部署是否成功。只有仓库文件保存成功还不代表网页已经更新。

```yaml
---
layout: post
title: "文章标题"
date: 2026-10-07 00:00:00 +0800
no-catalog: false
typora-root-url: ../
typora-copy-images-to: ../assets/images/文章目录
tags:
  - Graphics Sutdy
---
```

正文使用 Markdown。用 `##`、`###` 等标题组织章节，文章目录会读取正文标题生成跳转。没有小标题的短文设置 `no-catalog: true`，不要为凑目录改动正文。本站当前 Hux 模板读取的是 `no-catalog`，不使用旧文档中的 `catalog` 字段。

图片放在 `assets/images/`，正文引用例如：

```markdown
![图片说明](/assets/images/文章目录/figure-01.png)
```

图片需要图注时，可以沿用现有文章的 `<figure>` / `<figcaption>` 结构。正文图片保留比例，居中并限制显示宽度。首页先列出设置了 `pinned: true` 的文章。置顶文章和其余文章分别按日期从新到旧排列。文件名和 `date` 保持一致。

在文章开头的 `tags` 中沿用 `Technical Artist`、`Graphics Sutdy`、`Math` 和 `闲谈`，页面分别显示为「技术美术」「图形学」「数学」「闲谈」。`_config.yml` 中的 `tag_labels` 控制显示名称，原标签保留在筛选链接里。含空格的标签保持为一个列表项。

## 本地写作

本地仓库位于 `E:\GitHub\DzPmx.github.io`。用 Typora 打开这个文件夹，在 `_posts` 中编辑文章，保留开头的日期、标签和目录设置。新文章复制上面的配置，将文章目录、标题、日期和标签替换为实际值。

- 开始编辑前，在 GitHub Desktop 中点击 **Fetch origin**，有更新时再点击 **Pull origin**。
- `typora-root-url: ../` 让 Typora 从博客根目录查找 `/assets/images/...` 图片；`typora-copy-images-to` 指定这篇文章插入图片时的保存目录。
- 插入或粘贴图片后，检查图片链接以 `/assets/images/` 开头。不要提交 `C:\...`、`file:///...` 或 `../assets/...` 这样的正文图片地址；文章发布后的网址层级与本地文件夹不同。
- Typora 中保存文件后，在 GitHub Desktop 查看文章和图片改动，填写提交说明，点击 **Commit to main**，再点击 **Push origin**。只有推送后才会触发博客发布。
- Typora 用于正文编辑，文章目录和页面布局以实际网页为准。无需导出 HTML 或插入 `[TOC]`。

## 数学公式

含公式的文章在开头配置中加上 `math: true`，正文沿用 Typora 的写法：

- 内联公式：`$P=O+tD$`。
- 独立公式：用单独两行 `$$` 包住公式。

推送后，GitHub Actions 使用 Pandoc 解析这些文章，在 Markdown 转换前保护公式中的竖线、下标和反斜杠；网页通过固定版本的 MathJax 显示公式。源 Markdown 不会被改写回仓库，普通文章继续使用原来的解析方式。无需在本地安装 Pandoc 或运行构建。

## 站点维护

- `_config.yml` 设置站点名称、作者、语言和时区。
- `index.md` 设置首页简介和文章列表标题。
- 首页和职业时间线共用 `_includes/experience.html` 中的项目、时间、岗位和官网链接。
- `_includes/sculpture.html` 用 WebGL 2 绘制首页的互动图形。
- `_layouts/`、`_includes/`：Hux 页面结构及本站集成。
- `css/bootstrap.min.css`、`css/hux-blog.css`：Hux 使用的原版样式。
- `css/dzpmx.css` 控制深色主题、响应式排版和文章图片的显示尺寸。
- `js/`：Hux 导航、目录和标签归档依赖。
- `_config.yml` 的 `exclude` 列出了不再打包的旧头图和海报。文章里的 `header-img` 可原样保留，正文图片仍由文章内的链接加载。

**Settings → Pages → Source** 使用 **GitHub Actions**。发布流程位于 `.github/workflows/pages.yml`，推送到 `main` 后自动处理公式文章、生成并部署博客。日常仍使用 Typora 保存、GitHub Desktop 提交和推送。
