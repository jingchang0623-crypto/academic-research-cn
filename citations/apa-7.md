# APA 7 参考文献格式怎么写？四种文献的文内引用和文末示例

如果学校或期刊指定 **APA 第 7 版**，先按文献类型核对作者、日期、题名和来源，再检查正文与文末是否对应。英文正文用作者—年份标注，例如 **(Codd, 1970)**。文末列出能让读者找到原文的完整条目。 [APA 作者—年份规则](https://apastyle.apa.org/style-grammar-guidelines/citations/basic-principles/author-date) · [APA 官方参考文献示例](https://apastyle.apa.org/style-grammar-guidelines/references/examples)

## 文内引用怎么写

| 情况 | 括号式 | 叙述式 |
| --- | --- | --- |
| 一位作者 | (Codd, 1970) | Codd (1970) |
| 两位作者，演示姓名 | (Wang & Li, 2024) | Wang and Li (2024) |
| 三位及以上作者 | (James et al., 2021) | James et al. (2021) |
| 机构作者 | (Zotero, 2025) | Zotero (2025) |

直接转引原文时给出页码或其他可用的定位信息。比如在引用某篇文章第 379 页的一段原话时，括号格式是 **(Codd, 1970, p. 379)**。同一作者或同一组作者在同年有多条作品时，核对是否需要标为 2024a、2024b，并同步修改正文和文末。三位及以上作者的通用缩写遇到歧义时，按 APA 的消歧说明处理。 [APA 文内引用规则](https://apastyle.apa.org/style-grammar-guidelines/citations/basic-principles/author-date)

## 四种文献的格式与真实示例

### 1. 期刊论文

依次给出作者、年份、文章题名、期刊名、卷期、页码或文章号，以及可用的 DOI。期刊名和卷号用斜体，期号放在不斜体的圆括号内。文内示例为 **(Codd, 1970)**。

> Codd, E. F. (1970). A relational model of data for large shared data banks. *Communications of the ACM*, *13*(6), 377–387. <https://doi.org/10.1145/362384.362685>

### 2. 专著

给出整本书的作者、年份、书名、适用的版次、出版社及 DOI。书名斜体。文内示例为 **(James et al., 2021)**。

> James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An introduction to statistical learning: With applications in R* (2nd ed.). Springer US. <https://doi.org/10.1007/978-1-0716-1418-1>

### 3. 编著中的章节

条目先列被引用章节的作者和标题，再在 **In** 后列编者、书名、版次和章节页码。正文引用章节作者。文内示例为 **(Mayer, 2014)**。这里引用的是第四版出版物，年份采用出版方给出的章节引用信息。

> Mayer, R. E. (2014). Multimedia instruction. In J. M. Spector, M. D. Merrill, J. Elen, & M. J. Bishop (Eds.), *Handbook of research on educational communications and technology* (4th ed., pp. 385–399). Springer. <https://doi.org/10.1007/978-1-4614-3185-5_31>

### 4. 网站上的网页

记录作者或机构、该页面的发布日期或明确标注的更新日期、网页题名和 URL。网站名称与机构作者相同时省去重复的网站名。找不到日期时用 **n.d.**。文内示例为 **(Zotero, 2025)**。

> Zotero. (2025, January 12). *Installing the Zotero word processor plugins*. <https://www.zotero.org/support/word_processor_plugin_installation>

## 提交前清单

- [ ] 条目按 APA 的排序规则排列，通常先看第一作者姓氏。每一条正文引用都能在文末找到对应项。
- [ ] 文章、书和章节标题按 APA 句首式大小写处理，同时保留专有名称。期刊名沿用期刊的正式写法。
- [ ] 有 DOI 时使用 `https://doi.org/…`。校对卷、期、页码或文章号，核对 DOI 真正指向的是哪一版。
- [ ] 文末使用悬挂缩进，按交稿方要求确认行距和标题。如果指南有专门规定，以交稿方的格式要求为准。

四种示例均用整理后的元数据通过 Pandoc 和 APA CSL 生成，再与作者、日期、版次和来源页对照。实际在 Word 里使用 Zotero 时，从 **Document Preferences** 选 APA 样式，纠正条目字段后按 **Refresh**。 [Zotero Word 插件安装与排错](zotero-word-plugin.md) · [参考文献格式总指南](README.md)
