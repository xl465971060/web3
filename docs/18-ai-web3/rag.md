# RAG 知识管理（向量数据库 / LangChain / Pinecone / 合约文档问答）

## 背景与痛点

RAG（Retrieval-Augmented Generation，检索增强生成）是让 LLM 能够回答特定领域问题的核心技术。对于 Web3 项目而言，RAG 可以构建"合约文档智能问答系统"——开发者问"这个协议的手续费怎么算？"，系统从合约代码和文档中检索出相关段落，LLM 基于检索结果生成准确回答。

核心痛点：**(1) 合约代码的语义理解**——Solidity 代码的语义不同于自然语言，标准的文本分块（chunking）在代码上效果差；**(2) 向量化策略**——用什么 embedding 模型处理 Solidity + 英文文档混合内容？**(3) 实时性**——协议升级后文档和合约变了，向量索引如何同步更新？**(4) 幻觉抑制**——LLM 可能在缺少检索结果时编造API或参数名，这在合约调用中是灾难性的。

## 核心模块

### 1. LangChain + Pinecone RAG 架构

```python
# RAG pipeline for smart contract documentation
from langchain.document_loaders import TextLoader, DirectoryLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Pinecone
from langchain.chains import RetrievalQA
from langchain.llms import OpenAI
import pinecone

# 1. 加载文档（Solidity 源码 + Markdown 文档）
loaders = [
    DirectoryLoader('./contracts/src', glob='**/*.sol', loader_cls=TextLoader),
    DirectoryLoader('./docs', glob='**/*.md', loader_cls=TextLoader),
]

documents = []
for loader in loaders:
    documents.extend(loader.load())

# 2. 代码感知分块策略
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=[
        "\ncontract ",      # Solidity 合约边界
        "\nfunction ",     # 函数边界
        "\n## ",           # Markdown 标题
        "\n### ",
        "\n",
        " ",
    ]
)
chunks = text_splitter.split_documents(documents)

# 3. 向量化 + 存入 Pinecone
embeddings = OpenAIEmbeddings(model="text-embedding-3-large")

pinecone.init(
    api_key=os.environ["PINECONE_API_KEY"],
    environment="us-west1-gcp"
)

vectorstore = Pinecone.from_documents(
    chunks,
    embeddings,
    index_name="contract-docs",
    namespace="v2",         # 版本化管理
)

# 4. 查询
qa_chain = RetrievalQA.from_chain_type(
    llm=OpenAI(model="gpt-4o"),
    chain_type="stuff",
    retriever=vectorstore.as_retriever(
        search_kwargs={"k": 5}  # 返回 top 5 最相关文档
    ),
    return_source_documents=True,
)

# 用户查询
response = qa_chain({
    "query": "How does the protocol calculate swap fees? Show me the exact Solidity code."
})

print(response["result"])
print("Sources:", [doc.metadata for doc in response["source_documents"]])
```

### 2. 代码感知分块策略

```python
class SmartContractChunker:
    """Solidity 感知的分块器：保持函数/合约完整性"""
    
    def chunk_contract(self, source_code: str) -> list[dict]:
        chunks = []
        
        # 解析 Solidity AST 结构
        contract_pattern = r'(contract|library|interface)\s+(\w+)'
        function_pattern = r'function\s+(\w+)\s*\([^)]*\)'
        
        current_contract = None
        current_chunk = []
        current_lines = 0
        
        for line in source_code.split('\n'):
            # 检测合约边界
            if re.match(contract_pattern, line):
                if current_chunk:
                    chunks.append({
                        'contract': current_contract,
                        'content': '\n'.join(current_chunk),
                        'type': 'contract_code',
                    })
                current_contract = re.match(contract_pattern, line).group(2)
                current_chunk = [line]
                current_lines = 1
            else:
                current_chunk.append(line)
                current_lines += 1
                
                # 超过 50 行从函数边界切分
                if current_lines >= 50 and 'function ' in line:
                    if current_chunk:
                        chunks.append({
                            'contract': current_contract,
                            'content': '\n'.join(current_chunk),
                            'type': 'function_code',
                        })
                    current_chunk = []
                    current_lines = 0
        
        if current_chunk:
            chunks.append({
                'contract': current_contract,
                'content': '\n'.join(current_chunk),
                'type': 'contract_code',
            })
        
        return chunks
```

### 3. 向量数据库对比

| 数据库 | 类型 | 自托管 | 特色 |
|--------|------|--------|------|
| Pinecone | 云服务 | 否 | 最易用，性价比高 |
| Weaviate | 云/自托管 | 可选 | GraphQL API, 混合搜索 |
| Qdrant | 云/自托管 | 可选 | Rust 实现，高性能 |
| Chroma | 自托管 | 是 | 开发友好，本地优先 |
| pgvector | PostgreSQL 插件 | 是 | 利用现有 PG 基础设施 |

