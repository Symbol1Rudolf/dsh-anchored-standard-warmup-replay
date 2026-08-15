# DSH Preset 整合包(A+B)— GitHub 发布版

把本机实测可用的两个 DeepSeek Harness agent preset 整理成可发布、可安装、可验证的发布包。本包**只做发布整理,不改机制**;两个 preset 的运行文件与本地安装版逐字节一致,发布前已排除全部 `.bak` 备份。

## 包内文件

```
dsh-presets-github-release/
├─ README.md                     # 本文件(使用前提 / 安装 / 验证 / 许可)
├─ LICENSE                       # MIT,注明三个基座来源
├─ NOTICE                        # 基座与修改说明
├─ docs/
│  ├─ preset-选择指南.md          # 本地会话纪律与决策表(原样收录)
│  └─ 会话开场白模板.md            # 模板 A(Pro)/ 模板 B(Flash)(原样收录)
├─ dsh-anchored-standard/
│  ├─ agent.cordis.yml           # 含 bootstrapMaxTokens: 1024(双保险锚 2)
│  ├─ preset.yml                 # 菜单名:PRO·V4 锚定 (对标 Minimal 基线 98/99)
│  └─ tool-bootstrap.mjs         # 首轮双工具 → 晋升全量工具的机制(未改动)
└─ warmupbetter-replay/
   ├─ agent.cordis.yml           # 首轮重放,不调用模型(机制未改动)
   ├─ preset.yml                 # 菜单名:Flash·warmup 重放 (flash 省钱·零首轮开销)
   ├─ warmup-replay.mjs          # 重放实现(未改动)
   ├─ replay.json                # 预录 warmup COT + 回复(未改动)
   └─ LICENSE.deepseek-harness   # DeepSeek Harness 基座许可(原样保留)
```

## 两个 preset

| 目录 | 菜单名 | 首轮机制 | 适用模型 |
|---|---|---|---|
| `dsh-anchored-standard` | PRO·V4 锚定 (对标 Minimal 基线 98/99) | 真实模型生成锚定:Minimal 双工具 + 1024 token 预算双保险;首次工具调用/回复后晋升完整 Standard | deepseek-v4-pro(官方 API) |
| `warmupbetter-replay` | Flash·warmup 重放 (flash 省钱·零首轮开销) | 首轮重放预录 COT、不调模型(省一次调用),第二轮起真实模型 + 完整 Standard | deepseek-v4-flash(官方 API) |

## 使用前提

### PRO·V4 锚定

- 模型:`deepseek-v4-pro`(官方 API)。
- 推理等级:`MAX`。成功样本均运行在 MAX(有 session.jsonl 实证);DEFAULT / HIGH 未测,本包**不声称**非 MAX 可用。
- 首轮只暴露 `bash` + `str_replace_editor` 两个工具,并剥离 AGENTS.md/CLAUDE.md 与 skill-catalog 注入;`agent.cordis.yml` 已含 `bootstrapMaxTokens: 1024`。
- 首轮工具少是设计,不是环境坏了:先完成锚定(回一句话或调一次工具),晋升后全量工具。

### Flash·warmup 重放

- 模型:`deepseek-v4-flash`(官方 API)。
- 推理等级:首轮是重放、不调模型,不受等级影响;**第二轮起选 HIGH 或 MAX**。DEFAULT 实测失败(let me 风格)。
- `replay.json` 缺失/损坏时 fail-soft 回退真实模型,不会卡死。

## 推理等级实测表

| 模型 | DEFAULT | HIGH | MAX |
|---|---|---|---|
| flash(第二轮起实测) | let me 风格 → **实测失败** | We need 风格 → 可用 | We need 风格 → 可用 |
| pro | 未测 | 未测 | We need 风格 → **仅 MAX 有 session.jsonl 实证** |

补充说明:

- OFF:机制上无思考,不适用本包两个 preset。
- 推理等级会话开始后不可中途改;要换等级就新开会话。

## 跑分来源标注

PRO·V4 锚定菜单里的跑分引用,来源与口径如下,发布时保持原文:

> 对标 V4 Pro Minimal 模式 Project2 跑分(作者实测 98/99,非第三方复现)

即:**作者实测结果,非第三方独立复现**,使用或引用时请保留该限定语。

## YAML 引号教训(发布检查项)

`preset.yml` 的 `description` 字段外层用英文双引号包裹,字段**内部**一律用中文引号「」,禁止再出现英文双引号,否则 YAML 解析会炸。

- ✅ `description: "...首轮 Minimal 双工具 + 1024 token 预算双保险锚定(「We need」轨迹)..."`
- ❌ `description: "...双保险锚定("We need" 轨迹)..."` ← 内层英文双引号,解析失败

发布前已用 **js-yaml 实跑两个 `preset.yml`** 验证解析通过(见下方复现命令):

```bash
npm install js-yaml   # 在仓库根目录执行;验证完可删除 node_modules/ 与 package*.json
node -e "const yaml=require('js-yaml'),fs=require('fs');for(const f of ['dsh-anchored-standard/preset.yml','warmupbetter-replay/preset.yml']){const d=yaml.load(fs.readFileSync(f,'utf8'));console.log(f,'->',d.name)}"
```

## 安装方法

DSH home 默认 `%USERPROFILE%\.dsh`(Windows)或 `~/.dsh`(Linux/macOS,可用 `DSH_HOME` 覆盖)。

### Windows(PowerShell)

