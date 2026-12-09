# 历史事故与验收细节

本文件保存已经实证过的失败模式。它们不是流程，而是验收时必须主动检查的已知缺陷。

## 整篇 overwrite 静默截断（2026-11-26）

单次 `docs +update --command overwrite` 带多块画板时，dry-run 报 `content len: 63720`、`whiteboards: 8` 全部正常，实际只写入标题加第一章（543 字节），其余丢失，且返回 `result: success`。

判定：

- 发布前必须备份并记录 `revision_id`。
- 单次请求体控制在 20KB XML 以内。
- 发布后回读体量，骤降即视为截断，用 `history-revert` 回滚，不在残骸上修补。
- `success` 只说明请求被接受，不说明内容完整。

## 列表被增量追加而非替换

`block_replace` 一个 `<ul>` 时，新 `<li>` 可能追加到旧列表，而不是替换。表现为「解决方案」从 4 条变 7 条、「参考资料」从 10 条变 17 条，旧条目仍在前面。

判定：回读目标列表，逐条核对数量与顺序。多余项用 `block_delete` 删除。

## block id 在写入后失效

`block_replace`、`block_delete`、`block_move_after` 之后旧 block id 失效。拿旧 id 再操作会返回 `degrade_code=1011 Instruction produced no document changes`，真实原因是 id 对不上，不是内容相同。

判定：每次写入后重新 `docs +fetch --detail with-ids` 取当前 id。排查「无变更」类报错时，先查 id。

## callout emoji 降级

- `⚠️`（U+26A0 + U+FE0F）会被服务端降级成 `💡`，即使底色是红 `rgb(254,241,241)`。
- `❗`（U+2757）能正常存活。
- 不写 `emoji` 会继承被替换块的原值，不会按底色推断。

判定：发布后核对所有红底 callout 的 emoji 是否为 `❗`。

## 新建文档的空壳

`wiki +node-create` 只建空 docx 壳，返回 `ok:true` 与新 node token，正文需要再执行一次 `docs +update`。两步之间中断，线上就是空文档，回读也不报错。

判定：`docs +fetch --scope outline` 的 outline 非空才算已发布。

## 保真对象丢失

线上出现本地没有的 `cite`、`img`、`source`、`whiteboard`、`sheet`、`bitable`、`synced_reference`，通常意味着人工编辑或合并冲突。不能假设是飞书自动格式化。

判定：先生成 diff，再问用户合并路径。不要直接 `block_replace` 覆盖。

## 画板创建降级

`block_replace` 换画板返回 `degrade_code=2106 Whiteboard creation failed` 时，先用原文已有的同款 SVG 复测。若同样失败，是服务端临时故障，等待重试，不要改图。

## 画板 token 漂移

通过 `overwrite` 或 `block_insert_after` 导入含 `<whiteboard token="X">` 的内容会生成新 token。文档可见 token 每次导入都会变。

判定：写入后更新 authority 与 SVG 源到新 token，后续直接写文档可见的 clone token。

## 画板更新与文档 revision

只有画板内容变化时，文档 `revision_id` 会变，但正文内容 hash 不变。manifest 校验要区分这两种变化，不能把画板更新误判为正文漂移。

## 导出 PNG 与真实画板不一致

飞书导出的 PNG 可能把文字渲染成黑色，不能用来判断文字颜色。文字颜色看 `whiteboard +export --output-type raw` 的存储 hex，或直接看 live board。

## 脚本路径

`skills/write-doc-lark/scripts/...` 是相对工作区根的路径。cwd 在 `docs/feishu/<doc>/` 时会 `No such file`。一律解析到 `/home/fantengyuan/.claude/skills/write-doc-lark/scripts/` 再调用。

## 媒体下载

`docs +media-download` 只认 `--token` 与 `--type`，没有 `--doc` 参数。导出的是方形缩略图，不是紧边界图。核对画板真实渲染可以用它，交付图仍用本地 `whiteboard-cli` 生成的紧边界 PNG。
