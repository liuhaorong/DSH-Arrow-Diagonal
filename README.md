# dsh-arrow-diagonal · Diagonal Curtain Break

A video skin for **DeepSeek Harness (DSH)**. Startup plays an underwater beam sequence with sound. Once the app is ready, a looping video stays behind the DSH interface. [中文说明](README.zh.md)

**Diagonal Curtain Break**: an icy-blue arc sweeps from the lower-left toward the upper-right, tears the startup frame along that diagonal, and reveals the DSH interface waiting underneath.

> **Project status:** This is a personal, source-only fork maintained by **liuhaorong**. It is distributed from GitHub only and has **not been published to npm**. `dsh-arrow-diagonal` is the name this plugin uses locally; there is no matching npm registry release. Install it directly from this repository with the GitHub command below.
>
> The original MIT-licensed `dsh-video-skin` and copyright © 2026 Something11235 are retained. Modifications are © 2026 liuhaorong. This is not an official release by the original author. See [LICENSE](LICENSE); maintenance notes and optional future publishing steps are in [PUBLISHING.md](PUBLISHING.md).

Current source version: `0.1.7-arrow.3`

## Screenshots

| The diagonal beam sweeps across | The tear reveals DSH underneath |
| --- | --- |
| ![Icy-blue beam sweeping from lower-left to upper-right](docs/arrow-strike.png) | ![Diagonal tear showing the light DSH interface underneath](docs/arrow-rift.png) |

| Underwater startup frame | Dark theme with the looping video behind it |
| --- | --- |
| ![Deep blue underwater bubbles and light rays](docs/boot-underwater.png) | ![Moon-lit illustration in dark mode with the diagonal curtain edge still visible](docs/dark-theme.png) |

| Default Balanced transparency panel (light theme) |
| --- |
| ![Light theme with the video background and expanded transparency panel](docs/controls-light.png) |

These are real captures of the bundled media and the running plugin. DSH's first-run welcome notice is dismissed in the captures so the skin is easier to see.

## Highlights

- **Purpose-built diagonal transition** — the bundled startup clip starts the effect around media time 9.55 s. A glowing edge sweeps across, splits the real rendered video pixels into two pieces along a jagged ice-blue seam, then closes into the app. The handoff happens around media time 10.49 s.
- **Audible startup** — a 12.54-second startup clip with audio, sound on by default. Click, `Esc`, Space or Enter skips early. Startup hold/grace settings are configurable.
- **Looping video background with tuned contrast** — a silent background loop with separate light/dark tuning. The defaults were checked against real foreground/background contrast thresholds in Chromium.
- **Transparency controls** — click the round corner button or press `Alt+B` for sliders covering dark panel opacity, dark video veil and light panel opacity. The top-right presets are “Close to native”, “Balanced” and “Clearest video”. The same controls appear under **Settings → Diagonal Curtain Break**.
- **Bring your own media** — upload a local video from the settings page. Startup video, background video and volume can each be overridden in configuration.
- **Plays well with other wallpaper plugins** — the default `background.mode: "auto"` yields when another wallpaper plugin is active. `"own"` keeps this skin's background; `"off"` disables it.
- **No runtime dependencies or build step**. Background and transparency edits take effect on refresh; startup settings are read at the next restart.

## Install

Requires a DeepSeek Harness version that supports `dsh.bundle.patch` and Web client injection. The plugin itself requires Node.js 22 or newer.

The plugin is installed directly from this GitHub repository. You do not need an npm account, and no npm-published package is required.

### From GitHub

```powershell
dsh plugin --profile desktop add "github:liuhaorong/DSH-Arrow-Diagonal#main"
```

You can also give `github:liuhaorong/DSH-Arrow-Diagonal#main` to the graphical “Add plugin” control. **Fully quit and reopen DSH** after installing, then start it again.

If the original `dsh-video-skin` is installed, remove it in Plugins first. Both packages inject a similar interface layer, so do not enable them together.

Remove this package with:

```powershell
dsh plugin --profile desktop remove dsh-arrow-diagonal
```

## Using the skin

1. Install and restart DSH. On the next start, the underwater sequence plays; an icy-blue beam breaks the picture diagonally, then the app appears.
2. Open the round appearance button in the lower-right corner, or press `Alt+B`, to open the transparency panel. `Esc` closes it; changes save to your user config.
3. Tune the background and panel brightness as you like. The default **Balanced** preset is dark panel opacity **65%**, dark veil **14%**, light panel opacity **60%**, light veil **10%**, and panel **100%**.
4. For your own video, open **Settings → Diagonal Curtain Break**. Upload or enable a clip there; each file can be up to 96 MiB and may be any MP4 / WebM / OGV format the browser can decode. A custom startup clip that is not the bundled 1920×1080, ~12.533-second clip exits normally without the bespoke arrow transition.

