# 福嚴慧日講義 Markdown 版

由 `../福嚴慧日講義/` 下 2015 篇 PDF 使用 **OpenDataLoader PDF 2.7.0** 批量转换生成。

## 转换设置

- 模式：本地纯文本模式（Java 引擎，未启用 hybrid/OCR）
- 输出格式：Markdown（`-f markdown`）
- 不抽取图片（`--image-output off`）
- 目录结构与原 PDF 目录一一对应，文件名同名（`.pdf` → `.md`）

## 结果统计

| 状态 | 数量 | 说明 |
|---|---:|---|
| `ok` | 1967 | 正常提取正文 |
| `ok_repaired` | 1 | `講座/導讀班/瑜伽師地論導讀班/第三期/191206_001_瑜伽師地論卷三⼗六.pdf` 原 PDF 对象损坏，先用 PyMuPDF 修复后转换成功 |
| `image_only_stub` | 47 | 图片／图表型 PDF（板書、科判圖、扫描图），纯文本模式无正文可提取，生成占位 md 并附原 PDF 相对链接 |
| **合计** | **2015** | 全部 PDF 均有对应 md 文件 |

- 另有 18 篇板書 PDF 仅含少量嵌入文字，生成的 md 很短（<50 字节），属正常提取结果。
- 47 篇 `image_only_stub` 曾用 OpenDataLoader hybrid（Docling + Tesseract）试跑，因板書为彩色幻灯片／图表，OCR 结果不可用，故未写入正文；如需可改用 MinerU、PaddleOCR 等重新 OCR。

## 索引文件

- `_manifest_md.tsv`：四列 `pdf`（相对原 PDF 目录）、`md`（相对 downloads 目录）、`bytes`、`status`
