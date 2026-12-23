# 第三方组件与开源许可声明 · Third-Party Notices

DSH RS 是 [guzhou079-arch/deepseek-harness-android](https://github.com/guzhou079-arch/deepseek-harness-android)
的**非官方 Rust 重构衍生版**（二创），与 DeepSeek 官方无关。原作者已在
[Issue #21](https://github.com/guzhou079-arch/deepseek-harness-android/issues/21)
确认可以二开，并给出四条边界；本仓库与发布包按这四条执行：

1. 原项目 MIT 版权声明与许可文本随仓库、随包保留（见 [`LICENSE`](LICENSE)）；
2. LGPL-3.0 部分（虚拟屏 vscreen，源自 Operit）**已剔除，不随包分发**（见下）；
3. 其他第三方组件按各自协议保留声明（见本文件）；
4. 继续明确标注非官方衍生版。

本仓库仅发布 App 安装包，不发布源码。

---

## 1. 上游项目与引擎内核

| 项 | 内容 |
|---|---|
| 原项目 | **deepseek-harness-android** — 作者 [guzhou079-arch](https://github.com/guzhou079-arch)，仓库 <https://github.com/guzhou079-arch/deepseek-harness-android>，**MIT License**，Copyright (c) 2026 zhou-gu24，许可全文见 [`LICENSE`](LICENSE) |
| 安卓壳骨架 | **deepseek-harness-android-app** — 作者 [woaiys3](https://github.com/woaiys3)，仓库 <https://github.com/woaiys3/deepseek-harness-android-app>，**MIT License**，Copyright (c) 2026 woaiys3（上游项目在其 WebView + Service 结构、payload 打包、权限引导之上适配增强，旧骨架的 MIT 归属与许可声明继续保留） |
| 引擎内核 | **@deepseek-ai/dsh**（DeepSeek Harness）— 仓库 <https://github.com/deepseek-ai/deepseek-harness>，版权归 **DeepSeek**，MIT License，Copyright (c) 2026 DeepSeek；包内含其构建产物，本项目不对其主张任何权利 |

## 2. 虚拟屏（vscreen）— LGPL-3.0 部分已剔除声明

上游项目的虚拟屏功能包含源自 **Operit**（<https://github.com/AAswordman/Operit>，
作者 AAswordman）的代码，该部分按 **LGPL-3.0** 分发，不属于 MIT。

**DSH RS 不分发这部分代码。** 具体而言：

- 已发布的 **0.3.0-a42** 安装包内不含虚拟屏服务端代码
  （无 `FakeContext` / `Workarounds` / 虚拟屏服务端组件）；
- 后续版本同样**剔除虚拟屏组件**后再发布，不以任何形式随包分发
  LGPL-3.0 覆盖的代码；
- 因此本仓库与发布包不附带 LGPL-3.0/GPL-3.0 全文，也不提供该部分的
  对应源码——因为该部分根本不在分发范围内。

如需虚拟屏功能，请使用上游原项目或 Operit 本身，并按 LGPL-3.0 遵守其条款。

## 3. Shizuku — Apache-2.0

| 项 | 内容 |
|---|---|
| 项目 | **Shizuku**（免 Root 使用系统 API 的特权通道） |
| 仓库 | <https://github.com/RikkaApps/Shizuku> |
| 许可证 | Apache License 2.0 |

特权通道通过 Shizuku 提供的 SDK 实现，未做修改，按原样分发。

## 4. Node.js 运行时与 npm 依赖

| 项 | 说明 |
|---|---|
| Node.js 运行时 | **Node.js**（MIT 许可），随包分发 |
| payload 内的依赖闭包 | 来自 npm 的 `@deepseek-ai/*` 及其他第三方包，**版权与许可归各自作者所有**，随包原样分发，各包的 LICENSE/NOTICE 文件在包内原样保留；本仓库不重新授权它们 |

其中个别组件许可不同（如 `@deepseek-ai/libreoffice-kit` 为 MPL-2.0），
以包内各自的 LICENSE/NOTICE 文件为准。

## 5. 本地语音识别运行时

| 项 | 说明 |
|---|---|
| sherpa-onnx / ONNX Runtime 的 Android arm64 运行时 | sherpa-onnx（Apache-2.0）与 ONNX Runtime（MIT），按原样随包分发 |
| Kotlin 标准库 | JetBrains Kotlin 标准库（Apache-2.0） |
| SenseVoice 模型 | 不随包分发；首次语音输入时按需下载，按模型仓库自身许可使用 |

## 6. 能力面板图标（Lucide 规格重建）

按 Lucide 图标（<https://lucide.dev>，ISC License，版权归 Lucide Contributors
所有；部分源自 Feather，MIT）的规格重绘的 PNG，随包分发。

## 7. 社区技能与生态创意

随包扩展技能的交互设计与原型思路借鉴自 DSH / AI 开源社区与创作者，
本项目针对安卓内嵌端与移动端场景进行了原生重构与深度适配。

## 8. DSH RS Rust 引擎 — 本项目原创，未开源

DSH RS 的 Rust 引擎（约 4.2 万行原生重构代码）是本项目的原创作品，
**版权归 Pablo／本项目所有**。该部分未随本仓库开源，仅以 App 安装包
形式分发；未经许可，不得复制、反编译后提取或再分发其中的原创代码。

上文各上游部分的 MIT 许可（安卓壳骨架、原项目、@deepseek-ai/dsh）
只覆盖其各自的代码，**不覆盖 Rust 引擎的原创代码**；本仓库的
[`LICENSE`](LICENSE) 为上游原项目 MIT 全文，按其要求保留，不构成对
Rust 引擎代码的开源授权。安卓壳中源自上游骨架／原项目的部分，继续按
各自 MIT 声明归属原作者。

## 9. Rust 引擎第三方 crate

Rust 引擎静态链接的第三方 crate（Cargo.lock 共 295 个包，含仅特定
平台使用的传递依赖）均为宽松许可，主要类型如下，版权归各自作者所有，
本项目不重新授权它们：

| 许可类型 | 代表组件 |
|---|---|
| MIT 和／或 Apache-2.0（双许可可选其一，含 MIT/Apache-2.0 写法） | tokio、axum、hyper、serde、serde_json、reqwest、chrono、uuid、rand、base64、sha2、hmac、futures-util 等绝大多数 crate |
| Apache-2.0 | russh／russh-cryptovec／russh-util（SSH）、sync_wrapper |
| BSD-3-Clause | curve25519-dalek、ed25519-dalek、subtle、zstd／zstd-safe（zstd-sys 为 BSD-3-Clause AND BSD-2-Clause） |
| ISC | rustls-webpki、untrusted；ring 为 Apache-2.0 AND ISC |
| Unicode-3.0 | ICU4X 系列（icu_*、yoke、zerovec 等）、unicode-ident（与 MIT/Apache-2.0 组合） |
| Zlib / Unlicense / 0BSD / BSL-1.0（多为与 MIT/Apache-2.0 可选） | foldhash、zlib-rs、memchr、byteorder、adler2、ryu 等 |
| CDLA-Permissive-2.0 | webpki-roots（Mozilla CA 根证书数据） |
| 公共领域 | rusqlite `bundled` 方式内嵌的 SQLite 本体 |

个别传递依赖的许可表达式含可选的 LGPL-2.1-or-later 选项（如 r-efi 的
`MIT OR Apache-2.0 OR LGPL-2.1-or-later`），本项目按其中的 MIT／
Apache-2.0 选项使用，不按 LGPL 条款分发。各 crate 的许可文本随其
源码包保留；引擎二进制内不另附逐 crate 全文，完整清单以构建时的
Cargo.lock 为准。

## 10. 社区插件（随包保留）

随包保留的社区插件版权归各自作者所有，本项目不主张权利，也不重新
授权它们；仅做最小兼容适配（peer 版本上界、cordis inject 声明、
auto-summary 校验去构造化），原件可回滚：

| 插件 | 版本 |
|---|---|
| dsh-android-console | 0.1.0 |
| dsh-smart-search | 0.3.1 |
| dsh-memory-ui | 0.1.0 |
| dsh-user-profile | 0.1.0 |
| dsh-settings-extensions | 0.1.0 |
| dsh-self-card | 0.2.0 |
| dsh-plugin-auto-summary-policy | 0.1.2 |

上述插件包内未声明 license 字段；如作者希望补充或调整声明方式，
欢迎提 Issue。其余随包技能与插件（office-kit 等）以包内各自的
LICENSE/NOTICE 文件为准。

## 11. LSP 语言服务层

| 组件 | 版本 | 许可 | 分发方式 |
|---|---|---|---|
| TypeScript | 5.9.3 | Apache-2.0 | 随包（payload lsp 层，含 ThirdPartyNoticeText.txt） |
| typescript-language-server | 6.1.0 | Apache-2.0 | 随包（payload lsp 层） |
| pyright | 1.1.414 | MIT | 不随包；运行时按需下载，版本与 SHA-512 双钉校验 |

---

## 摘要

| 范围 | 许可证 |
|---|---|
| 原项目 deepseek-harness-android | **MIT**（Copyright (c) 2026 zhou-gu24，见 [`LICENSE`](LICENSE)） |
| 安卓壳骨架 [deepseek-harness-android-app](https://github.com/woaiys3/deepseek-harness-android-app) | **MIT**（Copyright (c) 2026 woaiys3） |
| 引擎内核 [@deepseek-ai/dsh](https://github.com/deepseek-ai/deepseek-harness) | **MIT**（Copyright (c) 2026 DeepSeek） |
| 虚拟屏 vscreen（源自 [Operit](https://github.com/AAswordman/Operit)） | **LGPL-3.0 —— 已剔除，不随包分发** |
| Shizuku | **Apache-2.0** |
| sherpa-onnx / Kotlin 标准库 | **Apache-2.0**；ONNX Runtime **MIT** |
| Lucide 规格图标 | **ISC** |
| Node 运行时、npm 依赖 | 各自原许可，包内保留（859 个 LICENSE 文件） |
| **DSH RS Rust 引擎（原创代码）** | **版权归 Pablo／本项目所有，未开源，仅随 App 安装包分发** |
| Rust 第三方 crate | MIT／Apache-2.0 为主，含 BSD、ISC、Unicode-3.0、Zlib、CDLA-Permissive-2.0 等，各自原许可 |
| 社区插件（7 个） | 版权归各自作者，未声明 license 字段，仅最小兼容适配 |
| TypeScript／typescript-language-server | **Apache-2.0**，随包 |
| pyright | **MIT**，不随包，按需下载双钉校验 |

## 免责

- 使用本包产生的任何后果由使用者自行承担；
- 本包不修改、不绕过任何付费机制；
- 如对合规性有疑问、或发现归属遗漏，欢迎提 Issue 讨论。
