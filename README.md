# 蔡东赟研究报告

独立研究报告合集 — 技术、安全、AI 治理

## 目录结构

每篇报告一个子目录，包含 HTML、Markdown、PDF 三种格式：

```
aisecurity/                          ← 根目录
├── index.html                       ← 首页（所有报告索引，可直接浏览器打开）
├── README.md                        ← 本文件
│
└── ai-data-sovereignty/             ← 报告1：AI 数据主权（子目录名 = 报告英文名）
    ├── whitepaper-v20.html          ← 浏览器直接看
    ├── whitepaper-v20.md            ← Markdown 源文件
    └── whitepaper-v20-zh-v2.pdf     ← 打印版 PDF
```

## 已发布报告

### AI 数据主权：谁在记录你的一切？

> 目录：`ai-data-sovereignty/` · 2026年5月

一条 AI 对话的数据流路径、三种知识提取机制、四类角色的处境与应对、四层防御模型。

- **在线查看**：[whitepaper-v20.html](ai-data-sovereignty/whitepaper-v20.html)
- **Markdown**：[whitepaper-v20.md](ai-data-sovereignty/whitepaper-v20.md)
- **PDF 下载**：[whitepaper-v20-zh-v2.pdf](ai-data-sovereignty/whitepaper-v20-zh-v2.pdf)

## 添加新报告

每篇新报告三步：

1. 在根目录下建一个子目录，用英文小写加连字符命名（如 `new-report-name/`）
2. 放入 `xxx.html` + `xxx.md` + `xxx.pdf` 三个文件
3. 在 `index.html` 中新增一个 `.card`，在 `README.md` 中新增一行

```
aisecurity/
├── ai-data-sovereignty/     ← 第1篇
├── new-report-name/         ← 第2篇
│   ├── index.html
│   ├── report.md
│   └── report.pdf
└── another-study/           ← 第3篇
    ├── ...
```
