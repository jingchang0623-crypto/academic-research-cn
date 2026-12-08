# 文献检索式怎么写？布尔检索示例和检索记录模板

把研究问题拆成几个必要概念。同一概念的同义词用 **OR**，不同概念组之间用 **AND**。用括号把同义词圈在一组，按所用数据库的规则给固定词组加引号。先跑一遍，再从结果里检查漏检和噪音。 [IFIS 文献检索指南](https://ifis.libguides.com/chinese-best-practice/search-strategy)

## 1. 从研究问题提取三组词

示例问题是「高校学生用生成式 AI 获得写作反馈后，如何修订论文或课程作业？」先选三组词跑通检索。研究结果和测量指标留到标题摘要或全文筛选时判断，以免漏掉摘要里只写「反馈」的研究。

| 概念组 | 中文词 | 英文词 |
| --- | --- | --- |
| 教育场景 | 高等教育、高校、大学、本科生 | higher education, university, undergraduate |
| 工具 | 生成式人工智能、生成式 AI、ChatGPT | generative AI, ChatGPT, large language models |
| 任务 | 写作反馈、写作评价、作文反馈 | writing feedback, automated writing evaluation, written corrective feedback |

先分别运行各组，看看有无拼写歧义，再组合。只在数据库文档明确支持时使用截词、邻近运算或字段代码。复制到另一库前，先确认引号、括号、字段和筛选器各自的含义。

## 2. 跑一个可以复现的 OpenAlex 查询

```text
("higher education" OR university) AND ("generative AI" OR ChatGPT) AND ("writing feedback" OR "automated writing evaluation")
```

将检索式传入 OpenAlex Works API 的 `search` 参数，再用 `filter` 限定发表日期。本例日期范围是 2023-01-01 至 2025-12-31，只显示前三条题录。需要检索中文文献时，可在中文库另跑中文概念组并单独记录结果。 [打开本次 OpenAlex 查询](https://api.openalex.org/works?search=%28%22higher%20education%22%20OR%20university%29%20AND%20%28%22generative%20AI%22%20OR%20ChatGPT%29%20AND%20%28%22writing%20feedback%22%20OR%20%22automated%20writing%20evaluation%22%29&filter=from_publication_date%3A2023-01-01%2Cto_publication_date%3A2025-12-31&per_page=3&select=display_name%2Cdoi%2Cpublication_year) · [OpenAlex 检索文档](https://help.openalex.org/api/searching/)

2026-12-08 执行时，API 返回 2,449 条候选记录，前三条里包括一项以 ChatGPT 写作评价为题的研究和一篇高等教育生成式 AI 的系统综述。前者值得读摘要，后者可以用来找研究线索。是否纳入还要回到预先设定的人群和研究设计条件。数据库更新时，命中数和排序都可能变动。 [写作评价研究 DOI](https://doi.org/10.1007/s10639-025-13775-3) · [系统综述 DOI](https://doi.org/10.1016/j.caeai.2025.100407)

## 3. 根据漏检和噪音改式

| 看见的问题 | 先尝试怎么改 | 改完查什么 |
| --- | --- | --- |
| 已知的相关论文漏掉了 | 分别跑三组词，看哪组过滤掉这篇，补上题名摘要里的别名 | 已知论文是否重新出现，新出现的题录是否相关 |
| 出现许多生成式 AI 通用教学论文 | 保留反馈词组并检查 AND、OR 括号，必要时缩到可用的标题或摘要字段 | 抽查靠前的结果，同时复查种子文献 |
| 结果集中在 ChatGPT | 补 `"large language model"` 等表达，对新增题录抽样 | 是否补到其他模型研究，检索范围是否被无关论文拉宽 |
| 看到大量中小学研究 | 先在筛选表里记录教育阶段，再评估是否需要加本科生同义词 | 保留摘要没写教育层次、全文中符合条件的研究 |

用相关综述的参考文献补查更早的文章，也可查看关键研究后来被哪些文章引用。把这些线索另记为引文追溯，去重时保留发现渠道。

## 4. 复制这份检索日志

```text
研究问题：
数据库及入口：
检索日期和时区：
库内检索字段：
完整检索式：
筛选条件（年份、语种、文献类型等）：
报告的命中数：        实际导出数：
导出文件名及格式：
已知相关文献是否命中：
修改了什么、为什么：
补充检索（引文追溯、网站等）：
```

跨库操作时每个数据库单独存一份记录。导出后按 DOI、标题和年份核对重复项，保留不同数据库的命中记录。进入全文筛选和写作时，再把纳入理由、研究设计和结果记入证据表。 [文献综述怎么写](README.md)
