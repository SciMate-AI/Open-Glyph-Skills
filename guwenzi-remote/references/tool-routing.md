# API、CLI 和本地工具路由

下表使用 `guwenzi.tools.v1` 的名称。有远端任务时，先用 `guwenzi-tools tools --server` 和命令的 `--help` 检查部署支持哪些工具和参数。本地核字和排印不需要连接服务。

## 页面、版面和字框

| 任务 | API 工具 | CLI 方向 | 结果 |
| --- | --- | --- | --- |
| 登记 PDF 或图片 | `document_open` 或 `asset_import` | `document open FILE`，图片可直接用 `omni IMAGE` 或 `ocr IMAGE` | `document_id`、页面数或 OCR 回执里的原始 asset |
| 取一页原图 | `page_prepare` | `page prepare` | 页面图、方向、区域和来源 |
| 分析版面 | `layout_analyze` | `call layout_analyze` | regions、lines、slots 提案 |
| 找字符候选 | `glyph_detect` | `glyph detect` | 全部编号候选、原图 bbox 和 crops |
| 规则切线 | `split_line` | `line split` | 沿显式方向的 slots |
| 保存阅读计划 | `reading_plan` | `call reading_plan` | regions、units、列顺序和配对 |
| 精确裁原图 | `crop` | `crop` | 带来源的原图 crop |

不得自行发明 `document_id`、`asset_id` 或稳定 `unit_id`。`bbox_px` 是输入 `asset_id` 图像的像素坐标，使用半开区间 `[left, top, right, bottom]`。优先复用检测框。若当前工具接受粗略 bbox，可由用户区域或图像观察提出框，再让 `glyph_detect` 返回正式候选。记录输入资产和框来源。托管工作台可以有更严格的检测器边界要求。

`asset_import` 是 API 工具名，当前 CLI 没有单独的 `asset import` 子命令。CLI `upload` 只返回上传凭据，不等于页面准备或 OCR。

`ocr IMAGE` 依次上传图片、调用 `asset_import` 和 `text_read`。`omni IMAGE` 直接把图片交给 Omni 接口。PDF 先用 `document open` 和 `page prepare`，优先复用识别服务能访问的 `page_asset.asset_id`，用 `omni --asset-id` 或 `ocr --asset-id`。

Omni 与裁片服务可能分开授权。只核字时，直接用 `agent review --image` 在本地看图。需要远端裁字时，先核实裁片服务能访问同一页图。仅在确需登记且允许上传时，用 `guwenzi-tools upload scan.png`，将返回的 `input_key` 传给 `guwenzi-tools call asset_import --json '{"input_key":"INPUT_KEY"}'`。确认导入结果的 `sha256` 与原图一致、`asset_id` 与 OCR 的 `source_asset_id` 相同后再裁。若不同，回查原始页图，不能改写回执强行绑定。

## OCR 和文字台账

| 任务 | API 工具 | CLI | 结果或用途 |
| --- | --- | --- | --- |
| 整页 Omni 初稿 | `omni_read`，`mode="fast"` 或 `"thorough"` | `guwenzi-tools omni IMAGE --mode fast --output work/ocr` | `glyphs`、独立 `detections`、去噪图 |
| 逐行初稿 | `text_read`，`layout="lines"`、`character_details=true` | `guwenzi-tools ocr IMAGE --layout lines --character-details --output work/ocr` | 逐行文字、字符详情和定位信息 |
| 整页快速初稿 | `text_read`，`layout="page"` | `guwenzi-tools ocr IMAGE --layout page --output work/ocr` | 页级文字，定位和特殊字字段较少 |
| 写回逐字内容 | `transcribe` | `guwenzi-tools transcribe` | 已核对的文字或字形绑定 |
| 读取回执 | `document_result` | `guwenzi-tools document result DOCUMENT_ID --output work/result.json` | 原始文档回执 |
| 建立本地疑字索引 | 本地读取 OCR 回执 | `guwenzi-tools agent review work/ocr/result.json --output work/review` | `review.json`、按需生成 `crops.json` 和 `search.json` |
| 本地可视化校对与调框 | 本机回环工作台（离线） | `guwenzi-tools review-ui work/ocr --image scan.png` | 浏览器查看原图/去噪图、点字定位框与虚线粗框、调框/改绑/改字，导出 `crops/*.png`、`reviewed_result.json` 和 `text.txt` |

常用的 `text_read` 请求如下。

```json
{
  "asset_id": "工具返回的 asset_id",
  "layout": "lines",
  "writing_mode": "vertical-rl",
  "second_options": true,
  "character_details": true,
  "retrieval_threshold": 0.7,
  "top_k": 8
}
```

`retrieval_threshold` 是未校准的检索触发分数。它不能改变主文。`complete`、截断、空输出和编码异常要进入报告。

`agent review` 在本地读取回执和可选的原图。它会保留 `source_ref`、字符原始位置、`bbox_px` 和裁片资产，并在确有可用裁片时生成 `search.json`。只有这个文件里的资产才送给批量 `glyph_search`，这样 DINO 结果可以按索引接回原始位置。

## 字形检索和组字

| 任务 | API 工具 | CLI |
| --- | --- | --- |
| DINO 字形检索 | `glyph_search` | `glyph search` |
| 绑定候选身份 | `glyph_select` | `glyph select` |
| 查看公共整字和部件 | `glyph_lookup` | `glyph lookup` |
| 图像模板检索 | `glyph_template_search` | `glyph templates` |
| 展开真实节点 | `glyph_template_inspect` | `glyph inspect` |
| 复用或组字 | `glyph_compose` | `glyph compose` |
| 保存未识原形 | `glyph_register` | `glyph register` |
| 可逆清理 | `glyph_clean` | `call glyph_clean` |
| 原图转字体 | `glyph_make_font` | `glyph make-font` |
| 比较最终字体 | `glyph_verify` | `call glyph_verify` |

`glyph_compose` 的五种输入 `glyph`、`ids`、`structure`、`program`、`proposal_id` 互斥。只提交一个。`program` 必须来自模板搜索或 inspect。`structure` 的叶子必须是实际的字形引用。没有确认正式字符时省略 `unicode_codepoint`。

## 本地排印

已有文字可直接在本地预览和导出。

```sh
guwenzi-tools typeset OCR.json --preview --output review
guwenzi-tools workbench OCR.json --workspace proof
guwenzi-tools typeset proof/draft.json --output delivery
```

预览检查 `unresolved`、`warnings`、`glyphs`。正式导出检查源文件哈希、字体映射、Word 文字层和 ZIP 内容。工作台默认只监听 `127.0.0.1`，不向浏览器发送账号凭据。

## 批量和失败恢复

- `crop`、`glyph_search` 和 `glyph_compose` 保留每个输入的索引。Omni 的 `glyphs` 与 `detections` 独立返回，不能按序号配对。单项失败不覆盖其他项。
- `detections` 是裁字的首选框来源。`glyphs[].bbox_px` 只作 OCR 定位证据。当前 `agent review` 用行序、方向和唯一锚点提出保守配对，无法确认时保留未匹配项。
- 长任务使用 `--detach`，状态未知时查 `status` 或已有回执。
- API schema 不含某个字段时不要猜字段名。记录部署差异，改走可用路径。
- 未解决项可以先生成预览。缺字体、映射冲突、损坏文件和路径越界必须停止导出。
- 任何远端请求都保留输入哈希、回执和下载资产哈希。
