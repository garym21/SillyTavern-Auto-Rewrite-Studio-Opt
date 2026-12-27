# SillyTavern Auto-Rewrite Studio（精简优化版）— 交接文档

> 本文件是给下一个接手的 AI 看的完整交接。包含：用户环境、已完成改动、剩余计划、踩过的坑、技术决策、文件结构、测试流程。读完即可接手。

## 1. 这是什么

基于 [jgu75968-boop/SillyTavern-Auto-Rewrite-Studio](https://github.com/jgu75968-boop/SillyTavern-Auto-Rewrite-Studio)（前身 [wujimol/SillyTavern-Auto-Rewrite](https://github.com/wujimol/SillyTavern-Auto-Rewrite)）的精简优化 fork。继承原版全部功能与配置（`rewrite_writer` 命名空间向后兼容）。

- **GitHub 仓库**：`https://github.com/garym21/SillyTavern-Auto-Rewrite-Studio-Opt`（公开）
- **本地工作目录**：`C:\Users\maoyu\Desktop\SillyTavern-Auto-Rewrite-Studio-Opt`（已 git init，remote origin 已连，可 push）
- **源码副本（编辑用）**：`C:\Users\maoyu\AppData\Local\Temp\commandcode\C--Users-maoyu\7e0e75ea-e750-489d-b968-4104b07cc34e\scratchpad\Studio`（从原版 clone，在此编辑后复制到工作目录）
- **版本**：5.4.0（原版 5.3.2）

## 2. 用户环境（关键！）

- **设备**：手机 SillyTavern（Termux/移动端），无法本地调试代码，只能"改→推→用户更新扩展→反馈"
- **模型**：Gemini 4 Neon（2M 上下文，预设回复长度 30000）
- **预设**：弥卡（Mika）文学人格预设 v1.15（**不是 TRANS-AM**——之前误判过一次，详见第 7 节）
- **API**：通过中转站（OpenAI 兼容代理转发 Gemini）
- **酒馆助手**：已装 JS-Slash-Runner，且有"尾部保险"脚本（修复 Gemini 不接受 assistant 结尾的 400 错误）
- **已装 MVU**：JS-Slash-Runner 内置 MVU 模块

## 3. 已完成的改动 ✓

### 3.1 审稿截断根治（阶段 4.5）★核心
**根因**：原版 `aux-api.js` 的 `callViaConnectionProfile` 硬编码 `stream:false` + maxTokens 兜底 4096 + 超时 120s。长修改单十次七八次被中转站掐断或撞上限。
**改了什么**：
- `src/aux-api.js`：`stream:true` + 复用 `readSseStream` + onChunk 进度；兜底 4096→8192；DEFAULT_TIMEOUT_SEC 120→300
- `index.js`：`critic.apiMode` 默认 `same_as_main`（原 `connection_profile`）；`critic.timeoutSec` 默认 400；`critic.maxTokens` 默认 16384；老用户旧默认值自动迁移
- 用户实际走 `same_as_main`（`ctx.generateRaw`），继承主 API 流式 + 3万 max_tokens，30-40秒跑完

### 3.2 重写注入整合（阶段 4.6）
- `src/rewriter-prompt.js`：3 个模板→1 个"重写直出（跳过思维链）"；position 4→2（删 before_main/after_main）
- `rewriterPrompt.enabled` 默认 false = **重写跟随预设思维链**（用户明确要的）
- `stripTrailingPrefill` 默认关，与尾部保险脚本协同（不重复处理）

### 3.3 奶人/高手 + 悬浮球移除（阶段 1、2）
- `src/ui-helpers.js`：`EXPERIENCE_MODES=['pro']`，`normalizeExperienceMode` 恒返 'pro'
- `index.js`：`ui.experienceMode` 强制 'pro'；`ui.showFloatingOrb` 强制 false
- `src/workbench-ui.js`：切换按钮加 `hidden`；悬浮球靠设置 false 隐藏（代码保留但不可见）
- 主入口 = 魔法棒扩展菜单 `injectWandMenuEntry()` + 斜杠命令

### 3.4 标签人话化（阶段 7 部分）
- `TAB_META` + 导航按钮 + `applyExperienceMode` 标签全改：概览/重写模型/版本对比/提示词优化/重写意见/历史与外观
- 审稿通道选项重排（same_as_main 第一+【推荐】）+ 白话说明
- 审稿超时/maxTokens 字段加 `.rw-field-hint` 白话说明
- `workbench.css` 加 `.rw-field-hint` 样式

### 3.5 标签剥离（diff-engine.js）
**重要踩坑**：用户换了预设（TRANS-AM→Mika），标签完全不同。原版 `extractProse` 只剥 `<thinking>/<thought>/<pre>/<UpdateVariable>`。
**已加的内置标签**：think/cot/*_cot/reasoning/analysis/ta_plan/tw_plan/scratchpad/literary_intent/literary_review/observation/observation-guidance/combat_driver/mika_author
**关键正则**：`<observation>` 用 `(?![\w-])` 负向前瞻避免误匹配 `<observation-guidance>`；闭合标签要吃掉 `>`（用 `[^>]*>`）

### 3.6 自定义剥离标签设置项 ★用户可自填
- `src/diff-engine.js`：`setExtraStripTags(tags)` 模块级注册器，`extractProse` 先剥自定义再剥内置
- `index.js`：`proseStripTags` 设置项（字符串，逗号分隔），`settings()` 每次调用同步给 diff-engine
- `src/workbench-ui.js`：审稿卡片里加输入框 `rw_prose_strip_tags`（在 inc_base 开关下、系统提示词 details 上）
- 用户填了标签名后，审稿+版本对比都剥，换预设自己改，不用推代码

### 3.7 updater.js
- `CURRENT_VERSION` 同步 5.4.0
- 三个 GitHub URL 收敛到一个 `REPO_URL` 常量（已指向 garym21 fork）

## 4. 剩余计划（按收益/风险排序）

完整计划在 `C:\Users\maoyu\.commandcode\plans\auto-rewrite-studio-optimization.md`。

### ① 审稿卡片两层重组 + 合并两个审稿弹窗（阶段 4 UI）
- critic 卡片（workbench-ui.js :348-481）所有开关平铺，手机要滚很久。常改的留面上、少改的收进"高级"折叠
- `confirmCritique`(:1311) 与 `openSavedCritiqueDialog`(:1357) 两个重叠弹窗合成 `openCritiqueDialog({mode})`
- 风险中（动事件绑定）

### ② 底部消息栏精简（阶段 3）
- `makeBar()`(:3805) 现在 10 按钮。砍到 重写正文·自动重写·对比·工作台，其余进"⋯更多"
- 风险中（按钮都绑了事件）

### ③ 标签 6→4 合并（阶段 5，风险最高）
- overview+models → "重写"；history 拆到重写标签底部 + 外观齿轮弹窗
- 动 switchTab 调度，盲改易断。建议最后做或"改一点测一点"

### ④ 顶部状态摘要条 + 推荐徽章 + ?悬停（阶段 7 剩余）
- 重写标签顶加"双模型·审稿用X·超时400s·跟随思维链·意见3条"实时摘要
- 推荐选项打【推荐】；术语旁加?悬停
- 风险低

### ⑤ 入口去重（阶段 4 末尾）
- "立即重写"5处→2处，"复用审稿"5处→2处。风险低

### ⑥ defer三开关收进高级区（阶段 6）
- deferMvuExtraAnalysis/deferDatabaseUpdate/deferStoryOracleDiagnose 移到高级折叠，默认关。风险低

## 5. 关键技术决策（别推翻）

### 5.1 为什么是 GitHub 扩展不是酒馆助手脚本
扩展直接 `import * as core from '../../../../script.js'`，依赖 `ctx.swipe.to`、`setExtensionPrompt`、`chatCompletionSettings` 改写、`ConnectionManagerRequestService`、`eventSource`、`saveChat`/`addOneMessage`、`SlashCommandParser` 等十余项 ST 内部接口。酒馆助手脚本是 iframe 沙箱，这些都没有。**核心重写流水线无法移植成酒馆助手脚本。**

### 5.2 generateRaw（same_as_main）vs connection_profile
- same_as_main：零配置、继承主连接流式/代理/回复长度、快。但审稿=重写用同一模型（失去双模型"独立挑刺"意义）
- connection_profile：能换更强审稿模型、独立连接。但要配第二个连接/密钥
- 用户只有一个模型，默认 same_as_main 是对的。想提升审稿质量时切 connection_profile 挂个更强模型

### 5.3 尾部保险脚本的关系
用户装了独立的"Gemini 尾部保险"酒馆助手脚本（全局修 assistant 结尾请求）。本扩展的 `stripTrailingPrefill`（仅重写请求、破坏性删）与它重叠。**默认关 stripTrailingPrefill，由尾部保险脚本全局接管。** 未装脚本的用户开"跳过思维链"主开关联动 strip。

## 6. 文件结构

```
SillyTavern-Auto-Rewrite-Studio-Opt/
├── manifest.json          # 版本 5.4.0，loading_order 225，js=index.js css=style.css
├── index.js               # ★已改：设置默认值、迁移、setExtraStripTags 接入、proseStripTags 设置
├── style.css              # 未改
├── workbench.css          # ★已改：加 .rw-field-hint 样式
├── inplace-rewrite.js     # 未改（同楼 Swipe 核心）
├── model-routing.js       # 未改
├── revisions.js           # 未改
├── mvu-compat.js          # 未改
├── feedback-library.js    # 未改
├── background-scheduler.js# 未改
├── src/
│   ├── workbench-ui.js    # ★已改：标签人话化、切换按钮隐藏、审稿通道重排+hint、自定义剥离标签输入框
│   ├── aux-api.js         # ★已改：stream:true、兜底8192、DEFAULT_TIMEOUT 300、onChunk
│   ├── rewriter-prompt.js # ★已改：3模板→1、position 4→2
│   ├── diff-engine.js     # ★已改：内置剥离标签扩充、setExtraStripTags 接口
│   ├── updater.js         # ★已改：CURRENT_VERSION 5.4.0、REPO_URL 指向 garym21 fork
│   ├── ui-helpers.js      # ★已改：EXPERIENCE_MODES stub
│   ├── critic-engine.js   # 未改（请求构建/上下文汇集不动）
│   ├── ai-analyzer.js     # 未改
│   ├── critic-cache.js    # 未改
│   ├── builtin-prompts.js # 未改
│   ├── preset-routing.js  # 未改
│   ├── rewriter-custom-routing.js # 未改
│   ├── stream-guard.js    # 未改
│   ├── mvu-defer.js       # 未改
│   ├── database-defer.js  # 未改
│   ├── story-oracle-defer.js # 未改
│   └── ui-helpers.js      # ★已改
├── regex/                 # 未改
└── tests/                 # 未改
```

## 7. 踩过的坑（别重蹈）

1. **预设误判**：最开始用户丢的 TRANS-AM 预设，一路默认用户在用 TRANS-AM。实际用户中途换了弥卡 Mika v1.15 预设。标签完全不同（TRANS-AM: cot/ta_plan；Mika: observation/combat_driver/literary_intent）。**教训：标签剥离要按用户实际输出的标签补，别从预设提示词猜。现在有"自定义剥离标签"设置项，让用户自己填。**

2. **`<observation>` 正则误匹配 `<observation-guidance>`**：`<observation\b>` 的 `\b` 在连字符处也匹配，会吃掉 guidance 的开标签但找不到闭合。解法：用 `(?![\w-])` 负向前瞻 + 先剥 guidance 再剥 observation。闭合标签要 `[^>]*>` 吃掉 `>`，否则留孤立 `>`。

3. **PowerShell `Set-Content -Encoding utf8` 在 PS 5.1 写 UTF-8 BOM 会把中文搞乱**，导致 node --check 误报语法错。校验时用 `Copy-Item`（字节保留）+ `node --check`，别用 Set-Content 中转。

4. **git push 偶发 DNS "Could not resolve host: github.com"**：本环境网络波动。重试 1-2 次通常成功。已加 `for` 重试逻辑。

5. **Copy-Item -Recurse 会把源目录的 .git 一起复制过去**，覆盖目标仓库的 .git。解法：`Get-ChildItem | Where-Object Name -ne '.git' | Copy-Item`。

6. **edit_file 的 old_string 如果末尾有空行，匹配会出问题**，导致两个语句挤到一行。注意 old_string 精确匹配。

## 8. 工作流程（改→推→测循环）

```
# 1. 编辑源码副本
# 路径：scratchpad\Studio\...（在此改）

# 2. 语法校验（字节保留方式）
$sp='...scratchpad\Studio'
$tmp="$env:TEMP\_chk.mjs"
Copy-Item "$sp\src\xxx.js" $tmp -Force
node --check $tmp

# 3. 复制到工作目录
$dst='C:\Users\maoyu\Desktop\SillyTavern-Auto-Rewrite-Studio-Opt'
Copy-Item "$sp\src\xxx.js" "$dst\src\xxx.js" -Force

# 4. 提交推送
Set-Location $dst
git add -A
git commit -m "描述" -m "Co-authored-by: CommandCodeBot <noreply@commandcode.ai>"
git push   # DNS 偶发失败就重试

# 5. 用户在手机酒馆：扩展管理→更新→刷新→测试→反馈
```

## 9. 用户确认过的决策

| 项 | 决定 |
|---|---|
| 审稿默认通道 | `same_as_main`（零配置） |
| 审稿超时 | 400s |
| 审稿 maxTokens | 16384 |
| 底部栏 | 精简到 4 按钮+更多菜单（未做） |
| 标签 | 合并到 4 个（未做） |
| 重写思维链 | 默认跟随（跳过思维链关） |
| 自定义剥离标签 | 已做成设置项，用户自己填 |
| 尾部保险 | 靠用户装的独立脚本，本扩展不重复 |

## 10. 待验证 / 已知限制

- 手机无法本地实测，所有改动靠用户反馈验证
- `callViaConnectionProfile` 的 `stream:true` 依赖 `ConnectionManagerRequestService.sendRequest` 是否支持流式返回 Response；不支持则该路径退化为非流式+高兜底。用户走 same_as_main 不受影响
- 审稿实时进度（onChunk）：same_as_main 路径只能显示"进行中"（generateRaw 不暴露增量）
- 标签剥离是预设相关的：内置覆盖了 TRANS-AM + Mika 的标签；换其他预设可能要补（用户可用"自定义剥离标签"框自己填）

## 许可
继承原项目 AGPL-3.0，见 LICENSE。感谢原作者 jgu75968-boop 与 wujimol。
