# 外部 guwenzi-tools CLI：证据、造字与排印

仅用于有终端和看图能力的外部 Agent；网站出现 TaskState / PreparePage 时使用托管工具，不安装 CLI 或整库。

## 连接与工具发现

```sh
guwenzi-tools login
guwenzi-tools whoami
guwenzi-tools tools --server
```

登录凭据不进入提示词或成果；使用返回的真实 schema、asset_id、document_id 和下载地址。远端负责检测、DINO 检索和 KAGE，不向每个客户端下载模型/字库。CLI 自身不认识图中文字。

## 指定页面与候选

```sh
guwenzi-tools document open paper.pdf
guwenzi-tools page image DOCUMENT_ID 32 --output work/page
guwenzi-tools glyph detect ASSET_ID --output work/candidates --preview-only
guwenzi-tools glyph search CROP_ASSET_ID --output work/search
guwenzi-tools glyph lookup 旣 --output work/variants
```

用用户指定的物理页；不要遍历别页寻找释文。page image 不机械跑全套版面/切字。源字节、原始分辨率与坐标空间保留；模型视图用灰度。先查看总览，再按候选编号分批看图并保存辨认，所有 contact_sheets 都可接续，不能只看第一张。

单字检测提出字框，不确认字义。来源特有、罕见或有争议的形用 glyph_search 查形、glyph_lookup 查真实字库预览；DINO 相似度不是身份概率。相同 Unicode 不等于同一种原排形体。可登记未识原图得到 gwz 身份，但原图本身不是排印字体。

有可信原生 PDF 字体/path 时优先复用，不为了调用次数重建。实际需要时才调用原子 crop、reading_plan、split_line，参数以实时 schema 为准。用户要求检测器独占坐标时，模型不得自拟 bbox、补框或用投影重裁。几何排序保留方向和分段；vertical-rl 为右列先、列内上到下，不倒置原字串。

## 按结构造字，不写笔画

### 可编辑模板路径（CLI 0.6+，默认优先）

先用 `guwenzi-tools tools --server` 确认 `glyph_template_search`、`glyph_template_inspect` 与 `glyph_compose` 的 program/proposal_id 字段，再按需调用：

```sh
guwenzi-tools glyph templates ASSET_ID --scope all --output work/templates
guwenzi-tools glyph inspect --program @program.json --hint-asset ASSET_ID --output work/nodes
guwenzi-tools glyph compose --program @edited.json --hint-asset ASSET_ID --output work/font
# 若 inspect 的原图绑定候选合适，替代上一条：
guwenzi-tools glyph compose --proposal RETURNED_ID --hint-asset ASSET_ID --output work/font
```

program.json 来自实际候选，节点来自 inspect；scope=component 检索部件/笔画组。高层 JSON 使用 schema/base/edits，可选 modules/select，不写底层 KAGE。原图绑定 proposal 不能跨字复用。细节见 guwenzi-compose 的模板参考。

图像服务可解析 `box="auto"` 或约束拟合，LaTeX 离线编译器只接收已解析整数框。`guwenzi.template-program.v1` 是单字程序，`openglyph.project.v1` 是离线项目容器；不要混用。下载实际 OTF、catalog.tex、project.json 和 LaTeX 包，按用户要求编译或重建。普通 LaTeX 编译不回调远端服务。

### 原有整字／IDS／结构树路径（继续支持）

```sh
guwenzi-tools glyph lookup u65e3-j --mode parts --output work/parts
guwenzi-tools glyph compose --glyph '实际返回的glyph_ref' --output work/reused
guwenzi-tools glyph compose --ids '⿱艹⿰日月' --output work/composed
```

当前接口 glyph/ids/structure/program/proposal_id 五选一；IDS 和结构树没有废弃。能复用的整字不必编辑，简单的上下/左右等结构可走 IDS；用户指定 IDS 时按其要求。程序处理部件依赖与底层 KAGE。原图可用 --hint-asset 绑定；只有确有依据的标准字符才传 --unicode-codepoint，否则用字体局部 PUA 保留形体。批量保留各项成败。

print_font.status=ready 表示字体文件可用。下载 OTF/TTF、mapping 与可复制文本；PNG/SVG 是预览或中间轮廓，不替代最终字体正文。

## 整篇正文排印（0.5.1+）

```sh
guwenzi-tools typeset manuscript.json --output delivery
# 已有 WeasyPrint/Pango 时可增加 --pdf
```

manifest 示例（将引用换成工具实际返回的值）：

```json
{
  "title": "排印正文",
  "sections": [{"heading": "正文", "text_path": "body.txt"}],
  "fonts": [{"font_path": "glyphs.otf", "mapping_path": "glyph-map.json"}]
}
```

正文保留普通 Unicode，缺字写成 `⟦gwz:sha256:实际64位摘要⟧`。文件路径相对 manifest。程序按 gwz 身份把各字体汇成统一 cmap，导出可编辑 DOCX（内嵌 TTF）、HTML（内嵌 OTF）、TXT 和字体/映射 ZIP，避免把多个单字字体的 U+E000 错串在一起。TXT 离开配套字体不能保证缺字显示。

reading.html 是原图证据预览，不是排印正文。主文档用字体文字，原图对照另作附注。缺实际字体、损坏文件、cmap 冲突会明确报错，不降级成图片、空白或猜读；这与可选的字形质量检查不同。

## 机器核对与人工接受分开

glyph_verify / verify-font 是可选质量诊断。未执行、needs_review、blocked 或未达相似度均不阻止排印、交付和任务完成，不触发无限重试或为了“补全回执”重复调用。按用户需要精校时检查真实最终字体，保留来源、码位和差异；不要把新字体自动继承成已核对。

交付完成与字形正确分开记录。可先交付可用结果供人校读；需要用户回答或选形时实际等待，不把口头提问当授权。不能声称未经核对的形已得到学术确认。DINO 不作验收，0.95 不是正确率或发布阈值。

## 状态与安全

transcribe 只保存 Agent 给出的文字/结构引用，不是 OCR。gwz 身份、来源字体码位、PUA、Unicode 和学者释读分层保存；不做 NFC/NFKC、繁简转换或静默替字。batch 保留单项索引；preview-only 只控制下载视图，不删原始资产引用。

长任务可 --detach 后 status JOB_ID --wait 接续。已提交请求状态未知时按回执查，不盲目重发 POST；429 不自动重试。分页、批次是显示窗口，不另设全文字数/时间上限。输出用可读文件名与目录，保留原文和未解决事项，下载链接只使用工具返回值。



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
