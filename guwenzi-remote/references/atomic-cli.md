# 外部 guwenzi-tools CLI

先用 `guwenzi-tools --help` 确认本地命令。以下远端示例要求当前账号有权限，用 `guwenzi-tools tools --server` 确认实际字段。大写参数替换成前一步真实返回的值，输出选新目录。各节可独立使用。

## 整页 Omni OCR

当前部署提供 `omni_read` 时，图片可直接运行：

```sh
guwenzi-tools omni scan.png --mode fast --output work/ocr
# 长任务可加 --detach，完成后用 --resume 继续同一目录
```

`result.json` 的 `glyphs` 是阅读模型逐字提案，`detections` 是独立视觉框。即使数量相同也不能按数组位置配对。`bbox_px` 属于 `coordinate_space` 指定的页图。`agent review` 会保留 `#/glyphs/i`，只为需要核对的单元生成补裁请求。

## 页面和 OCR

本地图片可直接识别。PDF 先取指定物理页，读取 `work/page12/result.json` 的 `page_asset.asset_id` 作为下方的 PAGE_ASSET_ID。不要把整个 PDF 传给 `ocr`。

```sh
guwenzi-tools ocr scan.png --layout lines --output work/image-ocr
guwenzi-tools document open paper.pdf
guwenzi-tools page prepare DOCUMENT_ID 12 --detail regions --output work/page12
guwenzi-tools ocr --asset-id PAGE_ASSET_ID --layout lines --writing-mode vertical-rl \
  --second-options --character-details --output work/ocr
```

## 字框和原图

```sh
guwenzi-tools glyph detect PAGE_ASSET_ID --box LEFT TOP RIGHT BOTTOM --output work/detection
guwenzi-tools crop PAGE_ASSET_ID --box LEFT TOP RIGHT BOTTOM --output work/crop
guwenzi-tools asset CROP_ASSET_ID --output work/original.png
```

`glyph detect` 接受粗略范围，可省略 `--box` 查全图。检查返回的 `candidates[].bbox_px` 和 `asset.asset_id`。已有合适裁片直接复用。`crop` 只用于精确裁切，四个整数使用输入资产的原图像素。若检测输入是行图，框就相对行图。两种框不能直接互换。

## 批量裁切与 DINO 回填

先看 `review.json`，按 `units` 的零基下标选字。示例用 `--unit 16`，可重复指定。原图在手时给第二条命令添加 `--image scan.png`，可直接检查 `local/` 的裁片。只核图就到这里，无需发远端请求。

```sh
guwenzi-tools agent review work/ocr/result.json --output work/review
guwenzi-tools agent review work/ocr/result.json --unit 16 --output work/selected
```

先核对 `units[16].detection` 和整行。Omni 只用配上的 `detections` 裁图，`glyphs[].bbox_px` 只提供定位线索。没有 `crops.json` 时，可能已有裁片，也可能缺框、坐标不明或无需补裁，查看 `review_reasons`。如果裁片服务无法读取 Omni 原页，先按[工具对照](tool-routing.md)核实原图资产。

下面的示例使用新目录。只在需要远端检索且已核实原图时运行。保持原始回执、`--unit` 集合和请求内容一致。

```sh
review_selected_glyphs() {
  set -- work/ocr/result.json --unit 16
  plan=work/selected
  if [ -f "$plan/crops.json" ]; then
    guwenzi-tools batch crop --json "@$plan/crops.json" --output work/crops || return 1
    [ -f work/crops/result.json ] || return 1
    set -- "$@" --crop-results work/crops/result.json
    plan=work/review-cropped
    guwenzi-tools agent review "$@" --output "$plan" || return 1
  fi
  if [ -f "$plan/search.json" ]; then
    guwenzi-tools batch glyph_search --json "@$plan/search.json" --output work/search || return 1
    [ -f work/search/result.json ] || return 1
    guwenzi-tools agent review "$@" --search-results work/search/result.json \
      --output work/review-with-search
  fi
}
review_selected_glyphs
```

核对 `review_crop`、`crop_error`、`search_asset_id` 和 `search_results`。失败项单列，成功项可继续。不要用本地文件名冒充 `asset_id`，也不要删改批次后按旧索引回填。

