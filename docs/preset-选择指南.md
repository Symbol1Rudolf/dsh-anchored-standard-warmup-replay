# DSH Preset 选择指南(本地整合包)

> 目的:开新会话时一眼选对 preset,不用记 GitHub 仓库、不用理解底层机制。
> 适用 DSH 安装:D:\Agents\Deepseek_Harness(官方 API + 本机已装 preset)。

## 一、会话纪律(最重要,先读)

1. **模式(preset)、模型、推理等级、工作区必须在会话第一轮之前定好**。会话一旦开始产生内容就锁死:
   - 模式不可中途切换(工具集 + system prompt 由首轮定死);
   - 切换模型 ≠ 切换模式——锚定不会重新发生,换了模型只是"接棒干活";
   - 推理等级不可中途改,要换就新开会话;
   - 含图会话只能选 image-capable 模型。
2. **锚定只发生在首轮**:首轮 Minimal 工具 + 输出预算 + MAX 深度思考 → "We need" 轨迹 → 晋升后全量工具。
   想换模式 = 新开会话,没有别的办法。
3. 正确用法不是"一个会话里切换",而是**按任务/预算开不同会话**,每次开工前问一句"这次值得用 Pro 吗"。

## 二、决策表

| 场景 | 新开会话选(菜单名) | 适用模型 | 首轮机制 |
|---|---|---|---|
| 高质量任务 | PRO·V4 锚定 (对标 Minimal 基线 98/99) | deepseek-v4-pro(官方 API) | 真实模型首轮生成锚定(Minimal 工具 + 1024 cap + 建议 MAX 思考) |
| 省钱任务 | Flash·warmup 重放 (flash 省钱·零首轮开销) | deepseek-v4-flash(官方 API) | 首轮重放预录 COT、不调模型,第二轮起真实模型 + 全量工具 |
| opencode-go 用户 | 对应 flash/pro 的两个(当前用官方 API,暂用不上) | opencode-go | — |

## 二·五、推理等级(reasoningEffort)推荐 — 实测结论

**flash(你实测,第二轮起):DEFAULT→let me 风格;HIGH→We need;MAX→We need → 建议 HIGH 或 MAX,DEFAULT 别用。pro:成功样本均在 MAX,非 MAX 未测 → 建议 MAX。**

| 推理等级 | flash(你实测) | pro |
|---|---|---|
| OFF | 无思考(未测,机制上不可用) | 机制上不可用 |
| DEFAULT | 思考为 let me 风格 | 未实测 |
| HIGH | 思考为 We need 风格 | 未实测 |
| MAX | 思考为 We need 风格 | 成功样本均在 MAX,非 MAX 未验证 |

注:代码对 DEFAULT 的 wire 行为有歧义——prepareCall→resolveCallFor(1247 行)会把未设值补成 high,resolveThinking(26 行)也存在不发 reasoning_effort 参数的分支;实测 DEFAULT≠HIGH,一律以实测为准,机制细节待抓真实 wire 请求确认。

**Flash·warmup 重放**:首轮重放不调用模型,锚定不受推理等级影响;第二轮起建议 HIGH 或 MAX。
**PRO·V4 锚定**:建议 MAX(实证);HIGH/DEFAULT 未测。

⚠️ **换等级 = 新开会话**:推理等级会话开始后不可中途改。

## 三、已装 preset 清单

| preset(菜单名) | 目录 | 状态 |
|---|---|---|
| PRO·V4 锚定 (对标 Minimal 基线 98/99) | `D:\Agents\Deepseek_Harness\home\.agent-presets\dsh-anchored-standard\` | ✅ 已装,菜单名已标注 |
| Flash·warmup 重放 (flash 省钱·零首轮开销) | `D:\Agents\Deepseek_Harness\home\.agent-presets\warmupbetter-replay\` | ✅ 已装 |

### 安装 Flash·warmup 重放(一次性,需在你终端执行)

```powershell
git clone https://github.com/0liveiraaa/myDshPresets.git
cd myDshPresets
# ⚠️ 装前核对:仓库为作者自用、star 少,先 git log -1 看 commit、与作者主页对照(沿用 CDN 旧版事故的教训)
.\install-presets.ps1 -Presets warmupbetter-replay
# 或手动:把 warmupbetter-replay 的 preset 三件套复制到
#   D:\Agents\Deepseek_Harness\home\.agent-presets\dsh-warmupbetter-replay\
```

装好后把该 preset 的 preset.yml 改成与本文档一致的标注(注意:YAML 双引号字符串里不要再用英文双引号,避免引号事故):
```yaml
name: Flash·warmup 重放 (flash 省钱·零首轮开销)
description: 适用于 deepseek-v4-flash(官方 API)。首轮重放预录 COT 不调模型,第二轮起真实模型 + 完整 Standard 工具。Pro 任务请新开会话选 PRO·V4 锚定。模式会话内不可切换。
```

## 四、验证方法(每次装完/怀疑时)

导出 session JSONL,查首轮 `request/header`:

| 检查项 | PRO·V4 锚定 期望 | Flash·warmup 期望 |
|---|---|---|
| tools | `["bash","str_replace_editor"]` | 首轮无模型调用(纯重放) |
| config.maxTokens | 1024(开了双保险时),否则 adapter 默认 | — |
| **config.reasoningEffort** | **max**(实证样本;非 MAX 未验证,见二·五节) | 不影响首轮(重放),第二轮起建议 high 或 max |
| 首轮注入 | 不含 skill-catalog / agent-instructions | 预录 COT |

首轮回复首行:"We need..."/"We should..." → 锚定成功;"Let me..."/"I'll..." → 未锚定,重开会话重试。

⚠️ **rc.6 坑**:本机 DSH = 0.1.0-rc.6,双保险的 1024 cap 可能被 `adapterDefaults.maxTokens` 覆盖(该机制验证环境是 rc.5 source checkout)。若首轮不是 1024,说明锚 2 失效,只剩工具 schema 锚定(rc.6 下仍有效)。

## 五、开场白

每个新会话第一轮粘贴 `会话开场白模板.md` 对应模板,让 agent 知道:当前模式、适用模型、推理等级、不能中途切换、工作区约束(不建 AGENTS.md)。
