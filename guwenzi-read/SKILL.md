---
name: guwenzi-read
description: Read ancient-character papers with separate source, glyph and interpretation evidence; capture printed forms and photo-to-print pairs using the website detector-owned ledger or the available external CLI. Not for ordinary non-palaeographic papers.
---

# 古文字阅读与逐字采集

先遵守 guwenzi-remote 的当前环境契约。网页出现TaskState/PreparePage时走托管采集，**不用布局模型，不让语言模型写bbox或裁字**，不适用外部原子CLI的手工框流程。

## 任务范围与身份

先分清“解读/提取资料”与“介绍或使用排印软件”。用户只问 OpenGlyph-LaTeX 的安装、已有字输入或编译时，转 guwenzi-compose 的 LaTeX 参考；不要改写成 OCR/skills 使用教程。用户要求 LaTeX 源稿时，以 `.tex`、实际字体与映射、可编译项目和 PDF 为目标；可用原生字体或已有字形就复用，不为每个字重跑检索。

需要用户决定时用环境提供的提问工具真正等待。网站可先交付文件供人校读，但没有用户明确确认结束，不由模型回收工作区；修改时接续原台账。

“隶定释文／照原录／打印体／原字形／字形表／逐字对应”及此前错字的复核属于严格采集，不是概括论文。心理预期是研究罕见字、异构与无编码形；不能以普通OCR或语义补全替代。普通概括论证无需为每个字造字或验收。

以用户指定PDF物理页为范围，书内页码另记。缺少配对的一侧时说明，不猜书籍编排或擅自寻找别页释文。原始文字层、图片、作者括注和Agent推断分开保存。原生字体/path有可靠证据就保留，不为了增加工具调用重建原字。

## 网站逐字流程

TaskState → PreparePage（总览＋当前批次）→ 看这一批并立即RecordReadings → NextCandidates接续，直到全部候选初录 → SearchCandidates/glyph_lookup查证 → 结构造字与配对 → ExportCapture交付字体正文。字形比较另作按需质量诊断，不是流程结束前的必过步骤。

不要为“先全面了解”反复翻完所有局部才开始记录。照片侧先保存photo角色、text=null；未知打印体保存null和具体note，不能为了推进伪造文字。当前批次的图和最新工具结果受上下文保护；整理后接着pending_batches写回，不重新取页。原样复制返回unit_id，不能另编u001或只写c1。此处初录不是验收完成，疑字后续必须按证据修订。

坐标、文档/页面ID和逐字台账由程序拥有。模型只对已有unit_id作阅读、角色标注和配对。漏检不补框，错框写note，不能自行用Python或投影另裁。未识text=null保留原图与稳定来源标记，不留一个看不见的空格或偷换熟字。单字候选可能实际是合文、部件或噪声，检测编号不等于字符真值。

每个print/photo/annotation候选都要有角色或明确未定原因；不要只处理看起来容易的字。多个疑字批量查，同字的不同排形不自动合并。同一原图哈希可以复用检索，不重复生成整篇文档。

程序按方向和几何列给出初始字序。vertical-rl为右列先、列内从上到下；不倒置字符串、不旋转原图。混排分段/夹注不能靠全页x排序确定：保留column_id、unit_order与具体疑点，展示分列校样，不冒称顺序已确认。

照片配对使用photo_unit_ids；允许缺项、1:n和残迹。不能按相同y或数量相等直接zip。原图与打印体每行使用真实裁片；长条照片配长串文字不是“一字一图”。

## 检索、打印和验收

罕见、非标准、被纠错或有一点一画差异的形都要看字库实图。搜索没有命中不等于没有Unicode，检查作者明示字名、构形、变体和部件。Unicode编码、原形身份和释读是不同问题，不能用释读字覆盖原排。

需要可输入排印时依 guwenzi-compose 复用整字或造字：默认优先 ASCII 模板 JSON 与 LaTeX 路径，IDS/structure 并行保留；明确指定 IDS 或其它输出格式时按用户选择。已确认字保留正式 Unicode，其他保留 gwz 身份与对应字体/映射。不要把 PNG 称作已完成的字体交付。

需要精校时可比较最终字体的实际渲染，包括普通Unicode和符号。没有比较、差异未解决或检测遗漏只记录为质量情况，不影响任务完成或交付，也不宣称全对。检查器给出具体编号与可选建议，不能为凑覆盖率重复调用或拒绝交付可用结果。

ExportCapture从台账生成字体正文、字体包与独立核对表，不手工重写位置表。CaptureAudit不认证学术释读，也不决定任务能否完成。最终给真实下载链接，质量情况与任务完成状态分开；不得为了等“全部验收通过”而拖延交付。

## 解释写作

解读分别写清页面所见、作者主张与Agent推断。HTML/PDF附相关原图、物理页和证据编号；稀有字保持文本层与字形层双层记录，不做Unicode规范化或繁简转换。文字型PDF优先保留原文，不一律重新OCR；普通论证阅读不必全页逐字验收。外部CLI按guwenzi-remote的独立参考执行，不能把网站未暴露的工具当作可用。


## OpenGlyph-OCR-IDS 识别与排印

需要机器识别初稿时，先检查实时工具中有 `text_read`。外部 CLI 0.7+ 可直接：

```sh
guwenzi-tools ocr input.png --layout lines --second-options --output outputs/ocr
# 竖排加 --writing-mode vertical-rl；整面用 --layout page（无 IDS 拼写器/第二候选）
guwenzi-tools ocr --resume --output outputs/ocr
```

`result.json` 保留完整回执、原图框、逐行文字、备选与模型版本，`text.txt` 是原始标记文本。正文的普通 Unicode、`<gw:精确名称>`、`<ids>嵌套结构</ids>` 必须保留，不输出模型内部 token 编号，不删标签、不做 Unicode 规范化或繁简转换，不将第二候选自动替换正文。`complete=false` 表示未完整识别；机器初稿不等于学术核定。

OpenGlyph-LaTeX 0.3+ 的 `python scripts/openglyph.py ocr outputs/ocr/result.json --remote -o outputs/paper` 会通过当前账号合成所需字形，检查正文字体覆盖，并输出字体、别名、原始文字、`main.tex` 和 `body.tex`。普通正文缺字时按原 Unicode 码位补齐；不支持的精确字形/选择符必须明确报出，不能静默换字。依赖 `guwenzi-tools` 和 `fonttools`，TeX 字体首次未缓存时传 `--text-font` 指定 OTF/TTF。随后真实编译 `main.tex`，检查缺字、嵌入字体和原图差异。PDF 中无编码字的复制内容用 ActualText 保留原 GW/IDS 标记，仍需随附字体与映射。

DeepSeek Harness 使用 `gwz_open(kind=image)` → `gwz_text_read` → `gwz_latex_ocr(source_file=full_json, project_dir=新目录)` → `gwz_latex_compile`；不要求用户手工粘贴每个标记。网站托管沙箱仍按实际暴露工具操作，不能安装 CLI 或绕过既有坐标/台账流程。
