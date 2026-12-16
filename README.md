# Wynne Prism

**在你等回复的时候，输入框上方已经打起来了。**

紫猫负责追，龙宝宝负责扑，豆包负责指挥。至于橙蟹，偶尔也会赢。

[**下载 Windows x64 安装包 ↗**](https://github.com/loveq8888/wynne-prism/releases/download/v3.0.0/Wynne-Prism-3.0.0-Windows-x64.zip)　·　[版本与校验值](https://github.com/loveq8888/wynne-prism/releases/tag/v3.0.0)　·　[English](README.en.md)

![龙宝宝扑向橙蟹，紫猫挤过来争宠，最后橙蟹反击](media/play.gif)

*用 v3.0.0 的角色和动作程序生成的三个片段。输入框与夜景为演示布景。*

Wynne Prism 是给 **OpenBot Windows 桌面版**做的非官方像素桌宠。它跟着聊天窗口走，站在输入框上沿。切换应用时，其他窗口可以盖住它们。最小化 OpenBot，它们也跟着消失。

## 第一次玩，先试这三件事

1. **右键任意角色 → 小剧场 → 螃蟹逆袭**。17 个小剧场都能点播，平时也会随机上演。
2. **把豆包轻轻放在龙宝宝背上**。它们会一起出发。换成拎起紫猫，往旁边一甩，看看它怎么落地。
3. **右键 → 安静休息**。想恢复活动，再点一次。平时它们也会各自打盹。

![紫猫蜷起尾巴，龙宝宝趴睡，橙蟹翻肚，豆包钻进被窝](media/sleep.png)

## 安装与找回

需要 Windows 10 / 11 x64 和已安装的 OpenBot 桌面版。当前菜单为中文。其他系统、网页版和手机端不支持。

1. 下载上方的 **Windows x64 安装包**，解压 ZIP，双击 `Wynne-Prism-3.0.0-Setup.exe`。GitHub 自动生成的 Source code 压缩包不含安装程序。
2. 确认安装，打开 OpenBot 主聊天页，等输入框出现。无需管理员权限。安装目录附有独立夜景 HTML 预览，安装不会替换原壁纸。
3. 没看到伙伴？双击桌面 **Wynne Prism**，或双击系统托盘图标。窗口太小、输入框隐藏或客户端改版都可能让定位暂时失效。先放大窗口并回到聊天页。

本版本未做数字签名。请核对仓库地址和[发布页](https://github.com/loveq8888/wynne-prism/releases/tag/v3.0.0)的 SHA-256 校验值。遇到安全拦截请暂停安装，保留系统保护。

## 它在后台做什么？

- 安装到当前用户目录，创建桌面和开始菜单快捷方式。登录 Windows 后，一个后台进程检测 OpenBot 是否运行，另一个进程负责显示角色。完全退出 OpenBot 后，监听仍会等待下次启动。
- 通过 Windows 辅助功能接口定位输入框，使用鼠标位置与最近一次输入时间安排动作。此版本没有读取聊天正文、记录按键内容或上传聊天的功能，不修改 OpenBot 客户端。
- 暂时收起用右键菜单里的 **隐藏伙伴**。移除程序和登录启动项，在 Windows 设置 → 应用 中搜索 **Wynne Prism** 并卸载。

## 反馈

[提交问题](https://github.com/loveq8888/wynne-prism/issues/new)时请写明 Windows 和 OpenBot 版本、显示缩放比例、是否使用副屏，以及怎样重现。公开截图请先遮住对话、账号和通知。

本仓库用于分发和反馈。Wynne Prism 与 OpenBot 官方无隶属关系。