### 4. 混合检索（Hybrid Search）

```python
# 结合语义搜索 + 关键词搜索
from langchain.retrievers import BM25Retriever, EnsembleRetriever

# 语义检索（向量相似度）
semantic_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# 关键词检索（BM25，对代码函数名/变量名更友好）
keyword_retriever = BM25Retriever.from_documents(chunks)
keyword_retriever.k = 5

# 混合检索
ensemble_retriever = EnsembleRetriever(
    retrievers=[semantic_retriever, keyword_retriever],
    weights=[0.7, 0.3],  # 70% 语义 + 30% 关键词
)

# 对技术查询，关键词搜索权重更高
ensemble_retriever.weights = [0.4, 0.6]
```

```python
# 自定义查询重写（Query Rewriting）
def rewrite_query(query: str) -> str:
    """将自然语言查询改写为更技术化的检索查询"""
    rewrites = {
        "手续费": "fee calculation swapFee protocolFee LP fee",
        "怎么质押": "stake function deposit stakingRewards",
        "提取": "withdraw function withdrawAll emergencyWithdraw",
    }
    
    for cn_term, tech_term in rewrites.items():
        if cn_term in query:
            return f"{query} {tech_term}"
    
    return query
```

## 核心原理

### RAG 的检索-增强-生成循环

RAG（Retrieval-Augmented Generation）解决的核心问题：**LLM 的知识截止日期 + 幻觉**。

```mermaid
graph TD
    QUERY["❓ 用户查询<br/>'这段 Solidity 代码有什么漏洞？'"] --> EMBED["🔢 向量化查询<br/>(embedding model)"]

    EMBED --> SEARCH["🔍 向量相似度搜索"]
    
    subgraph "知识库 (Vector DB)"
        DOCS["Solidity 文档<br/>审计报告<br/>漏洞数据库<br/>合约源码"]
    end

    SEARCH --> DOCS
    DOCS --> TOPK["📋 Top-K 相关文档片段"]

    TOPK --> AUGMENT["📝 增强 Prompt<br/>query + retrieved context"]
    AUGMENT --> LLM["🤖 LLM 生成回答"]
    LLM --> ANSWER["✅ 带引用的回答"]

    style QUERY fill:#60a5fa,color:#000
    style DOCS fill:#fbbf24,color:#000
    style ANSWER fill:#4ade80,color:#000
```

### Web3 特化的 RAG 挑战

1. **代码感知分块**：Solidity 合约不能按段落分块——需要按函数/合约边界分块，保持语义完整性
2. **版本管理**：合约升级后旧版本的知识需要标记但不删除（支持历史查询）
3. **混合检索**：向量搜索 + 关键词搜索（合约地址、txHash 不适合向量化）

## 面试痛点与核心逻辑

**Q: RAG 和 Fine-tuning 的区别？什么时候用哪个？**
- 默认按字符数分块会把一个函数切成两半
- Solidity 函数有完整的语义单元（可见性、参数、逻辑、事件）
- 保持函数/合约的完整性 -> 检索结果更可理解

**Q: 混合检索 vs 纯向量检索？**
- 纯向量：擅长语义匹配（"手续费" 能匹配到 "swapFee"）
- 关键词：擅长精确匹配（函数名 `swapExactTokensForTokens` 精确检索）
- 混合：两者结合，技术文档场景中关键词权重更高

**Q: RAG 系统如何处理合约升级后的文档变更？**
- 使用 namespace 版本化：`contract-docs/v1`, `contract-docs/v2`
- 每次升级：重新索引新版本，查询时用最新 namespace
- 或增量更新：只替换变更的 chunks（通过 metadata file_path + git hash）

**核心逻辑**：RAG for Web3 = 代码感知分块 + 混合检索 + 版本管理——让开发者能用自然语言查询合约和文档。

## 参考资料

- [LangChain RAG 文档](https://python.langchain.com/docs/tutorials/rag/) — LangChain RAG 实现教程
- [Pinecone 文档](https://docs.pinecone.io/) — 向量数据库和语义搜索
- [Chroma 文档](https://docs.trychroma.com/) — 开源向量数据库
- [LlamaIndex 文档](https://docs.llamaindex.ai/) — 数据索引和 RAG 框架
- [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings) — OpenAI 文本嵌入 API
- [The Graph 文档](https://thegraph.com/docs/) — Web3 数据索引与 RAG 数据源
