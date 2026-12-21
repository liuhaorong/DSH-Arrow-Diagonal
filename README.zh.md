# dsh-arrow-diagonal · 斜射破幕

给 DeepSeek Harness（DSH）用的视频皮肤插件。启动画面是一段深海光束、带声音的入场动画；进入应用后，在 DSH 的界面背后保留一层可循环播放的视频背景。[English](README.md)

**斜射破幕**：冰蓝色的弧形剑光沿对角线从左下扫向右上，把启动画面撕开，露出下方已经就绪的 DSH。

> **当前状态：个人维护、仅通过 GitHub 分发的源码版本，尚未发布到 npm。** `dsh-arrow-diagonal` 是本仓库使用的包名，用于 DSH 本地识别和安装；npm registry 上没有对应的公开包。当前请使用下方 GitHub 安装方式，不需要 npm 账号。
>
> 本分支基于原作者 **Something11235** 以 MIT 许可发布的 `dsh-video-skin`，原始版权声明完整保留；修改部分版权归 **liuhaorong**。详见 [LICENSE](LICENSE)。本分支不是原作者官方发布；维护及将来可选的发布步骤见 [PUBLISHING.md](PUBLISHING.md)。

当前源码版本：`0.1.7-arrow.3`

## 效果截图

| 斜射光束扫过画面 | 沿对角裂开，露出 DSH |
| --- | --- |
| ![斜射光束从左下扫向右上](docs/arrow-strike.png) | ![对角裂开露出下方的 DSH 界面](docs/arrow-rift.png) |

| 静谧的深海启动画面 | 暗色主题与循环视频背景 |
| --- | --- |
| ![深海蓝色气泡与光束](docs/boot-underwater.png) | ![暗色主题下的月下人物与斜向破幕边缘](docs/dark-theme.png) |

| 默认“均衡”透明度面板（亮色主题） |
| --- |
| ![亮色主题、视频背景和已展开的透明度面板](docs/controls-light.png) |

截图来自本仓库随包素材和插件运行时的真实截图；其中收起了 DSH 首次运行的欢迎提示，以更清楚地展示皮肤。

## 这个版本的特点

- **专属斜射破幕转场**：随包启动片的约 9.55 秒处起笔，先有一束发光剑锋扫过，再沿视频真实像素形成上下两片与冰蓝锯齿边，最后自然合拢交接；转场在视频时间的约 10.49 秒触发。
- **有声音的启动画面**：带音频的 12.54 秒启动片，默认有声；点击画面、`Esc`、空格或回车可提前跳过，也支持“长片看完/悬停后继续”等启动策略。
- **视频背景与自适应对比度**：无声背景循环播放；亮色、暗色主题分别调校，默认值在真实浏览器里通过了文字对比度下限检查。
- **可调透明度**：右下角圆钮或 `Alt+B` 打开滑块；可分别控制暗色面板不透明度、暗色视频蒙版、亮色面板不透明度，右上角预设提供“接近原生 / 均衡 / 视频最清”。设置也会同步到 **设置 → 斜射破幕**。
- **可换自己的素材**：设置页支持上传本地视频并启用；启动片、背景片和音量也能在配置里单独覆盖。
- **和其他壁纸皮肤共处**：默认 `background.mode: "auto"` 检测到其他壁纸插件在台上时自动让路；`"own"` 可强制使用本皮肤，`"off"` 关闭背景。
- **没有运行时依赖、不需要构建**：安装后即由 DSH 加载；背景和透明度设置刷新页面即生效，启动画面参数在重启后生效。

## 安装

需要支持 `dsh.bundle.patch` 与 Web 客户端注入的 DeepSeek Harness 版本；插件本身要求 Node.js 22 或更新版本。

目前只从本仓库的 GitHub 源码安装，不需要 npm 账号，也不要求 npm 上存在同名包。

### 从 GitHub 安装

```powershell
dsh plugin --profile desktop add "github:liuhaorong/DSH-Arrow-Diagonal#main"
```

也可以把 `github:liuhaorong/DSH-Arrow-Diagonal#main` 交给图形界面的“添加插件”。安装完成后请**完全退出并重新打开 DSH**，再开始下一次启动。

如果原来安装过 `dsh-video-skin`，请先在插件管理里移除它；两个包会注入同一类界面层，不建议同时启用。

卸载：

```powershell
dsh plugin --profile desktop remove dsh-arrow-diagonal
```

## 使用

1. 安装并重启 DSH。下一次打开时先播放深海启动片，冰蓝剑光沿对角线撕开画面，随后进入 DSH。
2. 右下角有圆形外观按钮，或按 `Alt+B` 打开“透明度调节”；`Esc` 收起面板，设置会自动保存到用户配置。
3. 背景和面板的亮度、蒙版可按喜好调整。默认“均衡”预设为暗色面板不透明度 **65%**、暗色蒙版 **14%**、亮色面板 **60%**、亮色蒙版 **10%**，面板 **100%**。
4. 需要自己的视频时，打开 **设置 → 斜射破幕**，在设置页上传或启用素材；单文件上限 96 MiB，支持浏览器可解码的 MP4 / WebM / OGV。自定义启动片如果不是随包素材的 1920×1080、约 12.533 秒，则正常退场，不套用专属箭头画面。

### 关于视频解码

