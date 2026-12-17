# boom — Downloads

Public precompiled downloads for **boom**, an Unreal Engine editor plugin that displays an image when a Blueprint compilation fails or a Blueprint runtime exception occurs.

## Download

[Download boom 1.0.0 — UE 5.6 Windows](https://github.com/darry-darry/boom-downloads/releases/download/v1.0.0/boom-1.0.0-UE56-Win64.zip)

[Release notes and SHA256 checksum](https://github.com/darry-darry/boom-downloads/releases/tag/v1.0.0)

## 安装

1. 关闭 Unreal 编辑器，下载并解压 ZIP。
2. 把整个 `boom` 文件夹复制到你的项目的 `Plugins` 文件夹中，路径应为 `YourProject/Plugins/boom/boom.uplugin`。
3. 使用 Epic Launcher 安装的 **UE 5.6.1 / Windows x64** 打开项目，在 Edit > Plugins 确认 boom 已启用；如有提示则重启。
4. 在 **Tools > boom - Preview Popup** 预览。
5. 在 **Edit > Editor Preferences > Plugins > boom** 设置自定义 PNG、冷却时间、自动关闭时间等。

这是预编译的编辑器安装包，不包含 C++ 实现源码或调试符号。它用于兼容版本编辑器内的 Blueprint 工作流，不支持重新编译插件、自定义引擎构建或其他引擎版本；若项目要求重建该模块，需要对应的源码版。插件不在打包后的游戏中显示图片。

蓝图编译失败和运行异常会触发弹窗；普通编译警告、正常断点不会触发。默认五秒冷却、八秒自动关闭，可换自己的 PNG。

源码仓库单独保留为私有。本仓库用于安装包分发，与 Fab 审核状态无关。

## English

Close the editor, extract the ZIP, and copy its `boom` folder into `YourProject/Plugins`. Enable boom and restart if prompted. Preview through **Tools > boom - Preview Popup**. Preferences are under **Edit > Editor Preferences > Plugins > boom**.

Precompiled for the Epic Launcher Windows x64 Unreal Engine 5.6.1 editor. Source code is not included. Recompilation, custom engine builds and other engine versions are unsupported by this binary download. Editor only; no packaged-game popup support.
