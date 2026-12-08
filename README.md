# 高校教师科研工具箱

面向高校教师和课题组的学术科研指南（Academic Research Guides）。围绕文献检索与综述、论文引用与写作、选刊与投稿、同行评审及返修整理可查证的操作资料。

## 中文科研指南

| 栏目 | 主指南 | 操作示例与清单 |
| --- | --- | --- |
| 文献检索与综述 | [文献综述怎么写](literature-review/README.md) | [文献检索式怎么写](literature-review/search-strategy.md) |
| 引用与论文写作 | [参考文献格式怎么写](citations/README.md) | [GB/T 7714—2025 参考文献格式](citations/gbt-7714.md) |
| 选刊、投稿与出版 | [期刊投稿流程](journal-submission/README.md) | [期刊投稿需要准备什么](journal-submission/checklist.md) |

### 范例、模板与操作

| 栏目 | 实例与操作 |
| --- | --- |
| 文献检索与综述 | [文献综述范例](literature-review/examples.md) · [系统综述与 PRISMA 流程图](literature-review/systematic-review.md) |
| 引用与论文写作 | [Zotero Word 插件安装与排错](citations/zotero-word-plugin.md) · [APA 7 参考文献格式](citations/apa-7.md) |
| 选刊、投稿与出版 | [英文投稿信模板](journal-submission/cover-letter.md) · [期刊版面费与 APC 查询](journal-submission/check-publication-fees.md) |

另有五份 [Zotero 期刊参考文献格式指南](#按期刊查找-zotero-引用格式)，包含本刊的样式名、Word 设置、文内与文末示例及作者指南。

## 文献检索与综述（Literature Review）

1. **把问题写小。** 先写明要比较的对象、场景和结果。把这些概念拆成几组检索词，为每组补英文别名和常用缩写。
2. **保存检索记录。** 每个数据库留下完整检索式、执行日期、字段、筛选条件和命中数。下一轮补检时可以复用这些条件。
3. **去重和筛选。** 将记录导入文献库，合并重复条目，先按标题和摘要筛出待阅读全文的文献。保留逐条筛选理由。
4. **按问题写综述。** 在证据表里记录研究设计、样本、主要发现与局限。按问题归纳共识、分歧和证据不足的地方，再用对应论文支撑这些判断。

## Zotero 参考文献格式怎么改

1. **安装样式。** 打开 Zotero 桌面端的「设置 → 引用 → 样式」，点击「获取更多样式」，按期刊全名搜索。手里已有 `.csl` 文件时，也可以点样式列表的 **+** 导入。
2. **切换当前文档。** 在 Word 的 **Zotero → Document Preferences** 选择目标期刊样式。已有 Zotero 引文域和参考文献表会随文档样式更新。
3. **核对内容。** 先修正 Zotero 条目的作者、年份、卷期、页码或 DOI，再在 Word 中点 **Refresh**。投稿要求以期刊当前的作者指南为准。 [Zotero 样式设置](https://www.zotero.org/support/preferences/cite) · [Word 插件说明](https://www.zotero.org/support/word_processor_plugin_usage)

## 按期刊查找 Zotero 引用格式

| 期刊 | ISSN-L | 核对重点 |
| --- | --- | --- |
| [Journal of Business Ethics](journal-of-business-ethics-zotero-citation-style.md) | 0167-4544 | 作者—年份，含 DOI 与长作者列表处理 |
| [Genes & Genomics](genes-and-genomics-zotero-citation-style.md) | 1976-9571 | 作者—年份，区分相近刊名 |
| [Research Involvement and Engagement](research-involvement-and-engagement-zotero-citation-style.md) | 2056-7529 | 方括号编号，示例含起止页码缩写 |
| [Frontiers in Environmental Science](frontiers-in-environmental-science-zotero-citation-style.md) | 2296-665X | 作者—年份，区分 Frontiers 的两类引用格式 |
| [Journal of Water Process Engineering](journal-of-water-process-engineering-zotero-citation-style.md) | 2214-7144 | 方括号编号，区分初投和校样规范 |

## 如何复现示例

1. 在 Zotero 的「设置 → 引用 → 样式」搜索指南列出的期刊样式。
2. 按指南中列出的 DOI 导入示例文献，在 Word 插入引文并生成参考文献表。
3. 提交前打开本刊作者指南，核对当前稿件类型和投稿阶段的要求。

示例使用真实出版物的 DOI 元数据，由 [Citation Style Language](https://citationstyles.org/) 样式和 Pandoc 生成。样式安装和 Word 操作可参阅 [Zotero 官方文档](https://www.zotero.org/support/word_processor_plugin_usage)。

## 选刊与投稿（Journal Finder）

准备候选期刊时，逐刊对照官网的研究范围、最近发表的同类稿件和可投稿的稿件类型。再查当前的材料清单、稿件提交入口、开放获取政策和费用适用条件。把这些信息和核对日期记在一起。尤其在改投时，先核对期刊是否允许初稿采用一致的通用参考文献格式，再决定何时切换样式。

## 仓库范围

- **文献检索与综述** · 数据库检索、去重、文献筛选与综合。
- **引用与论文写作** · Zotero、EndNote、Mendeley 和 LaTeX/BibTeX 的引用任务。
- **选刊、投稿与出版** · 期刊选择、投稿准备、稿件类型和费用核对。
- **同行评审与返修** · 审稿意见梳理、逐条回应和修订核对。

由知研工具志整理。