随包素材使用 HEVC（H.265）。本机 Windows 上的 Chrome 在启用 GPU 解码时通过了完整的启动、破幕、背景播放验证；如果在你的系统上浏览器不支持或禁用了 HEVC 解码，启动/背景可能黑屏或无法播放。你可以在设置页上传自己的 H.264/VP9 视频，或在配置中关闭相应片段：

```json
{
  "boot": { "enabled": false },
  "background": { "enabled": false }
}
```

## 配置

无需改任何文件也能用：透明度面板会把 5 个外观值写到 `$DSH_HOME/dsh-arrow-diagonal.json`。更完整的覆盖顺序：

1. **用户配置（优先级最高）**：`$DSH_HOME/dsh-arrow-diagonal.json`；Windows 默认通常是 `%USERPROFILE%\.dsh\dsh-arrow-diagonal.json`。
2. **部署配置**：插件根目录下的 `arrow-diagonal.config.json`（一般不需要直接改 `node_modules`）。
3. **内置默认值**：见 [arrow-diagonal.config.example.json](arrow-diagonal.config.example.json)。

可以把示例文件复制到上面任一位置后改字段；只写想改的字段也可以，其余用默认值。`file` 可以是包内相对路径，也可以是绝对路径。上传的素材由插件放在 `$DSH_HOME/dsh-arrow-diagonal-media/`。

默认配置的常用项：

```json
{
  "boot": {
    "enabled": true,
    "file": "assets/boot.mp4",
    "sound": true,
    "volume": 1,
    "fadeMs": 1000,
    "skipFadeMs": 320,
    "holdMs": 18000
  },
  "background": {
    "enabled": true,
    "file": "assets/background.mp4",
    "mode": "auto",
    "surface": 0.65,
    "surfaceLight": 0.6,
    "veil": 0.14,
    "veilLight": 0.1,
    "panel": 1,
    "controls": true,
    "delayMs": 1200
  },
  "theme": { "mode": "ask" }
}
```

- `background.surface`：暗色面板不透明度，0–1；`surfaceLight`：亮色面板不透明度，0–1；`veil` / `veilLight`：对应主题的视频蒙版浓度；`panel`：控件与输入区的底板不透明度。数值越高越接近不透明的原生界面，越低越能看清后面的视频。
- 只显式写 `surface` 而不写 `surfaceLight` 时，亮色值按 `min(1, surface + 0.4)` 联动；两个都不写时使用新默认 `0.65 / 0.6`。三个圆钮预设只改 `surface` 与 `veil`，不改 `panel`。
- `background.mode`：`auto`（默认，检测到其他壁纸插件在台上时让路）、`own`（始终使用本皮肤背景）、`off`（关闭背景，效果等同 `background.enabled: false`）。
- `theme.mode`：`ask`（默认，遇到亮色主题时询问是否允许切换回暗色）、`auto`（自动处理主题切换）、`off`（不做主题联动）。
- 斜射破幕本身没有独立开关：它只在随包启动片（精确为 1920×1080、约 12.533 秒）且系统未要求“减少动态效果”时出现；其他启动片按常规淡出/退出逻辑播放。

## 兼容性与验证

- 本仓库在 `0.1.7-arrow.3` 上通过 **102 条 Node 单元测试**、语法检查和 `scripts/verify-all.mjs` 的素材/打包/安装器自检。
- 真 Chromium 的端到端脚本 `scripts/verify-browser.mjs` 在 GPU 开启、允许自动播放的隔离 profile 中 **81/81 通过**：启动、跳过/自动退场、箭头 canvas、暗/亮主题背景循环、透明度面板与预设、上传/切换、壁纸让路、文字对比度等。随包素材的实测对比度（相对阈值）为暗色最小值 6.55、5% 分位 6.88、中位 15.92；亮色最小值 7.52、5% 分位 7.76、中位 9.30。
- 未开启 GPU 的无头 Chromium 不能解码 HEVC，对应检查会失败；这不是透明度或 CSS 问题。脚本默认现在不再传 `--disable-gpu`，并需在可解码 HEVC 的桌面浏览器里运行。
- 端到端脚本需要可连接的 DSH 调试端口和一个隔离 profile，不要把它指向你的日常 DSH 配置。细节和从源码安装的维护步骤见 [PUBLISHING.md](PUBLISHING.md)。

## 目录

- `index.js` / `lib/`：宿主端 Cordis 插件、HTTP 路由、配置读取、启动片/背景片与媒体管理。
- `runtime/skin.js`、`runtime/skin.css`：浏览器端注入的启动阶段、背景层、斜射 canvas、亮暗主题适配与透明度控件。
- `client.js`：DSH 设置页中的“斜射破幕”卡片与素材上传。
- `assets/boot.mp4`、`assets/background.mp4`：随包启动片和背景片。
- `tests/`：宿主与配置的 Node 测试；`scripts/verify-*.mjs`：静态、HTTP、浏览器与可重复构建检查。
- `docs/`：上面的效果截图。

## 许可与来源

MIT。原始版本 `dsh-video-skin` 由 **Something11235** 创建；本仓库在其可用的 `0.1.7-arrow.2` 基础上改名、重做包元数据与文档、校正透明度默认值并重新验证，修改部分版权归 **liuhaorong**。当前版本仅通过 GitHub 分发，未发布到 npm。本分支不声称是原作者官方发布，原作者也不对本分支的改动负责。完整版权声明见 [LICENSE](LICENSE)。
