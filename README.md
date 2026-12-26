<div align="center">

# Frostling · 霜翎

**一只住在你 Windows 桌面上的小白龙**

你忙的时候，她会翻书、打盹，偶尔沿着任务栏散步。等你有空了，去舞蹈室点一支「冰雪华尔兹」吧。

[![下载霜翎 v2.0.0 Windows x64 便携版](docs/download.svg)](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/releases/download/v2.0.0/Frostling-v2.0.0-Windows-x64.zip)

[下载 Windows x64 便携版 · 85.8 MiB](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/releases/download/v2.0.0/Frostling-v2.0.0-Windows-x64.zip)　·　[下载 70 秒演示 · MP4](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/raw/refs/heads/main/docs/motion.mp4)　·　[版本说明与校验值](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/releases/tag/v2.0.0)

简体中文　·　离线运行　·　免安装　·　无需账号、Codex 或额外安装 .NET

<img src="docs/home.png" width="820" alt="霜翎的伙伴主页，左侧是雪景中的霜翎，右侧可以选择陪伴模式和调整大小">

</div>

## 第一次见面

1. 下载 **[Frostling-v2.0.0-Windows-x64.zip](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/releases/download/v2.0.0/Frostling-v2.0.0-Windows-x64.zip)**，右键选择「全部解压」，放到你有写入权限的文件夹。
2. 打开 `霜翎桌宠-V2`，双击 **`Frostling.exe`**。旁边的 5 个 DLL 需要和程序放在一起。
3. 在「舞蹈室」点 **轻快摇摆**，关掉面板，看她在桌面上表演。想再打开面板时，左键点系统托盘里的霜翎图标。

> 本版未做代码签名。请核对下载来源和 [SHA-256 校验值](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/releases/download/v2.0.0/SHA256SUMS.txt)，保留 Windows 安全防护。GitHub 自动生成的 “Source code” 压缩包只包含本仓库的展示资料，运行程序请用上方的 Windows 便携版。

## 和她一起玩

| [![舞蹈室里的八支舞](docs/studio.png)](docs/studio.png) | [![动作图鉴里的魔法动作](docs/gallery.png)](docs/gallery.png) |
| :---: | :---: |
| **舞蹈室 · 8 支舞** | **动作图鉴 · 7 类 42 项** |

- **给她点一支舞。** 从「小白龙舞」到「抱枕晚安」，每支舞都有自己的节奏。跳到喜欢的地方摸摸头，她会收住动作，记住你的偏好。把自动跳舞频率调到 0，就只在你点播时跳。
- **试试不同的落地。** 拎起她，换个方向，再轻轻松手。移动快慢、拎起多久、她困不困，都会影响落地反应。2.0 有 6 种步态和 15 种落地反应。
- **看一段小剧场。** 在「动作图鉴 → 小剧场」里挑一段「魔法失控」或「偷懒被发现」。等她读书时，短时间内连点三次，看看她怎么回应。
- **安静地待在一起。** 工作时可以切换到「安静」，也能单独关掉对话气泡。全屏时她默认会躲开，电脑空闲一段时间后还会睡着。

截图使用演示存档。视频由程序的动画渲染器在模拟桌面上绘制，无声音。

## 常用操作

| 想做的事 | 怎么操作 |
| --- | --- |
| 调整大小 | 在她身上滚动鼠标滚轮，或在主页把大小调到 70%～160% |
| 找回霜翎 | 左键点击托盘图标，打开伙伴主页后点「召回」 |
| 让鼠标点到她身后的窗口 | 右键点击托盘图标，开启「鼠标穿透」。在同一个菜单里可以关闭 |
| 临时休息或完全退出 | 在主页点「暂停活动」，或右键点击托盘图标，选择「退出霜翎」 |

## 存档、升级和隐私

位置、亲密度和偏好保存在程序旁的 `data/profile.json`。升级时先退出旧版，备份整个 `data` 文件夹，再把它复制到新版的 `Frostling.exe` 旁边。也可以在托盘菜单的「本地记忆」里导出和导入存档。新旧版本一次只能运行一个。

霜翎在本机根据鼠标位置、按键状态、系统空闲时间和窗口位置做出反应。她不记录键入的文字、窗口标题或屏幕图像，不上传存档。开机启动默认关闭，手动开启后请在移动或删除程序前先关闭。

## 反馈

[提交问题](https://github.com/guanhuasheng8-ai/frostling-desktop-pet/issues/new) 时，请写明 Windows 版本、霜翎版本和复现步骤。如果遇到动画卡顿，也请附上当时的动作、角色大小和显示器刷新率。公开反馈请隐去个人信息，无需上传存档。

本仓库提供下载、演示和使用说明。项目代码及角色美术未在此授予开源或再分发许可。详见 [项目声明](NOTICE.md)，运行时许可证随便携包附在 `licenses` 目录。
