# GitHub Pages 静态站点

这个目录已经整理成 GitHub Pages 可直接发布的静态站点。

## 文件

- `index.html`: 页面入口，来自原始 HTML 报告。
- `.nojekyll`: 让 GitHub Pages 直接发布静态文件，不经过 Jekyll 处理。

## 发布到 GitHub Pages

1. 在 GitHub 新建或打开一个仓库。
2. 将本目录中的文件放到仓库根目录。
3. 进入仓库 `Settings` -> `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择 `main` 分支和 `/ (root)` 目录，然后保存。
6. 发布完成后访问 `https://<你的用户名>.github.io/<仓库名>/`。

提示：GitHub Pages 需要入口文件位于发布目录顶层；这里已经提供了 `index.html`。

## 隐私提醒

GitHub Pages 页面通常会公开在互联网上。若报告包含姓名、病历号、检查编号、住院号、联系方式等个人医疗信息，建议先脱敏后再发布。
