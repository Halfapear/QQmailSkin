# QQ 邮箱 / Outlook 网页版 · 壁纸毛玻璃皮肤

一个 Tampermonkey 用户脚本，给 **QQ 邮箱网页版** 和 **Outlook 网页版** 换上壁纸背景 + 毛玻璃卡片。

只改样式，不碰邮件数据，不联网、不上报任何信息。

![阅读区](screenshots/reader-frosted.png)

## 效果

- 壁纸铺满整个页面，界面元素变成半透明毛玻璃
- 邮件列表每行是一张独立的玻璃卡片，行与行之间透出壁纸
- 阅读区是一整块毛玻璃面板，正文压在浅色底上，不影响阅读
- 内置 12 张壁纸，右下角 🎨 一键切换
- 三个滑杆实时调：遮罩浓度 / 面板不透明度 / 玻璃模糊

| 列表 | 壁纸库 |
|---|---|
| ![列表](screenshots/list-view.png) | ![壁纸](screenshots/wallpapers.png) |

## 安装

1. 先装浏览器扩展 [Tampermonkey](https://www.tampermonkey.net/)（Edge / Chrome / Firefox 都支持）
2. 装好后点下面任意一条，Tampermonkey 会弹出安装页：
   - **Greasy Fork（推荐）**：<https://greasyfork.org/zh-CN/scripts/607636>
   - **jsDelivr 直链（国内快）**：<https://cdn.jsdelivr.net/gh/Halfapear/QQmailSkin@main/qq-outlook-skin.user.js>
   - 仓库内文件：[qq-outlook-skin.user.js](./qq-outlook-skin.user.js)
3. 点「安装」即可

也可以复制脚本内容，在 Tampermonkey 管理面板里「添加新脚本」粘贴进去。

> 更新地址已指向 jsDelivr（`@updateURL` / `@downloadURL`），国内也能自动更新；Greasy Fork 站点在国内需要代理才能打开。

## 使用

打开 <https://wx.mail.qq.com> 或 <https://outlook.office.com/mail>，右下角会出现一个 🎨 按钮：

- 点开是壁纸选择面板，12 张缩略图，点哪张换哪张
- 「无壁纸」可以去背景，只保留毛玻璃
- 「上传图片」可以用自己的图（会转成 data URL 存在本地 localStorage）
- 三个滑杆分别控制：遮罩浓度、面板不透明度、玻璃模糊
- 「重置」恢复默认

设置保存在 `localStorage` 的 `dsh_skin_cfg_v5` 键里，不上传任何地方。

## 兼容性

| 站点 | 状态 |
|---|---|
| QQ 邮箱网页版（<https://wx.mail.qq.com>） | 已适配，选择器经过实测 |
| Outlook 网页版（<https://outlook.office.com/mail>） | 已适配，覆盖列表/阅读/写信主要区域 |

QQ 邮箱的类名是压缩过的（`.frame-route-wrap`、`.mail-list-page-item` 这类），腾讯改版后可能需要更新选择器。

## 说明

- 壁纸来自作者本地收藏，已转成 base64 内嵌在脚本里，所以脚本有 1.6 MB
- 想减小体积：删掉 `BUILTIN_WALLPAPERS` 数组里不用的项即可
- 玻璃效果依赖 CSS `backdrop-filter`，需要较新的 Edge / Chrome / Firefox

## 致谢

毛玻璃参数模型（壁纸只铺一层、上面盖 veil 遮罩、卡片单独 alpha 这套思路）参考了 DSH 皮肤插件 [dsh-skin-center](https://www.npmjs.com/package/dsh-skin-center) 的实现方式，代码本身是为这两个邮箱站点重写的。

## License

MIT
