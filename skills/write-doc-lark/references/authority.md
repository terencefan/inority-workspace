# 本地 authority 与漂移校验

authority 是工作区级 `docs/feishu/<doc>/` 下的本地源稿与 manifest。线上文档是发布结果，不是唯一真相源。临时 fetch、diff、导出放 `tmp/feishu/`，不要占用 `docs/`。

脚本真身：

```text
/home/fantengyuan/.claude/skills/write-doc-lark/scripts/
```

文档里出现的 `skills/write-doc-lark/scripts/...` 是相对工作区根的路径。cwd 在子目录时会 `No such file`，一律解析到上述绝对路径再调用。

## 建立基线

```bash
mkdir -p docs/feishu/<doc> tmp/feishu

lark-cli docs +fetch --doc "<URL|token>" --scope full --detail with-ids --as user \
  > tmp/feishu/baseline-online.json

node /home/fantengyuan/.claude/skills/write-doc-lark/scripts/lark_doc_manifest.mjs create \
  --fetch tmp/feishu/baseline-online.json \
  --authority docs/feishu/<doc>/doc.authority.xml \
  --manifest docs/feishu/<doc>/doc.manifest.json \
  --doc-url "<URL>"
```

## 发布前校验

```bash
lark-cli docs +fetch --doc "<URL|token>" --scope full --detail with-ids --as user \
  > tmp/feishu/current-online.json

node /home/fantengyuan/.claude/skills/write-doc-lark/scripts/lark_doc_manifest.mjs verify \
  --fetch tmp/feishu/current-online.json \
  --manifest docs/feishu/<doc>/doc.manifest.json
```

退出非 0 表示在线 revision 或内容 hash 已漂移。先 diff，再问用户合并路径。

## 漂移 diff

```bash
node /home/fantengyuan/.claude/skills/write-doc-lark/scripts/lark_doc_manifest.mjs diff \
  --baseline-fetch tmp/feishu/baseline-online.json \
  --current-fetch tmp/feishu/current-online.json \
  --authority docs/feishu/<doc>/doc.authority.xml \
  --out-dir tmp/feishu/diff
```

产出 `online-baseline-vs-current.diff`、`current-online-vs-authority.diff` 与 `summary.json`。把 diff 作为证据，让用户在互斥路径中选择：

- 保留线上改动并合并本地草稿
- 用本地 authority 覆盖目标区段
- 暂停发布，人工处理

同一任务内不重复询问已经确认的合并路径。只有该选择之后线上再次实质变化时才重新进入。

## 章节检查

```bash
node /home/fantengyuan/.claude/skills/write-doc-lark/scripts/lark_doc_xml_tools.mjs inspect \
  --fetch tmp/feishu/current-online.json \
  --section-heading "<标题>" --next-heading "<下一标题>"

node /home/fantengyuan/.claude/skills/write-doc-lark/scripts/lark_doc_xml_tools.mjs export \
  --fetch tmp/feishu/current-online.json --out tmp/feishu/online.xml
```

`inspect` 用来核对标题列表、`cite`、`whiteboard`、图片、表格等保真对象数量，以及标题是否带人工序号、标题后是否存在空段落。

## 线上章节回同步

用户选择“保留线上人工编辑，并同步回本地 authority”时：

```bash
node /home/fantengyuan/.claude/skills/write-doc-lark/scripts/lark_doc_xml_tools.mjs sync-section \
  --authority docs/feishu/<doc>/doc.authority.xml \
  --section-fetch tmp/feishu/section.json \
  --out docs/feishu/<doc>/doc.authority.xml \
  --section-heading "<标题>" --next-heading "<下一标题>"
```

同步后刷新 manifest 基线，再应用本地草稿。

## 发布前校验器

```bash
python3 /home/fantengyuan/.claude/skills/write-doc-lark/scripts/validate_headings_callout.py \
  docs/feishu/<doc>/doc.authority.xml

python3 /home/fantengyuan/.claude/skills/write-doc-lark/scripts/validate_no_semicolons.py \
  docs/feishu/<doc>/doc.authority.xml
```

两者都必须退出 0，且不能只在最终定稿时跑一次。详见 [../scripts/README.md](../scripts/README.md)。
