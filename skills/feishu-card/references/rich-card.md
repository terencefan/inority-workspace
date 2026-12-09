# 富文本卡片（默认风格）

彩色 header + 状态 chip + 指标卡/table/grey-50 信息块。所有飞书卡默认用它（2026-10-22 用户令）。

## 骨架（schema 2.0）

```json
{
  "schema": "2.0",
  "config": {"update_multi": true, "width_mode": "fill",
             "summary": {"content": "会话列表预览一行字"}},
  "header": {
    "title":    {"tag": "plain_text", "content": "标题（无 emoji）"},
    "subtitle": {"tag": "plain_text", "content": "时间 · 语境一行"},
    "template": "green",
    "icon":     {"tag": "standard_icon", "token": "lark-logo_colorful"},
    "text_tag_list": [{"tag": "text_tag", "text": {"tag": "plain_text", "content": "全部通过"}, "color": "green"}]
  },
  "body": {"direction": "vertical", "padding": "12px 12px 20px 12px", "elements": []}
}
```

## body 四件套（按需取用）

1. **指标卡**（结论/关键数字）：column_set，`background_style: "<status>-50"`，每列 `##` 大数字 + `<font color='grey'>小标签</font>`，`text_align: center`
2. **table**（矩阵/清单/结果）：`data_type:"options"` 列传 `[{text,color}]` 上色；`header_style:{background_style:"grey",bold:true,lines:1}`；`freeze_first_column:true`；`page_size` 控分页
3. **grey-50 信息块**（次要字段对）：column_set bisect，两列 `background_style:"grey-50"`
4. **notation 脚注**：`{"tag":"markdown","text_size":"notation"}` 收尾

## 语义色

green=通过/成功/上线、red=失败/告警、orange=需介入、blue=信息/指令、turquoise=执行/工具、purple=AI、grey/default=系统。
同一画面里的多类卡片**颜色互斥**。
chip 颜色与 header template 同色系；`-50` 后缀 token 可用作块底色。

## 选择卡（AskUserQuestion 桥，v1.4 实证）

orange header「需要选择」+ chip 随状态流转（orange 待选择 → green 已作答：`已作答：X` / default 超时回落 / red 已取消），
全部走 **patch 原地更新**（`+messages-patch`/card update，不在群里追加新卡）：
- 问题：grey-50 块一行；选项：每项一个 blue-50 块 `**N.** label — desc`（N=回复编号）
- 脚注 notation 写清回复约定（线程内回数字/多题 `a,b,c`/文本=自定义/超时回落）
- 交互闭环发**线程内**两条 ack（收到+写入成功），bot 身份 `+messages-reply --message-id <卡id>` 即落线程；
  对**普通用户消息** ack 加 `--reply-in-thread` 在该消息下开线程（v1.5 交互桥配方）；
  轻量状态 ack 可改点表情：`im reactions create --as bot --params '{"message_id":"om_x"}' --data '{"reaction_type":{"emoji_type":"Typing"}}'`
  （v1.6 配方：Typing=收到/DONE=完成/CrossMark=失败；**无 EYES key**，重复点同表情服务器只留一条）
- 卡片线程的回复用 `+threads-messages-list --thread <卡id>` 读（bot 身份可读用户回复）

## 折叠面板（collapsible_panel，2026-10-17 实测）

```json
{"tag": "collapsible_panel", "expanded": false,
 "header": {"title": {"tag": "markdown", "content": "**标题** ×N"}, "vertical_align": "center"},
 "elements": [{"tag": "markdown", "content": "..."}]}
```
- 需飞书 V7.9+；工具卡每组一面板（默认收起，标题带次数/✓/✗/运行中）
- **header 里 `background_style`、`padding`、`icon_expanded_collapsed` 都拒（200621）**；panel 级 `background_style` 也拒——配色走标题 `<font color>`（非法色名降级默认色，不拒卡）；折叠暗示用标题静态 `▸` 前缀
- 面板内容放 fenced code block 时内部**不渲染任何 markdown/font**，状态标记用纯文本符号（✓✗⠋）；代码块天然等宽，适合工具调用明细
- **卡片 patch 会把 `expanded` 重置为 JSON 值**：高频 patch 场景用户手动展开会被打回收起；面板交互有回调（card.action.trigger）可做展开态记忆，未实现

## 硬坑（230099 拒；简洁式 markdown 项同样适用）

- 色块属性只能叫 `background_style`（写 `background_color` 拒）；token 裸写（indigo/green-50…）
- `interactive_container` 组件不支持；`note` 标签不支持
- markdown 可用：粗体/列表/行内代码/代码块/hr/`<font color>`/`##`/MD 表格；链接文本不可着色
- table 列宽必须是**带单位字符串**：`"80px"`~`"600px"` 或 `"auto"`（裸数字逐列拒 230099/200912；窄列 90px、长文本列 auto 最稳）；table `options` 单元格色只用基线实证过的 green/blue/red（turquoise 与 70px 同时在飞被拒，先避用）
- table **禁列级 `options` 属性**（报 230099/200621）：options 列只写 `data_type:"options"`，上色在单元格对象 `{"text":..., "color":...}` 里给（2026-10-24 实证，RCA 卡修复分级表）
- table `rows` 必须是**对象数组**（`[{"col_name":"val",...}]` 按列名键值），**不是数组的数组**——数组形态报 230099/200914 且报错误导（2026-10-21 实证）；纯文本列单元格直接传字符串最稳
- table 列**必须带 `name` 字段**且 rows 按 `name`（非 display_name）键值——列缺 `name` 或 rows 键 display_name 报 230099/200907 `ErrMsg: column idx:N`（2026-11-09 实证·scilink monitor.py 真身对照；改列宽/降级 options 均无效，报错列序号有迷惑性）
- options 单元格必须是**数组包对象** `[{"text":…,"color":…}]`，裸对象形态同上报拒（2026-11-09 实证·scilink 真身 `"result":[{"text":…,"color":…}]`）
- column 级 **`text_align` 拒**（200621 unknown property，2026-11-03 实证）——指标卡想要居中只能靠 markdown 自身；`vertical_align` 可用
- `column_set` 的 **columns 每项必须带 `"tag": "column"`**（2026-11-06 实证：漏写报 200621 no tag specified → path 指向 columns[i]）
- table 列 **`display_name` 必须纯字符串**，plain_text 对象形态拒 200621（2026-11-03 实证）
