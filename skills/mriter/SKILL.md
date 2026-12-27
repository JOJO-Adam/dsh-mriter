---
name: mriter
description: "Mriter 编曲与歌词诊断：先查 33 种风格 id，有词先体检，再编成多轨 MIDI/GP8 草稿（首次 compose 需登录，设备码，90 天）。支持 seed 复现、variation 整体换一版、scope 局部重 Roll（电子系仅 vocal）。只给可编辑草稿与可核对事实，不产出成品歌。"
---

# Mriter · 编曲与词诊断

> **本文件是 canonical（正本）**，随 DSH 插件发布；镜像在 `packaging/dsh-skill/mriter/SKILL.md`。
> 改内容先改这里，再整份同步过去——两份必须一致。

Mriter 是**人类深度参与**的音乐工具：AI 给可编辑的编曲草稿与可核对的事实，词、判断、决定始终在人手里。
引擎是确定性的：**同 seed 同参数 = 同产物**。

## 先分流：要文字还是要产物

- 用户说「改成 thrash / 编成 X / 出一版 / 听听」= **要产物** → 必须走 `mriter_compose`
- 用户只问「这段词什么风格好 / 怎么改」= 要方向 → 可用 `mriter_direction`（**它不产生任何文件**）
- **不要用 `mriter_direction` 回答"编曲"类请求**——那是"没产物"的最常见原因

## 八工具纪律（按顺序，不要跳）

1. **`mriter_styles`** 先取风格 id（33 个）。**不许猜风格名**——`style` 唯一合法来源就是它。
2. **`mriter_direction`**（要方向时）——歌词 → 创作方向八节报告，**只出文字、不落文件**。
3. **`mriter_diagnose`**（有词时先跑）——韵脚、套话、句长落差、助词密度；只建议，不改词。
4. **`mriter_suggest`**（可选）——按词的句长/押韵给风格候选排名。
5. **`mriter_progression`**（可选）——和弦走向在 1029 首语料里的稀有度；被问「这个走向常见吗」才用。
6. **`mriter_sources`**（可选）——查某风格的席位声源（原声/合成器），切声源只改音色，不改音符。
7. **`mriter_random`**（可选）——Roll 一首算法歌词；**没有语义层，必须提醒用户人工改**。
8. **`mriter_compose`** 编曲，本地写出 `.mid` + `.gp8`。

`mriter_advice` 是 `mriter_direction` 的旧名别名（同一实现，下个版本移除）：旧会话/旧技能里见到它按 `direction` 理解，
**新对话一律用主名**。

## 重 Roll 的三条路（别混）

| 想要 | 用什么 | 实测事实 |
|---|---|---|
| 只改某段某轨 | `scope = { seg, track, nonce }`，`seg` **逐字**取自 `sections[].name`（如 `chorus1`，不是 `[Chorus]`） | 只重算指定段/轨，其余音符不变；用 `fp_exact` 前后对比证明 |
| 整体换一版 | `variation` | **电子系（默认 psy_electro）：鼓组律动不变**（0→1 鼓轨 1188 音逐音相同，变的是和声与旋律层）；**乐队系：鼓会变**（thrash 0→2：drm 385→378，vocal/gtr/lead/bas 四席音数不变） |
| 换一批素材但可复现 | `seed` | 同 seed 同参数 = 同产物；`fp_exact` 变了才说明真改了 |

🔴 **电子系不能 `scope` 除 `vocal` 以外的轨**：`drums / bass / rhythm / acoustic / lead` 由合成器层承担，
会返回 `error.code = "scope_unsupported_for_style"`（`vocal` 实测可用）。要变化就换 `variation`。

## 参数事实（agent 最容易说错的四条）

- **`bpm` 按风格分叉**：电子系只改速度/密度、不改音符（同参数 88 vs 136 逐轨相同）；乐队系会改动音符（thrash 88→136 主音 64→44，鼓/贝斯/吉他不变）。
  不要写成通用结论「bpm 不改音符」；按风格用 `variation` / `seed`，以 `fp_exact` 验证。
