# Ninebot MiOS · Ranger 主题

九号 TFT 仪表 MiOS 外置主题「Ranger」：墨色简约风格。

- `index.html`：网页版主题源码（预览 / 调版用）
- 打包好的 `.ntm` 主题包见本仓库 **Releases**

主题内容：开机三幕、驾驶舱（导航中码表上方显示导航卡片）、左侧菜单、6 个弹窗（讯息 / 导航 / 功率 / 音乐 / 行程 / 设置）、待机充电页、系统与来电弹窗。

## 预览

| 驻车 | 行驶 |
| --- | --- |
| ![驻车](docs/preview-park.png) | ![行驶](docs/preview-ride.png) |

![导航卡片](docs/preview-navi.png)

## 本地预览

网页版依赖 [MiOS-NTM-Theme-Design](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design) 工具链的 `tools/ntm-kit.js`：把本仓库放到该工具链目录的同级（与作者本地布局一致），在上层目录起 `python -m http.server`，打开 `/Ranger/index.html?v=1&c=1`；也可以把 `index.html` 里 `ntm-kit.js` 的路径改成你本地工具链的相对路径。

## 来源

- 主题版式、配色与代码：Jov3
- 预览引擎与 NTM 打包工具链：[shaun071212-cell/MiOS-NTM-Theme-Design](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design)（MiOS 1.6.2 · NTM1 ABI v1）
- 字体烘焙用到系统自带的 Bahnschrift 与微软雅黑

## 许可

MIT，见 [LICENSE](LICENSE)。
