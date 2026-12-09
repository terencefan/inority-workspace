---
name: feishu-card
description: 发送飞书卡片，两种风格——默认=interactive 2.0 简洁式（单 markdown 盒，2026-11-14 用户长期偏好令：发飞书消息都用它）；富文本卡片（彩色 header+指标卡/表格）仅点名「富文本/SciLink 式」时用。用户要"发飞书卡片""interactive 2.0"或任何卡片汇报时使用，lark-cli 发送。
---

# 飞书卡片（默认：interactive 2.0 简洁式；点名才用富文本卡片）

**风格路由（2026-11-14 用户长期偏好令，取代 2026-10-22 路由）**：
- **简洁式（interactive 2.0）** = 默认且唯一默认风格：**发飞书消息都用它**——单 markdown body 盒。原「zcf 简洁式」。
- **富文本卡片** = 仅当用户明确点名「富文本」「SciLink 式」时用：彩色 header + 状态 chip + 指标卡/table/grey-50 信息块。原名「SciLink 巡检式」。

完整配方渐进加载（按所用风格读其一）：
- 富文本卡片 → [references/rich-card.md](references/rich-card.md)
- 简洁式 → [references/simple-card.md](references/simple-card.md)（硬坑节 markdown 相关项同样适用）

配方源（历史出处）：富文本卡片=`~/workspace/k8s-workspace/canary/artifacts/scilink-s3-e2e-monitor/monitor.py` 的 `build_card()`，样板群「SciLink 线上服务巡检」（oc_b049d1b53b8d024140bd9193da407303）；简洁式=`~/.local/lib/feishu-cc-channel/lib.sh` 的 `build_card()`。

## 共同红线（两风格都适用）

- **知会/通知类卡片必须 @ 到相关的人**（用户 2026-10-24 令）：发卡前 `im +chat-members-list`（字段 `member_id`）拿 open_id，受影响用户逐个用 `<at id="ou_xxx"></at>` 写进正文；不在群里的人点名请代转达。纯结果汇报（巡检通过、给用户本人 DM）不强制
- 不要 emoji 标题；不要满屏高饱和 header（用户 2026-10-16 评"丑"）
- 内容里 bucket/路径/资源清单一律写**完整 URI**（如 `s3://bucket/prefix/`），不拆 bucket+前缀两列
- markdown 特殊字符 HTML 转义（`<`→`&#60;`）；`content` 内换行用 `\n`

## 发送 / 读回

```bash
lark-cli im +messages-send --chat-id oc_xxx --msg-type interactive --content -   # JSON 走 stdin
# 失败报 230099 时幂等键不消耗，修完可重发
# mget 读回的 content 可能是 <card ...> markdown 渲染形态，不是原始 JSON，别误判卡片类型
```

构造后逐项验收，全部满足才发送：

- `schema` 为 `2.0`，发送返回 `ok`，且 `mget` 能读回同一张卡。
- 标题无 emoji；不使用满屏高饱和 header。
- 知会 / 通知类卡片已 @ 到受影响的人；纯结果汇报不强制。
- 视觉块 2–5 个，焦点唯一；chip 与 template 同色系。
- bucket、路径、资源清单写完整 URI，不拆成两列。
- `mget` 读回的 `content` 可能是 `<card ...>` markdown 渲染形态，不是原始 JSON。不能据此误判卡片类型。
