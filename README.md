# @jojonadam/dsh-mriter · DSH 插件

> **一句话生成一首歌，不是创作，是抽奖。**
>
> Mriter 是人类深度参与的 AI 音乐制作工具：AI 给可编辑的编曲草稿与可核对的事实，词、判断、决定始终在你。

把 Mriter 引擎接进 DSH：**8 个工具**——风格库、声源面板、算法歌词、风格推荐、歌词体检、完整编曲（多轨 MIDI / GP8），外加创作方向报告与和弦稀有度查询。
编曲全程本地跑，**词与音频不出本机**。

- 官网 / 注册：<https://mriter.com>
- npm：`@jojonadam/dsh-mriter`

## 首次使用（三步）

1. 装插件（见下方「安装」）。
2. **登录一次**（免费注册）：

   ```bash
   npx -y @jojonadam/mriter-mcp login
   ```

   终端会打出**一条已经带好登录码的链接**（形如 `https://mriter.com/device/?c=ABCD-1234`），
   点开直接点「授权」即可，不用手抄。也可以手动打开 <https://mriter.com/device> 输入那 8 位码。
   授权后终端自动继续；`login --start` 的 JSON 里也带 `authorize_url`，方便 agent 直接转述。

3. 之后直接让 agent 出歌，不再需要联网。

**未登录可先试用 `mriter_compose` 3 次**（结果里的 `trial` 字段会显示剩余次数）；第 4 次起被拦，走下方登录。

只拦 `mriter_compose`：`mriter_styles` / `mriter_sources` / `mriter_random` /
`mriter_suggest` / `mriter_diagnose` 不用登录就能用，网页版 `/try/` 也免注册。

## 授权

| 项 | 行为 |
|---|---|
| 有效期 | **90 天**；到期后还有 **7 天宽限**（掉网、时钟漂移不会让你当场停摆） |
| 续期 | 进入宽限期时会自动尝试续期一次；在线调用成功后静默换新，不阻塞出歌 |
| 换机 | 换机器 = 重新登录一次（授权文件在本地，不跟机器绑定） |
| 文件 | `~/.mriter/license.json`（权限 0600） |
| 命令 | `login`（交互）、`login --start` / `login --poll`（agent 两段式）、`logout`、`license [--json]` |
| 环境变量 | `MRITER_API_BASE`（默认 `https://mriter.com`）、`MRITER_LICENSE`（授权文件路径） |

插件用户不用另装 CLI：用 `npx -y @jojonadam/mriter-mcp <命令>` 即可；
本机已装 `mriter-mcp` 的直接用短命令。

## 工具

| 工具 | 作用 |
|---|---|
| `mriter_styles` | 33 种风格 id（style 参数唯一合法来源） |
| `mriter_sources` | 某风格的席位声源面板（原声/合成器、切换代价） |
| `mriter_random` | Roll 算法歌词（无语义层，需人工改） |
| `mriter_suggest` | 按词的句长/押韵给风格候选 |
| `mriter_diagnose` | 歌词体检（韵脚/套话/句长落差/助词密度） |
| `mriter_compose` | 完整编曲 → `.mid` + `.gp8`（参数见下） |
| `mriter_login` | 设备码登录：`start` 拿链接 / `poll` 等授权 / `status` 查授权 / `logout` 退出 |
| `mriter_direction` | 歌词 → 创作方向八节报告（**只出文字、不产文件**；要 MIDI/GP8 用 compose） |
| `mriter_progression` | 和弦走向在 1029 首中文流行语料里的稀有度 |

### `mriter_compose` 参数

| 参数 | 说明 |
|---|---|
| `lyrics` | 留空 = 无词 club 编排；有词 = 按歌词分段 |
| `style` / `tonic` | 风格 id（取自 `mriter_styles`）/ 主音 |
| `bpm` | 按风格分叉：电子系只改速度/密度；乐队系会改动音符（thrash 88→136 主音 64→44，鼓/贝斯/吉他不变） |
| `variation` | 按风格分叉：电子系动和声/旋律、鼓律动不变；乐队系鼓会变、其余声部音符数不变 |
| `seed` | 同 seed 同参数 = 同产物；`fp_exact` 变了才说明真改了 |
| `scope` | 局部重 Roll `{seg,track,nonce}`，仅乐队席位；电子系（默认 `psy_electro`）仅 `vocal` 可用 |
| `bars` | 仅无词时生效，最小 64、按 8 的倍数吸附 |
| `out_dir` | 输出目录，不传则落 `~/.cache/dsh-mriter/out` |
| `sources` / `lineup` / `riff` | 声源覆盖 / 编制 / Riff 种子 |
| `tier` | 许可档（Beta 默认 `pro`，全部能力开放） |
| `lang` | 返回文案语言（zh/en） |
| `include_files` | 文件回传方式：`paths`（默认）/ `b64` / `none` |
| `split_midi` | 同时出 DAW 分轨包（一轨一 `.mid`，落 `out_dir/split/`）——单文件导入会被并轨的 DAW 用这个 |
| `include_prompts` | 是否返回落地提示词（**默认 true**） |

