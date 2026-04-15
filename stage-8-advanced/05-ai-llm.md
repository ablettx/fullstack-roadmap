# 8.5 AI 与 LLM 应用开发

> 方向：把大模型作为工程能力落到产品中。

---

## 一、能力栈

```
基础：Prompt Engineering
      ├─ 角色、约束、示例（few-shot）、CoT
      └─ 结构化输出（JSON schema、tool use）

中级：RAG
      ├─ 文档切分（chunking）
      ├─ Embedding + 向量检索
      ├─ Rerank
      └─ 上下文压缩

高级：Agent / 工作流
      ├─ Tool Use / Function Calling
      ├─ 多轮规划（ReAct / Plan-and-Execute）
      ├─ LangGraph / Anthropic Agent SDK
      └─ 多 Agent 协作

专项：模型适配
      ├─ 微调（LoRA / QLoRA）
      ├─ 蒸馏
      └─ 量化
```

## 二、API 选型

| 模型家族 | 代表 | 场景 |
|----------|------|------|
| Claude | Opus 4.6、Sonnet 4.6、Haiku 4.5 | 强推理、长上下文、工具使用 |
| GPT | GPT-5、GPT-4o | 通用、多模态 |
| Gemini | 2.5 Pro / Flash | 超长上下文、多模态 |
| 开源 | Llama、Qwen、DeepSeek | 私有化、微调 |

**建议**：默认 Claude / GPT 托管 API，私有数据敏感再上开源。

## 三、Prompt 工程

### 结构化 Prompt
```
<role>
你是一名资深财务分析师...
</role>

<task>
从用户上传的财报中提取以下指标：...
</task>

<constraints>
- 只输出 JSON，符合下方 schema
- 金额精确到分
- 缺失字段填 null
</constraints>

<schema>
{ "revenue": number, "profit": number, ... }
</schema>

<examples>
输入：...
输出：...
</examples>
```

### 技巧
- **明确角色与目标**
- **few-shot 示例**优于纯描述
- **Chain of Thought**：让模型"先想后答"
- **输出约束**：JSON schema / Tool Use
- **避免否定**："只输出 JSON" 比 "不要输出其他内容" 好

## 四、RAG 核心

### 流程
```
文档 → 切分 → Embedding → 向量库
                                ↓
用户提问 → Embedding → 检索 top-K → Rerank → 上下文
                                              ↓
                              LLM + 上下文 → 回答
```

### 关键决策

**切分**
- 固定字数 vs 按结构（标题 / 段落 / 代码块）
- chunk 大小 500 ～ 1500 tokens
- overlap 10 ～ 20%

**Embedding**
- OpenAI `text-embedding-3-small/large`
- Voyage、Cohere、BGE（开源中文）
- 一致性：建库与查询用同一模型

**向量库**
- 小：**pgvector**（PG 扩展）
- 中大：Milvus、Qdrant、Weaviate
- 托管：Pinecone

**Rerank**
- 检索 top 50，rerank 取 top 5
- Cohere Rerank、BGE Reranker

**评估**
- 检索：recall@K、MRR
- 生成：faithfulness、answer relevancy（RAGAS 框架）

## 五、Tool Use / Function Calling

LLM 可调用你定义的函数：
```ts
const tools = [{
  name: 'get_weather',
  description: '查询指定城市天气',
  input_schema: {
    type: 'object',
    properties: { city: { type: 'string' } },
    required: ['city'],
  },
}];

const res = await anthropic.messages.create({
  model: 'claude-sonnet-4-6',
  tools,
  messages: [{ role: 'user', content: '北京今天天气？' }],
});
// 模型返回 tool_use → 执行 → 回传结果 → 模型继续
```

**最佳实践**：
- 工具描述清晰（LLM 看描述选工具）
- 参数 schema 严格（避免幻觉参数）
- 返回结果结构化

## 六、Agent 模式

### ReAct
```
Thought → Action → Observation → Thought → ...
```

### 工作流 vs Agent
- **工作流**：固定步骤编排（LangGraph、Temporal）
- **Agent**：模型自主决策循环（风险高，但更灵活）

**建议**：能用工作流别用 Agent，可预期 & 可调试。

## 七、工程化要点

### 成本
- Token 计费，注意 input × N 轮积累
- **Prompt Caching**（Claude / GPT）：重复前缀缓存，省 90%
- 用小模型兜底（Haiku / Flash）

### 延迟
- 流式输出（Server-Sent Events）
- 预取 / 并行工具调用
- 短 prompt、短输出

### 稳定性
- 幂等（tool 调用要幂等）
- 超时 + 重试
- 降级（LLM 失败回规则）
- **输出校验**：Zod 校验 JSON，不符合重试

### 监控
- Token 用量、延迟、错误率
- 按用户 / 功能维度打点
- **LangSmith / Langfuse / Arize** 专用观测

## 八、安全

- **Prompt 注入**：隔离用户输入（XML 标签包），别和指令混在一起
- **越权工具**：工具加权限校验（模型请求不代表用户授权）
- **PII 脱敏**：敏感字段进 LLM 前遮蔽
- **输出过滤**：防返回恶意内容
- **审计**：所有 LLM 交互留日志

## 九、评估

- **离线**：Golden Set + 人工评分 + LLM-as-judge
- **在线**：A/B、点踩率、重写率
- **回归**：新 prompt / 模型上线前跑全量集
- 工具：Promptfoo、Ragas、Langsmith

## 十、模型微调（进阶）

场景：
- 行业术语 / 风格强（法律、医疗）
- 固定任务需要高稳定
- 私有化部署

方式：
- **LoRA / QLoRA**：低成本，8G 显存可训 7B
- **全参微调**：效果好，成本高
- **RLHF / DPO**：对齐偏好

**建议**：先用 Prompt + RAG，压榨到天花板再考虑微调。

## 十一、动手

1. 用 Anthropic SDK 写一个带工具调用的 Agent
2. 用 pgvector + Claude 实现文档 RAG 问答
3. 接入 Prompt Caching，对比 token 成本
4. 写一个 Golden Set + 自动评估脚本

---

← 返回 [阶段 8 README](./README.md)
