# 《Genes & Genomics》参考文献格式与 Zotero 设置

在 Zotero 和 Word 中选择 **Genes & Genomics**。以期刊的 ISSN-L `1976-9571` 对照同名或近名结果。本页核验的 CSL 使用作者—年份引文。

## 在 Zotero 和 Word 里设置

1. 打开 Zotero 桌面端的 **设置 → 引用 → 样式**，点击 **获取更多样式**，搜索 `Genes & Genomics` 并安装。也可从下面的 CSL 源文件页下载 `.csl`，回到样式列表点击 **+** 导入。[打开 Zotero 样式目录](<https://www.zotero.org/styles?q=Genes+%26+Genomics>) · [查看 CSL 源文件](<https://github.com/citation-style-language/styles/blob/1b1c4f0b53b95838aeeb568f3cc3922bf60147c4/dependent/genes-and-genomics.csl>)
2. 在 Word 打开 **Zotero → Document Preferences（文档首选项）**，选择同名样式，用 **Add/Edit Citation** 插入引文。已有 Zotero 域的稿件也可在此切换样式。
3. 将光标放在文末，点 **Add/Edit Bibliography** 插入参考文献表。修改文献元数据后回到 Word 点 **Refresh**。[Zotero Word 插件操作说明](<https://www.zotero.org/support/word_processor_plugin_usage>)

## 文内和文末长什么样

下面使用一篇期刊论文、一本书和一篇会议论文演示。同一组文献可用下方 DOI 导入 Zotero 重现。

**文内引文**

> 在讨论数据库设计时引用论文 (Codd 1970)。

> 比较统计建模与交互设计时，也可以在同一处引用两份资料 (Amershi et al. 2019; James et al. 2021)。

**参考文献表**

> Amershi S, Weld D, Vorvoreanu M, et al (2019) [Guidelines for Human-AI Interaction](https://doi.org/10.1145/3290605.3300233). In: Proceedings of the 2019 CHI Conference on Human Factors in Computing Systems. ACM, New York, NY, USA, pp 1–13

> Codd EF (1970) A relational model of data for large shared data banks. Commun ACM 13:377–387. <https://doi.org/10.1145/362384.362685>

> James G, Witten D, Hastie T, Tibshirani R (2021) [An Introduction to Statistical Learning: with Applications in R](https://doi.org/10.1007/978-1-0716-1418-1), 2nd edn. Springer US, New York, NY

## 投稿前核对

要选的刊名带 &。搜索时容易遇到另一本 Journal of Genetics and Genomics。用 ISSN 1976-9571 和完整样式名称确认目标期刊。期刊指南要求文内按作者和年份引用，文末先按作者姓氏排序。此 CSL 的文内示例是作者姓加年份，中间留空格。[期刊作者指南](https://link.springer.com/journal/13258/submission-guidelines)

参考文献内容有误时，先改 Zotero 条目的作者、年份、题名、卷期、页码或 DOI，再回到 Word 刷新。准备交付前，在副本中对照期刊最新要求核对最终版式。

## 示例来源与版本

- 示例 DOI · [期刊论文](https://doi.org/10.1145/362384.362685) · [图书，第 2 版](https://doi.org/10.1007/978-1-0716-1418-1) · [会议论文](https://doi.org/10.1145/3290605.3300233)
- 样例于 2026-12-08 用 Pandoc 3.10.2 和 CSL 样式生成。Zotero 的数据字段、自动缩写和 Word 排版设置会影响最终显示。[Citation Style Language 项目](<https://citationstyles.org/>) · [样式安装原文](<https://www.zotero.org/support/preferences/cite>)
