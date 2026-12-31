---
name: guwenzi-read
description: 识别与转录古籍、简帛、碑帖图片或论文 PDF，核对阅读顺序、疑字、异体和照片与打印体的对应关系。用 OpenGlyph Omni 或逐行 OCR、bbox 字框、原图裁片和 DINO 字形检索校勘。
---

# 从原页读到疑字

先看用户要读的范围和手头材料。已有 OCR 回执直接核读，已有单字图直接查形。只要初稿就交原文和缺项。要校勘时才逐字查证。原件、机器初稿与修订稿分别保留。

## 选择识别入口

先看页图，划清正文、注文、页码、图版和阅读顺序。竖排右起通常从右向左、列内自上而下。PDF 有文字层或字体时先复用并对图。扫描页可用 `document_open` 和 `page_prepare` 取得 `page_asset.asset_id`。有真实页图编号时以 `--asset-id` 代替图片路径。

只选当前部署提供的入口。CLI 用 `guwenzi-tools --help` 和 `guwenzi-tools tools --server` 检查。直接 API 看宿主提供的实际工具和字段。

- **整页识别**　`omni_read`（`OpenGlyph-Omni-2`）支持整页 OCR/IDS、独立检测框、上下文对齐头（`alignment`）与去噪图。用 `guwenzi-tools omni scan.png --mode fast --output work/ocr`。按需选 `thorough`。保存 `raw_text.txt`、`text.txt` 和 `result.json`。`glyphs` 是逐字提案，`detections` 是独立检测框，两者即使等长也不能按序号配对。Omni 的 `bbox_px` 可能是小数，交给 `agent review` 生成原图整数裁切请求。去噪图供对读，判断原形时回看原图。
- **逐行识别与第二候选**　部署提供 `text_read` 时可用 `guwenzi-tools ocr scan.png --layout lines --writing-mode vertical-rl --second-options --character-details --output work/ocr`。`characters` 可能已含裁片和检索结果。可用 `--retrieval-threshold 0.7 --top-k 8` 请求对低分或缺分字查形，阈值仅为示例。此接口的 `--layout page` 不提供 IDS 拼写器、第二候选或逐字详情。
- **托管采集**　若宿主管理页面台账、检测框和写回，沿用真实页号、`unit_id`、待办批次与它提供的操作。按工具表使用 `PreparePage`、`RecordReadings` 等，勿把这些名称当 CLI 命令。照片用 `role=photo`，未识保留 `text=null` 和疑点。由宿主管框时记录错框、漏检，不另裁图或绕过宿主。

检查空输出、截断、未闭合标记、乱码、漏行和跳过的区域。空页与截断页单列，评测同时交代有效页数和覆盖率。`complete` 只能说明输出完整性。保留原 Unicode、变体选择符、`<ids>…</ids>` 和 `<gw:…>`。不按常见写法自动换字。

## 先核实字框归属

运行 `guwenzi-tools agent review work/ocr/result.json --output work/review`，查看 `review.json` 的 `warnings`、`units`、`review_reasons` 和 `evidence`。`source_ref` 末尾的 `#/glyphs/i` 或 `#/characters/i` 指向原始机器结果，`i` 从零开始。保留已有的 `line_id` 和 `unit_id`。一个 IDS 或 GlyphWiki 标记可以代表一个字位，不能按标记的字符串长度数框。

- Omni 裁字只用专门检测器的 `detections`。`glyphs[].bbox_px` 只提供定位线索。`agent review` 先按行向、间距和唯一几何锚点提出配对，再用 Omni-2 返回的上下文对齐头（`alignment.reader_to_detection`，置信度阈值 0.7）一对一补齐重叠或漏配字位，结果见 `units[i].detection`（含 `mapping: "unique_anchor" | "line_spatial_order" | "context_alignment"`）。`position_verified: false` 表示仍需对照原页确认无错列、切半或粘连。
- 看不到 `detection`，先查 `unmatched_detection_indices` 和原图。漏检、重复框和有冲突的归属保留未决。需要补检测时，可用 `glyph_detect` 在原页或指定区域找候选。不要按字数均分原图，也不要套用拼图、行图或缩放图上的坐标。
- 逐行 OCR 已有裁片时看 `evidence.asset`，有 `evidence.retrieval` 时复用原候选。只有整页文本时，先按页或行引用，需要时再定位。