- **`bars` 只在无词时生效**：最小 64、按 8 的倍数吸附；请求 32 会被钳到 64，并在 `bars_note` 回显。
  有词时曲式由歌词决定，别承诺「给你 8 小节」。
- **`out_dir` 不传时**：裸 MCP 调用落相对当前目录的 `./mriter-out`；DSH 插件路径落 `~/.cache/dsh-mriter/out`。
  交付时报绝对路径。
- **`tier`**：不传即最高档（Beta 全开）；显式传才钳制（`free` 4 轨仅 MIDI / `base` 6 轨 + GP8 / `pro` 不限）。

## 首次使用要登录（只说一次）

**未登录可先免费试用 `compose` 3 次**（`trial={used,limit,remaining,message}` 随结果返回；只剩 `missing` 状态能试用，已过期/无效的授权不走试用）。第 4 次起被拦。**墙只拦 `compose`**：`styles / sources / random / suggest / diagnose / direction / progression` 不用登录就能调，
网页版 `/try/` 也免注册。第一次 `compose` 会被拦，返回：

```json
{"ok": false, "error": {"code": "license_required", "message": "…", "hint": "…",
  "meta": {"verification_uri": "https://mriter.com/device", "user_code": "ABCD-1234",
           "authorize_url": "https://mriter.com/device?c=ABCD-1234", "expires_in": 599}}}
```

- **试用成功时**：把 `trial.message`（还剩几次）如实转告用户；剩余 0 次时主动说明下一次需要登录。
- **首选做法**：把 `error.meta.authorize_url` 原样递给用户——链接已带登录码，点开点「授权」即可，
  全程不用碰终端。`hint` 里通常已经含同一条链接。
- **DSH 插件用户优先用工具**：调 `mriter_login`（`action=start` 拿带码链接 → 把链接给用户 → 用户授权后 `action=poll` → 重试 `mriter_compose`）。它走包内二进制，不依赖 PATH 与 npx；`action=status` 可查剩余天数。
- **需要命令行时**（其他环境，PATH 里没有 `mriter-mcp`）：

  ```bash
  npx -y @jojonadam/mriter-mcp login           # 交互：打印链接，等授权
  npx -y @jojonadam/mriter-mcp login --start   # agent 两段式第一步：拿码/链接就返回
  npx -y @jojonadam/mriter-mcp login --poll    # 第二步：收结果，只回 {ok,status}
  ```

- **有效期**：90 天；到期后还有 **7 天宽限**（掉网/时钟漂移不会当场停摆），宽限期内联网成功会自动续期。
- 换机器要重新登录；授权文件 `~/.mriter/license.json`（0600）；`logout` 可清除，`license` 可查状态。
- **令牌永不打印**（0.3.10 起）：`login --poll` 只回 `{ok,status}`，令牌只写进本地文件。
- 三类错误的处置：`license_required` → 给链接；`license_expired` → 重新登录；
  `license_invalid` → 删 `~/.mriter/license.json` 再登。

授权成功后**不要再提注册**；只说这一次。

## 怎么讲给用户

- 只说**产物路径**和**下一步能改什么**，不解释内部规则名（G/M/W 是内部语言）。
- 产物是**草稿**，不是成品歌：没有人声演唱、没有混音、没有母带。
- 同 seed 可复现，想锁定就记下 seed。

## 红线

- 不替用户写完整词曲、不打分"好不好听"。
- 不把内部判据名/规则编号讲给用户。
- **编曲数据零上报**：词、音频、MIDI 不出本机。**只有登录与续期**会请求 mriter.com 的设备码接口与令牌，
  请求里不含词与音频。别再说「插件无任何上报」——那句现在是假的。

## 版本

| 版本 | 行为 |
|---|---|
| 0.3.8 | `compose` 上闸（设备码登录）；CLI `login/logout/license` |
| 0.3.9 | `authorize_url` 带码直链贯穿客户端（`login --start` 与 `license_required` 都给链接） |
| 0.3.10 | `login --poll` 不再把令牌打到 stdout |
| 0.3.11 | 无待登录时 `login --poll` 回 JSON 错误，不再 traceback |
