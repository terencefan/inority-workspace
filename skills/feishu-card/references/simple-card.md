# 简洁式（默认风格）

单 markdown body 盒。**2026-11-14 用户长期偏好令：发飞书消息都用 interactive 2.0 卡片 = 本风格为默认**（取代 2026-10-22 的富文本默认路由）。

## 配方（schema 2.0）

```json
{
  "schema": "2.0",
  "config": {"update_multi": true, "width_mode": "default", "summary": {"content": "会话列表预览一行"}},
  "header": {
    "title":    {"tag": "plain_text", "content": "标题（无 emoji）"},
    "subtitle": {"tag": "plain_text", "content": "可选一行语境"},
    "template": "blue",
    "icon":     {"tag": "standard_icon", "token": "lark-logo_colorful"},
    "text_tag_list": [{"tag": "text_tag", "text": {"tag": "plain_text", "content": "chip 文字"}, "color": "blue"}]
  },
  "body": {"direction": "vertical", "padding": "12px 12px 16px 12px", "elements": [
    {"tag": "column_set", "flex_mode": "none", "margin": "0px", "columns": [
      {"tag": "column", "width": "weighted", "weight": 1, "background_style": "grey-50",
       "padding": "10px 14px", "elements": [{"tag": "markdown", "content": "<全部内容的单个 markdown>"}]}
    ]}
  ]}
}
```

## 要点（与富文本卡片的差异）

- `width_mode` 用 **`default`**（不是 fill）
- body = **单个 markdown 元素**装全部内容；不放 table/指标卡组件。可裸放，也可整体套 grey-50 单列盒
- 排版词汇全用 markdown：`**字段**` 标签、`---` 分节、`<font color='grey'>` 弱化注记、行内代码、`-`/数字列表、`▸`/`✓`/`✗` 状态符号
- chip 色与 template 同色系（如 blue 卡配 blue chip）
- MD 表格可直接放进 markdown content；markdown 硬坑见 rich-card.md 的硬坑节
