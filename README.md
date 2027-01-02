# Boat-H2SO4-Runtimes
Android arm64 runtime resources and integrity manifests for Boat H2SO4.

## Android ARM64 运行组件

- [基础组件（Java 8 / 17 / 21 / 25 和渲染器）](https://github.com/ChlorineAya2/Boat-H2SO4-Runtimes/releases/tag/beta-1.14) · 按游戏版本安装所需的 Java 与图形组件。
- [可选组件（替代 Java、Zink、NG-GL4ES、MobileGlues）](https://github.com/ChlorineAya2/Boat-H2SO4-Runtimes/releases/tag/optional-1.20) · 按模组需要选择，替代 Java 仍需对应的基础包。
- **VGPU** · [项目源码](https://github.com/PojavLauncherTeam/VGPU) · [FCL 1.3.5.6 的 ARM64 二进制文件](https://github.com/FCL-Team/FoldCraftLauncher/blob/1.3.5.6/FCL/src/main/jniLibs/arm64-v8a/libvgpu.so) · [直接下载](https://raw.githubusercontent.com/FCL-Team/FoldCraftLauncher/1.3.5.6/FCL/src/main/jniLibs/arm64-v8a/libvgpu.so)

VGPU 直接从 FCL 仓库获取，本仓库不托管副本。在线安装会校验 SHA-256。离线导入时，请将 `libvgpu.so` 置于 ZIP 根目录。

## Runtime downloads

Use the base packages for your game version. Optional runtimes are listed separately above. VGPU is fetched directly from the linked FCL distribution. To import it offline, put `libvgpu.so` at the root of a ZIP archive.
