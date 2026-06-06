# Markdown to Word Converter

> 一键将 Markdown 文档转换为专业 Word 文档，应用企业级设计系统

[![Python Version](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-3.1.0-orange.svg)](markdown-to-word/SKILL.md)

---

## 🎉 v3.1.0 重大更新

### 新增功能
- ✅ **完整图片支持**：本地/网络/绝对/相对路径，自动居中+图注
- ✅ **超链接支持**：蓝色下划线可点击
- ✅ **代码块支持**：浅灰背景+等宽字体+细边框
- ✅ **嵌套列表**：无序/有序/任务列表，任意层级
- ✅ **引用块**：蓝色左边框+浅灰底色
- ✅ **删除线/行内代码/键盘标记**

### 代码优化
- 🔥 代码行数从 964 精简到 **658 行**（减少 32%）
- 🔥 函数数量从 17 个精简到 **12 个**（减少 29%）
- ✅ **表格文字居中**：表头和数据行全部居中
- ✅ 修复所有 DeprecationWarning

### Bug 修复
- 🐛 **核心 bug**：v2.x 完全不处理图片
- 🐛 路径安全检查过严导致 `../` 路径被拒
- 🐛 H4 字号判断逻辑反了

---

## 核心特性

- **企业级设计系统**：完全应用 minimax-docx 设计系统
- **3 套专业模板**：企业报告 / 学术论文 / 通用文档
- **中文优化**：完美支持中文排版（黑体 + 微软雅黑）
- **表格美化**：自动三线表 + 条纹样式 + 文字居中
- **图片支持**：本地图片、网络图片自动下载、路径智能解析
- **5-10 秒转换**：纯本地 Python 脚本，稳定可靠

---

## 支持的模板

### 企业报告模板 (corporate)

适用场景：商业计划书、投资分析报告、企业白皮书

| 元素 | 字体配置 | 字号 | 颜色 | 间距 |
|------|---------|------|------|------|
| H1 | Calibri Light + 黑体 | 22pt | #1A3A6B 深蓝 | 前 18pt/后 8pt |
| H2 | Calibri Light + 黑体 | 16pt | #1A3A6B 深蓝 | 前 14pt/后 6pt |
| H3 | Calibri Light + 黑体 | 13pt | #1A3A6B 深蓝 | 前 10pt/后 4pt |
| 正文 | Calibri + 微软雅黑 | 11pt | #2D2D2D 深灰 | 后 6pt, 1.25 倍行距 |
| 表格标题 | - | - | #2B579A 蓝底白字 | **居中** |
| 表格数据 | - | - | - | **居中** |
| 表格条纹 | - | - | #E8EEF4 浅蓝 | - |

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
pip install markdown python-docx beautifulsoup4 requests
```

### 使用方法

```bash
# 使用默认企业模板
python scripts/markdown_to_word_pro.py 输入文件.md

# 指定输出文件
python scripts/markdown_to_word_pro.py 输入文件.md -o 输出文件.docx

# 使用学术模板
python scripts/markdown_to_word_pro.py 输入文件.md -t academic
```

---

## 支持的 Markdown 元素

| Markdown | Word 映射 | v3.1.0 状态 |
|---------|----------|:-----------:|
| `# H1` | 一级标题 | ✅ |
| `## H2` | 二级标题 | ✅ |
| `### H3` | 三级标题 | ✅ |
| `#### H4` | 四级标题 | ✅ |
| 正文 | 正文 | ✅ |
| `**粗体**` | 粗体 | ✅ |
| `*斜体*` | 斜体 | ✅ |
| `~~删除线~~` | 删除线 | ✅ |
| `` `行内代码` `` | 浅灰底色行内代码 | ✅ |
| `[链接](url)` | 蓝色下划线超链接 | ✅ |
| `![图片](path)` | 居中图片 + 图注 | ✅ |
| `- 列表` | 无序列表 | ✅ |
| `1. 列表` | 有序列表 | ✅ |
| `- [ ] 任务` | 任务列表 | ✅ |
| 嵌套列表 | 任意层级嵌套 | ✅ |
| `> 引用` | 引用块（左边框） | ✅ |
| `---` | 水平分割线 | ✅ |
| ```` ```代码块``` ```` | 等宽字体代码块 | ✅ |
| `|表格|` | 三线表（居中） | ✅ |
| 脚注 | 简化降级为正文 | ⚠️ |

---

## 与其他工具对比

| 功能 | markdown-to-word | Pandoc | Word 原生导入 |
|------|-----------------|--------|--------------|
| 图片支持 | ✅ 自动居中+图注 | ✅ | 需手动 |
| 超链接 | ✅ 蓝色下划线 | ✅ | 需手动 |
| 代码块样式 | ✅ 灰底+等宽 | ❌ | 需手动 |
| 表格样式 | ✅ 自动居中 | 基础 | 手动设置 |
| 中文支持 | ✅ 完美 | 需配置 | 完美 |
| 转换速度 | 5-10 秒 | 1-3 秒 | 30 分钟 + |
| 学习成本 | 零学习 | 中等 | 高 |
| 代码质量 | 658 行精简版 | - | - |

---

## 项目结构

```
markdown-to-word/
├── README.md                      # 本文档
├── LICENSE                        # MIT 许可证
├── .gitignore                     # Git 忽略规则
├── markdown-to-word/              # 技能主目录
│   ├── SKILL.md                   # 技能说明（v3.1.0）
│   ├── README.md                  # 技能 README
│   ├── scripts/
│   │   └── markdown_to_word_pro.py # 核心脚本（658行）
│   ├── references/
│   │   ├── design_principles.md   # 设计原则
│   │   ├── troubleshooting.md     # 故障排查（v3.1.0）
│   │   └── usage_guide.md         # 使用指南
│   └── assets/
│       └── styles/
│           ├── corporate_styles.xml   # 企业样式
│           ├── academic_styles.xml    # 学术样式
│           ├── default_styles.xml     # 默认样式
│           └── user_default_styles.xml # 用户默认样式
```

---

## 更新日志

### v3.1.0 (2026-06-06) 🔥 代码精简版

**优化**：
- 代码行数：964 → 658（减少 32%）
- 函数数量：17 → 12（减少 29%）
- 配置表驱动替代多层 if-else
- 拆分表格函数提高可读性

**修复**：
- 表格数据行文字居中
- 所有 DeprecationWarning
- XML 元素判断用 `is not None`

### v3.0.0 (2026-06-06) 🔥 重大功能更新

**新增**：
- 完整图片支持（本地/网络/绝对/相对/../前缀）
- 超链接支持（外部链接+锚点）
- 代码块（浅灰背景+等宽字体）
- 嵌套列表（无序/有序/任务）
- 引用块、删除线、水平分割线

**修复**：
- 核心 bug：v2.x 完全不处理图片
- 路径安全检查过严
- H4 字号判断反了

### v2.0.0 (2026-05-20)

- user_default 模板全面重写
- 颜色 fallback 安全修复
- 表格样式修复

### v1.0.0 (2026-04-03)

- 初始版本发布
- 3 套模板（企业/学术/通用）
- 基础 Markdown 元素支持

---

## 许可证

MIT License - 自由使用、修改和分发

---

## 作者

**Claw** - 董事长助理 AI

由 minimax-docx 设计系统提供样式支持