```powershell
$root = Join-Path $env:USERPROFILE '.dsh\.agent-presets'
New-Item -ItemType Directory -Force -Path $root | Out-Null

foreach ($name in 'dsh-anchored-standard','warmupbetter-replay') {
  $dst = Join-Path $root $name
  if (Test-Path -LiteralPath $dst) {
    Copy-Item -Recurse -LiteralPath $dst "$dst.bak.$(Get-Date -Format yyyyMMddHHmmss)"
    Remove-Item -Recurse -Force -LiteralPath $dst
  }
  Copy-Item -Recurse -LiteralPath ".\$name" -Destination $dst
}
```

### Linux / macOS

```sh
dsh_home="${DSH_HOME:-$HOME/.dsh}"
mkdir -p "$dsh_home/.agent-presets"
for name in dsh-anchored-standard warmupbetter-replay; do
  dst="$dsh_home/.agent-presets/$name"
  [ -e "$dst" ] && mv "$dst" "$dst.bak"
  cp -R "$name" "$dst"
done
```

装完**完全重启 DeepSeek Harness,新建空白会话**,在 preset 菜单选:

- `PRO·V4 锚定 (对标 Minimal 基线 98/99)`
- `Flash·warmup 重放 (flash 省钱·零首轮开销)`

## 验证方法(导出 session 看首轮 request/header)

安装后导出 session JSONL,检查第一条 `request/header`。

### PRO·V4 锚定

| 检查项 | 期望值 | 含义 |
|---|---|---|
| `tools` | `["bash","str_replace_editor"]` | 工具 schema 锚定生效 |
| `config.maxTokens` | `1024` | 双保险 cap 锚定生效 |
| `config.reasoningEffort` | `max` | 推理等级锚定生效 |
| messages | 不含 skill-catalog / agent-instructions | 首轮上下文剥离生效 |

首轮回复首行 `We need...` / `We should...` → 锚定成功;`Let me...` / `I'll...` → 未锚定,重开会话重试。

PowerShell 快速检查:

```powershell
$objs = Get-Content .\session.jsonl | ForEach-Object { $_ | ConvertFrom-Json }
$objs | Where-Object type -eq 'request/header' | Select-Object -First 1 |
  ForEach-Object { $_.data.header.config | Select-Object model,maxTokens,reasoningEffort }
$objs | Where-Object type -eq 'request/header' | Select-Object -First 1 |
  ForEach-Object { $_.data.header.tools }
```

> ⚠️ 若 `maxTokens` 不是 1024:先查本机 DSH 版本是否 rc.6 prebuilt profile 包(它可能用 `adapterDefaults.maxTokens` 覆盖 cap)。该坑与对策详见 `docs/preset-选择指南.md` 第四节。

### Flash·warmup 重放

| 检查项 | 期望值 |
|---|---|
| 首轮 | 无真实模型调用(重放 `replay.json` 的 chunk;用户输入顺延到第二轮) |
| 第二轮 `request/header` | 完整 Standard 工具目录,`config.reasoningEffort` 为 `high` 或 `max` |
| 首轮提示 | 不注入 skill-catalog / agent-instructions |

## 作者、思路与基座来源(引用声明)

本包把「作者」「思路」「代码基座」分开写清:作者按 GitHub 账号署名;思路引用不改写作者成果;代码基座逐文件见 `NOTICE`。

| 作者 / 仓库 | 思路来源 | 本包采用情况 |
|---|---|---|
| [YeEeck/dsh-pristine](https://github.com/YeEeck/dsh-pristine) | **Pristine 思路**:新会话首轮保持纯净 Minimal,避免 AGENTS.md / 技能目录注入污染首轮轨迹 | `warmupbetter-replay` 的 warmup 轮借鉴此思路(思路引用,未复制其代码) |
| [xiaobright/dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard)(commit `a1e1c1d`) | Minimal 真实双工具 schema 锚定;issue #6 首轮上下文剥离;issue #11 控制变量实验(Minimal 工具 + 256K → 5/5 锚定;任意 schema + `max_tokens=1024` → 26/32 "We need") | `dsh-anchored-standard` 的直接代码基座;本包在此基础上增加**双保险修改** `bootstrapMaxTokens: 1024` |
| [0liveiraaa/myDshPresets](https://github.com/0liveiraaa/myDshPresets) | Warmup Better 热身轮,以及 warmupbetter-replay 的**预录 COT 重放**(省首轮调用 + fail-soft 兜底) | `warmupbetter-replay` 的直接代码基座;运行文件未改动,仅改发布菜单名/描述 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)(commit `47f9438`) | Standard / Minimal preset 的 agent 编排与工具配置 | 两个 `agent.cordis.yml` 的代码基座,MIT,详见 `NOTICE` |

致谢与使用建议:

- 以上作者名单以 GitHub 账号为准;若对应作者在仓库或 README 中声明了真实姓名/其他署名偏好,发布时以其声明为准替换。
- 基座仓库自己的 README 致谢(如 myDshPresets 对 dsh-pristine、dsh-anchored-standard 的致谢)已在 `NOTICE` 中原文保留其指向。
- 本包只做发布整理:除「双保险修改 + 菜单名/描述」外,未改动任何机制文件。

## 许可证

MIT。三个代码基座与各思路来源见根目录 `LICENSE` / `NOTICE`,以及 `warmupbetter-replay/LICENSE.deepseek-harness`。本社区项目不隶属于 DeepSeek,也不受其认可。
