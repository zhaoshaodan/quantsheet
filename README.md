# 料单 / QuantSheet 静态页说明

**正式地址**：https://zhaoshaodan.github.io/quantsheet/

本目录 6 个文件直接由 GitHub Pages 发布（main / root）：

- `index.html` — 官网首页
- `privacy.html` — 隐私政策（ASC 隐私政策 URL）
- `support.html` — 技术支持（ASC 支持 URL）
- `terms.html` — 使用条款
- `style.css` — 四页共用样式
- `i18n.js` — 中英词典 + 语言切换逻辑（纯前端，无 fetch）

## 上线信息

- 首页：https://zhaoshaodan.github.io/quantsheet/
- 隐私政策：https://zhaoshaodan.github.io/quantsheet/privacy.html
- 技术支持：https://zhaoshaodan.github.io/quantsheet/support.html
- 使用条款：https://zhaoshaodan.github.io/quantsheet/terms.html

页面内已无任何占位符（无 `[开发者姓名]` / `[域名]` / `[App Store 链接]` / `[生效日期]` / `[版本号]` / `[构建号]`），可直接作为正式站点使用。生效日期 2026-12-20；版本 1.0.0（构建 1）；不署名开发者姓名，统一写「QuantSheet 开发者」。

## App Store 下载入口（当前隐藏）

App 尚未上架，为避免 404，**首页的下载按钮与「下载」小节已删除**，当前 `index.html` 中没有 App Store 下载链接。

上架后补回步骤：

1. 在 `index.html` 首屏 hero 区与「定价」小节之后，各重新加入一个下载按钮 `<p data-i18n-html="…"><strong><a href="真实 App Store URL">…</a></strong></p>`。
2. 在 `i18n.js` 的 `zh` 与 `en` 两个词典中补回对应键值。
3. 下载按钮文案两语各一份，指向同一个真实 App Store URL。

## 中英双语切换

- 页头右侧「中文 / EN」按钮即时切换当前页，不跳页。
- 词典内联在 `i18n.js` 顶部的 `const I18N = { zh: {...}, en: {...} }`，不使用 fetch，`file://` 本地预览也可用。
- 语言选择存 `localStorage` 的 `qs-lang`；无存储时按 `navigator.language` 判断（`zh` 开头用中文，否则英文）。
- 切换会同步更新 `<html lang>`（`zh-CN` / `en`）、`document.title`、`<meta name="description">`。

## 修改文案时

正文中文与 `../` 目录下的四份 Markdown 草稿对应；改文案需同步 `i18n.js` 的 `zh` / `en` 两侧，并保证两侧键集合一致。四页导航、样式、脚本引用均为相对路径，不要改成绝对地址。
