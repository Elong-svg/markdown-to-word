# Markdown to Word Converter

> 一键将 Markdown 文档转换为专业 Word 文档，应用企业级设计系统

[![Python Version](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 核心特性

- 企业级设计系统：完全应用 minimax-docx 设计系统
- 3 套专业模板：企业报告 / 学术论文 / 通用文档
- 中文优化：完美支持中文排版（黑体 + 微软雅黑）
- 表格美化：自动三线表 + 条纹样式
- 5-10 秒转换：纯本地 Python 脚本，稳定可靠

---

## 支持的模板

### 企业报告模板 (corporate)

适用场景：商业计划书、投资分析报告、企业白皮书

| 元素 | 字体配置 | 字号 | 颜色 | 间距 |
|------|---------|------|------|------|
| H1 | Calibri Light + 黑体 | 28pt | #1F3864 深蓝 | 前 24pt/后 12pt |
| H2 | Calibri Light + 黑体 | 24pt | #1F3864 深蓝 | 前 18pt/后 6pt |
| H3 | Calibri Light + 黑体 | 18pt | #1F3864 深蓝 | 前 12pt/后 4pt |
| 正文 | Calibri + 微软雅黑 | 11pt | #333333 深灰 | 后 8pt, 1.15 倍行距 |
| 表格标题 | - | - | #2F5496 蓝底白字 | - |
| 表格条纹 | - | - | #D9E2F3 浅蓝 | - |

### 学术论文模板 (academic)

适用场景：学术论文、研究报告、文献综述

| 元素 | 字体配置 | 字号 | 颜色 | 间距 |
|------|---------|------|------|------|
| H1 | Times New Roman + 宋体 | 14pt | 黑色 | 前 24pt/后 12pt（居中） |
| H2 | Times New Roman + 宋体 | 13pt | 黑色 | 前 18pt/后 6pt |
| H3 | Times New Roman + 宋体 | 12pt | 黑色 | 前 12pt/后 4pt |
| 正文 | Times New Roman + 宋体 | 12pt | 黑色 | 双倍行距，首行缩进 0.5 寸 |

---

## 快速开始

### 安装依赖

```bash
pip install markdown python-docx beautifulsoup4
```

### 使用方法

```bash
# 使用默认企业模板
python scripts/markdown_to_word_pro.py 输入文件.md

# 指定输出文件
python scripts/markdown_to_word_pro.py 输入文件.md 输出文件.docx

# 使用学术模板
python scripts/markdown_to_word_pro.py 输入文件.md -t academic
```

---

## 支持的 Markdown 元素

| Markdown | Word 映射 | 样式说明 |
|---------|----------|---------|
| `# H1` | 一级标题 | 28pt，深蓝色，粗体 |
| `## H2` | 二级标题 | 24pt，深蓝色，粗体 |
| `### H3` | 三级标题 | 18pt，深蓝色，粗体 |
| 正文 | 正文 | 11pt，深灰色，1.15 倍行距 |
| `**粗体**` | 粗体 | 保留格式 |
| `*斜体*` | 斜体 | 保留格式 |
| `- 列表` | 无序列表 | 圆点符号，悬挂缩进 |
| `1. 列表` | 有序列表 | 数字编号，悬挂缩进 |
| `\|表格\|` | 三线表 | 蓝色表头，条纹行 |
| `> 引用` | 引用块 | 灰色斜体，左右缩进 |
| `---` | 分页符 | 插入分页符 |

---

## 与其他工具对比

| 功能 | markdown-to-word | Pandoc | Word 原生导入 |
|------|-----------------|--------|--------------|
| 样式质量 | 企业级 | 基础 | 企业级（手动） |
| 中文支持 | 完美 | 需配置 | 完美 |
| 表格样式 | 自动美化 | 基础 | 手动设置 |
| 转换速度 | 5-10 秒 | 1-3 秒 | 30 分钟 + |
| 学习成本 | 零学习 | 中等 | 高 |

---

## 项目结构

```
markdown-to-word/
├── README.md                      # 本文档
├── SKILL.md                       # 技能说明
├── scripts/
│   └── markdown_to_word_pro.py   # 核心转换脚本
├── references/
│   ├── design_principles.md      # 设计原则
│   ├── typography_guide.md       # 字体排版指南
│   └── troubleshooting.md        # 故障排查
└── assets/
    └── styles/
        ├── corporate_styles.xml   # 企业样式
        ├── academic_styles.xml    # 学术样式
        └── default_styles.xml    # 默认样式
```

---

## 技术实现

### 核心技术栈

- `markdown` - Markdown 解析
- `BeautifulSoup` - HTML AST 解析
- `python-docx` - Word 文档生成

### 转换流程

```
Markdown (.md)
    ↓ (markdown 库)
HTML
    ↓ (BeautifulSoup)
AST (抽象语法树)
    ↓ (python-docx)
Word (.docx)
```

---

## 许可证

MIT License - 自由使用、修改和分发

---

## 作者

**Claw** - 董事长助理 AI

由 minimax-docx 设计系统提供样式支持