### A note on video decoding

The bundled media uses HEVC (H.265). On this Windows machine, Chrome with GPU decoding passed the full startup, arrow-transition and background-playback checks. If HEVC is unavailable or disabled in your browser/OS, startup or background video may stay black or fail to play. Upload an H.264/VP9 clip in Settings, or turn the clips off in configuration:

```json
{
  "boot": { "enabled": false },
  "background": { "enabled": false }
}
```

## Configuration

You do not need to edit files to use the skin: the transparency panel writes its five appearance values to `$DSH_HOME/dsh-arrow-diagonal.json`. Full precedence:

1. **User config (highest)** — `$DSH_HOME/dsh-arrow-diagonal.json`; on Windows this is usually `%USERPROFILE%\.dsh\dsh-arrow-diagonal.json`.
2. **Deployment config** — `arrow-diagonal.config.json` in the plugin root (normally no need to edit inside `node_modules`).
3. **Built-in defaults** — see [arrow-diagonal.config.example.json](arrow-diagonal.config.example.json).

Copy the example to either path and change the fields you care about; omitted fields use defaults. `file` may be a package-relative path or an absolute path. Uploaded media is stored in `$DSH_HOME/dsh-arrow-diagonal-media/`.

Selected defaults:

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

- `background.surface` is dark panel opacity (0–1), `surfaceLight` is light panel opacity, `veil` / `veilLight` are the corresponding video-veil strengths, and `panel` is the opacity of control/input plates. Higher values are more opaque and closer to native DSH; lower values show more video.
- If you explicitly set `surface` but omit `surfaceLight`, the light value defaults to `min(1, surface + 0.4)` for compatibility. If both are omitted, the new independent defaults `0.65 / 0.6` apply. The three corner presets change only `surface` and `veil`, leaving `panel` alone.
- `background.mode`: `auto` (default, yields to another active wallpaper plugin), `own` (always use this skin's background), or `off` (disable the background, equivalent to `background.enabled: false`).
- `theme.mode`: `ask` (default; when DSH is in a light theme, asks before switching back to dark), `auto`, or `off`.
- The arrow transition has no separate switch. It appears only for the bundled startup clip (1920×1080, about 12.533 seconds) and only when the system has not requested reduced motion. Other startup clips use the normal fade/exit path.

## Compatibility and verification

- Release `0.1.7-arrow.3` passes **102 Node unit tests**, syntax checks, and the asset/package/installer checks in `scripts/verify-all.mjs`.
- The real-Chromium end-to-end suite `scripts/verify-browser.mjs` passes **81/81 checks** in an isolated profile with GPU enabled and autoplay allowed: startup, skip/auto-exit, arrow canvas, dark/light looping background, transparency panel/presets, upload/selection, yielding to another wallpaper, and legibility. Measured contrast against the thresholds for the bundled media: dark minimum 6.55, 5th percentile 6.88, median 15.92; light minimum 7.52, 5th percentile 7.76, median 9.30.
- Headless Chromium without GPU cannot decode HEVC, so those media checks fail in that environment; that is not a transparency or CSS fault. The browser test no longer passes `--disable-gpu` and needs a desktop browser that can decode HEVC.
- The E2E script needs a reachable DSH debugging port and an isolated profile; do not point it at your everyday DSH configuration. Maintenance and publishing notes are in [PUBLISHING.md](PUBLISHING.md).

## Repository map

- `index.js` / `lib/` — host Cordis plugin, HTTP routes, config reader, boot/background media and upload management.
- `runtime/skin.js`, `runtime/skin.css` — injected browser stage, background layer, arrow canvas, light/dark adaptation and transparency UI.
- `client.js` — the “Diagonal Curtain Break” card and media upload in DSH Settings.
- `assets/boot.mp4`, `assets/background.mp4` — bundled startup and background clips.
- `tests/` — Node host/config tests; `scripts/verify-*.mjs` — static, HTTP, browser and reproducible-build checks.
- `docs/` — the captures above.

## License and provenance

MIT. The original `dsh-video-skin` was created by **Something11235**. This fork starts from its published `0.1.7-arrow.2` release, changes package/repository identity and documentation, fixes transparency defaults, and re-verifies the result. Modifications are © 2026 **liuhaorong**. This fork is distributed from GitHub only and has not been published to npm. It is not an official release by the original author, who is not responsible for changes here. See [LICENSE](LICENSE) for the full notices.
