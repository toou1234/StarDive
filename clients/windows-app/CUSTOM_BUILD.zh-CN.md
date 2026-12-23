# 自编译 Windows 便携版（无锐识账号 · 自定义大模型 API）

本目录在原版 `clients/windows-app` 基础上做了自定义改动，编译出的便携版不包含锐识账号入口，可直接配置任意 OpenAI 兼容的大模型 API。本文件说明改动内容、构建与使用方法，以及如何跟随上游更新。

## 与原版的差异

- **移除锐识**：设置页不再有「星图锐识」服务按钮、账号面板和「锐识云端转写」选项；`bridge.py` 在非官方构建中拒绝 `provider=raixis`、`speech=raixis` 和 `live` 网关调用。
- **新增「自定义 API（OpenAI 兼容）」**：填写 Base URL、模型名称、API Key（本机服务可留空）和可选的云端转写模型。配置与密钥整体用当前 Windows 用户的 DPAPI 加密保存在 `%LOCALAPPDATA%\StarDiveIslandTest007\Service\.stardive\custom_api.bin`。
  - Base URL 必须是 `https://`，或本机回环地址（`localhost` / `127.x` / `::1`）的 `http://`。
  - 任务走 brain 自带的 `openai-compatible:<模型>` 提供方（`src/freefall/providers/openai_compatible.py`），模型需支持图片输入（`image_url`）。
  - 「验证」经确认后只请求 `<Base URL>/models`，不发送画面和指令。
- **保留**：本机 Ollama、火山方舟北京区、DeepSeek 固定模型。
- **云端转写（可选）**：语音服务选「云端转写 · 自定义 API」时，每次录音前经确认后 POST `<Base URL>/audio/transcriptions`（multipart，`model` 填自定义配置里的转写模型，带 `Bearer` 密钥）。
- **本地连续语音**：交互方式选「连续语音」（语音服务为本机识别）时，由界面内的能量 VAD 断句 → 本机 SenseVoice / 已安装的千问模型转写 → 作为普通指令发给当前模型服务 → 本机朗读回复。全程不调用锐识，也不需要任何厂商的实时语音 API。限制：不支持说话中途打断，任务和朗读结束后才听下一句；连按两次 Esc 或点「停止」结束。
- **声纹**：`个人声纹（单次转写）` 本来就是本机 CAM++ / Silero 模型计算并由 DPAPI 保存，不依赖锐识。

主要改动文件：`ui/index.html`、`ui/app.js`、`bridge.py`、`src-tauri/src/main.rs`、`tests/offline.py`。

## 构建

环境：Windows x64、PowerShell 7、Python 3.13、Rust stable MSVC 工具链（`rustup` 默认）、Visual Studio C++ 生成工具与 Windows SDK、WebView2 Runtime。构建时需要联网下载内嵌 Python 运行时、锁定版本的 wheels 和本地语音模型。

```powershell
$env:PATH = "$HOME\.cargo\bin;$env:PATH"
$out = 'dist/StarDive-Windows'
& ./clients/windows-app/build.ps1 -Output $out -HostPython 'C:\Users\hanks\AppData\Local\Programs\Python\Python313\python.exe'
```

不要设置 `STARDIVE_EDITION=official`，脚本默认就是 `opensource` 自编译版。产物 `dist/StarDive-Windows/StarDiveDesktop.exe` 可直接运行，整个目录可作为绿色版复制。生成 NSIS 安装包另需 NSIS 3，参见原 README 的「本地安装包」。

## 验证

```powershell
& "dist/StarDive-Windows/brain/python/python.exe" -I -B -X utf8 -u clients/windows-app/tests/offline.py
cargo test --manifest-path clients/Cargo.toml --locked -p freefall-windows -p freefall-client-core --lib
```

离线用例包含自定义 API 的 DPAPI 存储、URL 校验、接收方核对，以及模拟 HTTP 端点下的任务成功与 401 分支。

## 跟随上游更新

- **应用内热更新（可选，保留）**：设置 → 高级与关于 → 检查更新。上游签名清单里的 *brain 热更新* 只覆盖 `brain/` 内纯 Python 的 `freefall` 包（约 1 MB，Ed25519 签名校验），不会改动 `bridge.py`、界面和 Rust 壳。它仅在依赖锁哈希一致、且原生壳版本不低于清单要求时生效，启动失败会自动回滚。因为本构建没有改动 `src/freefall` 和依赖，热更新可以正常使用；如果上游热更新要求的壳版本高于 `0.0.17`，会自动停在手动重建。设置页只提供「检查更新」，完整安装包不会自动下载覆盖，而是提示更新源码后重新构建。
- **完整版本更新（手动重建）**：本目录的改动应与上游保持小且集中。新版发布后：

  ```sh
  git fetch origin
  git rebase origin/main        # 或 git merge origin/main，解决冲突
  # 重新运行上面的 build.ps1，输出到新的目录
  ```

  改动集中在 5 个文件，冲突面小；上游若改了同一段代码（尤其是 `bridge.py` 的 `task_service` / `run` 和 `ui/app.js` 的模型服务区块），按 `git diff` 逐个核对后重建即可。新构建沿用原 `prefs-oss` 偏好、DPAPI 密钥和自定义配置，不需要重新填写。
- 不建议直接在 `dist/` 里热改代码：便携目录每次重建都会整体覆盖。
