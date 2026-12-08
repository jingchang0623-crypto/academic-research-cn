# 参考文献格式怎么写？文内引用、文末条目和 Zotero 设置

先查交稿对象要求的样式，再填文献信息。学位论文看本校或学院的当年模板，期刊稿件看该刊作者指南及稿件类型要求。要同时核对**文内引用**和**文末参考文献表**，也要区分初投、返修和校样阶段。

## 1. 从交稿要求确认四件事

| 要核对什么 | 去哪里看 | 怎么落到稿件上 |
| --- | --- | --- |
| 规范和版本 | 最新学位论文模板、期刊作者指南 | 记录样式全名和年份，例如 GB/T 7714—2025 顺序编码制 |
| 文内标注 | 模板里的正文示例 | 确认是编号还是作者和年份，编号是否上标 |
| 文末列表 | 模板里的各文献类型示例 | 确认排列方式、作者显示规则、期刊名和 DOI 的写法 |
| 适用阶段 | 投稿系统和修改通知 | 初投可用统一格式时先核对元数据，按期刊要求切换正式样式 |

例如，*Journal of Water Process Engineering* 的作者指南允许初投参考文献采用一致的格式，并说明出版格式在校样阶段处理。各刊要求请逐刊核对。 [期刊作者指南](https://www.sciencedirect.com/journal/journal-of-water-process-engineering/publish/guide-for-authors) · [该刊 Zotero 样式和示例](https://github.com/jingchang0623-crypto/academic-research-cn/blob/main/journal-of-water-process-engineering-zotero-citation-style.md)

## 2. 同一篇论文，两种标注方式

以 Edgar F. Codd 1970 年发表的期刊论文为例。下面分别使用 APA 和 GB/T 7714—2025 顺序编码样式从同一条 DOI 元数据生成示例。 [原文 DOI](https://doi.org/10.1145/362384.362685)

**APA 作者—年份制**

- 文内：关系数据模型的早期研究见 Codd (1970)。
- 文末：Codd, E. F. (1970). A relational model of data for large shared data banks. *Communications of the ACM*, *13*(6), 377–387. https://doi.org/10.1145/362384.362685

**GB/T 7714—2025 顺序编码制**

- 文内：关系数据模型的早期研究见文献<sup>[1]</sup>。
- 文末：[1] Codd E F. A relational model of data for large shared data banks[J/OL]. Communications of the ACM，1970，13（6）：377-387. DOI:10.1145/362384.362685.

顺序编码制按正文首次引用顺序编号，再引用同一篇时沿用原编号。作者—年份制要核对同一作者同年多篇文献是否有区分标记，以及文内标记是否和文末一致。 [GB/T 7714 版本选择和其他文献类型示例](gbt-7714.md)

## 3. 先录完整字段，再让样式控制排版

| 文献类型 | 优先核对的字段 | 容易出错的地方 |
| --- | --- | --- |
| 期刊论文 | 作者、文章题名、期刊名、年、卷期、页码或文章号、DOI | 电子文章号被填进期号，或者把在线发表日期和正式卷期混用 |
| 专著 | 作者或编者、书名、版次、出版社、年份、DOI 或 ISBN（如有） | 引用第二版却导入了第一版 |
| 书中章节或会议论文 | 章节或论文作者及题名、所收入的书或论文集、页码、标识符 | 只导入整本书，文末缺少章节作者和页码 |
| 网页 | 作者或机构、页面题名、发布日期或更新日期、链接和需要的访问日期 | 把网站首页当作具体引文页面 |

通过 DOI 导入后要打开出版物页面对照标题和作者，尤其在看到预印本、在线优先版和正式版时。优先核对自己实际读到和引用的版本。

## 4. 用 Zotero 在 Word 里统一调整

1. 在 Zotero 点魔杖按钮，输入 DOI 并回车。打开条目核对类型和字段。
2. 在 Zotero 的「设置 → 引用 → 样式」安装目标样式。在 Word 的 **Zotero → Document Preferences** 为当前文档选择该样式。
3. 通过 **Add/Edit Citation** 插入文内引用，使用 **Add/Edit Bibliography** 生成文末列表。需要页码时，在引文对话框中填定位信息。
4. 发现作者、卷期或页码问题时，先修改 Zotero 条目，再在 Word 点 **Refresh**。复制来的纯文本编号需要替换成引用域，才能随样式更新。 [Zotero 样式设置](https://www.zotero.org/support/preferences/cite) · [Word 插件操作](https://www.zotero.org/support/word_processor_plugin_usage)

提交前抽查首条、末条以及一条多作者文献，再看表格、图注里的引用是否进入文末表。若期刊明确要求提交无引用域版本，在副本中执行 **Unlink Citations**，保留一份仍可更新的工作稿。其他样式可从[按期刊查找 Zotero 引用格式](https://github.com/jingchang0623-crypto/academic-research-cn#按期刊查找-zotero-引用格式)继续核对。
