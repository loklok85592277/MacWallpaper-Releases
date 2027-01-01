> **免责声明**　MacWallpaper 由第三方独立制作，与 Wallpaper Engine、Steam 及其运营方均无任何隶属、分发或授权关系。

# MacWallpaper

为 Apple Silicon 原生开发的轻量动态壁纸应用。免费使用，可离线播放本地壁纸。

**[下载 MacWallpaper 1.2（PKG）](https://github.com/loklok85592277/MacWallpaper-Releases/releases/download/v1.2/MacWallpaper-v1.2-arm64.pkg)** · [所有版本](https://github.com/loklok85592277/MacWallpaper-Releases/releases) · [更新说明](MacWallpaper-v1.2.md) · [问题反馈](https://github.com/loklok85592277/MacWallpaper-Releases/issues)

需要 **macOS 13 或更高版本**和 **Apple Silicon（ARM64）**，不支持 Intel Mac。安装包未经 Apple 公证，请先查看[安装与校验](#安装与校验)。

## 快速开始

1. 下载并双击安装包，在「应用程序」中打开 MacWallpaper。
2. 将图片、动图、视频或整个壁纸项目文件夹拖进壁纸库。可以一次拖入多个项目。
3. 在壁纸库中选择要应用的壁纸。应用会从原位置读取素材，请保留原文件和文件夹。

![MacWallpaper 壁纸库与桌面效果，右侧可调节对齐方式、模糊补边和播放速度](docs/images/library.png)

## 播放与省电

- **画面**　每张场景壁纸可单独调节对齐方式、缩放比例和播放速度。想保留完整画面，选「适应」并打开「模糊补边」。想铺满屏幕，选「填充」，边缘可能会被裁切。
- **省电**　可从视频中选一帧作为静态壁纸，按播放规则在需要省电时切换到静态画面，也可以单独设置锁屏壁纸。
- **菜单栏**　关闭壁纸库窗口后，仍可从菜单栏暂停或继续播放。

<details>
<summary>查看播放规则、省电和场景设置截图</summary>

**播放规则** · 为切换应用、窗口最大化和全屏等情况分别设置播放行为。

![播放规则，可选择继续、静音、暂停或停止](docs/images/playback.png)

**省电与启动** · 跟随系统低电量模式，或在电量降至指定比例时显示固定壁纸。

![省电设置，示例中电量降至 30% 时启用省电模式](docs/images/power.png)

**画面与声音** · 对支持薄雾的场景，可切换薄雾开关并调节浓度。

![场景设置，显示薄雾浓度、播放音量和锁屏选项](docs/images/scene.png)

</details>

## 壁纸编辑器（Beta）

点击「创作壁纸」，从图片或模板开始。可以叠加图层、添加时钟和日期，移动鼠标实时预览视差。1.2 提供 **47 种图像特效**和 **35 种粒子预设**。

作品可保存到壁纸库或导出为 PKG。编辑器仍在测试中，建议保留原始工程。没有可编辑工程的第三方 PKG 仅支持预览和修改本地特效名称。

![壁纸工作室，左侧管理图层和粒子，中间实时预览，右侧调节图像特效和鼠标视差](docs/images/editor.png)

## 导入 Wallpaper Engine 壁纸

在 Windows 上通过正版 Steam 和 Wallpaper Engine 获取有权使用的壁纸，右键打开壁纸所在的文件夹。将**整个项目文件夹**复制到 Mac，再拖进壁纸库。请保留项目配置和素材的目录结构，应用会自动识别其中的视频或场景文件。

**Scene PKG 仅部分兼容。** 依赖 SceneScript、自定义着色器（Shader）或 3D 渲染的场景，可能缺少特效或无法正常显示。MacWallpaper 不提供 Steam 创意工坊下载，也不提供破解或绕过授权的功能。

## 安装与校验

1.2 安装包未经 Developer ID 签名和 Apple 公证，macOS 可能提示无法验证开发者。若安装包保存在「下载」文件夹或桌面，安装成功后它可能会被移到废纸篓。需要留存时请先备份。

<details>
<summary>如何核对 1.2 安装包的 SHA-256？</summary>

如果文件在「下载」文件夹中且未改名，在「终端」运行以下命令。

```sh
shasum -a 256 ~/Downloads/MacWallpaper-v1.2-arm64.pkg
```

将输出开头的校验值与下方数值逐字对照。若不一致，请停止安装并从本仓库的 Releases 页面重新下载。

```text
9d778e6db115f096d44a3ba17898ba5a22888b76f473d996e09ece4b05ccbfcd
```

</details>

若系统仅提示无法验证开发者，请先确认下载来源可信、校验值一致。尝试打开后，可前往「系统设置」→「隐私与安全性」，按系统提示选择「仍要打开」。请保留 Gatekeeper 的全局保护。如果系统提示文件已损坏或含有恶意软件，请停止安装。

## 问题反馈

请在 [Issues](https://github.com/loklok85592277/MacWallpaper-Releases/issues) 提供 macOS 版本、芯片型号、MacWallpaper 版本、壁纸类型和复现步骤。可附上已遮挡个人信息的截图，请勿上传无权分享的壁纸或素材。

## 项目与版权

本仓库用于发布安装包、更新说明和收集反馈。仓库包含 [MIT 许可证](LICENSE)，应用完整源码仍在私有仓库中维护。

Wallpaper Engine、Steam 和 Apple 的商标归各自权利人所有。截图中的壁纸仅用于功能展示，版权归原作者所有。
