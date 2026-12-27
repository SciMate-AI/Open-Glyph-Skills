---
name: guwenzi-compose
description: 选择并保存整字、GlyphWiki、IDS、结构树、图像模板或原形字体，把特殊字接入本地排印工作台和可编辑文档。
---

# 组字与排印

先看要保留的形体和现有证据。排印需要一个稳定字形身份，释读仍单独记录。已有标记直接在本地试排。缺少字形时才查整字、DINO 候选或模板。

## 选择表示方式

- **公共整字**　已有明确 Unicode、GlyphWiki 名称、`glyph_ref` 或稳定 `gwz` 时，先 `glyph_lookup`。看实际图和变体，再用返回的真实引用调用 `glyph_compose` 的 `glyph` 字段。
- **图像候选**　只有原图裁片时用 `glyph_search`。比较候选图后，确有匹配才用同一 `search_id` 和 `candidate_id` 调 `glyph_select`。没有合适候选就保留原图并登记，或转模板/IDS/原形字体。
- **模板编辑**　需要增删部件或改比例时用 `glyph_template_search`，再用 `glyph_template_inspect` 展开同一个真实候选的节点和差异图。提交真实 `proposal_id` 或编辑后的 `program`。节点和编辑动作见[模板 JSON](references/template-json.md)。不要编造节点编号，不要把一个字的程序套给另一个字。
- **IDS 或结构树**　结构明确且部件有来源时，用 `glyph_lookup(mode="parts")` 查看叶子，再传 `ids` 或 `structure`。IDS 表达构形方案，不自动证明原图就是该结构。多拆一层也不自动等于识读错误，说明它是原图观察还是排印方案。
- **原形字体**　公共字和模板都不合适、而用户要保留原图时，可用 `glyph_make_font`。无需加入私人检索索引时用 `guwenzi-tools glyph make-font CROP_ASSET_ID --no-index --output work/original-font`。保留原始裁片、清理图、字体、映射和 `gwz` 身份。没有可靠释读时省略 Unicode 码位，不用 PUA 代替永久身份。

每次组字都保存原图资产、来源单元、候选、绑定结果、IDS 或 program、recipe/hash、表示方式和状态。不同形体不能因为 Unicode 相同而覆盖同一记录。把“形体未定”“读法未定”“字体可用”分成三个字段。

## 本地工作台

已有 OCR、校订稿、IDS、GlyphWiki 标记或字体映射时先用[本地工作台](references/local-workbench.md)。它不重新 OCR，也不替代原图核读。普通文章不必建立逐字台账，只在字形或引文影响论点时保留对应证据。

`guwenzi-tools >= 0.9.1` 首次运行 `typeset`、`workbench` 或 `review-ui` 时会自动下载并 SHA-256 校验 `typeset-v1` 本地字库（~85 MB，优先魔搭社区、备源 GitHub Releases）到 `~/.cache/openglyph/typeset-v1`；也可显式执行 `guwenzi-tools setup-data` 预装（不需要登录任何账号）。纯 `<ids>` 6 阶段组字无需 Node.js，仅 `<gw:…>` KAGE 回退需要 Node.js。

```sh
guwenzi-tools setup-data
guwenzi-tools typeset result.json --preview --output work/preview
guwenzi-tools workbench result.json --workspace work/proof
guwenzi-tools typeset work/proof/draft.json --output work/delivery
```

先读预览返回的 `unresolved`、`warnings` 和 `glyphs`。带未决项也可以交预览，但要把未决清单交给用户。正式导出前解决缺字、坏映射和冲突。浏览器和 AI 共用一份草稿时读取当前 `revision`，`PUT` 保存遇到 409 就重读合并。工作台只处理已有文字和字形包，不上传原稿，不调用 OCR 或 DINO。

## 交付

普通文字使用字体文字。导出保留标记原文、编辑草稿、HTML、Word、字体映射、字体包和来源说明。HTML 可以保留竖排，Word 和打印目前采用横排。PDF 需要本机 WeasyPrint/Pango。LaTeX 读[OpenGlyph-LaTeX 排印](references/openglyph-latex.md)。

`delivery_status` 说明文件是否可用，`quality_status` 说明做过哪些图形检查，`reading_verified` 说明是否有人确认释读，`source_equivalence_verified` 说明排印形是否和原图等价。字体生成不等于释读确认。
