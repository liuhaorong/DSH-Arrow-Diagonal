# 维护、验证与发布

本文件记录 `dsh-arrow-diagonal` 这个独立分支如何验证、推送到 GitHub，以及将来如需由作者本人的 npm 账号发布时的操作步骤。命令以 Windows PowerShell 为例。**当前状态：仅通过 GitHub 公开分发，尚未发布到 npm；下文第 3、4 节是尚未执行的可选发布流程。**

## 身份与边界

- **GitHub 仓库**：<https://github.com/liuhaorong/DSH-Arrow-Diagonal>，默认分支 `main`，`origin` 指向它。
- **包名（将来如需发布时预留的 npm 包名）**：`dsh-arrow-diagonal`（公开、非 scoped；尚未在 npm registry 发布）。
- **当前版本**：`0.1.7-arrow.3`。
- **作者/维护者**：liuhaorong。
- 原项目 `dsh-video-skin` 的作者是 Something11235。本分支沿用 MIT 许可；`LICENSE` 同时保留原始版权和修改版权，不应删除。发布到 npm 的包名不是原作者的包名，也不应覆盖或接管原包。
- npm 不接受已发布版本的覆盖。之后任何会让用户可见的改动都要先升版本（例如 `0.1.7-arrow.4`），并同步检查包内版本引用。

发布用的 npm 账号、GitHub 凭据只能由账号持有人本人在自己的浏览器或终端中输入；不要把密码、一次性验证码、token 或 `.npmrc` 发给别人，也不要提交进仓库。

## 1. 发布前验证

在仓库根目录、Node.js 22+ 环境执行：

```powershell
npm run check
node --test --test-isolation=none "tests/**/*.test.mjs"
npm run verify
```

- `npm run verify` 会运行静态、素材、打包清单、Cordis 补丁、语法、单元和 HTTP 检查。当前版本的结果是 **15/15 通过**。
- 在限制子进程 IPC 的沙箱里，默认 `node --test` 可能无法启动隔离工作进程；`--test-isolation=none` 只用于这种环境，结果应为 **102/102 通过**。普通本机终端直接 `npm test` 即可。
- `tests/` 检查的是运行与配置契约，`scripts/verify-media.mjs`、`verify-theme.mjs`、`verify-settings.mjs`、`verify-coexist.mjs` 等还会在对应环境里做更多集成检查；当前发布验证经过的是 `verify-all` 和 `verify-browser` 两条主线。

### 真浏览器端到端

`verify-browser.mjs` 会启动真实 Chrome/Edge（自动探测），以 CDP 访问一个可连接的 DSH 页面并截图。默认值已改为暗色面板不透明度 0.65 / 蒙版 0.14、亮色面板 0.6 / 蒙版 0.1，文字对比度门槛断言跟这个默认值一致；不要再写回旧版 0.2 / 0.1。

它需要：

- 能把 `assets/boot.mp4` / `assets/background.mp4` 真正解码出来的桌面级 GPU Chromium（素材是 HEVC，`--disable-gpu` 的旧无头环境无法解码）；
- 一个**独立**的 `DSH_HOME` 和 profile，避免碰日常正在用的 DSH；
- 应用已安装本仓库并真正启动出带 token 的 URL；
- 运行环境允许浏览器创建用户目录/临时文件、监听调试端口。受沙箱限制时在明确批准后只给这条验证命令放宽，不要改动桌面 DSH 配置。

在本仓库里可以先生成隔离 profile：

```powershell
node scripts/make-verify-profile.mjs --home .verify-home --profile verify
$env:DSH_HOME = (Resolve-Path .verify-home).Path
dsh --profile verify --no-open --port 19388
```

命令行参数以你安装的 DSH CLI 实际输出为准；`dsh` 可从 DSH 的安装目录或 PATH 调用。上面的脚本会打印一个带临时 token 的本地地址，保留该终端运行服务，另开终端执行（把 URL 换成实际输出）：

```powershell
node scripts/verify-browser.mjs --url "http://127.0.0.1:19388/?token=..." --shot-dir .verify-shots --dsh-home .verify-home --autoplay allow --port 9451
```