## 本地可视化校对与调框（`review-ui`）

当用户需要直观对照原页核字、微调裁框、处理未匹配/重叠字框，或希望人工改几处框和字后再交给 AI 继续检索/排印时，启动本地可视化校对工作台 `guwenzi-tools review-ui`：

```sh
# 直接指向 omni 输出目录（自动发现 result.json、denoised.png 与原图）
guwenzi-tools review-ui work/ocr
# 或显式指定回执与原页图片；AI 协同模式可加 --no-browser 获取本机链接
guwenzi-tools review-ui work/ocr/result.json --image scan.png --workspace work/review-ui --no-browser
```

- **用途**：纯离线在 `127.0.0.1` 打开本机浏览器界面（不上传原件、不自动触发远端 DINO）。点击右侧校对字自动在原页标亮并滚入对应的检测框（未匹配时以虚线显示 OCR 粗定位参考，可一键按粗位置新建框并绑定），支持拖动/缩放/新增/删除字框、修改字框类目、手动改绑字与框、编辑文字与 IDS/GlyphWiki；`guwenzi-tools >= 0.9.1` 首次启动时若缺少 `typeset-v1` 会自动从魔搭/GitHub 下载并校验（也可提前运行 `guwenzi-tools setup-data`），随后用 6 阶段 `han_engine` 实时渲染 `<ids>`、`<gw:>` 与扩展区生僻字，并可一键在「排印字形 / 原始标记」间切换核对。
- **人机协同与产物**：浏览器与 AI 共用工作区内的 `draft.json`（带 `revision` 并发保护与 `history/` 修订记录）；导出后生成 `text.txt`、`reviewed_result.json`（可直接交给 `guwenzi-tools typeset` 或 `workbench` 排印）、更新后的本地裁片 `crops/*.png`、`box_manifest.json` 及远端补裁清单 `crops.json`。详见 `guwenzi-tools agent guide local-workbench --plain`。

## 裁字、检索与校订

有同一原图时，按所选的 OCR 字位在本地核字。`--unit` 可重复，示例中的 `16` 表示第 17 项。

```sh
guwenzi-tools agent review work/ocr/result.json --image scan.png --unit 16 --output work/review-local
```

看 `units[16].local_crop.file` 指向的图片。原图哈希不符，或与回执记录的尺寸、方向冲突时停止。样页 `open-glyph-small.png` 中，第 17 项原读“文”，配到 `detections[15]`，裁片与整行都显示“金”。这个对应只适用于该页，各页以 `detection.source_ref` 为准。

需要 DINO 时，先复用已有的裁片资产。只有需要补裁、有合适的框且原图资产与坐标可用时才会生成 `crops.json`。核对后执行 `batch crop`，再把结果交给 `agent review --crop-results`。有 `search.json` 才提交 `batch glyph_search`。本地 PNG 没有远端资产编号。完整命令见[批量裁切与回填](../guwenzi-remote/references/atomic-cli.md)，也可读 `guwenzi-tools agent guide atomic-cli --plain`。

比较原字和候选的关键部件、位置、连接与残损，再看上下文和同页用例。DINO 分数只决定先看哪张图。确有依据且需绑定时才用同一次检索的 `search_id` 和 `candidate_id` 调 `glyph_select`。IDS 多拆一层可能仍然正确，分别判断构形和读法。分不清就保留原形与分歧。需要核查某字的历代考释意见、上古声韵与书目时，可调用 `guwenzi-tools lexicon head "<字或IDS>" --plain` 或 `guwenzi-tools lexicon search "<关键词>"`（或在网页 `/ocr/` 选中字位后点「查考释文献 ↗」）。

交付修订稿，写明关键改字的出处、原读、改读、依据及未定项。引文交给 `guwenzi-write`，组字与试排见 `guwenzi-compose`。写回已有文档时用 `transcribe`，每个 part 只填一个非空的 `text`、`binding_id`、`glyph_code` 或 `asset_id`。

仅在研发配对模型时读[轻量对齐头说明](references/ocr-bbox-alignment.md)。当前 CLI 的自动配对未经独立标注，不能直接用作训练真值或准确率。
