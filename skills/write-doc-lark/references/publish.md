# 发布与回滚

命令语法以当前 `lark-cli` 为准。发布前先读官方口径：

```bash
lark-cli skills read lark-doc
lark-cli skills read lark-doc/references/lark-doc-update.md
lark-cli docs +update --help
lark-cli docs +fetch --help
```

本文件只补充官方 skill 没覆盖的发布编排与安全顺序。`lark-cli` 1.0.100 起 `docs +update` 支持 `--revision-id` 与 `--dry-run`，二者是漂移门禁的主要手段。

## 发布顺序

1. **备份**：拉一份线上全文，记下 `revision_id` 与内容长度。

   ```bash
   lark-cli docs +fetch --doc "<URL|token>" --scope full --detail with-ids --as user \
     > tmp/feishu/before-publish.json
   ```

2. **钉住基线**：以备份的 `revision_id` 作为 `--revision-id`。服务端会在版本不符时拒绝写入，这是 A1 的运行时保障，不要用默认 `-1` 绕过。

3. **预演**：先加 `--dry-run` 看请求体、块数量与内容长度，确认没有超限或误伤范围。

4. **增量写**：优先 `str_replace`（行内文本）与 `block_replace`（块或同父连续范围）。新增用 `block_insert_after`，删除用 `block_delete`。禁止对已有内容的文档用 `overwrite`。

   ```bash
   lark-cli docs +update --doc "<URL|token>" --command block_replace \
     --block-id "<blk...>" --content @tmp/feishu/patch.xml \
     --revision-id "<baseline>" --as user
   ```

5. **控体量**：单次 `--content` 控制在 20KB XML 以内。超过就拆成多次块操作，正文与画板分开写。

6. **回读验证**：每次写后按影响范围重新 fetch。检查 `result`、`warnings`、`updated_blocks_count`、体量与保真对象。`success` 但 `warnings` 非空，或体量明显小于发布前，按失败处理。

   回读清单（结构项，成本低，先扫一遍）：

   - 表格：每表 `<col` 数量与每行 `<td>` / `<th>` 数量一致。线上读回是 `<col width="307"/>`，`count('<col/>')` 恒为 0，用 `<col\b` 或 `<col width` 匹配。
   - 段落：标记超过 260 字的 `<p>`，`<pre>` 内不算。
   - 结构：空段落数量、标题是否跳级、每章首块是否为 callout、列表 `<li>` 条数是否符合预期。
   - 配色：红底 callout 的 emoji 是否为 `❗`。

   这些只覆盖结构，不能替代 PDF 目检。

7. **失败回滚**：

   ```bash
   lark-cli docs +history-list --doc "<URL|token>"
   lark-cli docs +history-revert --doc "<URL|token>" --history-version-id "<id>"
   lark-cli docs +history-revert-status --doc "<URL|token>" --task-id "<id>"
   ```

## block 操作约束

- 每次写后旧 `block_id` 失效。替换、删除、移动后必须重新 fetch `--detail with-ids`，不得复用旧 id。
- `block_replace` 的范围必须同父、连续、正向，不跨容器。
- 替换列表范围时 `--content` 用 `<li>` 层级；替换段落用 `<p>`。
- `block_replace` 一个 `<ul>` 时，服务端可能把新 `<li>` 追加到旧列表，而不是替换。回读后逐条删除多余项，见 [verified-failures.md](verified-failures.md)。

## 画板写入

- 已有画板必须复用原 board token，不新建空白画板。
- 内容以 SVG 写入时，先用 `whiteboard-cli --to openapi --format json` 转换，再走 `lark-cli whiteboard +update`。
- `--idempotent-token` 同一次逻辑更新只生成一次；重试原样复用，不要重新生成时间戳。
- 需要覆盖整板才加 `--overwrite`；增量追加省略该参数。
- 写入后核对返回的 `revision_id`。只有画板变化时，文档 `revision_id` 会变但内容 hash 不变。

```bash
npx -y @larksuite/whiteboard-cli@^0.2.13 -i diagram.svg --to openapi --format json \
  | lark-cli whiteboard +update --whiteboard-token "<tok>" \
      --source - --input_format raw --overwrite \
      --idempotent-token "<ts>-board-1" --as user
```

## 新建文档

`wiki +node-create` 只建空壳，返回 `ok:true` 不代表有正文。必须再执行一次 `docs +update` 写入内容，然后以 `docs +fetch --scope outline` 的 outline 非空作为发布判据。

## 渲染目检

API 回读查不出代码块换行、列表合并、表格列宽、图与正文间距、长表格换行观感。页面级结论一律走导出：

```bash
lark-cli drive +export --url "<docx-url>" --file-extension pdf \
  --output-dir tmp/feishu/export --overwrite
pdfinfo tmp/feishu/export/*.pdf | grep Pages
pdftoppm -r 110 -png tmp/feishu/export/*.pdf tmp/feishu/export/page
```

逐页看图。headless Chrome 直开飞书文档会跳登录页，不要用截图代替服务端导出。
