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
| 04 | [向量检索和关键词检索的区别？](questions/04-retrieval-types.md) | RAG、检索 | [11. 向量检索和关键词检索的区别？](https://xiaolinnote.com/ai/rag/11_retrieval_types.html) |
| 04 | [Embedding 是什么？怎么选、怎么评估？](questions/04-embedding-selection.md) | RAG、Embedding | [6. 在 RAG 中 Embedding 究竟是什么？如何选择和评估一个 Embedding 模型？](https://xiaolinnote.com/ai/rag/6_embedding.html) |
| 05 | [Embedding 算法有哪几代演进？](questions/05-embedding-algos.md) | RAG、Embedding | [7. Embedding 有哪几种算法你了解过吗？](https://xiaolinnote.com/ai/rag/7_embedding_algos.html) |
| 06 | [什么是向量数据库？怎么做对比选型？](questions/06-vector-db.md) | RAG、向量数据库 | [8. 什么是向量数据库？有没有做过向量数据库的对比选型？](https://xiaolinnote.com/ai/rag/8_vectordb.html) |
| 07 | [向量数据库实战：数据量级、性能指标与瓶颈排查](questions/07-vectordb-practice.md) | RAG、向量数据库、性能 | [9. 讲讲你用的向量数据库？数据量级是多大？性能如何？遇到过性能瓶颈吗？](https://xiaolinnote.com/ai/rag/9_vectordb_practice.html) |
| 08 | [用户提问后，RAG 在线链路怎么走？](questions/08-online-workflow.md) | RAG、在线流程 | [10. 你使用 RAG 给大模型一个输入，系统是怎样的工作流程？](https://xiaolinnote.com/ai/rag/10_online_workflow.html) |
