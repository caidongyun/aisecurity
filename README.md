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
    ├── index.html                   ← 报告入口页
    ├── 蔡东赟-AI数据主权白皮书-v20.html
    ├── 蔡东赟-AI数据主权白皮书-v20.md
    └── 蔡东赟-AI数据主权白皮书-v20.pdf
```

## 已发布报告

### AI 数据主权：谁在记录你的一切？

> 目录：`ai-data-sovereignty/` · 2026年5月 · 作者：蔡东赟

一条 AI 对话的数据流路径、三种知识提取机制、四类角色的处境与应对、四层防御模型。

- **在线查看**：[AI数据主权白皮书-蔡东赟-v20.html](ai-data-sovereignty/AI数据主权白皮书-蔡东赟-v20.html)
- **Markdown**：[AI数据主权白皮书-蔡东赟-v20.md](ai-data-sovereignty/AI数据主权白皮书-蔡东赟-v20.md)
- **PDF 下载**：[AI数据主权白皮书-蔡东赟-v20.pdf](ai-data-sovereignty/AI数据主权白皮书-蔡东赟-v20.pdf)

## 添加新报告

每篇新报告三步：

1. 在根目录下建一个子目录，用英文小写加连字符命名（如 `new-report-name/`）
2. 放入 `作者名-报告名.html` + `作者名-报告名.md` + `作者名-报告名.pdf` 三个文件
3. 在 `index.html` 中新增一个 `.card`，在 `README.md` 中新增一行

```
aisecurity/
├── ai-data-sovereignty/     ← 第1篇
├── new-report-name/         ← 第2篇
│   ├── 作者名-报告名.html
│   ├── 作者名-报告名.md
│   └── 作者名-报告名.pdf
└── another-study/           ← 第3篇
    ├── ...
```
