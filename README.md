# 商业学习

学习商业知识，记录读书笔记与案例分析。

GitHub Pages 网站地址：https://feelang.github.io/business-learning/

## 本地预览

安装 Ruby 和 Bundler 后，在项目根目录运行：

```sh
bundle install
bundle exec jekyll serve
```

访问 http://localhost:4000/business-learning/ 。

## 添加文章

在 `_posts/` 中添加 `YYYY-MM-DD-slug.md` 文件，例如 `2026-12-20-business-model.md`：

```markdown
---
title: 商业模式学习笔记
---

在这里编写 Markdown 正文。
```

文章会自动按年份和日期显示在首页。图片可放在 `assets/images/` 中，使用 `{{ '/assets/images/example.png' | relative_url }}` 引用。

## 发布到 GitHub Pages

将项目推送至 GitHub 的 `main` 分支，在仓库 Settings → Pages 中选择 **Deploy from a branch**，分支选择 `main`，目录选择 `/ (root)`。之后推送新增文章即可自动构建和发布网站。