- `--autoplay allow` 对应 `--autoplay-policy=no-user-gesture-required`，相当于桌面壳对自动播放的宽松策略。还需要真实用户手势的用例由脚本自行触发。
- `.verify-home/` 已在 `.gitignore` 中；验证结束后可以直接删除这个可抛弃目录和 `.verify-shots/`，不要提交。
- 本次发布的真浏览器结果是 **81/81 通过**；对比度实测：暗色最小 6.55 / 5% 分位 6.88 / 中位 15.92，亮色最小 7.52 / 5% 分位 7.76 / 中位 9.30。斜射破幕只在随包 HEVC 启动片（1920×1080、约 12.533 秒）且没有减少动态效果偏好时出现，F1–F9 用例验证了起笔、切幕、合拢和正常退场。
- 结果异常时先看是哪一段：`Text contrast` 失败表示默认值/门槛问题；视频 `readyState 0` 或 `media error 4` 通常说明当前浏览器没解码 HEVC，而不是 CSS 未生效。不要把对比度或时长断言直接放宽来“消掉红灯”，先确认 UI 截图与解码真实成功。
- 文档截图放在 `docs/`：`arrow-strike.png`（约 9.82 秒的剑锋）、`arrow-rift.png`（约 10.02 秒已裂开）、`boot-underwater.png`、`dark-theme.png`、`controls-light.png`。旧版 `e2e-*.png` 已删除，不要再从旧版恢复；需要重拍时先收起 DSH 首次运行的欢迎模态与 toast，确认暗色和控件截图干净，再检查截图内容。

### 发布用的独立安装包检查

```powershell
npm pack --dry-run --json
npm pack
```

确认 tarball 的 `files` 包含 `index.js`、`client.js`、`lib/`、`runtime/`、`assets/`、`docs/`、README、LICENSE、Cordis 补丁和示例配置；不应包含 `.push-staging/`、`.verify-home/`、`.verify-shots/` 或任何临时脚本/用户数据。`assets/boot.mp4` 的 faststart（`moov` 在 `mdat` 前）和 `assets/background.mp4` 的无音轨约束由 `verify-all` 检查。

`make-verify-profile.mjs` 会把当前目录 junction 到隔离 profile，用于开发验证。它不应用于把用户日常 desktop profile 指到未提交的目录；验证/安装发布包则用下面第 4 节的隔离 profile。

## 2. GitHub

```powershell
git status --short
git diff --stat
git push origin main
git ls-remote origin refs/heads/main
```

- 当前 `origin` 是 `https://github.com/liuhaorong/DSH-Arrow-Diagonal.git`，分支 `main`。推送前确认 GitHub 上目标就是你的仓库、无需 force push、提交中不含凭据或临时验证目录。
- `git ls-remote` 的 `main` 应等于本地 `git rev-parse HEAD`。如果 HTTPS 推送需要认证，在弹出窗口/凭据管理器里由本人登录；不要把 PAT 写进远端 URL 或仓库文件。
- `npm run repo:backup` 可用 `git clone --bare` 做仓库外备份；它与 npm 发布无关。

## 3. 第一次由你本人发布到 npm

### 3.1 建账号、登录

1. 在浏览器打开 <https://www.npmjs.com/signup>，用你自己的邮箱创建 npm 账号并完成验证邮件。用户没有 npm 账号时，插件代码和 GitHub 推送都不需要 npm；只有发布这一步需要。
2. 建议登录 npm 后进入 **Account → Security**，开启 Two-Factor Authentication（Authenticator app），并保存恢复码。发布时可只要求 OTP，或同时要求密码 + OTP。
3. 回到终端：

```powershell
npm login --auth-type=web --registry=https://registry.npmjs.org/
npm whoami --registry=https://registry.npmjs.org/
```

`npm login` 会打开浏览器或给出登录链接，登录信息由你本人填入。`npm whoami` 应打印**你自己的 npm 用户名**而不是报错 `ENEEDAUTH`。这一步完成后，终端会使用系统用户目录里的 npm 凭据，不需要也不应该把 token 写到仓库里。

### 3.2 先确认包名和草稿

```powershell
npm view dsh-arrow-diagonal version --registry=https://registry.npmjs.org/
npm pack --dry-run --json
```

