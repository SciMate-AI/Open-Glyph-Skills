# 证据型文章和研究报告

这份参考用于“自动 OCR 后写文章”“根据字形和文献写说明”以及“交付一篇可复核的论文草稿”。一般介绍文章可以直接以可靠资料为证，不需要逐字台账。涉及原字形、异体、释读或页内证据的段落，需要保留足以回查的来源。

## 先确定文章类型

- **资料整理** 目标是把页面、原文、字形和出处整理成可查阅的文本。
- **字形研究** 目标是比较原形、变体、部件和字库来源。
- **释读论证** 目标是提出读法、语义和文献论证。
- **普通说明** 只需要可靠资料和引用，不需要为每个字符造字。

文章类型决定需要多少 OCR、DINO 和人工选择。不要为了生成文章而自动完成用户没有要求的严格释读。

## 成文示例

> **样页中的两个“文”**
>
> OpenGlyph 测试页第三行，机器初稿作“甲骨文文古文字”。放大第三字，可以看到上方撇捺相合，下部有数道横画。紧邻的第四字下方是交叉的撇捺，两字写法分明。对照整行，第三字应改作“金”，全行录为“甲骨金文古文字”。〔1〕
>
> 〔1〕测试图 `open-glyph-small.png`，第三行第三、四字。

这段说明只讨论样页的校订。证据表里把注〔1〕关联到该页的 OCR 回执、`#/glyphs/16`、`#/detections/15` 和原图裁片。读者可以按行、字找到原文，整理者也能追溯这次改读。

## 文件结构

复杂研究任务可使用下面的目录。普通短文沿用手边的文件组织即可。

```text
project/
  source/                 原 PDF、图片和下载回执
  ocr/                    result.json、text.txt、版本和警告
  ledger/                 页面、bbox、unit、候选和选择
  glyphs/                 gwz、IDS、GlyphWiki、字体和映射
  article/
    outline.md            论点和章节
    draft.md              文章草稿
    evidence.json         每个关键句的出处
  delivery/
    article.md
    preview/              本地工作台 HTML 或截图
    fonts/
    report.json
```

## 写作顺序

### 1. 先写范围和论点

记录物理页范围、版本、用户要求和暂定论点。把论点分成“页面所见”“作者主张”“模型推断”。模型推断没有出处时不能写成事实。

### 2. 建立证据索引

每条与释读或字形相关的关键证据有 `source_ref`、物理页、region 或 `unit_id`、原文片段、字形身份和状态。普通文献事实使用常规引用即可。推荐使用下面这些状态。

- `observed` 直接从原图或原文看到
- `machine_transcription` OCR 初稿
- `selected_candidate` 已选择字形候选
- `local_revision` 人工改过的文字
- `composed` 由 IDS、模板或部件生成排印形
- `reading_verified` 有人确认释读
- `interpretation` 解释或推断

`composed` 不自动升级为 `reading_verified`。`Unicode` 也不自动升级为原形确认。

### 3. 先写来源再写段落

先把证据索引中的事实整理成笔记，再写文章段落。内部台账用稳定的 `source_ref` 关联页图、裁片和单字。正文使用读者看得懂的书目信息、页码、图版号和脚注，不把哈希和内部单元编号直接放进段落。字形判断应能从文章引用回查来源图、候选图、GlyphWiki 名称或 IDS 结构。没有足够证据时写“未定”，不要用常见字填空。

### 4. 处理特殊字

文章正文可以保留普通 Unicode、`<gw:精确名称>`、`<ids>…</ids>` 或稳定的 `⟦gwz:…⟧`。生成排印字体时让工具负责字体局部 PUA 和映射。不要把 PUA 码位直接写进文章，也不要把 PNG 当成文字。

### 5. 生成和校对

按用户需要选择交付格式。

1. 把要排印的正文另存为 UTF-8 文本或 OCR JSON，再用 `guwenzi-tools typeset article-body.txt --preview --output delivery/preview`。Markdown 源稿保留在 `article.md`，不要把 Markdown 标记误当成正文。
2. 查看所有 `unresolved`、截断警告和特殊字清单。
3. 需要人和 AI 一起改时打开 `guwenzi-tools workbench article-body.txt --workspace proof`，保存草稿版本。
4. 用 `typeset` 导出 HTML、Word，装有 WeasyPrint 和 Pango 时可加 `--pdf`。LaTeX 项目另走 OpenGlyph-LaTeX 流程。
5. 检查引用、字体映射、复制文本和原文哈希。

文章的文字交付状态、字形质量状态和释读确认状态分开写。

## 最终检查

- 关键结论可追溯到书页、图版或原图位置。
- OCR 初稿和人工修订没有混为原文。
- 特殊字没有被繁简转换、Unicode 规范化或常见字替换。
- IDS 只是结构表达，已经明确它是原图证据还是排印建议。
- DINO 相似度没有写成准确率。
- 未识字、截断、空输出、缺框和不同候选都在附录或报告中列出。
- 文章可以脱离模型上下文，依靠文件、字体和来源回查。
