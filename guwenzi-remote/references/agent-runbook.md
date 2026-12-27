# 从 PDF 到文章和排印

以“看这份 PDF 第 1 至 3 页，录出竖排原文，选有代表性的异体写一篇说明，附可编辑校样”为例。下面使用外部 CLI，假定已有远端权限，服务支持逐字 OCR。部署也提供 Omni 时，可先取得带 IDS 的整页初稿和独立检测框。只有 API 时按[工具对照](tool-routing.md)取相同材料。只有原文或校订稿时直接从写作或排印开始。

## 1. 先拿到可读原文

先确认物理页和方向。PDF 有可靠文字层、原字体或轮廓时保留它们，对缺字或扫描区再做 OCR。以下示例用于扫描页。

```sh
guwenzi-tools tools --server
guwenzi-tools document prepare paper.pdf --pages 1-3 --output project/source
```

`document prepare` 已经逐页取图。先读第一页，确认正文、夹注和阅读顺序，再处理其余指定页。以下示例使用 POSIX shell。部署支持 Omni 时，可复用它能访问的页图资产，取得带 IDS 的整页初稿和独立检测框。

```sh
read_scan_page() {
  page="$1"
  page_asset=$(python3 -c 'import json,sys; print(json.load(open(sys.argv[1], encoding="utf-8"))["page_asset"]["asset_id"])' "project/source/pages/$page/result.json") || return 1
  guwenzi-tools omni --asset-id "$page_asset" --mode fast --output "project/ocr/$page"
}
read_scan_page p0001
# 核实第一页后继续
read_scan_page p0002
read_scan_page p0003
```

只有单张原图时，直接用 `guwenzi-tools omni page.png --mode fast --output project/ocr/p0001`。需要逐行第二候选或只有 `text_read` 时，将函数内的 `omni` 命令换为以下命令，已有结果请另选输出目录。

```sh
guwenzi-tools ocr --asset-id "$page_asset" --layout lines --writing-mode vertical-rl \
  --second-options --character-details --output "project/ocr/$page"
```

检查回执中的 `result.text` 和 `result.complete`。Omni 另留 `raw_text.txt` 和 `text.txt`，核对 `glyphs` 和 `detections`。逐行回执检查 `lines`、`characters` 和 `skipped_regions`。空输出、截断、乱码和漏识区域单列。保留文件名、物理页与页图 ID 的关系。只需要快速转录就到这里交付。

## 2. 从一个疑字回到原图

```sh
guwenzi-tools agent review project/ocr/p0001/result.json --output project/ledger/p0001
```

查看 `review.json` 的 `warnings` 和 `units`。每项的 `source_ref` 由原始回执哈希与 `#/glyphs/i` 或 `#/characters/i` 组成，`i` 从零开始。保留原有的 `unit_id`、`line_id` 和页号。修订文字后不要用旧偏移去切改稿。

Omni 的 `glyphs[].bbox_px` 只用于定位。裁字看 `units[i].detection.bbox_px` 和 `detection.source_ref`，用独立检测框回查原页，不能按两个数组的下标配对。有原始页图时可直接本地裁字，例如核对第 17 项。

```sh
guwenzi-tools agent review project/ocr/p0001/result.json --unit 16 \
  --image page.png --output project/ledger/p0001-local
```

- `page.png` 必须和该页 OCR 的输入字节一致。若生成 `local_crop`，放大裁片并连同整行一起看。没有合适的独立检测框时保留未决，按[字框和裁切示例](atomic-cli.md)补检测。
- 逐行回执有裁片时，直接用 `guwenzi-tools asset CROP_ASSET_ID --output project/glyphs/original.png` 下载 `evidence.asset.asset_id` 对应的原图。已有 `evidence.retrieval` 就先检查候选。
- 只有整页文本时，按原页和引文位置引用。需要逐字校勘时再补检测或逐行 OCR，不根据字数等分图片。

## 3. 按需要查字

