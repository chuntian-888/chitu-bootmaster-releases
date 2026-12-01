<div align="center">

<img src="https://raw.githubusercontent.com/chuntian-888/chitu-bootmaster-releases/main/docs/assets/banner.jpg" width="100%" alt="赤兔自启">

<br>

<h1>赤兔自启</h1>

<p><b>哈弗赤兔 12.3 寸横屏车机的开机自启与自动化编排工具</b><br>
车一上电，按编排好的顺序把应用一个个拉起来，顺手清一遍后台。</p>

<p>
  <img src="https://img.shields.io/badge/platform-Android%208.0%20x86-3DDC84?logo=android&logoColor=white">
  <img src="https://img.shields.io/badge/client-Haval%20Chitu%2012.3%22-7B61FF">
  <img src="https://img.shields.io/github/v/release/chuntian-888/chitu-bootmaster-releases?label=latest&color=2EA043">
  <img src="https://img.shields.io/badge/size-0.42%20MB-2EA043">
  <img src="https://img.shields.io/badge/package-com.chitu.bootmaster-0A66C2">
  <img src="https://img.shields.io/badge/license-Personal%20Use-black">
</p>

<p>
  <a href="https://github.com/chuntian-888/chitu-bootmaster-releases/releases/latest"><b>⬇ 下载最新版 v1.9.106</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/chuntian-888/chitu-bootmaster-releases/releases"><b>📦 全部版本（9 个）</b></a>
</p>

</div>

> 这里是 **安装包下载专区**，只放成品 APK。源码与调试资料在私有仓库，不在公开范围。

## 下载

进 [**Releases**](https://github.com/chuntian-888/chitu-bootmaster-releases/releases) 页，点 Assets 里的 APK 直接下：

| 版本 | 说明 | 大小 |
| --- | --- | --- |
| [**v1.9.106**](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.106) | 当前版 · 系统自带字体 · 日志 5 MB 自动清理 | **0.42 MB** |
| [v1.9.105](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.105) | 侧栏改版 · 内置字体最后一版（对照 / 回滚用） | 9.81 MB |
| [v1.9.104](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.104) | 内存清理页收紧 | 9.81 MB |
| [v1.9.103](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.103) | 快捷应用卡片改横向布局 | 9.81 MB |
| [v1.9.102](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.102) | 字体瘦身 · 13.63 → 10.29 MB | 9.81 MB |
| [v1.9.101](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.101) | 修蓝奏云验证页卡住 | 13.01 MB |
| [v1.9.100](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.100) | 蓝奏云上传按钮 | 13.00 MB |
| [v1.9.99](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.99) | 上传按钮首版 | 13.00 MB |
| [v1.9.98](https://github.com/chuntian-888/chitu-bootmaster-releases/releases/tag/v1.9.98) | 蓝奏云下载改造 | 13.00 MB |

每个 Release 的说明里都写了 MD5 和字节数，下完可对一下。

## 安装

**车机上装**：APK 拷到 U 盘插车机，用文件管理器点开安装（提示「未知来源」时允许一次）。

**电脑上装**（车机已开 USB 调试）：

```bash
adb install -r -t chitu_v1.9.106_x86.apk
```

升级安装必须同签名；报签名冲突就先卸载旧版再装。

## 装好之后

1. 首次打开会要四项权限：悬浮窗、电池优化白名单、通知、开机自启，按提示逐项开启
2. 在车机设置里把「赤兔自启」加入**自启动 / 后台运行白名单**，否则系统会拦掉开机广播
3. 侧栏六个页面：开机启动、内存清理、快捷应用、网络存储、运行日志、高级设置

## 功能一览

- **开机启动编排**：多套任务，每步「等几秒 / 拉应用 / 回桌面 / 清内存」，可拖拽调序、单步延时、失败重试
- **打开软件自动执行**：进应用即跑一遍任务，不用重启车机就能验证
- **内存清理**：一键清后台 + 开机自动清理，自带跳过规则（桌面、前台、输入法、系统常驻）
- **快捷应用**：常用应用卡片直达，另含原厂界面一键直达（图库 / 环视、行车记录仪、车辆设置、工程模式）
- **网络存储**：蓝奏云 / 139 / 123 / 夸克 登录浏览，文件下到 `内部存储/Download`
- **运行日志**：落盘上限 5 MB，超了自动清到最近 1500 行
- **高级设置**：开机等待、启动间隔、失败重试、去重窗口 + 四项权限自检

## 实测

| 环境 | 结果 |
| --- | --- |
| Android 12（MuMu 实例 1） | `adb reboot` 真实重启后自启成功 |
| Android 15（MuMu 实例 0） | 14 步任务跑通 6/6，耗时 53 秒；真重启不自启为 MuMu 镜像层拦截，非应用问题 |

## 免责

个人自用车机的调试项目，通过 adb / 开机广播 / 后台查杀介入车机系统，存在系统异常、数据丢失的风险，**使用风险自担**。上车前建议先在模拟器跑一遍。debug 证书签名，仅供调试，不上架任何应用商店。

「哈弗」「长城」等商标归其权利人所有，本项目与其无隶属关系。

<div align="center"><sub>Made for my own Haval Chitu · 仅供自用调试</sub></div>