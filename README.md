# 料单 / QuantSheet 静态页部署说明

本目录的 6 个文件可直接发布到 GitHub Pages：

- `index.html` — 官网首页
- `privacy.html` — 隐私政策（ASC 隐私政策 URL）
- `support.html` — 技术支持（ASC 支持 URL）
- `terms.html` — 使用条款
- `style.css` — 四页共用样式
- `i18n.js` — 中英词典 + 语言切换逻辑（纯前端，无 fetch）

## 部署步骤

1. 把本目录内容推到 GitHub 仓库（建议放仓库根目录）。
2. 进入仓库 **Settings → Pages → Build and deployment**。
3. Source 选择 **Deploy from a branch**，Branch 选 `main` / `/ (root)`，点击 Save。
4. 等待部署完成，访问 `https://[用户名].github.io/[仓库名]/`。

> 若仓库挂在子路径（如 `username.github.io/repo/`），页面内所有链接均为相对路径（`privacy.html`、`support.html`、`terms.html`、`style.css`、`i18n.js`），**无需修改**即可正常使用。

## 中英双语切换

- 页头右侧有「中文 / EN」按钮，点击即时切换当前页，不跳页。
- 词典内联在 `i18n.js` 顶部的 `const I18N = { zh: {...}, en: {...} }`，**不使用 fetch**，因此 `file://` 本地双击预览也能正常切换。
- 语言选择存 `localStorage` 的 `qs-lang`；无存储时按 `navigator.language` 判断（以 `zh` 开头用中文，否则英文）。
- 切换会同步更新 `<html lang>`（`zh-CN` / `en`）、`document.title` 和 `<meta name="description">`。
- 待填清单在英文模式下显示为 `Pre-launch checklist`。
- 品牌名「料单 / QuantSheet」、邮箱、专有名词（SwiftData / UserDefaults / StoreKit / CoreGraphics / AppStore.sync() / Data Not Collected）中英一致，不翻译。
- `href="[App Store 链接]"` 是**双语共用的机器 token**，切换语言时脚本会保留 href 原值，只替换链接文字。替换成真实 URL 后，两种语言都指向同一个地址。

## 部署前必须替换的占位符

| 占位符（中文页） | 英文页对应 | 出现位置 | 说明 |
|---|---|---|---|
| `[开发者姓名]` | `[Developer Name]` | 四个 HTML 页脚，及首页 / 隐私政策 / 使用条款正文 | 个人开发者姓名 |
| `[域名]` | `[domain]` | 四个 HTML 正文（页面地址、待填清单中的链接说明） | 静态页实际域名；正文里的 `https://[域名]/...` 文本需一并替换 |
| `[App Store 链接]` | `[App Store link]` | `index.html`：`href="[App Store 链接]"` 两处，及待填清单文字 | App Store 产品页地址 |
| `[生效日期]` | `[Effective Date]` | `privacy.html`、`terms.html` 正文 | 政策 / 条款生效日期 |
| `[版本号]` | `[Version]` | `support.html` 正文 | 当前 App 版本，如 `1.0.0` |
| `[构建号]` | `[Build]` | `support.html` 正文 | 当前构建号，如 `1` |

替换时请用文本编辑器全局搜索 `[` 定位；**中英两套都要替换**（`i18n.js` 的 `zh` 和 `en` 词典里各有一份）。方括号占位仅用于部署前提示，不应出现在正式页面。

## 注意事项

- 每个 HTML 尾部的「待填清单」/ `Pre-launch checklist` 为部署提醒块，正式发布前确认全部替换后**可整块删除**（删除时同步清理 `i18n.js` 里对应的 `*.43` 等条目）。
- 四个页面的导航、样式、脚本引用均为相对路径，不要改成绝对地址。
- 正文文案与 `../` 目录下的四份 Markdown 一一对应；修改文案时需同步更新 HTML 的初始中文文本和 `i18n.js` 词典的 `zh` / `en` 两侧。