在首次发布前，第一条应是 registry 的 `404 Not Found`（这个名字当时未被占用；已有的错误提示可能同时含有 registry 错误 JSON 或本机日志目录权限警告，关键看 registry 本身是否找到包）。如果它已有非你账号的版本，**停止**并换新的名字；不要用 `--force` 或尝试覆盖。若只是 `npm whoami` 因日志目录权限失败而 registry 查询正常，则可以继续登录后重试，不要把它误判为包名被占用。

`npm pack --dry-run --json` 是发布内容的最后检查：确认版本号 `0.1.7-arrow.3`、作者、仓库 URL、README/LICENSE、五个 docs 截图和素材均在；大小应接近本地 tarball 而不含校验临时文件。若用实际 `npm pack`，生成的 `.tgz` 只是打包产物，可删除或存放在仓库外，不要提交。

### 3.3 登录后发布

确认工作区已清理/提交并已推送，再在仓库根目录运行：

```powershell
npm publish --access public --tag latest --registry=https://registry.npmjs.org/
```

- 这是**非 scoped** 包，`--access public` 明确公开；`--tag latest` 让未指定版本的安装也能拿到这个 prerelease 版本（版本号本身是 `0.1.7-arrow.3`）。没有发布到别的 registry 的意图，不要改 registry。
- npm 若提示 `EOTP`，在终端提示处输入你验证器当前的 6 位码；不要把 OTP 发给其他人。凭据管理窗口需要你本人处理时再接手终端/浏览器。
- 常见错误：`ENEEDAUTH` → 没登录成功，重做 `npm login` + `npm whoami`；`E403` → 名字权限/归属或 2FA 问题，先停下确认；`E409` → 该版本已存在，不能重新发布同一版本，删掉本地 tarball 后把版本升到下一号并修改 `package.json`。

## 4. 发布后的验证

```powershell
npm view dsh-arrow-diagonal version dist-tags dist.tarball dist.integrity --json --registry=https://registry.npmjs.org/
npm view dsh-arrow-diagonal@0.1.7-arrow.3 version --registry=https://registry.npmjs.org/
```

应看到 `version: "0.1.7-arrow.3"`、`dist-tags.latest` 同样是该版本，并有一个 registry.npmjs.org 的 tarball URL。接着可在隔离 profile 实测 registry 安装（不要装进用户日常 profile 后直接覆盖）：

```powershell
# 新建一个干净的隔离 DSH_HOME，不要复用 make-verify-profile 创建的源码 junction
New-Item -ItemType Directory -Force .verify-pkg-home | Out-Null
$env:DSH_HOME = (Resolve-Path .verify-pkg-home).Path
dsh plugin --profile pkgcheck add dsh-arrow-diagonal@0.1.7-arrow.3
dsh --profile pkgcheck --no-open --port 19438
```

`dsh plugin` 的 `--profile` 会在该 `DSH_HOME` 下初始化新 profile；不要对用户日常 desktop profile 执行这套检查。安装成功并启动后，确认插件列表显示 `dsh-arrow-diagonal@0.1.7-arrow.3`、设置页出现“斜射破幕”卡片、重开能看到新默认 65% / 14% 的破幕效果。发布后 npm 页面上的 README、LICENSE、仓库链接也应指向 `liuhaorong/DSH-Arrow-Diagonal`，不应是 Something11235 的旧仓库。`.verify-pkg-home/` 是临时目录，验证完可删并恢复自己的 `DSH_HOME`，不要提交。

## 5. 出错与回滚

- 发布前任何检查失败都不要 `--ignore-scripts`、`--force`、改 registry 或降低测试门限来绕过；先修因。
- 版本一旦发布，常规更新只能升版本再 `npm publish`。确需撤回刚发布不久的坏版本，先登录 npm 后在网页 **Packages → 对应版本 → Settings** 操作，或谨慎使用 `npm unpublish dsh-arrow-diagonal@<version>`（会留下版本不可复用记录；不要 unpublish 整个包）。撤回后用下一个版本恢复，而不是覆盖。
- 如果 token/OTP 泄漏：立刻在 npm 的 Tokens/2FA 页面撤销并更换，检查仓库和命令行历史中没有写入凭据。
- 原创作者署名与 MIT 声明永远保留；本分支只改自己的包名、仓库、文档和维护信息，不冒充原作者官方账号。
