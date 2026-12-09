---
name: draw-dot
description: Graphviz DOT 图的样式权威与验收门槛，用于 Markdown 文档内嵌的架构图、流程图、状态机、依赖图、current-vs-target 对比与脑图。用户要求“画 dot 图”“画 graphviz”“补一张流程图/架构图/依赖图/脑图”，或需要在 spec、runbook、README 里放可渲染 DOT 片段时使用。Scope rule（user, 2026-10-22）：TUI 会话内默认用 ASCII 字符图，只有交付物是 Markdown 文档时才用本 skill。
---

# Draw Dot

本 skill 是 Markdown 内嵌 DOT 图的样式权威与验收门槛。它规定“怎样的 DOT 图算合格”，不规定渲染流程；模式与配色从 references 按需加载。

## 边界

- **适用范围**：交付物是 Markdown 文档里的 fenced `dot` / `graphviz` 块，或独立 `.dot` / `.gv` 文件。
- **不适用**：TUI 会话内的即时解释图默认用 ASCII 字符图。
- **内容归调用方**：图必须表达什么，由 `write-doc`、`runbook` 等调用方决定。
- **样式归本 skill**：DOT 布局、节点样式、配色、cluster、dark-mode 适配统一以本文件与 `references/` 为准。

修改既有图时保留其语义结构，除非用户要求改变语义。

## 交付契约

- 默认输出 fenced `dot` 块；用户明确要 raw DOT 时才只给 DOT。
- 周围说明文字保持简短。
- 图必须能通过实际渲染，而不是只通过语法检查。

## 验收门槛

### 机器可判定（全部必须通过）

- **D1 渲染**：`dotctl validate-markdown <path>`（Markdown）或 `dotctl validate-dot <path>`（raw）退出 0。它会对每个 DOT 块执行 `dot -Tsvg` render smoke。
- **D2 规则码**：当前模式下适用的 D 码（D010–D091）全部为 0。核心项：
  - Markdown 内嵌图显式 `bgcolor="transparent"`
  - node 默认属性含 `filled`，box 类含 `rounded`
  - node 与 edge 显式设置 `color`、`fontcolor`、`fillcolor`
  - 透明背景下的 cluster 显式设置 `color` 与 `fontcolor`
- **D3 CJK 字体**：含中日韩文字的图在 `graph`、`node`、`edge` 三处统一 `fontname="sans-serif"`。渲染后的 SVG 不得出现 `font-family="Times,serif"` 或其他非预期回退。
- **D4 字形保真**：box node 给安全最小宽度（通常 ≥ `1.8`），长 CJK 标签逐节点加宽。禁止用 `lengthAdjust="spacingAndGlyphs"` 压缩汉字。
- **D5 环境**：`dot -V` 可用。Graphviz 缺失是验收失败，不是 warning。不得在未渲染时宣称完成。

### 人工判定

- **J1 一图一问**：一张图只回答一个具体问题。节点与边不超过回答该问题所需。
- **J2 方向**：`rankdir` 与内容一致。层级、步骤、树用 `TB`；请求路径、分层系统、current-vs-target 用 `LR`。
- **J3 方向性**：依赖与调用边保持方向；运行时依赖与控制依赖不同时分开表达。
- **J4 语义形状**：一种形状语义贯穿全图。服务 / 系统 / 模块用 box，状态 / 事件用 ellipse，判断用 diamond。
- **J5 配色克制**：3–4 个按角色分组的填充色，不是一节点一色。颜色表达角色，不做装饰。
- **J6 对比度**：节点填充、边框、文字三者显式且可读。light fill 配深色文字，dark fill 配浅色文字，不依赖渲染器默认。
- **J7 无占位**：不输出 `模块A / 模块B` 之类占位节点，除非用户要骨架。
- **J8 分组有效**：只在边界、层级、部署单元或对比确实更清楚时使用 `subgraph cluster_*`。
- **J9 可读性**：标签简短，一节点一概念。标签过长时拆成多个节点，不把节点写成段落。

模式的起点在 [references/patterns.md](references/patterns.md)，配色与布局细节在 [references/style-guide.md](references/style-guide.md)，错误码在 [references/validator-error-codes.yaml](references/validator-error-codes.yaml)。