## 单字检索和组字

只查一个字时可直接用 `glyph search`。先按 `brief.json` 中的 `query.original_image` 和 `candidates[].original_image` 看图，确认匹配后才用同一检索的 `search_id` 和 `candidate_id` 选择。下面是不同任务的示例，按需调用。批量命令要用 `batch glyph_search`，单项命令要用 `glyph search`。

```sh
guwenzi-tools glyph search CROP_ASSET_ID --top-k 8 --output work/single
guwenzi-tools glyph select SEARCH_ID CANDIDATE_ID --output work/selection.json
guwenzi-tools glyph lookup 旣 --mode variants --output work/lookup
guwenzi-tools glyph lookup GLYPH_REF --mode parts --output work/parts
guwenzi-tools glyph compose --glyph GLYPH_REF --output work/whole
guwenzi-tools glyph templates CROP_ASSET_ID --scope all --output work/templates
guwenzi-tools glyph inspect --program @program.json --hint-asset CROP_ASSET_ID --output work/nodes
guwenzi-tools glyph compose --proposal PROPOSAL_ID --hint-asset CROP_ASSET_ID --output work/template-font
guwenzi-tools glyph compose --ids '⿱艹⿰日月' --output work/ids-font
guwenzi-tools glyph register CROP_ASSET_ID --output work/registered.json
guwenzi-tools glyph make-font CROP_ASSET_ID --no-index --output work/original-font
```

`program.json` 来自真实模板候选的 `program`。同一原图使用检查结果给出的 `proposal_id`。未确认码位时省略 `--unicode-codepoint`。若不需要私人检索索引，原形制字时用 `--no-index`。

## 本地可视化校对与调框（`review-ui`）

需要在浏览器里直观核对原页、点击校对字标亮对应检测框（未对齐时虚线显示 OCR 粗定位）、拖动/增删/分类字框、手动绑定字与框、改字并导出本地无损裁片和校订稿时，启动 `review-ui`（纯离线，仅监听 `127.0.0.1`）：

```sh
guwenzi-tools review-ui work/ocr
guwenzi-tools review-ui work/ocr/result.json --image scan.png --workspace work/review-ui --no-browser
```

导出的 `reviewed_result.json` 与 `text.txt` 可直接作为下方排印命令的输入，同时导出按新字框重裁的 `crops/*.png`、`box_manifest.json` 和 `crops.json`。

## 字头考释索引检索（`lexicon`）

查询古文字字头的上古声韵（56 韵部 / 332 声母）、多读记录、历代考释文献、按语及 BibTeX（简繁互通、FTS5 全文检索；需已运行 `guwenzi-tools login`，加 `--plain` 可输出人类可读文本）：

```sh
# 统一检索（字头 + 文献，简繁互通）
guwenzi-tools lexicon search "簠" --plain
guwenzi-tools lexicon search --rhyme "鱼" --initial "PA" --has-refs

# 查看单字详档（支持字头编号、汉字或 IDS）
guwenzi-tools lexicon head "簠" --plain
guwenzi-tools lexicon head "⿱叕貝"
guwenzi-tools lexicon head 802001

# 检索考释文献或查看单篇完整 BibTeX 与被引字头
guwenzi-tools lexicon lit "陈剑" --year-from 2018 --plain
guwenzi-tools lexicon lit 1655328 --plain

# 查看声韵表与索引状态
guwenzi-tools lexicon phonology --rhymes-only --plain
guwenzi-tools lexicon status
```

也可直接以同一 `Authorization: Bearer ogc_…` 凭据调用只读 REST API：`GET /api/lexicon/search/`、`/api/lexicon/heads/`、`/api/lexicon/heads/<id>/`、`/api/lexicon/literature/`、`/api/lexicon/literature/<id>/`、`/api/lexicon/phonology/`、`/api/lexicon/status/`。

## 排印

直接预览 `guwenzi-tools typeset work/ocr/result.json --preview --output work/preview`，或使用[本地工作台](local-workbench.md)。`review.json` 和 `materials.json` 用于回查证据，排印请用正文、原始 OCR 回执或保存后的草稿。
