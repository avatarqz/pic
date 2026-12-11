# OPDS 目录

本站点提供静态 OPDS 目录，涵盖电子书、论文、译文等 **1140** 种条目（PDF / EPUB / Markdown，含中文全文翻译）。

## 端点

| 格式 | 版本 | 目录入口 |
|---|---|---|
| Atom XML | OPDS 1.2 | [catalog.xml](catalog.xml) |
| JSON | OPDS 2.0 | [catalog.json](catalog.json) |

- OPDS **1.2** 规范只定义 Atom XML；JSON 版本对应 **OPDS 2.0**，不是 1.2 的 JSON 变体。
- 两套目录均按分库分页（每页 200 条），入口页为导航订阅，各分库为采集订阅。
- 链接指向站内原始文件（PDF / EPUB / MD）；中文译文作为额外的采集链接。

## 分库

电子书库（根目录）、Articles 论文、水野弘元论文集、梵文与佛学文献、AbhK、Books、khandhaka、vibhasa、smallpdfs、smallepubs、mediumfiles、Anālayo 研究资料库。

## 自建静态目录

生成脚本：`/home/webadmin/codebuddy/generate_opds.py`

```bash
python3 generate_opds.py --base http://192.168.4.32:8081/ --out opds
python3 generate_opds.py --base https://avatarqz.github.io/pic/ --out opds-gh
```

`--base` 用于 OPDS 2.0 JSON 与浏览器打开链接；OPDS 1.2 XML 使用相对链接，因此同一份 XML 在本地与 GitHub Pages 均可用。发布到 GitHub Pages 前请用第二个命令重新生成。
