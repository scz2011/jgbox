<div align="center">

<img src="docs/icon.png" width="150" alt="极光影视">

# 极光影视

### 专为大屏而生的 Android TV 影视应用 · 遥控器全链路适配 · 开箱即用

[![最新版本](https://img.shields.io/github/v/release/scz2011/jgbox?style=for-the-badge&color=7C5CFF&label=Release)](https://github.com/scz2011/jgbox/releases/latest)
[![系统要求](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/scz2011/jgbox/releases/latest)
[![下载量](https://img.shields.io/github/downloads/scz2011/jgbox/total?style=for-the-badge&label=Downloads&color=00B4D8)](https://github.com/scz2011/jgbox/releases)
[![平台](https://img.shields.io/badge/TV%20%2F%20%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90-18181B?style=for-the-badge)](https://github.com/scz2011/jgbox/releases/latest)
[![最近提交](https://img.shields.io/github/last-commit/scz2011/jgbox?style=for-the-badge&color=FF6B6B)](https://github.com/scz2011/jgbox/commits/main)
[![提交活跃度](https://img.shields.io/github/commit-activity/m/scz2011/jgbox?style=for-the-badge&color=F7B801)](https://github.com/scz2011/jgbox/graphs/commit-activity)

### [⬇️ 立即下载最新版](https://github.com/scz2011/jgbox/releases/latest) ｜ [蓝奏云备用下载](https://wwbqj.lanzoup.com/jgbox)

</div>

---

## 目录

- [功能特性](#功能特性)
- [界面预览](#界面预览)
- [下载](#下载)
- [安装要求](#安装要求)
- [u-盘安装教程](#u-盘安装教程)
- [常见问题](#常见问题)
- [遥控器操作提示](#遥控器操作提示)
- [版本历史](#版本历史)
- [免责声明](#免责声明)

## 功能特性

- **影视点播**：多站点资源聚合搜索、分类浏览、播放历史与收藏续看
- **电视直播**：内置 IPTV 直播源，支持频道列表、节目单（EPG）与时移回看
- **弹幕互动**：支持第三方弹幕接口，可随时开关
- **强劲播放内核**：基于 Media3 / ExoPlayer，软硬解自由切换
- **倍速与画面**：0.75x ~ 3x 倍速播放，画面比例、亮度、对比度、饱和度随心调节
- **极光视觉**：极光主题启动页、品牌图标与「我的」页头部，支持主题色与玻璃质感定制
- **遥控友好**：所有页面、弹窗、滑块均按 D-pad 焦点导航深度适配，无触摸也能流畅操作
- **预加载缓存**：首页栏目后台静默预加载并本地缓存，配合内容指纹比对，切换栏目零等待

## 界面预览

| 影视首页 · 电影 | 电视剧栏目 |
| :---: | :---: |
| ![影视首页](docs/screenshots/home-movies.jpg) | ![电视剧栏目](docs/screenshots/home-tv.jpg) |
| 搜索发现 · 热搜榜 | 电视直播 · 4K 频道与节目单 |
| ![搜索](docs/screenshots/search.jpg) | ![电视直播](docs/screenshots/live-tv.jpg) |

## 下载

| 渠道 | 地址 | 说明 |
| --- | --- | --- |
| GitHub Releases | [最新版本下载](https://github.com/scz2011/jgbox/releases/latest) | 官方主渠道，支持断点续传 |
| 蓝奏云 | <https://wwbqj.lanzoup.com/jgbox> | 国内备用渠道，访问 GitHub 较慢时使用 |

## 更新方式

- 推荐在 GitHub Releases 下载最新 APK 后直接覆盖安装，收藏、历史与登录状态都会保留
- 电视端已安装浏览器时，可在「我的 → 下载新版本」中跳转下载页
- 没有浏览器的设备请参考下方 U 盘安装教程

## 安装要求

- 系统：**Android 7.0（API 24）及以上**
- 设备：Android TV、电视盒子、带遥控器的智能电视或智能投影仪
- 遥控：支持标准 D-pad 遥控器，全部功能无需触摸操作
- 存储：安装包约 70 MB，请预留足够存储空间

## U 盘安装教程

1. 在电脑浏览器打开上面的下载地址，将 APK 文件拷贝到 U 盘
2. 将 U 盘插入电视的 USB 接口
3. 打开电视自带的文件管理器（没有的话可在应用市场安装一个），找到 U 盘中的 APK
4. 首次安装需在 **系统设置 → 安全 → 安装未知来源应用** 中授予文件管理器安装权限
5. 点击 APK，按屏幕提示完成安装即可使用

> 电视没有文件管理器时，也可在电视自带应用市场中搜索安装「当贝市场」等工具，再通过其文件管理功能找到 U 盘安装包。

## 常见问题

**安装时提示「禁止安装未知来源应用」？**
进入电视系统设置 → 安全 → 安装未知来源应用，为文件管理器或浏览器开启权限后重试。

**电视上没有浏览器，如何下载？**
在电脑浏览器访问下载地址，将 APK 拷贝到 U 盘后插入电视安装，详见上方 U 盘安装教程。

**播放卡顿或无法解析？**
在播放页切换播放源，或在播放参数中切换硬解 / 软解，并确认网络可以正常访问对应的资源站点。

**覆盖安装会丢失收藏和历史记录吗？**
不会，升级安装会保留收藏、播放历史与登录状态，无需重新配置。

## 遥控器操作提示

- **OK 键**：确认操作；全屏播放时切换播放 / 暂停
- **方向键**：在页面与弹窗间移动焦点；全屏播放隐藏控制条时，左右键快退 / 快进 10 秒
- **菜单键**：全屏播放时呼出或隐藏控制条
- **返回键**：先隐藏控制条或退出弹窗，再按一次退出当前页面
- **步进按钮**：倍速、亮度等滑块在电视端自动变为「- / +」按钮，用方向键即可调节

## 版本历史

### v1.5.2

- 首页栏目后台静默预加载并本地缓存，切换栏目即时呈现、零等待
- 节目内容指纹比对，只有栏目节目真正变化时才更新缓存，减少重复刷新
- 开启 R8 完整混淆模式并精简 x86_64 架构，安装包由约 89 MB 降至约 70 MB

### v1.5.1

- 全新视觉品牌升级：极光主题启动页、应用图标与「我的」页头部统一为极光影视品牌风格
- 优化播放内核与媒体徽章，修复若干已知问题
- 修复播放参数弹窗（倍速、解码、画面比例、画面参数等）在遥控器下无法获焦操作的问题
- 全 App 滑块控件适配电视：无触摸设备自动改为「- / +」步进按钮调节
- 下载更新改为浏览器 / U 盘引导方式，不再占用应用内安装权限

## 数据与隐私

- 应用不内置任何影视资源，播放内容均来自用户自行配置的公开网络来源
- 栏目缓存、播放历史与收藏数据仅保存在设备本地，卸载应用后自动清除
- 账号登录仅用于会员权益校验与多端会话管理，不申请通讯录、位置等敏感权限

## 免责声明

- 本仓库仅发布安装包，不内置任何影视资源，所有内容均来自用户自行配置的公开网络来源
- 请仅在合法授权范围内使用，本项目不承担任何内容版权相关责任
