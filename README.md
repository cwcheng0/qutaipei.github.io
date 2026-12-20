# 趣台北网站视觉改版

本包提供新版首页 `index.html`、全站样式 `css/site.css` 与交互脚本 `js/site.js`。

## 部署
1. 备份 GitHub 仓库现有文件。
2. 将 `index.html` 上传至仓库根目录，覆盖旧首页。
3. 将 `css/site.css` 与 `js/site.js` 上传至对应目录。
4. 保留现有 `images/` 目录；新版首页直接复用仓库中的图片文件名。
5. GitHub Pages 更新后检查桌面与手机画面。

## 说明
- 首页文案采用简体中文（`lang="zh-CN"`）。
- 设计为响应式布局，包含移动端导航、服务卡片、景点展示与联系入口。
- 原有页面链接（tour、guide、car、hotel、favoriate、about、contact、notice 等）保留。
- 此版本只替换首页及新增独立 CSS/JS，不会自动翻译其他 HTML 页面；要让全站每个页面都统一为简体中文，还需要逐页改写其内容和导航。
- 图片使用已有的 `/images/` 资源，不要求删除或重命名原照片。