## 错误形状

失败统一返回 `{ok:false, error:{code, message, hint}}`，不抛 Python traceback：

| code | 含义 | 怎么办 |
|---|---|---|
| `license_required` | 没登录 | 按 `hint` 里的网址 + 登录码完成登录 |
| `license_expired` | 超过 90 天 + 7 天宽限 | 重新 `login` |
| `license_invalid` | 本地授权串坏了/被改过 | 删 `~/.mriter/license.json` 重新登录 |
| `scope_unsupported_for_style` | 该席位不支持局部重 Roll | 换成 `variation` 整体重 Roll，或 `scope.track=vocal` |
| `unknown_style` | 风格 id 不存在 | 先调 `mriter_styles` |
| `bad_scope` | scope 结构不对 | `{seg, track, nonce}`，seg 取自 `sections[].name` |
| `engine_error` | 引擎内部错误 | 按 message 修参数；同 seed 可复现 |

登录类的错误还会带 `error.meta = {verification_uri, user_code, login_command}`，agent 可直接转述给用户。

## 契约（别自己发明）

- `style` 只能来自 `mriter_styles`
- `bars` 仅无词时生效，最小 64、按 8 吸附
- 重 Roll 用 `scope={seg,track,nonce}`；电子系的 drums/bass/rhythm/lead 由合成器层生成，
  会被拒并返回 `scope_unsupported_for_style`，`vocal` 可用
- 同 `seed` 同参数 = 同产物；`fp_exact` 变了才说明真改了

## 内置技能

插件带一份 `mriter` 技能（`skills/mriter/SKILL.md`），装插件即生效：
要产物 → `mriter_compose`；只要方向 → `mriter_direction`；
**第一次被拒（`license_required`）时引导用户登录一次**，之后不再反复推销。

## 安装

```bash
dsh plugin --profile desktop add @jojonadam/dsh-mriter
```

包内自带 `darwin-arm64` 二进制（`mriter` + `mriter-mcp`），**不需要 Python**。
其他平台：插件用 `npx -y @jojonadam/mriter-mcp` 兜底；也可设 `MRITER_MCP_BIN` / `MRITER_BIN` 指向自己的二进制。

## 隐私

- **编曲数据零上报**：词、音频、MIDI 全部留在本机。
- 只有**登录与续期**会联网，且只发设备码请求与授权令牌，**不含词与音频**。
- 网页版服务端只收两个指纹做查重（同 seed 防重复），不收词与音频。

## 版本

| 版本 | 变化 |
|---|---|
| 0.3.5 | 错误统一为 `{ok,error:{code,message,hint}}`；`scope` 限制写进描述；schema 补 `out_dir/bars/sources/lineup/riff` |
| 0.3.6 | compose 输出改稳定目录，不再每次 mkdtemp 留垃圾 |
| 0.3.7 | 重打二进制并同步进插件包（0.3.6 发的是旧二进制，mcp 层修复没生效） |
| 0.3.8 | 设备码登录 + `compose` 付费墙；CLI `login/logout/license`；结构化错误码 |
| 0.3.9 | `authorize_url` 带码直链贯穿客户端（`login --start` 与 `license_required` 的 hint 都给链接） |
| 0.3.10 | `login --poll` 不再把令牌打到 stdout（90 天凭据不进 agent 日志） |
| 0.3.11 | 没有待完成登录时 `login --poll` 返回 JSON 而不是 traceback |
| 0.3.12 | 技能按 0.3.11 行为重写；二进制重打 |
| 0.3.13 | DSH 侧补齐：`mriter_login` 工具（走包内二进制）、compose 补 `lang/include_files/split_midi` 参数、`include_prompts` 尊重默认并展示落地提示词、授权失败直接给 `authorize_url` 与登录步骤 |
| 0.3.14 | 用新 engine.zip 重打二进制（`split_midi` 生效） |
| 0.3.15 | 跟进 MCP 0.1.9：未登录试用 3 次——结果里展示 `trial` 剩余次数，试用耗尽时明确告知并引导登录；`mriter_login status` 正确识别未登录/过期/无效 |
| 0.3.16 | 适配 DSH 0.4.0：去掉 apply 里的 `ctx.tools.get()`（会抛 TOOL_REGISTRY_UNAVAILABLE），直接 `ctx.effect(() => ctx.tools.register(...))` |
