# agent-interview

小林面试笔记的**精简背诵版**：每题压成 1 分钟口述稿 + 骨架 + 追问速查，不堆原文。

线上仓库：https://github.com/just-coderJ/agent-interview.git

## 使用方式

- 只背「口述版」，面试前扫「一句话骨架」；
- 「追问速查」不用背，理解后用来接面试官的追问；
- 每题附原文链接，需要展开时回查。

## 收录标准

**收哪些**：高频题 ∪ 自己被问挂过 / 答不溜的题，不追求收全。

**是否单独成篇（增量校验）**：

1. 是否提供一条**新的口述主线**？
2. 是否包含**能被连续追问两轮的新知识点**？

- 两条都不满足 → 不新开文件，把增量并入已有题目的「骨架」或「追问速查」，并在原题来源处列为延伸阅读；
- 满足其一 → 新开一页，仍按「口述稿 + 骨架 + 追问速查 + 常见踩坑」写，不复制原文段落。

**组织方式**：题目扁平编号 + 索引表打标签，不预先按分类建目录；某个标签攒到 7～8 题再按实际分布拆子目录。

## 题目索引

| # | 题目 | 标签 | 参考原文（小林面试笔记） |
| --- | --- | --- | --- |
| 01 | [什么是 RAG？完整工作流程](questions/01-what-is-rag.md) | RAG、工程选型 | [1. 什么是 RAG？](https://xiaolinnote.com/ai/rag/1_whatisrag.html)<br>[2. RAG 主要解决什么问题？](https://xiaolinnote.com/ai/rag/2_rag_problems.html)<br>[3. RAG vs 微调](https://xiaolinnote.com/ai/rag/3_rag_vs_finetune.html)（后两篇增量已合并） |
| 02 | [RAG 文档怎么存？Chunking 策略](questions/02-chunking.md) | RAG | [4. RAG 中的文档是怎么存的？](https://xiaolinnote.com/ai/rag/4_chunking.html) |
| 03 | [怎么规避语义被切割掉的问题？](questions/03-semantic-cuts.md) | RAG | [5. 怎么规避语义被切割掉的问题？](https://xiaolinnote.com/ai/rag/5_semantic_cuts.html) |
| 04 | [Embedding 是什么？怎么选、怎么评估？](questions/04-embedding-selection.md) | RAG、Embedding | [6. 在 RAG 中 Embedding 究竟是什么？如何选择和评估一个 Embedding 模型？](https://xiaolinnote.com/ai/rag/6_embedding.html) |
| 05 | [Embedding 算法有哪几代演进？](questions/05-embedding-algos.md) | RAG、Embedding | [7. Embedding 有哪几种算法你了解过吗？](https://xiaolinnote.com/ai/rag/7_embedding_algos.html) |
| 06 | [什么是向量数据库？怎么做对比选型？](questions/06-vector-db.md) | RAG、向量数据库 | [8. 什么是向量数据库？有没有做过向量数据库的对比选型？](https://xiaolinnote.com/ai/rag/8_vectordb.html) |
| 07 | [向量数据库实战：数据量级、性能指标与瓶颈排查](questions/07-vectordb-practice.md) | RAG、向量数据库、性能 | [9. 讲讲你用的向量数据库？数据量级是多大？性能如何？遇到过性能瓶颈吗？](https://xiaolinnote.com/ai/rag/9_vectordb_practice.html) |
| 08 | [用户提问后，RAG 在线链路怎么走？](questions/08-online-workflow.md) | RAG、在线流程 | [10. 你使用 RAG 给大模型一个输入，系统是怎样的工作流程？](https://xiaolinnote.com/ai/rag/10_online_workflow.html) |
| 09 | [向量检索和关键词检索的区别？](questions/09-retrieval-types.md) | RAG、检索 | [11. 向量检索和关键词检索的区别？](https://xiaolinnote.com/ai/rag/11_retrieval_types.html) |
| 10 | [如何润色用户的 Query？](questions/10-query-rewrite.md) | RAG、查询优化 | [12. 如何润色用户的 Query（Query Rewrite）？](https://xiaolinnote.com/ai/rag/12_query_rewrite.html) |
| 11 | [什么是多路召回？具体怎么做？](questions/11-multi-retrieval.md) | RAG、检索 | [13. 什么是多路召回？具体怎么做？](https://xiaolinnote.com/ai/rag/13_multi_retrieval.html) |
| 12 | [RAG 检索优化策略有哪些？](questions/12-retrieval-optimization.md) | RAG、检索 | [14. RAG 检索优化策略有哪些？](https://xiaolinnote.com/ai/rag/14_retrieval_opt.html) |
| 13 | [了解哪些更复杂的 RAG 范式？](questions/13-advanced-paradigms.md) | RAG、范式 | [15. 了解哪些更复杂的 RAG 范式？](https://xiaolinnote.com/ai/rag/15_advanced_paradigms.html) |
| 14 | [什么场景下用图数据库增强向量检索？](questions/14-graph-db.md) | RAG、图数据库 | [16. 在什么场景下，你会选择使用图数据库来增强传统的向量检索？](https://xiaolinnote.com/ai/rag/16_graph_db.html) |
| 15 | [如何规避 RAG 系统中大模型的幻觉？](questions/15-hallucination.md) | RAG、幻觉 | [17. 如何规避 RAG 系统中大模型的幻觉？](https://xiaolinnote.com/ai/rag/17_hallucination.html) |
| 16 | [怎么量化你的 RAG 效果？](questions/16-evaluation.md) | RAG、评估 | [18. 怎么量化你的 RAG 效果？](https://xiaolinnote.com/ai/rag/18_evaluation.html) |
| 17 | [RAG 知识库如何实现动态与持续更新？](questions/17-dynamic-update.md) | RAG、工程化 | [19. RAG 知识库如何实现动态与持续更新？](https://xiaolinnote.com/ai/rag/19_dynamic_update.html) |
| 18 | [实际落地中，RAG 最难的地方是哪里？](questions/18-hardest-parts.md) | RAG、工程化 | [20. 在实际落地中，你觉得 RAG 最难的地方是哪里？](https://xiaolinnote.com/ai/rag/20_hardest_parts.html) |
| 19 | [不同来源文档发生知识冲突时信谁？](questions/19-knowledge-conflict.md) | RAG、知识治理 | [21. 不同来源的文档发生知识冲突时，RAG 应该信谁？](https://xiaolinnote.com/ai/rag/21_knowledge_conflict.html) |
| 20 | [上下文窗口很大时为什么还需要 RAG？](questions/20-rag-long-context.md) | RAG、长上下文 | [22. 上下文窗口很大时为什么还需要 RAG？](https://xiaolinnote.com/ai/rag/22_rag_long_context.html) |
| 21 | [RAG 与 Agent 自主文件检索如何选型？](questions/21-rag-vs-file-search.md) | RAG、Agent、选型 | [23. RAG 与 Agent 自主文件检索应该如何选型？](https://xiaolinnote.com/ai/rag/23_rag_vs_file_search.html) |