只查一两个字时，可用 `glyph search` 单查裁片资产。索引里有 `crops.json` 时，先按[批量裁切与 DINO 回填](atomic-cli.md)取得原图裁片和 `search.json`，回填时保持相同的 `--unit` 和 `--crop-results`。下面示例仅用于整页索引已直接给出 `search.json` 的情况，保留请求原样。

```sh
if [ -f project/ledger/p0001/search.json ]; then
  guwenzi-tools batch glyph_search --json @project/ledger/p0001/search.json --output project/glyphs/p0001 &&
  guwenzi-tools agent review project/ocr/p0001/result.json \
    --search-results project/glyphs/p0001/result.json --output project/ledger/p0001-searched
fi
```

用 `items[].index` 查请求中的 `asset_ids`，再由 `search_sources` 找到原位置。同一裁片可能对应多个位置。新索引里每个 `search_asset_id` 指向 `search_results` 的一项。失败项保留错误，零候选或看不清就记为未定。按 `brief.json` 的原图路径或 `materials.json` 中的资产查看裁片、候选和上下文。不要用缩略拼图坐标再次裁字。

DINO 候选初始可能只有图和临时编号。先比较关键部件的位置、笔画连接、缺损及同页用例。确实匹配才用同一次检索的一对编号绑定。用选择结果中的公共 `gwz` 编号查询整字，`glyph_ref` 取自查询结果。

```sh
guwenzi-tools glyph select SEARCH_ID CANDIDATE_ID --output project/glyphs/selection.json
guwenzi-tools glyph lookup PUBLIC_GWZ_CODE --mode variants --output project/glyphs/variants
```

## 4. 保存校勘意见，按需要组字

保留原始 OCR。另存选中位置的来源、机器读数、修订、依据、未决项和排印方案。例如“右部下端在原图已残，候选一和二在此处有别，暂保留原形”。每次写入都沿用返回的真实编号。仅在需要保存远端转写、且有真实 `document_id`、页码和 `block_id` 时使用 `transcribe`。

- 已有准确的 `<gw:…>` 或 `<ids>…</ids>` 可直接随文试排。多拆一层 IDS 并不必然改变读法。
- 需要整字、模板或改变部件比例时见[组字指南](../../guwenzi-compose/SKILL.md)。对新生成的形，记录其依据和与原图的差异。
- 需要保持原形且没有可靠候选，可将原图裁片制成字体。将返回的 `⟦gwz:…⟧` 标记写入排印稿，保留对应字体和映射。单独保留释读意见。

## 5. 写出文章，再排正文

按[写作示例](article-writing.md)从证据中选择论点和对照材料。把正文、注释、未决判断写入 `project/article/draft.md`。可用 `article/evidence.json` 保存注号与原页、字图、`source_ref` 的对应。另存含可读注号和注释的 UTF-8 排印稿 `project/article/body.txt`。只要原文校样时直接把下面的输入换成 OCR 回执或校订稿。

```sh
guwenzi-tools typeset project/article/body.txt --writing-mode vertical-rl --preview --output project/preview
guwenzi-tools typeset project/article/body.txt --writing-mode vertical-rl --output project/delivery
```

先看预览 HTML 和 `result.unresolved`、`warnings`、`glyphs`，处理缺字后再导出。若引用现成字体，在预览、工作台和导出时都传入对应 `--font-pack FONT MAP`。要共同修订时，在导出前用[工作台](local-workbench.md)保存修改，再以工作区的 `draft.json` 为最终输入。HTML 保留竖排，Word 和打印横排。

## 恢复中断

- 文档准备使用相同输入、参数、目录和 `--resume`。Omni 用 `guwenzi-tools omni --resume --output project/ocr/p0001`，逐行识别用 `guwenzi-tools ocr --resume --output project/ocr/p0001`。
- 其他已受理的异步任务用 `guwenzi-tools status JOB_ID --wait --output 原目录`。提交结果未知时先核实回执，不重复提交。
- 续写文章时从已保存的引文和草稿开始。更正一处字形后重新检查相关引文、预览和映射，其他页无需重跑。
