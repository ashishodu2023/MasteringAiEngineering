# AI Engineering Interview Questions and Answers — Study Document

Source URL: https://github.com/amitshekhariitbhu/ai-engineering-interview-questions.git

Repository page: https://github.com/amitshekhariitbhu/ai-engineering-interview-questions

License: [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0) (`Apache-2.0`). Copyright (C) 2026 Outcome School.

Apache-2.0 permits copying and redistribution of this material when the license terms are followed, including retaining copyright and attribution notices. Question and answer wording below is taken from the repository README at the commit listed in the metadata. This document does not add answers the repository does not include.

Extracted from a read-only local clone. The cloned repository was not modified.

## Repository metadata

| Field | Value |
| --- | --- |
| Owner | `amitshekhariitbhu` (user account) |
| Repository | `amitshekhariitbhu/ai-engineering-interview-questions` |
| Description | Your Cheat Sheet for AI Engineering Interview – Questions and Answers. |
| Visibility | Public |
| Default branch | `main` |
| License | Apache License 2.0 (`Apache-2.0`) |
| Primary language | Markdown |
| Homepage | https://outcomeschool.com/program/ai-and-machine-learning |
| Created | 2026-03-21 12:28 AM PT (2026-03-21T07:28:38Z) |
| Last push | 2026-12-24 6:55 PM PT (2026-12-25T02:55:11Z) |
| GitHub updated_at | 2026-12-25 7:36 AM PT (2026-12-25T15:36:54Z) |
| Last commit SHA | `f4faf117d30c0636385303f77e3d9148cf60c869` |
| Last commit message | Update README.md |
| Last commit author | amitshekhariitbhu |
| Last commit author date | 2026-12-24 6:51 PM PT (2026-12-25T02:51:15Z) |
| Last commit committer date | 2026-12-24 6:55 PM PT (2026-12-25T02:55:08Z) |
| Stars | 3990 |
| Forks | 707 |
| Watchers | 3990 |
| Subscribers | 43 |
| Open issues | 0 |
| Topics | agents, ai, ai-agents, ai-engineering, fine-tuning, interview, interview-preparation, interview-questions, llm, llm-inference, mcp, quantization, questions-and-answers, rag |
| Local clone | `/tmp/ai-engineering-interview-questions` on branch `main`, working tree clean |

Star, fork, watcher, and subscriber counts are from the GitHub API at extraction time on 2026-12-25.

## README summary

The repository is a single study sheet: almost all content lives in `README.md`. The README title is **AI Engineering Interview Questions and Answers**, with the subtitle *AI Engineering Interview Questions and Answers - Your Cheat Sheet For AI Engineering Interviews*.

It says the questions and answers are helpful for these roles:

- AI Engineer
- Gen AI Engineer
- LLM Engineer
- Agentic AI Engineer
- AI Agent Engineer
- Forward Deployed Engineer
- AI Solutions Architect
- AI Platform Engineer
- Applied AI Engineer
- MLOps Engineer
- LLMOps Engineer

It is prepared and maintained by Amit Shekhar, identified in the README as the Founder of [Outcome School](https://outcomeschool.com). The README also links Outcome School social accounts and the course [AI Engineering and Machine Learning](https://outcomeschool.com/program/ai-and-machine-learning), and notes that new questions and answers will keep being added.

The README table of contents lists 15 sections, from Must Know through Behavioral and Scenario-Based Questions. A short **Must Know** list names six core topics: LLM, RAG, MCP, Agent, Fine-tuning, and Quantization, and points to the video [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk).

The remaining sections are interview questions. Many items are phrased as questions. Others are topic titles used as prompts (for example `KV Cache Compression`, `AI Agent Memory`, `Prefill vs Decode`). Where the repository includes an answer, it is almost always a pointer: a Markdown link to an Outcome School blog, YouTube video, LinkedIn post, Substack post, or X/Twitter post. The README does not contain the full written explanations from those linked pages. Many questions have no answer line at all. Coding items ask the candidate to implement something; they do not include solution code.

At this commit the sheet contains **628 interview items** across 14 question sections, plus the 6 Must Know topics. **381** of the 628 items have an `Answer:` line. **247** have no answer in the repository.

The README opens with a banner image from `assets/banner.png`. The repository also contains `LICENSE` (Apache License 2.0 text) and `.gitattributes` (marks `*.md` as linguist-detectable and not documentation-only). There is no separate questions folder, no code samples, and no per-topic Markdown files.

### README front matter (verbatim)

<p align="center">
    <img alt="AI Engineering Interview Questions and Answers" src="https://github.com/amitshekhariitbhu/ai-engineering-interview-questions/blob/main/assets/banner.png">
</p>

# AI Engineering Interview Questions and Answers

> AI Engineering Interview Questions and Answers - Your Cheat Sheet For AI Engineering Interviews
>
> These interview questions and answers are helpful for roles such as:
>
> - AI Engineer
> - Gen AI Engineer
> - LLM Engineer
> - Agentic AI Engineer
> - AI Agent Engineer
> - Forward Deployed Engineer
> - AI Solutions Architect
> - AI Platform Engineer
> - Applied AI Engineer
> - MLOps Engineer
> - LLMOps Engineer

## Table of Contents

- [Must Know](#must-know)
- [LLM Fundamentals](#llm-fundamentals)
- [Prompt Engineering](#prompt-engineering)
- [Retrieval-Augmented Generation (RAG)](#retrieval-augmented-generation-rag)
- [AI Agents and Agentic Systems](#ai-agents-and-agentic-systems)
- [Fine-Tuning and Model Adaptation](#fine-tuning-and-model-adaptation)
- [Vector Databases and Embeddings](#vector-databases-and-embeddings)
- [AI System Design](#ai-system-design)
- [LLMOps and Production AI](#llmops-and-production-ai)
- [Evaluation and Testing](#evaluation-and-testing)
- [AI Safety, Ethics, and Responsible AI](#ai-safety-ethics-and-responsible-ai)
- [Multimodal AI](#multimodal-ai)
- [AI Infrastructure and Scalability](#ai-infrastructure-and-scalability)
- [Coding and Practical Implementation](#coding-and-practical-implementation)
- [Behavioral and Scenario-Based Questions](#behavioral-and-scenario-based-questions)

### Prepared and maintained by the **Founder** of [Outcome School](https://outcomeschool.com): Amit Shekhar

### Follow Amit Shekhar

- [X/Twitter](https://twitter.com/amitiitbhu)
- [LinkedIn](https://www.linkedin.com/in/amit-shekhar-iitbhu)
- [GitHub](https://github.com/amitshekhariitbhu)

### Follow Outcome School

- [YouTube](https://youtube.com/@OutcomeSchool)
- [X/Twitter](https://x.com/outcome_school)
- [LinkedIn](https://www.linkedin.com/company/outcomeschool)
- [GitHub](https://github.com/OutcomeSchool)

## I teach at Outcome School

- [AI Engineering and Machine Learning](https://outcomeschool.com/program/ai-and-machine-learning)

---

> **Note: We will keep updating this with new questions and answers.**

---

## Folder and file inventory

```
ai-engineering-interview-questions/
├── .gitattributes
├── LICENSE
├── README.md
└── assets/
    └── banner.png
```

| Path | Kind | Notes |
| --- | --- | --- |
| `.gitattributes` | file | `*.md linguist-detectable=true` and `*.md linguist-documentation=false` so GitHub language stats treat Markdown as source. |
| `LICENSE` | file | Full Apache License, Version 2.0, January 2004 text. |
| `README.md` | file | 1144 lines. Entire interview sheet, table of contents, maintenance note, questions, answer links, and license notice. |
| `assets/` | directory | Holds the README banner. |
| `assets/banner.png` | file | PNG, 1280 × 640, 8-bit RGB, about 42 KB. Referenced from the README. |

No other source files, tests, scripts, or notebooks are present.

## Topics and sections

| Section | Items | With an answer link | No answer in repo |
| --- | ---: | ---: | ---: |
| Must Know | 6 topics | 0 | 6 |
| LLM Fundamentals | 89 | 75 | 14 |
| Prompt Engineering | 32 | 14 | 18 |
| Retrieval-Augmented Generation (RAG) | 43 | 29 | 14 |
| AI Agents and Agentic Systems | 61 | 48 | 13 |
| Fine-Tuning and Model Adaptation | 35 | 28 | 7 |
| Vector Databases and Embeddings | 29 | 20 | 9 |
| AI System Design | 49 | 14 | 35 |
| LLMOps and Production AI | 53 | 33 | 20 |
| Evaluation and Testing | 36 | 15 | 21 |
| AI Safety, Ethics, and Responsible AI | 47 | 12 | 35 |
| Multimodal AI | 61 | 44 | 17 |
| AI Infrastructure and Scalability | 39 | 27 | 12 |
| Coding and Practical Implementation | 32 | 21 | 11 |
| Behavioral and Scenario-Based Questions | 22 | 1 | 21 |
| **Question sections total** | **628** | **381** | **247** |

Must Know is a topic checklist, not a set of interview questions. It is included because it is a named section in the repository.

## How to read the questions

- Wording of each item and each answer line is copied from `README.md`.
- An answer, when present, is the repository's `Answer:` line. It usually links out rather than explaining the topic in the README.
- If an item has no `Answer:` line, the repository does not include an answer or explanation for it. This document records that explicitly.
- Numbering is added for study use. It is not in the original README.

## Must Know

Topics listed in the README:

1. LLM
2. RAG
3. MCP
4. Agent
5. Fine-tuning
6. Quantization

Learn about the LLM, RAG, MCP, Agent, Fine-tuning & Quantization: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

## LLM Fundamentals

89 items. 75 include an answer link in the repository. 14 have no answer in the repository.

### 1. What are foundation models, and how have they changed AI engineering?

Question: What are foundation models, and how have they changed AI engineering?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 2. What is a Large Language Model (LLM), and how does it work?

Question: What is a Large Language Model (LLM), and how does it work?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does an LLM work?](https://outcomeschool.com/blog/large-language-model-llm)

### 3. Inside ChatGPT: What Happens After You Hit Enter?

Question: Inside ChatGPT: What Happens After You Hit Enter?

Answer: [Inside ChatGPT: What Happens After You Hit Enter](https://outcomeschool.substack.com/p/inside-chatgpt-what-happens-after) and [How does ChatGPT work in Simple Terms?](https://outcomeschool.com/blog/chatgpt)

### 4. What is the Transformer architecture and how does it work?

Question: What is the Transformer architecture and how does it work?

Answer: [Decoding Transformer Architecture](https://outcomeschool.com/blog/decoding-transformer-architecture)

### 5. What are the key components of the Transformer architecture?

Question: What are the key components of the Transformer architecture?

Answer: [Decoding Transformer Architecture](https://outcomeschool.com/blog/decoding-transformer-architecture)

### 6. Walk me through what happens, step by step, in one forward pass of a decoder-only Transformer.

Question: Walk me through what happens, step by step, in one forward pass of a decoder-only Transformer.

Answer: [Decoding Transformer Architecture](https://outcomeschool.com/blog/decoding-transformer-architecture)

### 7. What is tokenization in LLMs?

Question: What is tokenization in LLMs?

Answer: [Tokenization in LLMs](https://outcomeschool.com/blog/tokenization-in-llms) and [Tokenization in Large Language Models (LLMs)](https://www.youtube.com/watch?v=sK2s9I84EVI)

### 8. Explain BPE (Byte Pair Encoding).

Question: Explain BPE (Byte Pair Encoding).

Answer: [Byte Pair Encoding](https://outcomeschool.com/blog/bpe-in-llms)

### 9. Explain WordPiece and SentencePiece.

Question: Explain WordPiece and SentencePiece.

Answer: Not included in the repository.

### 10. What is positional encoding, and why is it needed in Transformers?

Question: What is positional encoding, and why is it needed in Transformers?

Answer: [Positional Embeddings in LLMs](https://outcomeschool.substack.com/p/positional-embeddings-in-llms) and [What is Positional Encoding in Transformers? Sinusoidal, Learned, RoPE, and ALiBi Explained](https://outcomeschool.com/blog/positional-encoding-in-transformers)

### 11. What are embeddings?

Question: What are embeddings?

Answer: [Embeddings in Machine Learning](https://www.youtube.com/watch?v=LedXW6xl21s)

### 12. Explain the Query(Q), Key(K), and Value(V) in attention.

Question: Explain the Query(Q), Key(K), and Value(V) in attention.

Answer: [Math behind Attention - Q, K, and V](https://outcomeschool.com/blog/math-behind-attention-qkv)

### 13. What is self-attention, and how does it work in Transformers?

Question: What is self-attention, and how does it work in Transformers?

Answer: [Self Attention in Transformers](https://outcomeschool.com/blog/self-attention-in-transformers)

### 14. What is Cross Attention in Transformers?

Question: What is Cross Attention in Transformers?

Answer: [Cross Attention in Transformers](https://outcomeschool.com/blog/cross-attention-in-transformers)

### 15. Why do we scale the dot product attention by √dₖ in the Transformer architecture?

Question: Why do we scale the dot product attention by √dₖ in the Transformer architecture?

Answer: [Math behind √dₖ Scaling Factor in Attention](https://outcomeschool.com/blog/scaling-dot-product-attention)

### 16. What is causal masking?

Question: What is causal masking?

Answer: [Causal Masking in Attention](https://outcomeschool.com/blog/causal-masking-in-attention)

### 17. What are multi-head attention mechanisms? Why use multiple attention heads?

Question: What are multi-head attention mechanisms? Why use multiple attention heads?

Answer: [Multi-Head Attention in Transformers](https://outcomeschool.com/blog/multi-head-attention-in-transformers)

### 18. What are Feed-Forward Networks in LLMs?

Question: What are Feed-Forward Networks in LLMs?

Answer: [Feed-Forward Networks in LLMs](https://outcomeschool.com/blog/feed-forward-networks-in-llms)

### 19. What is SwiGLU, and why do modern LLMs use it?

Question: What is SwiGLU, and why do modern LLMs use it?

Answer: [How does SwiGLU work?](https://outcomeschool.com/blog/swiglu)

### 20. What is Generative AI?

Question: What is Generative AI?

Answer: [What is Generative AI?](https://outcomeschool.com/blog/what-is-generative-ai)

### 21. What is the context window in LLMs, and why does it matter?

Question: What is the context window in LLMs, and why does it matter?

Answer: [Context Window in LLMs](https://www.linkedin.com/posts/amit-shekhar-iitbhu_the-context-window-is-the-llms-working-memory-activity-7437754426175672320-MH9c) and [How does the Context Window work?](https://outcomeschool.com/blog/context-window)

### 22. Why is the context window limited in LLMs?

Question: Why is the context window limited in LLMs?

Answer: [Why is the context window limited in LLMs?](https://www.youtube.com/watch?v=CGIhxIaOg3M&lc)

### 23. What is temperature in the context of LLMs, and how does it affect output?

Question: What is temperature in the context of LLMs, and how does it affect output?

Answer: [How does Temperature control LLM output?](https://outcomeschool.com/blog/how-does-temperature-control-llm-output)

### 24. Why is the first token slower than the rest in an LLM?

Question: Why is the first token slower than the rest in an LLM?

Answer: [The First-Token Latency Problem in LLMs](https://www.youtube.com/watch?v=XD8DD4cEHu0)

### 25. Explain Top-p (nucleus) sampling and Top-k sampling. How do they differ?

Question: Explain Top-p (nucleus) sampling and Top-k sampling. How do they differ?

Answer: [How do Top-k and Top-p Sampling work?](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work)

### 26. Compare greedy decoding, beam search, top-k, top-p, and temperature sampling. When does each fail?

Question: Compare greedy decoding, beam search, top-k, top-p, and temperature sampling. When does each fail?

Answer: [How do Top-k and Top-p Sampling work?](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work) and [How do Greedy Decoding and Beam Search differ?](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search)

### 27. What are logits, and how are they used in text generation?

Question: What are logits, and how are they used in text generation?

Answer: [Understanding Logits in Machine Learning](https://x.com/amitiitbhu/status/1927927814923207146) and [What are Logits in Machine Learning?](https://outcomeschool.com/blog/logits-in-machine-learning)

### 28. What are stop tokens in LLMs, and how does an LLM know when to stop generating?

Question: What are stop tokens in LLMs, and how does an LLM know when to stop generating?

Answer: [Stop Tokens in LLMs](https://outcomeschool.com/blog/stop-tokens-in-llms)

### 29. What is the difference between a stop token and a stop sequence?

Question: What is the difference between a stop token and a stop sequence?

Answer: [Stop Tokens in LLMs](https://outcomeschool.com/blog/stop-tokens-in-llms)

### 30. What are skip connections (residual connections) in Transformers?

Question: What are skip connections (residual connections) in Transformers?

Answer: [Skip connections (residual connections) in Transformers](https://www.linkedin.com/posts/amit-shekhar-iitbhu_machinelearning-llm-deeplearning-share-7414239846707392512-pQdQ)

### 31. What is the difference between open-source and closed-source LLMs? When would you choose one over the other?

Question: What is the difference between open-source and closed-source LLMs? When would you choose one over the other?

Answer: [Open-Source LLM vs Closed LLM](https://outcomeschool.com/blog/open-source-llm-vs-closed-llm)

### 32. What is the difference between encoder-only, decoder-only, and encoder-decoder Transformer architectures?

Question: What is the difference between encoder-only, decoder-only, and encoder-decoder Transformer architectures?

Answer: [Encoder vs Decoder in Transformers](https://outcomeschool.com/blog/encoder-vs-decoder-in-transformers)

### 33. What is KV cache, and how does it speed up inference?

Question: What is KV cache, and how does it speed up inference?

Answer: [What is KV Cache in LLMs?](https://outcomeschool.com/blog/kv-cache-in-llms)

### 34. Estimate the KV cache memory needed to serve a large model. How does it constrain batch size and context length?

Question: Estimate the KV cache memory needed to serve a large model. How does it constrain batch size and context length?

Answer: [KV Cache Compression](https://outcomeschool.com/blog/kv-cache-compression) and [How Many Users Can One GPU Serve with vLLM?](https://outcomeschool.com/blog/vllm-concurrent-users)

### 35. KV Cache Compression

Question: KV Cache Compression

Answer: [KV Cache Compression](https://outcomeschool.com/blog/kv-cache-compression)

### 36. What is model distillation, and how is it used with LLMs?

Question: What is model distillation, and how is it used with LLMs?

Answer: [How does Knowledge Distillation work?](https://outcomeschool.com/blog/how-does-knowledge-distillation-work)

### 37. What is Mixture of Experts (MoE), and how does it work in models like Mixtral?

Question: What is Mixture of Experts (MoE), and how does it work in models like Mixtral?

Answer: [Mixture of Experts Explained](https://outcomeschool.com/blog/mixture-of-experts)

### 38. What is the difference between dense and sparse models?

Question: What is the difference between dense and sparse models?

Answer: [Mixture of Experts Explained](https://outcomeschool.com/blog/mixture-of-experts)

### 39. How does DeepSeek-V4 work?

Question: How does DeepSeek-V4 work?

Answer: [DeepSeek-V4 Architecture Explained](https://outcomeschool.com/blog/decoding-deepseek-v4)

### 40. What is Flash Attention?

Question: What is Flash Attention?

Answer: [Decoding Flash Attention in LLMs](https://outcomeschool.com/blog/decoding-flash-attention)

### 41. What is Cross-Entropy Loss?

Question: What is Cross-Entropy Loss?

Answer: [Math Behind Cross-Entropy Loss](https://outcomeschool.com/blog/math-behind-cross-entropy-loss)

### 42. What is KL Divergence?

Question: What is KL Divergence?

Answer: [What is KL Divergence? The Math Explained Step by Step](https://outcomeschool.com/blog/kl-divergence)

### 43. What is perplexity in a language model?

Question: What is perplexity in a language model?

Answer: [What is perplexity in a language model?](https://outcomeschool.com/blog/perplexity-in-language-models)

### 44. What is Grouped-Query Attention (GQA), and how does it differ from Multi-Head Attention (MHA)?

Question: What is Grouped-Query Attention (GQA), and how does it differ from Multi-Head Attention (MHA)?

Answer: [Grouped Query Attention](https://outcomeschool.com/blog/grouped-query-attention)

### 45. What is Multi-Head Latent Attention (MLA), and how does it reduce the KV cache?

Question: What is Multi-Head Latent Attention (MLA), and how does it reduce the KV cache?

Answer: [How does Multi-Head Latent Attention work?](https://outcomeschool.com/blog/multi-head-latent-attention-mla)

### 46. How does Sliding Window Attention work?

Question: How does Sliding Window Attention work?

Answer: [How does Sliding Window Attention work?](https://outcomeschool.com/blog/how-does-sliding-window-attention-work)

### 47. How do Attention Sinks work?

Question: How do Attention Sinks work?

Answer: [How do Attention Sinks work?](https://outcomeschool.com/blog/how-do-attention-sinks-work)

### 48. How does Linear Attention work?

Question: How does Linear Attention work?

Answer: [How does Linear Attention work?](https://outcomeschool.com/blog/linear-attention)

### 49. What is Mamba, and how does it compare to Transformers?

Question: What is Mamba, and how does it compare to Transformers?

Answer: [How does Mamba work?](https://outcomeschool.com/blog/mamba)

### 50. How does Rotary Position Embedding (RoPE) work, and why is it preferred over learned positional embeddings?

Question: How does Rotary Position Embedding (RoPE) work, and why is it preferred over learned positional embeddings?

Answer: [Math Behind RoPE (Rotary Position Embedding)](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding)

### 51. How do LLMs extend their context window beyond the trained length (Position Interpolation, YaRN)?

Question: How do LLMs extend their context window beyond the trained length (Position Interpolation, YaRN)?

Answer: [How do LLMs extend their Context Window? Position Interpolation and YaRN Explained](https://outcomeschool.com/blog/context-window-extension)

### 52. Explain Layer Normalization

Question: Explain Layer Normalization

Answer: [Batch Normalization vs Layer Normalization](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization)

### 53. Explain RMSNorm (Root Mean Square Layer Normalization)

Question: Explain RMSNorm (Root Mean Square Layer Normalization)

Answer: [RMSNorm (Root Mean Square Layer Normalization)](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization)

### 54. Why do modern Transformers use Pre-LayerNorm (Pre-Norm) instead of Post-LayerNorm?

Question: Why do modern Transformers use Pre-LayerNorm (Pre-Norm) instead of Post-LayerNorm?

Answer: [RMSNorm (Root Mean Square Layer Normalization)](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization)

### 55. What are scaling laws (Chinchilla), and how do they guide model size vs training data decisions?

Question: What are scaling laws (Chinchilla), and how do they guide model size vs training data decisions?

Answer: [What are the Chinchilla scaling laws?](https://outcomeschool.com/blog/chinchilla-scaling-laws)

### 56. Your LLM keeps ignoring your instructions. How do you make it follow structured output formats?

Question: Your LLM keeps ignoring your instructions. How do you make it follow structured output formats?

Answer: [How does Constrained Decoding work?](https://outcomeschool.com/blog/constrained-decoding)

### 57. Your LLM-powered tool hits the context window limit on long documents. How do you handle it?

Question: Your LLM-powered tool hits the context window limit on long documents. How do you handle it?

Answer: Not included in the repository.

### 58. Your LLM does not admit when it does not know the answer. How do you make it say "I don't know"?

Question: Your LLM does not admit when it does not know the answer. How do you make it say "I don't know"?

Answer: Not included in the repository.

### 59. Your LLM generates responses that are too verbose. How do you control response length?

Question: Your LLM generates responses that are too verbose. How do you control response length?

Answer: Not included in the repository.

### 60. Your LLM memorized proprietary training data and leaks it in responses. How do you prevent this?

Question: Your LLM memorized proprietary training data and leaks it in responses. How do you prevent this?

Answer: Not included in the repository.

### 61. Your LLM coding assistant generates outdated code using deprecated libraries. How do you fix it?

Question: Your LLM coding assistant generates outdated code using deprecated libraries. How do you fix it?

Answer: Not included in the repository.

### 62. Your tokenizer splits important domain terms into meaningless subword pieces. How do you fix it?

Question: Your tokenizer splits important domain terms into meaningless subword pieces. How do you fix it?

Answer: Not included in the repository.

### 63. Your Transformer's KV cache grows too large during long sequence generation. How do you manage memory?

Question: Your Transformer's KV cache grows too large during long sequence generation. How do you manage memory?

Answer: [Paged Attention in LLMs](https://outcomeschool.com/blog/paged-attention-in-llms)

### 64. Your Transformer runs out of memory on long documents due to quadratic self-attention. How do you scale it?

Question: Your Transformer runs out of memory on long documents due to quadratic self-attention. How do you scale it?

Answer: [How does Sliding Window Attention work?](https://outcomeschool.com/blog/how-does-sliding-window-attention-work) and [Decoding Flash Attention in LLMs](https://outcomeschool.com/blog/decoding-flash-attention) and [How does Linear Attention work?](https://outcomeschool.com/blog/linear-attention) and [How does Mamba work?](https://outcomeschool.com/blog/mamba)

### 65. Your distilled student model fails on the complex reasoning that the teacher model handled. How do you close the gap?

Question: Your distilled student model fails on the complex reasoning that the teacher model handled. How do you close the gap?

Answer: Not included in the repository.

### 66. After RLHF alignment, your LLM became safer but lost capability on hard tasks. How do you manage the alignment tax?

Question: After RLHF alignment, your LLM became safer but lost capability on hard tasks. How do you manage the alignment tax?

Answer: Not included in the repository.

### 67. Your RLHF-trained LLM is gaming the reward model instead of being genuinely helpful. How do you fix reward hacking?

Question: Your RLHF-trained LLM is gaming the reward model instead of being genuinely helpful. How do you fix reward hacking?

Answer: [Reinforcement Learning from Human Feedback (RLHF)](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) and [What is Reward Hacking in Reinforcement Learning and How Do We Prevent It?](https://outcomeschool.com/blog/reward-hacking)

### 68. Your chatbot loses context after 10 turns in a conversation. How do you maintain a long conversation context?

Question: Your chatbot loses context after 10 turns in a conversation. How do you maintain a long conversation context?

Answer: [AI Agent Memory](https://outcomeschool.com/blog/ai-agent-memory) and [How does a voice agent manage conversation state across a long call?](https://outcomeschool.com/blog/conversation-state-in-voice-agents)

### 69. Your chatbot fails when users switch topics mid-conversation. How do you handle topic switches?

Question: Your chatbot fails when users switch topics mid-conversation. How do you handle topic switches?

Answer: Not included in the repository.

### 70. Your QA system always generates an answer even when no answer exists in the context. How do you detect unanswerable questions?

Question: Your QA system always generates an answer even when no answer exists in the context. How do you detect unanswerable questions?

Answer: Not included in the repository.

### 71. Your summarization system hallucinated facts not in the original article. How do you fix it?

Question: Your summarization system hallucinated facts not in the original article. How do you fix it?

Answer: Not included in the repository.

### 72. Your text generation repeats phrases in long outputs. How do you fix repetition?

Question: Your text generation repeats phrases in long outputs. How do you fix repetition?

Answer: Not included in the repository.

### 73. Transformers work on text, so can they also understand images?

Question: Transformers work on text, so can they also understand images?

Answer: [Decoding Vision Transformer (ViT)](https://outcomeschool.com/blog/decoding-vision-transformer-vit)

### 74. Small Language Models (SLMs)

Question: Small Language Models (SLMs)

Answer: [Small Language Models (SLMs)](https://outcomeschool.com/blog/small-language-models-slms)

### 75. Large Reasoning Models (LRMs)

Question: Large Reasoning Models (LRMs)

Answer: [Large Reasoning Models (LRMs)](https://outcomeschool.com/blog/large-reasoning-models)

### 76. What is test-time compute, and how does it make LLMs give better answers?

Question: What is test-time compute, and how does it make LLMs give better answers?

Answer: [What is Test-Time Compute? How LLMs Think Longer to Get Better Answers](https://outcomeschool.com/blog/test-time-compute)

### 77. Jev and System One Models

Question: Jev and System One Models

Answer: [Jev and System One Models Explained](https://outcomeschool.com/blog/jev-and-system-one-models-explained)

### 78. What are Autoregressive Models?

Question: What are Autoregressive Models?

Answer: [Autoregressive Models](https://outcomeschool.com/blog/autoregressive-models)

### 79. Explain the difference between autoregressive and masked language modeling.

Question: Explain the difference between autoregressive and masked language modeling.

Answer: Not included in the repository.

### 80. Proximal Policy Optimization (PPO)

Question: Proximal Policy Optimization (PPO)

Answer: [Proximal Policy Optimization (PPO)](https://outcomeschool.com/blog/proximal-policy-optimization-ppo)

### 81. Direct Preference Optimization (DPO)

Question: Direct Preference Optimization (DPO)

Answer: [Direct Preference Optimization (DPO)](https://outcomeschool.com/blog/direct-preference-optimization-dpo)

### 82. Group Relative Policy Optimization (GRPO)

Question: Group Relative Policy Optimization (GRPO)

Answer: [Group Relative Policy Optimization (GRPO)](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo)

### 83. Recursive Language Models (RLMs)

Question: Recursive Language Models (RLMs)

Answer: [Recursive Language Models (RLMs)](https://outcomeschool.com/blog/recursive-language-models)

### 84. Continual Learning in LLMs

Question: Continual Learning in LLMs

Answer: [Continual Learning in LLMs](https://outcomeschool.com/blog/continual-learning-in-llms)

### 85. What is Recursive Self-Improvement (RSI)?

Question: What is Recursive Self-Improvement (RSI)?

Answer: [What is Recursive Self-Improvement (RSI)?](https://outcomeschool.com/blog/what-is-recursive-self-improvement-rsi)

### 86. How do Diffusion Language Models (DLMs) work?

Question: How do Diffusion Language Models (DLMs) work?

Answer: [How do Diffusion Language Models (DLMs) work?](https://outcomeschool.com/blog/how-do-diffusion-language-models-dlms-work)

### 87. How Does LLM Watermarking Work?

Question: How Does LLM Watermarking Work?

Answer: [How Does LLM Watermarking Work?](https://outcomeschool.com/blog/how-does-llm-watermarking-work)

### 88. How do RNNs and Transformers differ?

Question: How do RNNs and Transformers differ?

Answer: [How do RNNs and Transformers differ?](https://outcomeschool.com/blog/how-do-rnns-and-transformers-differ)

### 89. What is model collapse, and why does training on AI-generated data cause it?

Question: What is model collapse, and why does training on AI-generated data cause it?

Answer: [How does Model Collapse work?](https://outcomeschool.com/blog/model-collapse)

## Prompt Engineering

32 items. 14 include an answer link in the repository. 18 have no answer in the repository.

### 90. What is prompt engineering, and why is it critical for AI applications?

Question: What is prompt engineering, and why is it critical for AI applications?

Answer: [How does Prompt Engineering work?](https://outcomeschool.com/blog/prompt-engineering)

### 91. What is the difference between prompt engineering and context engineering?

Question: What is the difference between prompt engineering and context engineering?

Answer: [Prompt Engineering vs Context Engineering](https://outcomeschool.com/blog/prompt-engineering-vs-context-engineering)

### 92. Explain zero-shot, one-shot, and few-shot prompting with examples.

Question: Explain zero-shot, one-shot, and few-shot prompting with examples.

Answer: [Explain zero-shot, one-shot, and few-shot prompting with examples](https://www.linkedin.com/posts/pallavi-shekhar_llm-prompting-ai-activity-7441801012472078336-JsHr) and [How does In-Context Learning work?](https://outcomeschool.com/blog/in-context-learning)

### 93. What is in-context learning, and how does it differ from fine-tuning?

Question: What is in-context learning, and how does it differ from fine-tuning?

Answer: [How does In-Context Learning work?](https://outcomeschool.com/blog/in-context-learning)

### 94. What is chain-of-thought (CoT) prompting, and when should you use it?

Question: What is chain-of-thought (CoT) prompting, and when should you use it?

Answer: [How does Chain-of-Thought (CoT) Prompting work?](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work)

### 95. Explain self-consistency prompting and how it improves reasoning.

Question: Explain self-consistency prompting and how it improves reasoning.

Answer: [How does Self-Consistency Prompting work?](https://outcomeschool.com/blog/self-consistency-prompting)

### 96. What is tree-of-thought prompting?

Question: What is tree-of-thought prompting?

Answer: [How does Tree of Thoughts work?](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work)

### 97. What is ReAct (Reasoning + Acting) prompting, and how does it work?

Question: What is ReAct (Reasoning + Acting) prompting, and how does it work?

Answer: [ReAct Agent](https://outcomeschool.com/blog/react-agent)

### 98. What is a system prompt, and how does it influence model behavior?

Question: What is a system prompt, and how does it influence model behavior?

Answer: [How does the System Prompt work?](https://outcomeschool.com/blog/system-prompt)

### 99. How do you structure prompts for consistent structured output (JSON, XML)?

Question: How do you structure prompts for consistent structured output (JSON, XML)?

Answer: Not included in the repository.

### 100. What is prompt injection, and how do you defend against it?

Question: What is prompt injection, and how do you defend against it?

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms)

### 101. What is jailbreaking in LLMs, and what are common jailbreak techniques?

Question: What is jailbreaking in LLMs, and what are common jailbreak techniques?

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms) and [What is jailbreaking in LLMs?](https://outcomeschool.com/blog/jailbreaking-in-llms)

### 102. How do you optimize prompts for cost and latency?

Question: How do you optimize prompts for cost and latency?

Answer: Not included in the repository.

### 103. What is the difference between prompt engineering and prompt tuning?

Question: What is the difference between prompt engineering and prompt tuning?

Answer: Not included in the repository.

### 104. What is a prompt template, and how do you design one for production use?

Question: What is a prompt template, and how do you design one for production use?

Answer: Not included in the repository.

### 105. How do you handle multi-turn conversations with LLMs?

Question: How do you handle multi-turn conversations with LLMs?

Answer: Not included in the repository.

### 106. What is role prompting, and when is it effective?

Question: What is role prompting, and when is it effective?

Answer: Not included in the repository.

### 107. What is prompt chaining, and how do you design a chain of prompts for complex tasks?

Question: What is prompt chaining, and how do you design a chain of prompts for complex tasks?

Answer: [How does Prompt Chaining work?](https://outcomeschool.com/blog/how-does-prompt-chaining-work)

### 108. How do you evaluate and iterate on prompt quality?

Question: How do you evaluate and iterate on prompt quality?

Answer: Not included in the repository.

### 109. What are meta-prompts, and how can they be used to generate prompts?

Question: What are meta-prompts, and how can they be used to generate prompts?

Answer: Not included in the repository.

### 110. What are the common failure modes in prompting, and how do you debug them?

Question: What are the common failure modes in prompting, and how do you debug them?

Answer: Not included in the repository.

### 111. How do you handle edge cases and adversarial inputs in prompt design?

Question: How do you handle edge cases and adversarial inputs in prompt design?

Answer: Not included in the repository.

### 112. What is the "lost in the middle" problem in long-context prompting?

Question: What is the "lost in the middle" problem in long-context prompting?

Answer: [The Lost in the Middle Problem in LLMs](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms)

### 113. What are output parsers, and why are they needed for production applications?

Question: What are output parsers, and why are they needed for production applications?

Answer: Not included in the repository.

### 114. How do you handle multi-language prompting effectively?

Question: How do you handle multi-language prompting effectively?

Answer: Not included in the repository.

### 115. Your few-shot prompting gives inconsistent results across similar inputs. How do you stabilize it?

Question: Your few-shot prompting gives inconsistent results across similar inputs. How do you stabilize it?

Answer: Not included in the repository.

### 116. Your LLM classification system is too sensitive to prompt wording changes. How do you reduce prompt sensitivity?

Question: Your LLM classification system is too sensitive to prompt wording changes. How do you reduce prompt sensitivity?

Answer: Not included in the repository.

### 117. Your chatbot's system prompt containing proprietary business logic is being leaked by users. How do you prevent it?

Question: Your chatbot's system prompt containing proprietary business logic is being leaked by users. How do you prevent it?

Answer: Not included in the repository.

### 118. Your LLM agent is vulnerable to prompt injection that reveals the system prompt. How do you defend it?

Question: Your LLM agent is vulnerable to prompt injection that reveals the system prompt. How do you defend it?

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms)

### 119. Your chain-of-thought prompting is not improving LLM accuracy on reasoning tasks. What do you fix?

Question: Your chain-of-thought prompting is not improving LLM accuracy on reasoning tasks. What do you fix?

Answer: Not included in the repository.

### 120. Your AI system works in English but fails for other languages. How do you add multilingual support?

Question: Your AI system works in English but fails for other languages. How do you add multilingual support?

Answer: Not included in the repository.

### 121. Your zero-shot cross-lingual transfer from English fails on other languages. How do you fix it?

Question: Your zero-shot cross-lingual transfer from English fails on other languages. How do you fix it?

Answer: Not included in the repository.

## Retrieval-Augmented Generation (RAG)

43 items. 29 include an answer link in the repository. 14 have no answer in the repository.

### 122. What is Retrieval-Augmented Generation (RAG), and why is it important?

Question: What is Retrieval-Augmented Generation (RAG), and why is it important?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does RAG work?](https://outcomeschool.com/blog/retrieval-augmented-generation-rag)

### 123. Explain the architecture of a basic RAG system.

Question: Explain the architecture of a basic RAG system.

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does RAG work?](https://outcomeschool.com/blog/retrieval-augmented-generation-rag)

### 124. What are the key components of a RAG pipeline?

Question: What are the key components of a RAG pipeline?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does RAG work?](https://outcomeschool.com/blog/retrieval-augmented-generation-rag)

### 125. What are chunking strategies, and how do you choose the right chunk size?

Question: What are chunking strategies, and how do you choose the right chunk size?

Answer: [Chunking Strategies for RAG](https://outcomeschool.com/blog/chunking-strategies-for-rag)

### 126. Compare fixed-size chunking, semantic chunking, and recursive chunking.

Question: Compare fixed-size chunking, semantic chunking, and recursive chunking.

Answer: [Chunking Strategies for RAG](https://outcomeschool.com/blog/chunking-strategies-for-rag)

### 127. What is Contextual Retrieval, and how does it improve RAG?

Question: What is Contextual Retrieval, and how does it improve RAG?

Answer: [How does Contextual Retrieval work?](https://outcomeschool.com/blog/how-does-contextual-retrieval-work)

### 128. What are embedding models, and how do they convert text to vectors?

Question: What are embedding models, and how do they convert text to vectors?

Answer: [What are Embeddings?](https://outcomeschool.com/blog/what-are-embeddings) and [How does an embedding model work?](https://outcomeschool.com/blog/embedding-model)

### 129. How do you choose an embedding model for your RAG system?

Question: How do you choose an embedding model for your RAG system?

Answer: Not included in the repository.

### 130. Explain Agentic RAG.

Question: Explain Agentic RAG.

Answer: [Agentic RAG](https://outcomeschool.com/blog/agentic-rag)

### 131. What is BM25, and how does it work?

Question: What is BM25, and how does it work?

Answer: [How does BM25 work?](https://outcomeschool.com/blog/bm25)

### 132. What is hybrid search, and why is it better than pure vector search?

Question: What is hybrid search, and why is it better than pure vector search?

Answer: [How does Hybrid Search work?](https://outcomeschool.com/blog/how-does-hybrid-search-work)

### 133. What is re-ranking, and how does it improve RAG retrieval quality?

Question: What is re-ranking, and how does it improve RAG retrieval quality?

Answer: [How does a Reranker work?](https://outcomeschool.com/blog/how-does-a-reranker-work)

### 134. What is ColBERT, and how does late interaction retrieval work?

Question: What is ColBERT, and how does late interaction retrieval work?

Answer: [ColBERT - Late Interaction Retrieval Explained](https://outcomeschool.com/blog/decoding-colbert)

### 135. Compare reranker architectures: cross-encoder, ColBERT, and LLM-based rerankers.

Question: Compare reranker architectures: cross-encoder, ColBERT, and LLM-based rerankers.

Answer: [How does a Reranker work?](https://outcomeschool.com/blog/how-does-a-reranker-work) and [ColBERT - Late Interaction Retrieval Explained](https://outcomeschool.com/blog/decoding-colbert)

### 136. How do you handle multi-document and multi-hop questions in RAG?

Question: How do you handle multi-document and multi-hop questions in RAG?

Answer: [Agentic RAG](https://outcomeschool.com/blog/agentic-rag) and [GraphRAG](https://outcomeschool.com/blog/graphrag)

### 137. What is the "lost in the middle" problem in RAG systems?

Question: What is the "lost in the middle" problem in RAG systems?

Answer: [The Lost in the Middle Problem in LLMs](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms)

### 138. How do you evaluate a RAG system? Explain faithfulness, relevance, and context precision/recall.

Question: How do you evaluate a RAG system? Explain faithfulness, relevance, and context precision/recall.

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation) and [How do you evaluate a RAG system?](https://outcomeschool.com/blog/rag-evaluation)

### 139. Explain Self-RAG. How does the model decide when to retrieve?

Question: Explain Self-RAG. How does the model decide when to retrieve?

Answer: [Agentic RAG](https://outcomeschool.com/blog/agentic-rag)

### 140. What is GraphRAG, and when would you use it over traditional RAG?

Question: What is GraphRAG, and when would you use it over traditional RAG?

Answer: [GraphRAG](https://outcomeschool.com/blog/graphrag)

### 141. Vectorless RAG

Question: Vectorless RAG

Answer: [Vectorless RAG](https://outcomeschool.com/blog/vectorless-rag)

### 142. How do you handle structured data (tables, SQL databases) in a RAG pipeline?

Question: How do you handle structured data (tables, SQL databases) in a RAG pipeline?

Answer: [How does Text-to-SQL work with LLMs?](https://outcomeschool.com/blog/text-to-sql)

### 143. What are the common failure modes of RAG systems, and how do you debug them?

Question: What are the common failure modes of RAG systems, and how do you debug them?

Answer: Not included in the repository.

### 144. How do you handle document updates and maintain freshness in a RAG system?

Question: How do you handle document updates and maintain freshness in a RAG system?

Answer: Not included in the repository.

### 145. How do you optimize RAG for latency in production?

Question: How do you optimize RAG for latency in production?

Answer: Not included in the repository.

### 146. What is the role of metadata filtering in RAG systems?

Question: What is the role of metadata filtering in RAG systems?

Answer: [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work)

### 147. Compare RAG vs fine-tuning. When would you use each?

Question: Compare RAG vs fine-tuning. When would you use each?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [RAG vs Fine-Tuning](https://outcomeschool.com/blog/rag-vs-fine-tuning)

### 148. Long context windows keep getting cheaper. When should you use retrieval (RAG) vs putting everything in the context window?

Question: Long context windows keep getting cheaper. When should you use retrieval (RAG) vs putting everything in the context window?

Answer: [The Lost in the Middle Problem in LLMs](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms) and [RAG vs CAG](https://outcomeschool.com/blog/rag-vs-cag)

### 149. What is query transformation in RAG (HyDE, query decomposition, step-back prompting)?

Question: What is query transformation in RAG (HyDE, query decomposition, step-back prompting)?

Answer: [How does HyDE work in RAG?](https://outcomeschool.com/blog/how-does-hyde-work) and [How do Query Rewriting and Multi-Query Retrieval work?](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work)

### 150. How do you implement citation and source attribution in RAG?

Question: How do you implement citation and source attribution in RAG?

Answer: Not included in the repository.

### 151. How do you scale a RAG system to millions of documents?

Question: How do you scale a RAG system to millions of documents?

Answer: [How does Approximate Nearest Neighbor (ANN) search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work)

### 152. What is parent-child chunking, and how does it improve retrieval?

Question: What is parent-child chunking, and how does it improve retrieval?

Answer: [Chunking Strategies for RAG](https://outcomeschool.com/blog/chunking-strategies-for-rag)

### 153. Your RAG system is hallucinating despite having the right context. How do you fix it?

Question: Your RAG system is hallucinating despite having the right context. How do you fix it?

Answer: Not included in the repository.

### 154. Your RAG chunk overlap causes redundant results. How do you reduce redundancy?

Question: Your RAG chunk overlap causes redundant results. How do you reduce redundancy?

Answer: Not included in the repository.

### 155. Your RAG retrieval is too slow with a large knowledge base. How do you speed it up?

Question: Your RAG retrieval is too slow with a large knowledge base. How do you speed it up?

Answer: [How does Approximate Nearest Neighbor (ANN) search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work)

### 156. Your RAG system returns duplicate results. How do you deduplicate?

Question: Your RAG system returns duplicate results. How do you deduplicate?

Answer: Not included in the repository.

### 157. Your RAG system needs per-user access control on internal documents. How do you implement it?

Question: Your RAG system needs per-user access control on internal documents. How do you implement it?

Answer: Not included in the repository.

### 158. Your RAG system fails on domain-specific jargon. How do you fix it?

Question: Your RAG system fails on domain-specific jargon. How do you fix it?

Answer: [How does Hybrid Search work?](https://outcomeschool.com/blog/how-does-hybrid-search-work)

### 159. Your text-only RAG system now needs to handle images and tables. How do you extend it?

Question: Your text-only RAG system now needs to handle images and tables. How do you extend it?

Answer: Not included in the repository.

### 160. Your RAG knowledge base gets updated frequently and needs versioning. How do you manage it?

Question: Your RAG knowledge base gets updated frequently and needs versioning. How do you manage it?

Answer: Not included in the repository.

### 161. Your RAG system fails on multi-hop questions that require combining multiple facts. How do you fix it?

Question: Your RAG system fails on multi-hop questions that require combining multiple facts. How do you fix it?

Answer: [Agentic RAG](https://outcomeschool.com/blog/agentic-rag) and [GraphRAG](https://outcomeschool.com/blog/graphrag)

### 162. Your enterprise RAG system returns contradictory answers from different source documents. How do you resolve conflicts?

Question: Your enterprise RAG system returns contradictory answers from different source documents. How do you resolve conflicts?

Answer: Not included in the repository.

### 163. Your RAG system returns outdated answers from an evolving knowledge base. How do you keep it current?

Question: Your RAG system returns outdated answers from an evolving knowledge base. How do you keep it current?

Answer: Not included in the repository.

### 164. Your RAG system struggles with PDF documents containing tables and layouts. How do you fix PDF parsing?

Question: Your RAG system struggles with PDF documents containing tables and layouts. How do you fix PDF parsing?

Answer: Not included in the repository.

## AI Agents and Agentic Systems

61 items. 48 include an answer link in the repository. 13 have no answer in the repository.

### 165. What is an AI agent, and how does it differ from a simple LLM call?

Question: What is an AI agent, and how does it differ from a simple LLM call?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk), [AI Agent Explained](https://outcomeschool.com/blog/ai-agent) and [LLM vs AI Agent](https://outcomeschool.com/blog/llm-vs-ai-agent)

### 166. What is the difference between an AI agent and a chatbot?

Question: What is the difference between an AI agent and a chatbot?

Answer: [AI Agent vs Chatbot](https://outcomeschool.com/blog/ai-agent-vs-chatbot)

### 167. What is the difference between an AI agent and Agentic AI?

Question: What is the difference between an AI agent and Agentic AI?

Answer: [AI Agent vs Agentic AI](https://outcomeschool.com/blog/ai-agent-vs-agentic-ai)

### 168. What is Agentic AI, and how is it different from Generative AI?

Question: What is Agentic AI, and how is it different from Generative AI?

Answer: [What is Agentic AI? Agentic AI vs Generative AI Explained](https://outcomeschool.com/blog/agentic-ai-vs-generative-ai)

### 169. AI Agent Memory

Question: AI Agent Memory

Answer: [AI Agent Memory](https://outcomeschool.com/blog/ai-agent-memory)

### 170. Harness Engineering in AI

Question: Harness Engineering in AI

Answer: [Harness Engineering in AI](https://outcomeschool.com/blog/harness-engineering-in-ai)

### 171. What matters more for an agentic coding tool like Claude Code: the model or the harness?

Question: What matters more for an agentic coding tool like Claude Code: the model or the harness?

Answer: [Harness Engineering in AI](https://outcomeschool.com/blog/harness-engineering-in-ai) and [How does Claude Code work?](https://outcomeschool.com/blog/how-does-claude-code-work)

### 172. Explain the ReAct (Reasoning + Acting) agent architecture.

Question: Explain the ReAct (Reasoning + Acting) agent architecture.

Answer: [ReAct Agent](https://outcomeschool.com/blog/react-agent)

### 173. What is the Plan-and-Execute agent pattern?

Question: What is the Plan-and-Execute agent pattern?

Answer: [Plan-and-Execute Agent](https://outcomeschool.com/blog/plan-and-execute-agent)

### 174. What is tool use (function calling) in LLMs, and how does it enable agents?

Question: What is tool use (function calling) in LLMs, and how does it enable agents?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does Function Calling work in LLMs?](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms)

### 175. What is the difference between structured output and function calling?

Question: What is the difference between structured output and function calling?

Answer: [How does Function Calling work in LLMs?](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms)

### 176. How do you design and define tools for an AI agent?

Question: How do you design and define tools for an AI agent?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 177. How does an agent decide when to call a tool versus answering from its own knowledge?

Question: How does an agent decide when to call a tool versus answering from its own knowledge?

Answer: Not included in the repository.

### 178. What is the difference between single-agent and multi-agent systems?

Question: What is the difference between single-agent and multi-agent systems?

Answer: [Multi-Agent Systems](https://outcomeschool.com/blog/multi-agent-systems)

### 179. When do multi-agent systems break down, and when is a single agent the better choice?

Question: When do multi-agent systems break down, and when is a single agent the better choice?

Answer: [Multi-Agent Systems](https://outcomeschool.com/blog/multi-agent-systems)

### 180. What is Model Context Protocol (MCP), and how does it standardize tool integration?

Question: What is Model Context Protocol (MCP), and how does it standardize tool integration?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [What is MCP (Model Context Protocol)?](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol)

### 181. How does MCP differ from traditional function calling?

Question: How does MCP differ from traditional function calling?

Answer: [What is MCP (Model Context Protocol)?](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol) and [How does Function Calling work in LLMs?](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms)

### 182. What is the difference between MCP and an API?

Question: What is the difference between MCP and an API?

Answer: [MCP vs API](https://outcomeschool.com/blog/mcp-vs-api)

### 183. What is the A2A (Agent-to-Agent) Protocol, and how is it different from MCP?

Question: What is the A2A (Agent-to-Agent) Protocol, and how is it different from MCP?

Answer: [How does the Agent-to-Agent (A2A) Protocol work?](https://outcomeschool.com/blog/agent-to-agent-protocol-a2a) and [MCP vs A2A](https://outcomeschool.com/blog/mcp-vs-a2a)

### 184. What are AI SubAgents?

Question: What are AI SubAgents?

Answer: [AI SubAgents](https://outcomeschool.com/blog/ai-subagents)

### 185. What are the different types of agent memory (short-term, long-term, episodic)?

Question: What are the different types of agent memory (short-term, long-term, episodic)?

Answer: [AI Agent Memory](https://outcomeschool.com/blog/ai-agent-memory)

### 186. How do you handle agent failures and implement error recovery?

Question: How do you handle agent failures and implement error recovery?

Answer: Not included in the repository.

### 187. What is an agent loop, and how does it decide when to stop?

Question: What is an agent loop, and how does it decide when to stop?

Answer: [AI Agent Loop](https://outcomeschool.com/blog/ai-agent-loop)

### 188. Context Engineering

Question: Context Engineering

Answer: [Context Engineering](https://outcomeschool.com/blog/context-engineering)

### 189. How does context compaction work?

Question: How does context compaction work?

Answer: [How does context compaction work?](https://outcomeschool.com/blog/how-does-context-compaction-work)

### 190. Loop Engineering

Question: Loop Engineering

Answer: [Loop Engineering](https://outcomeschool.com/blog/what-is-loop-engineering)

### 191. Graph Engineering

Question: Graph Engineering

Answer: [Graph Engineering](https://outcomeschool.com/blog/what-is-graph-engineering)

### 192. How AI Agents Communicate?

Question: How AI Agents Communicate?

Answer: [How AI Agents Communicate](https://outcomeschool.com/blog/how-ai-agents-communicate)

### 193. What are Agent Skills?

Question: What are Agent Skills?

Answer: [What are Agent Skills?](https://outcomeschool.com/blog/what-are-agent-skills)

### 194. What is the difference between MCP and Agent Skills?

Question: What is the difference between MCP and Agent Skills?

Answer: [MCP vs Agent Skills](https://outcomeschool.com/blog/mcp-vs-agent-skills)

### 195. How do you evaluate and test AI agents?

Question: How do you evaluate and test AI agents?

Answer: [AI Agent Evaluation](https://outcomeschool.com/blog/ai-agent-evaluation)

### 196. What are the security risks of agentic systems, and how do you mitigate them?

Question: What are the security risks of agentic systems, and how do you mitigate them?

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms) and [How do we secure AI Agents? Tool Poisoning, Sandboxing, and Least Privilege Explained](https://outcomeschool.com/blog/ai-agent-security)

### 197. Your agent reads untrusted content (emails, web pages, documents) and can call tools. How do you prevent indirect prompt injection and data exfiltration?

Question: Your agent reads untrusted content (emails, web pages, documents) and can call tools. How do you prevent indirect prompt injection and data exfiltration?

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms) and [How do we secure AI Agents? Tool Poisoning, Sandboxing, and Least Privilege Explained](https://outcomeschool.com/blog/ai-agent-security)

### 198. What is the difference between reactive and proactive agents?

Question: What is the difference between reactive and proactive agents?

Answer: Not included in the repository.

### 199. How do you manage token consumption and cost in long-running agent workflows?

Question: How do you manage token consumption and cost in long-running agent workflows?

Answer: [How does context compaction work?](https://outcomeschool.com/blog/how-does-context-compaction-work) and [How would you reduce the token consumption?](https://www.linkedin.com/posts/pallavi-shekhar_ai-aiagents-machinelearning-activity-7439550125015994368-LTmE)

### 200. What is the human-in-the-loop pattern for agents, and when is it needed?

Question: What is the human-in-the-loop pattern for agents, and when is it needed?

Answer: [How do Human-in-the-Loop agents work?](https://outcomeschool.com/blog/human-in-the-loop-agents)

### 201. How do you implement guardrails for AI agents to prevent harmful actions?

Question: How do you implement guardrails for AI agents to prevent harmful actions?

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 202. What is agent reflection, and how does it improve agent performance?

Question: What is agent reflection, and how does it improve agent performance?

Answer: [Reflection Agent](https://outcomeschool.com/blog/reflection-agent)

### 203. What is the difference between code-generating agents and tool-calling agents?

Question: What is the difference between code-generating agents and tool-calling agents?

Answer: Not included in the repository.

### 204. How do you handle multi-modal inputs and outputs in agentic systems?

Question: How do you handle multi-modal inputs and outputs in agentic systems?

Answer: Not included in the repository.

### 205. How do you implement state management in complex agent workflows?

Question: How do you implement state management in complex agent workflows?

Answer: [How does LangGraph work?](https://outcomeschool.com/blog/how-does-langgraph-work)

### 206. How do you build a customer support agent with escalation logic?

Question: How do you build a customer support agent with escalation logic?

Answer: [How does a voice agent transfer a call to a human with context?](https://outcomeschool.com/blog/call-transfer-with-context)

### 207. What is agent orchestration, and how do you implement it?

Question: What is agent orchestration, and how do you implement it?

Answer: [AI Orchestration](https://outcomeschool.com/blog/ai-orchestration)

### 208. What is Sakana Fugu, and how does it orchestrate a team of AI models?

Question: What is Sakana Fugu, and how does it orchestrate a team of AI models?

Answer: [Sakana Fugu - The Technical Report Explained](https://outcomeschool.com/blog/decoding-sakana-fugu)

### 209. How do you build a code execution agent safely using sandboxed environments?

Question: How do you build a code execution agent safely using sandboxed environments?

Answer: Not included in the repository.

### 210. Your AI agent is stuck in an infinite loop. How do you detect and break the cycle?

Question: Your AI agent is stuck in an infinite loop. How do you detect and break the cycle?

Answer: [Fix an infinite loop in an AI agent](https://www.linkedin.com/posts/pallavi-shekhar_ai-aiagents-machinelearning-share-7440257380707364864-5Ycc)

### 211. Your AI agent gets conflicting answers from different tools. How does it reconcile them?

Question: Your AI agent gets conflicting answers from different tools. How does it reconcile them?

Answer: Not included in the repository.

### 212. Your AI agent burns too many tokens per task. How do you reduce token consumption?

Question: Your AI agent burns too many tokens per task. How do you reduce token consumption?

Answer: [How would you reduce the token consumption?](https://www.linkedin.com/posts/pallavi-shekhar_ai-aiagents-machinelearning-activity-7439550125015994368-LTmE)

### 213. Your AI agent keeps exceeding its budget per task. How do you enforce budget limits?

Question: Your AI agent keeps exceeding its budget per task. How do you enforce budget limits?

Answer: [AI Agent Loop](https://outcomeschool.com/blog/ai-agent-loop)

### 214. Your AI agent hallucinates tool capabilities and passes wrong inputs. How do you fix it?

Question: Your AI agent hallucinates tool capabilities and passes wrong inputs. How do you fix it?

Answer: Not included in the repository.

### 215. Your AI agent deleted a production database. How do you prevent irreversible actions?

Question: Your AI agent deleted a production database. How do you prevent irreversible actions?

Answer: Not included in the repository.

### 216. Your AI agent has many tools, but keeps picking the wrong one. How do you improve tool selection?

Question: Your AI agent has many tools, but keeps picking the wrong one. How do you improve tool selection?

Answer: Not included in the repository.

### 217. Your AI agent takes too long to complete a task. How do you speed it up?

Question: Your AI agent takes too long to complete a task. How do you speed it up?

Answer: Not included in the repository.

### 218. Your long-running agent drifts after hours and confidently works on the wrong thing. How do you diagnose and fix it?

Question: Your long-running agent drifts after hours and confidently works on the wrong thing. How do you diagnose and fix it?

Answer: Not included in the repository.

### 219. Your LLM selects the right tool but extracts the wrong parameters. How do you fix parameter extraction?

Question: Your LLM selects the right tool but extracts the wrong parameters. How do you fix parameter extraction?

Answer: Not included in the repository.

### 220. How do Computer-Use Agents work?

Question: How do Computer-Use Agents work?

Answer: [How do Computer-Use Agents work?](https://outcomeschool.com/blog/how-do-computer-use-agents-work)

### 221. How do Browser Agents work?

Question: How do Browser Agents work?

Answer: [How do Browser Agents work?](https://outcomeschool.com/blog/how-do-browser-agents-work)

### 222. How does LangChain work?

Question: How does LangChain work?

Answer: [How does LangChain work?](https://outcomeschool.com/blog/how-does-langchain-work)

### 223. How does LangGraph work?

Question: How does LangGraph work?

Answer: [How does LangGraph work?](https://outcomeschool.com/blog/how-does-langgraph-work)

### 224. What is the difference between LangChain, LangGraph, and LangSmith?

Question: What is the difference between LangChain, LangGraph, and LangSmith?

Answer: [LangChain vs LangGraph vs LangSmith](https://outcomeschool.com/blog/langchain-vs-langgraph-vs-langsmith)

### 225. What is OKF (Open Knowledge Format)?

Question: What is OKF (Open Knowledge Format)?

Answer: [What is OKF (Open Knowledge Format)?](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format)

## Fine-Tuning and Model Adaptation

35 items. 28 include an answer link in the repository. 7 have no answer in the repository.

### 226. What is fine-tuning, and when should you fine-tune an LLM?

Question: What is fine-tuning, and when should you fine-tune an LLM?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 227. Explain the difference between full fine-tuning and parameter-efficient fine-tuning (PEFT).

Question: Explain the difference between full fine-tuning and parameter-efficient fine-tuning (PEFT).

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 228. What is LoRA (Low-Rank Adaptation), and how does it work?

Question: What is LoRA (Low-Rank Adaptation), and how does it work?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 229. What is QLoRA, and how does it enable fine-tuning on consumer hardware?

Question: What is QLoRA, and how does it enable fine-tuning on consumer hardware?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does QLoRA fine-tune on one GPU?](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora)

### 230. How does fine-tuning work?

Question: How does fine-tuning work?

Answer: [How does fine-tuning work?](https://outcomeschool.com/blog/how-does-fine-tuning-work)

### 231. Explain Prefix Tuning and Prompt Tuning. How are they different from LoRA?

Question: Explain Prefix Tuning and Prompt Tuning. How are they different from LoRA?

Answer: [How does Prefix Tuning work?](https://outcomeschool.com/blog/how-does-prefix-tuning-work)

### 232. What is adapter-based fine-tuning?

Question: What is adapter-based fine-tuning?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 233. Explain the difference between pre-training, supervised fine-tuning (SFT), and preference optimization (RLHF/DPO).

Question: Explain the difference between pre-training, supervised fine-tuning (SFT), and preference optimization (RLHF/DPO).

Answer: [Decoding InstructGPT](https://outcomeschool.com/blog/decoding-instructgpt) and [How does Pretraining work?](https://outcomeschool.com/blog/llm-pretraining) and [How does Instruction Tuning work?](https://outcomeschool.com/blog/instruction-tuning)

### 234. What is RLHF (Reinforcement Learning from Human Feedback), and how is it used to align LLMs?

Question: What is RLHF (Reinforcement Learning from Human Feedback), and how is it used to align LLMs?

Answer: [Reinforcement Learning from Human Feedback (RLHF)](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf)

### 235. What is a reward model, and how is it trained?

Question: What is a reward model, and how is it trained?

Answer: [What is a Reward Model and How Is It Trained?](https://outcomeschool.com/blog/reward-model)

### 236. What is the difference between a Process Reward Model (PRM) and an Outcome Reward Model (ORM)?

Question: What is the difference between a Process Reward Model (PRM) and an Outcome Reward Model (ORM)?

Answer: [How do Process Reward Models (PRMs) work?](https://outcomeschool.com/blog/process-reward-model-prm)

### 237. What is Deep RL from Human Preferences, the paper that started RLHF?

Question: What is Deep RL from Human Preferences, the paper that started RLHF?

Answer: [Deep RL from Human Preferences](https://outcomeschool.com/blog/decoding-deep-rl-from-human-preferences)

### 238. Why did DPO displace PPO-based RLHF at many labs? When is online RL still better?

Question: Why did DPO displace PPO-based RLHF at many labs? When is online RL still better?

Answer: [Direct Preference Optimization (DPO)](https://outcomeschool.com/blog/direct-preference-optimization-dpo) and [Proximal Policy Optimization (PPO)](https://outcomeschool.com/blog/proximal-policy-optimization-ppo)

### 239. What is instruction tuning, and why is it important for chat models?

Question: What is instruction tuning, and why is it important for chat models?

Answer: [Decoding InstructGPT](https://outcomeschool.com/blog/decoding-instructgpt) and [How does Instruction Tuning work?](https://outcomeschool.com/blog/instruction-tuning)

### 240. How do you prepare a dataset for fine-tuning an LLM?

Question: How do you prepare a dataset for fine-tuning an LLM?

Answer: Not included in the repository.

### 241. What is catastrophic forgetting, and how do you prevent it during fine-tuning?

Question: What is catastrophic forgetting, and how do you prevent it during fine-tuning?

Answer: [Continual Learning in LLMs](https://outcomeschool.com/blog/continual-learning-in-llms)

### 242. When should you choose fine-tuning over RAG over prompt engineering?

Question: When should you choose fine-tuning over RAG over prompt engineering?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk)

### 243. How do you evaluate a fine-tuned model's performance?

Question: How do you evaluate a fine-tuned model's performance?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 244. What is synthetic data generation, and how do you use it for fine-tuning?

Question: What is synthetic data generation, and how do you use it for fine-tuning?

Answer: [How does Synthetic Data train LLMs?](https://outcomeschool.com/blog/synthetic-data-for-llms)

### 245. What are the key hyperparameters for fine-tuning (learning rate, epochs, batch size, LoRA rank)?

Question: What are the key hyperparameters for fine-tuning (learning rate, epochs, batch size, LoRA rank)?

Answer: [LoRA - Low-Rank Adaptation of LLMs](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms)

### 246. Do the GPU memory math for full fine-tuning a 7B model in bf16 with Adam. Now with LoRA and QLoRA.

Question: Do the GPU memory math for full fine-tuning a 7B model in bf16 with Adam. Now with LoRA and QLoRA.

Answer: Not included in the repository.

### 247. How do you fine-tune a model for a specific domain (legal, medical, finance)?

Question: How do you fine-tune a model for a specific domain (legal, medical, finance)?

Answer: [How does domain adaptation work?](https://outcomeschool.com/blog/domain-adaptation)

### 248. What is continual pre-training, and when would you use it?

Question: What is continual pre-training, and when would you use it?

Answer: Not included in the repository.

### 249. How do you merge multiple LoRA adapters?

Question: How do you merge multiple LoRA adapters?

Answer: [LoRA - Low-Rank Adaptation of LLMs](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms)

### 250. What is model merging, and how do methods like SLERP, TIES, and DARE work?

Question: What is model merging, and how do methods like SLERP, TIES, and DARE work?

Answer: [How does Model Merging work?](https://outcomeschool.com/blog/model-merging)

### 251. What is the difference between SFT (Supervised Fine-Tuning) and alignment training?

Question: What is the difference between SFT (Supervised Fine-Tuning) and alignment training?

Answer: [Decoding InstructGPT](https://outcomeschool.com/blog/decoding-instructgpt)

### 252. What is RLAIF (RL from AI Feedback), and how does it differ from RLHF?

Question: What is RLAIF (RL from AI Feedback), and how does it differ from RLHF?

Answer: [What is RLAIF? Reinforcement Learning from AI Feedback Explained](https://outcomeschool.com/blog/reinforcement-learning-from-ai-feedback-rlaif)

### 253. What is Constitutional AI, and how does it differ from RLHF?

Question: What is Constitutional AI, and how does it differ from RLHF?

Answer: Not included in the repository.

### 254. What is RLVR (Reinforcement Learning with Verifiable Rewards), and when does it beat a learned reward model?

Question: What is RLVR (Reinforcement Learning with Verifiable Rewards), and when does it beat a learned reward model?

Answer: [Group Relative Policy Optimization (GRPO)](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo) and [What is Reinforcement Learning with Verifiable Rewards (RLVR)?](https://outcomeschool.com/blog/reinforcement-learning-with-verifiable-rewards-rlvr)

### 255. What is knowledge distillation for fine-tuning, and what are the legal considerations?

Question: What is knowledge distillation for fine-tuning, and what are the legal considerations?

Answer: [How does Knowledge Distillation work?](https://outcomeschool.com/blog/how-does-knowledge-distillation-work)

### 256. Your fine-tuned LLM produces factually wrong outputs due to training data quality issues. How do you fix it?

Question: Your fine-tuned LLM produces factually wrong outputs due to training data quality issues. How do you fix it?

Answer: Not included in the repository.

### 257. You must choose between LoRA and full fine-tuning for a domain-specific assistant. How do you decide?

Question: You must choose between LoRA and full fine-tuning for a domain-specific assistant. How do you decide?

Answer: [LoRA - Low-Rank Adaptation of LLMs](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms)

### 258. Your fine-tuned model memorized training data verbatim instead of learning patterns. How do you fix overfitting?

Question: Your fine-tuned model memorized training data verbatim instead of learning patterns. How do you fix overfitting?

Answer: Not included in the repository.

### 259. Your fine-tuned LLM forgot its general capabilities after domain-specific fine-tuning. How do you fix catastrophic forgetting?

Question: Your fine-tuned LLM forgot its general capabilities after domain-specific fine-tuning. How do you fix catastrophic forgetting?

Answer: [Continual Learning in LLMs](https://outcomeschool.com/blog/continual-learning-in-llms)

### 260. Your RLHF preference data has low annotator agreement. How do you ensure data quality?

Question: Your RLHF preference data has low annotator agreement. How do you ensure data quality?

Answer: Not included in the repository.

## Vector Databases and Embeddings

29 items. 20 include an answer link in the repository. 9 have no answer in the repository.

### 261. What are embeddings in the context of AI engineering?

Question: What are embeddings in the context of AI engineering?

Answer: [Embeddings in Machine Learning](https://www.youtube.com/watch?v=LedXW6xl21s)

### 262. How do embedding models convert text to vectors?

Question: How do embedding models convert text to vectors?

Answer: [What are Embeddings?](https://outcomeschool.com/blog/what-are-embeddings) and [How does an embedding model work?](https://outcomeschool.com/blog/embedding-model)

### 263. What is Contrastive Learning, and how is it used to train embedding models?

Question: What is Contrastive Learning, and how is it used to train embedding models?

Answer: [What is Contrastive Learning?](https://outcomeschool.com/blog/contrastive-learning)

### 264. What is the difference between sparse and dense embeddings?

Question: What is the difference between sparse and dense embeddings?

Answer: [How do sparse and dense embeddings differ?](https://outcomeschool.com/blog/sparse-vs-dense-embeddings)

### 265. What are Matryoshka embeddings, and how does Matryoshka Representation Learning work?

Question: What are Matryoshka embeddings, and how does Matryoshka Representation Learning work?

Answer: [How does Matryoshka Representation Learning work?](https://outcomeschool.com/blog/matryoshka-representation-learning)

### 266. Explain cosine similarity, dot product, and Euclidean distance for vector search.

Question: Explain cosine similarity, dot product, and Euclidean distance for vector search.

Answer: [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work) and [How does Cosine Similarity work?](https://outcomeschool.com/blog/cosine-similarity)

### 267. What is a vector database, and how does it differ from a traditional database?

Question: What is a vector database, and how does it differ from a traditional database?

Answer: [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work) and [Vector Database vs Relational Database](https://outcomeschool.com/blog/vector-database-vs-relational-database)

### 268. How does Approximate Nearest Neighbor (ANN) search work?

Question: How does Approximate Nearest Neighbor (ANN) search work?

Answer: [How does Approximate Nearest Neighbor (ANN) search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work)

### 269. How does HNSW work?

Question: How does HNSW work?

Answer: [How does HNSW work?](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw)

### 270. How does Product Quantization (PQ) work?

Question: How does Product Quantization (PQ) work?

Answer: [How does Product Quantization work?](https://outcomeschool.com/blog/product-quantization)

### 271. Compare HNSW, IVF, and flat indexes. How do you pick one, and what does recall@k cost in latency?

Question: Compare HNSW, IVF, and flat indexes. How do you pick one, and what does recall@k cost in latency?

Answer: [How does Approximate Nearest Neighbor (ANN) search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work) and [How does HNSW work?](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw)

### 272. How does an Embedding Cache work?

Question: How does an Embedding Cache work?

Answer: [How does an Embedding Cache work?](https://outcomeschool.com/blog/how-does-an-embedding-cache-work)

### 273. How do you choose the right embedding model for your use case?

Question: How do you choose the right embedding model for your use case?

Answer: Not included in the repository.

### 274. What is embedding dimensionality, and how does it affect performance and cost?

Question: What is embedding dimensionality, and how does it affect performance and cost?

Answer: Not included in the repository.

### 275. How do you handle embedding drift when the embedding model is updated?

Question: How do you handle embedding drift when the embedding model is updated?

Answer: Not included in the repository.

### 276. What are multi-modal embeddings, and how are they generated?

Question: What are multi-modal embeddings, and how are they generated?

Answer: [Multimodal AI](https://outcomeschool.com/blog/multimodal-ai)

### 277. How do you index and query multi-tenant data in a vector database?

Question: How do you index and query multi-tenant data in a vector database?

Answer: Not included in the repository.

### 278. What is quantization of embeddings, and how does it reduce storage costs?

Question: What is quantization of embeddings, and how does it reduce storage costs?

Answer: [How does Product Quantization work?](https://outcomeschool.com/blog/product-quantization)

### 279. How do you benchmark and evaluate embedding model quality?

Question: How do you benchmark and evaluate embedding model quality?

Answer: Not included in the repository.

### 280. What is the role of metadata in vector databases?

Question: What is the role of metadata in vector databases?

Answer: [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work)

### 281. How do you handle large-scale vector search with billions of vectors?

Question: How do you handle large-scale vector search with billions of vectors?

Answer: [How does Approximate Nearest Neighbor (ANN) search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work)

### 282. What is hybrid search (combining keyword search with vector search)?

Question: What is hybrid search (combining keyword search with vector search)?

Answer: [How does Hybrid Search work?](https://outcomeschool.com/blog/how-does-hybrid-search-work)

### 283. How do you fine-tune an embedding model for a specific domain?

Question: How do you fine-tune an embedding model for a specific domain?

Answer: [What is Contrastive Learning?](https://outcomeschool.com/blog/contrastive-learning)

### 284. Your vector database for RAG is consuming too much memory. How do you reduce it?

Question: Your vector database for RAG is consuming too much memory. How do you reduce it?

Answer: [How does Product Quantization work?](https://outcomeschool.com/blog/product-quantization)

### 285. Your vector database cannot scale to millions of embeddings. How do you fix the bottleneck?

Question: Your vector database cannot scale to millions of embeddings. How do you fix the bottleneck?

Answer: [How does Approximate Nearest Neighbor (ANN) search work?](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work)

### 286. Your new embedding model has different dimensions from the existing vectors in production. How do you handle the mismatch?

Question: Your new embedding model has different dimensions from the existing vectors in production. How do you handle the mismatch?

Answer: Not included in the repository.

### 287. Your vector search returns irrelevant results despite high similarity scores. How do you fix it?

Question: Your vector search returns irrelevant results despite high similarity scores. How do you fix it?

Answer: Not included in the repository.

### 288. You deployed a new embedding model, and search quality crashed overnight. How do you handle embedding drift?

Question: You deployed a new embedding model, and search quality crashed overnight. How do you handle embedding drift?

Answer: Not included in the repository.

### 289. Your semantic search fails for short queries. How do you improve it?

Question: Your semantic search fails for short queries. How do you improve it?

Answer: Not included in the repository.

## AI System Design

49 items. 14 include an answer link in the repository. 35 have no answer in the repository.

### 290. Design a Real-Time Voice AI Agent

Question: Design a Real-Time Voice AI Agent

Answer: [Design a Real-Time Voice AI Agent](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent)

### 291. Design ChatGPT: Training to Serving (End to End)

Question: Design ChatGPT: Training to Serving (End to End)

Answer: Not included in the repository.

### 292. Design a RAG System (Chat with Your Documents)

Question: Design a RAG System (Chat with Your Documents)

Answer: Not included in the repository.

### 293. Design an enterprise RAG assistant over 10M documents with per-user permissions.

Question: Design an enterprise RAG assistant over 10M documents with per-user permissions.

Answer: Not included in the repository.

### 294. Design Memory for a Personal AI Assistant

Question: Design Memory for a Personal AI Assistant

Answer: [AI Agent Memory](https://outcomeschool.com/blog/ai-agent-memory) and [How does ChatGPT remember you?](https://outcomeschool.com/blog/how-does-chatgpt-remember-you)

### 295. Design a Deep Research Agent

Question: Design a Deep Research Agent

Answer: [How does a deep research agent work?](https://outcomeschool.com/blog/deep-research-agent)

### 296. Design a Multi-Agent Customer Support System

Question: Design a Multi-Agent Customer Support System

Answer: [Multi-Agent Systems](https://outcomeschool.com/blog/multi-agent-systems)

### 297. Design an On-Device AI Assistant

Question: Design an On-Device AI Assistant

Answer: [Cloud vs On-Device Model Deployment](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment) and [How does llama.cpp run LLMs on everyday hardware?](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware)

### 298. Design a Multimodal Search System (Text, Image, Video)

Question: Design a Multimodal Search System (Text, Image, Video)

Answer: Not included in the repository.

### 299. Design an LLM Inference Platform (vLLM-as-a-Service)

Question: Design an LLM Inference Platform (vLLM-as-a-Service)

Answer: [How does vLLM work?](https://outcomeschool.com/blog/how-does-vllm-work) and [LLM Inference Optimization](https://outcomeschool.com/blog/llm-inference-optimization)

### 300. Design an LLM Evaluation Platform

Question: Design an LLM Evaluation Platform

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 301. Design a Text-to-Image Generation Service (Midjourney-like)

Question: Design a Text-to-Image Generation Service (Midjourney-like)

Answer: Not included in the repository.

### 302. Design a Music Generation Service (Suno-like)

Question: Design a Music Generation Service (Suno-like)

Answer: Not included in the repository.

### 303. Design a Video Generation Service (Sora-like)

Question: Design a Video Generation Service (Sora-like)

Answer: Not included in the repository.

### 304. Design an AI Coding Agent.

Question: Design an AI Coding Agent.

Answer: [How does Claude Code work?](https://outcomeschool.com/blog/how-does-claude-code-work) and [How does Cursor work?](https://outcomeschool.com/blog/how-does-cursor-work)

### 305. Design a code generation and review system.

Question: Design a code generation and review system.

Answer: Not included in the repository.

### 306. Design a content moderation system using AI.

Question: Design a content moderation system using AI.

Answer: Not included in the repository.

### 307. Design a real-time AI recommendation system.

Question: Design a real-time AI recommendation system.

Answer: Not included in the repository.

### 308. Design an AI-powered email assistant.

Question: Design an AI-powered email assistant.

Answer: Not included in the repository.

### 309. Design a medical diagnosis assistant using AI.

Question: Design a medical diagnosis assistant using AI.

Answer: Not included in the repository.

### 310. Design a fraud detection system powered by LLMs.

Question: Design a fraud detection system powered by LLMs.

Answer: Not included in the repository.

### 311. Design an AI-powered data extraction pipeline from unstructured documents.

Question: Design an AI-powered data extraction pipeline from unstructured documents.

Answer: Not included in the repository.

### 312. Design a Text-to-SQL system over a data warehouse with thousands of tables.

Question: Design a Text-to-SQL system over a data warehouse with thousands of tables.

Answer: [How does Text-to-SQL work with LLMs?](https://outcomeschool.com/blog/text-to-sql)

### 313. Design a personalized learning assistant.

Question: Design a personalized learning assistant.

Answer: Not included in the repository.

### 314. Design an AI system for automated code migration.

Question: Design an AI system for automated code migration.

Answer: Not included in the repository.

### 315. Design an AI-powered legal document review system.

Question: Design an AI-powered legal document review system.

Answer: Not included in the repository.

### 316. Design a conversational AI system with memory across sessions.

Question: Design a conversational AI system with memory across sessions.

Answer: [AI Agent Memory](https://outcomeschool.com/blog/ai-agent-memory) and [How does ChatGPT remember you?](https://outcomeschool.com/blog/how-does-chatgpt-remember-you)

### 317. How do you design for latency vs quality trade-offs in AI systems?

Question: How do you design for latency vs quality trade-offs in AI systems?

Answer: Not included in the repository.

### 318. How do you implement caching strategies for LLM applications?

Question: How do you implement caching strategies for LLM applications?

Answer: [How does Prompt Caching work?](https://outcomeschool.com/blog/how-does-prompt-caching-work) and [How does Semantic Caching work?](https://outcomeschool.com/blog/how-does-semantic-caching-work)

### 319. How do you design rate limiting and cost management for AI APIs?

Question: How do you design rate limiting and cost management for AI APIs?

Answer: Not included in the repository.

### 320. How do you handle failover and fallback strategies for AI systems?

Question: How do you handle failover and fallback strategies for AI systems?

Answer: Not included in the repository.

### 321. How do you design an AI system for high availability and fault tolerance?

Question: How do you design an AI system for high availability and fault tolerance?

Answer: Not included in the repository.

### 322. How do you design an AI system that gracefully degrades when the model is unavailable?

Question: How do you design an AI system that gracefully degrades when the model is unavailable?

Answer: Not included in the repository.

### 323. What are the key considerations for multi-region deployment of AI systems?

Question: What are the key considerations for multi-region deployment of AI systems?

Answer: Not included in the repository.

### 324. Design an AI-powered search engine for an e-commerce platform.

Question: Design an AI-powered search engine for an e-commerce platform.

Answer: Not included in the repository.

### 325. Design an AI gateway/proxy for managing LLM access across an organization.

Question: Design an AI gateway/proxy for managing LLM access across an organization.

Answer: [How does an LLM Gateway work?](https://outcomeschool.com/blog/llm-gateway)

### 326. How do you design a RAG system that handles conflicting information across sources?

Question: How do you design a RAG system that handles conflicting information across sources?

Answer: Not included in the repository.

### 327. How do you approach capacity planning for an AI system?

Question: How do you approach capacity planning for an AI system?

Answer: Not included in the repository.

### 328. Design a multi-tenant AI chatbot platform where each business gets a custom chatbot.

Question: Design a multi-tenant AI chatbot platform where each business gets a custom chatbot.

Answer: Not included in the repository.

### 329. Design an AI meeting summarizer system for thousands of meetings daily.

Question: Design an AI meeting summarizer system for thousands of meetings daily.

Answer: Not included in the repository.

### 330. Design an AI notification system that prioritizes instead of broadcasting.

Question: Design an AI notification system that prioritizes instead of broadcasting.

Answer: Not included in the repository.

### 331. Design an AI-powered anomaly detection system for cloud infrastructure.

Question: Design an AI-powered anomaly detection system for cloud infrastructure.

Answer: Not included in the repository.

### 332. Design an AI-powered document processing pipeline for financial institutions.

Question: Design an AI-powered document processing pipeline for financial institutions.

Answer: Not included in the repository.

### 333. Design an AI dynamic pricing engine.

Question: Design an AI dynamic pricing engine.

Answer: Not included in the repository.

### 334. Design an AI resume screening system that handles 100K applications per week.

Question: Design an AI resume screening system that handles 100K applications per week.

Answer: Not included in the repository.

### 335. Design an AI voice assistant architecture.

Question: Design an AI voice assistant architecture.

Answer: [Design a Real-Time Voice AI Agent](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent)

### 336. Design a multi-agent workflow system where agents collaborate on complex tasks.

Question: Design a multi-agent workflow system where agents collaborate on complex tasks.

Answer: [Multi-Agent Systems](https://outcomeschool.com/blog/multi-agent-systems)

### 337. Design a real-time AI transcription system for concurrent audio streams.

Question: Design a real-time AI transcription system for concurrent audio streams.

Answer: Not included in the repository.

### 338. Design an AI-powered live streaming content moderation system.

Question: Design an AI-powered live streaming content moderation system.

Answer: Not included in the repository.

## LLMOps and Production AI

53 items. 33 include an answer link in the repository. 20 have no answer in the repository.

### 339. How does Prompt Caching work?

Question: How does Prompt Caching work?

Answer: [How does Prompt Caching work?](https://outcomeschool.com/blog/how-does-prompt-caching-work)

### 340. Prefill vs Decode

Question: Prefill vs Decode

Answer: [Prefill vs Decode: LLM Inference Optimization](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization)

### 341. Why is prefill compute-bound and decode memory-bandwidth-bound?

Question: Why is prefill compute-bound and decode memory-bandwidth-bound?

Answer: [Prefill vs Decode: LLM Inference Optimization](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization)

### 342. What is chunked prefill, and why does it improve tail latency under mixed traffic?

Question: What is chunked prefill, and why does it improve tail latency under mixed traffic?

Answer: [Prefill vs Decode: LLM Inference Optimization](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization)

### 343. What is Prefill-Decode Disaggregation, and when does it pay off?

Question: What is Prefill-Decode Disaggregation, and when does it pay off?

Answer: [Prefill-Decode Disaggregation in LLM Inference](https://outcomeschool.com/blog/prefill-decode-disaggregation)

### 344. Explain the AI product lifecycle from ideation to production.

Question: Explain the AI product lifecycle from ideation to production.

Answer: Not included in the repository.

### 345. What is LLMOps, and how does it differ from traditional MLOps?

Question: What is LLMOps, and how does it differ from traditional MLOps?

Answer: [How do LLMOps and MLOps differ?](https://outcomeschool.com/blog/llmops-vs-mlops)

### 346. How do you serve LLMs in production?

Question: How do you serve LLMs in production?

Answer: [How does vLLM work?](https://outcomeschool.com/blog/how-does-vllm-work), [LLM Inference Optimization](https://outcomeschool.com/blog/llm-inference-optimization), [How does Model Serving work?](https://outcomeschool.com/blog/model-serving) and [How to Deploy an LLM in Production?](https://outcomeschool.com/blog/llm-deployment-in-production)

### 347. What is model quantization?

Question: What is model quantization?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does Model Quantization work?](https://outcomeschool.com/blog/how-does-model-quantization-work)

### 348. Explain post-training quantization (PTQ) vs quantization-aware training (QAT). What breaks when you push weights to 2-4 bits?

Question: Explain post-training quantization (PTQ) vs quantization-aware training (QAT). What breaks when you push weights to 2-4 bits?

Answer: [How does Model Quantization work?](https://outcomeschool.com/blog/how-does-model-quantization-work)

### 349. How do you monitor LLM applications in production?

Question: How do you monitor LLM applications in production?

Answer: [AI Agent Observability](https://outcomeschool.com/blog/ai-agent-observability)

### 350. What is LLM observability?

Question: What is LLM observability?

Answer: [AI Agent Observability](https://outcomeschool.com/blog/ai-agent-observability)

### 351. What are guardrails for LLMs, and how do you implement them?

Question: What are guardrails for LLMs, and how do you implement them?

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 352. How do you implement content filtering for AI outputs?

Question: How do you implement content filtering for AI outputs?

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 353. How do you estimate the cost of running an AI-powered feature in production?

Question: How do you estimate the cost of running an AI-powered feature in production?

Answer: Not included in the repository.

### 354. How do you optimize LLM inference costs in production?

Question: How do you optimize LLM inference costs in production?

Answer: [LLM Inference Optimization](https://outcomeschool.com/blog/llm-inference-optimization)

### 355. How do you implement A/B testing for LLM systems?

Question: How do you implement A/B testing for LLM systems?

Answer: Not included in the repository.

### 356. What is CI/CD for AI applications, and how does it differ from traditional CI/CD?

Question: What is CI/CD for AI applications, and how does it differ from traditional CI/CD?

Answer: Not included in the repository.

### 357. How do you version and manage prompts in production?

Question: How do you version and manage prompts in production?

Answer: Not included in the repository.

### 358. What is model versioning, and how do you handle model rollbacks?

Question: What is model versioning, and how do you handle model rollbacks?

Answer: [How does a Model Registry work?](https://outcomeschool.com/blog/model-registry)

### 359. How do you implement rate limiting and throttling for LLM APIs?

Question: How do you implement rate limiting and throttling for LLM APIs?

Answer: Not included in the repository.

### 360. How do you handle model updates and migrations without downtime?

Question: How do you handle model updates and migrations without downtime?

Answer: Not included in the repository.

### 361. What is the role of feature flags in AI deployments?

Question: What is the role of feature flags in AI deployments?

Answer: Not included in the repository.

### 362. How do you implement logging and tracing for LLM applications?

Question: How do you implement logging and tracing for LLM applications?

Answer: [AI Agent Observability](https://outcomeschool.com/blog/ai-agent-observability)

### 363. How do you handle PII and sensitive data in LLM inputs and outputs?

Question: How do you handle PII and sensitive data in LLM inputs and outputs?

Answer: Not included in the repository.

### 364. What is a gateway pattern for LLM API management?

Question: What is a gateway pattern for LLM API management?

Answer: [How does an LLM Gateway work?](https://outcomeschool.com/blog/llm-gateway)

### 365. How does Token Streaming work?

Question: How does Token Streaming work?

Answer: [How does Token Streaming work?](https://outcomeschool.com/blog/how-does-token-streaming-work)

### 366. How do you implement streaming responses for real-time AI applications?

Question: How do you implement streaming responses for real-time AI applications?

Answer: [How does Token Streaming work?](https://outcomeschool.com/blog/how-does-token-streaming-work)

### 367. How does vLLM work?

Question: How does vLLM work?

Answer: [How does vLLM work?](https://outcomeschool.com/blog/how-does-vllm-work)

### 368. How does SGLang work?

Question: How does SGLang work?

Answer: [How does SGLang work?](https://outcomeschool.com/blog/how-does-sglang-work)

### 369. How does TensorRT-LLM work?

Question: How does TensorRT-LLM work?

Answer: [How does TensorRT-LLM work?](https://outcomeschool.com/blog/how-does-tensorrt-llm-work)

### 370. How does llama.cpp run LLMs on everyday hardware?

Question: How does llama.cpp run LLMs on everyday hardware?

Answer: [How does llama.cpp run LLMs on everyday hardware?](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware)

### 371. How does Ollama work?

Question: How does Ollama work?

Answer: [How does Ollama work?](https://outcomeschool.com/blog/how-does-ollama-work)

### 372. When would you choose vLLM vs SGLang vs TensorRT-LLM?

Question: When would you choose vLLM vs SGLang vs TensorRT-LLM?

Answer: [How does vLLM work?](https://outcomeschool.com/blog/how-does-vllm-work), [How does SGLang work?](https://outcomeschool.com/blog/how-does-sglang-work) and [How does TensorRT-LLM work?](https://outcomeschool.com/blog/how-does-tensorrt-llm-work)

### 373. What are the key SLAs and metrics for production AI systems (latency, throughput, availability)?

Question: What are the key SLAs and metrics for production AI systems (latency, throughput, availability)?

Answer: Not included in the repository.

### 374. Cloud vs on-device Model Deployment for AI applications.

Question: Cloud vs on-device Model Deployment for AI applications.

Answer: [Cloud vs On-Device Model Deployment](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment)

### 375. How do you implement fallback strategies when the primary model is unavailable or rate-limited?

Question: How do you implement fallback strategies when the primary model is unavailable or rate-limited?

Answer: Not included in the repository.

### 376. How do you implement structured output from LLMs reliably in production?

Question: How do you implement structured output from LLMs reliably in production?

Answer: [How does Function Calling work in LLMs?](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms) and [How does Constrained Decoding work?](https://outcomeschool.com/blog/constrained-decoding)

### 377. How do you handle long contexts efficiently in production (context compression, prefix caching)?

Question: How do you handle long contexts efficiently in production (context compression, prefix caching)?

Answer: [How does Prompt Caching work?](https://outcomeschool.com/blog/how-does-prompt-caching-work) and [How does context compaction work?](https://outcomeschool.com/blog/how-does-context-compaction-work)

### 378. What is semantic routing, and how do you implement it in a multi-model system?

Question: What is semantic routing, and how do you implement it in a multi-model system?

Answer: [LLM Routing](https://outcomeschool.com/blog/llm-routing)

### 379. How do you manage secrets and API keys securely in LLM applications?

Question: How do you manage secrets and API keys securely in LLM applications?

Answer: Not included in the repository.

### 380. Your LLM API has latency spikes during peak hours. How do you stabilize it?

Question: Your LLM API has latency spikes during peak hours. How do you stabilize it?

Answer: Not included in the repository.

### 381. Your LLM endpoint's p99 latency doubled after a deploy with no model change. How do you diagnose it?

Question: Your LLM endpoint's p99 latency doubled after a deploy with no model change. How do you diagnose it?

Answer: Not included in the repository.

### 382. Your LLM costs are too high in production. How do you reduce costs without degrading quality?

Question: Your LLM costs are too high in production. How do you reduce costs without degrading quality?

Answer: [LLM Routing](https://outcomeschool.com/blog/llm-routing) and [How does Semantic Caching work?](https://outcomeschool.com/blog/how-does-semantic-caching-work)

### 383. Your application is hitting LLM provider rate limits during peak hours. How do you handle it?

Question: Your application is hitting LLM provider rate limits during peak hours. How do you handle it?

Answer: Not included in the repository.

### 384. Your application depends on one LLM provider. How do you switch providers without downtime?

Question: Your application depends on one LLM provider. How do you switch providers without downtime?

Answer: Not included in the repository.

### 385. Your AI system handles 100 requests/sec but crashes at 5000. How do you scale for concurrent requests?

Question: Your AI system handles 100 requests/sec but crashes at 5000. How do you scale for concurrent requests?

Answer: Not included in the repository.

### 386. A traffic spike brings down your AI system. How do you handle peak traffic?

Question: A traffic spike brings down your AI system. How do you handle peak traffic?

Answer: Not included in the repository.

### 387. One LLM provider outage took down your entire system. How do you eliminate single points of failure?

Question: One LLM provider outage took down your entire system. How do you eliminate single points of failure?

Answer: Not included in the repository.

### 388. Your multi-LLM pipeline fails when one model in the chain breaks. How do you handle orchestration failure?

Question: Your multi-LLM pipeline fails when one model in the chain breaks. How do you handle orchestration failure?

Answer: [AI Orchestration](https://outcomeschool.com/blog/ai-orchestration)

### 389. Your AI pipeline has zero visibility into which step is failing. How do you add observability?

Question: Your AI pipeline has zero visibility into which step is failing. How do you add observability?

Answer: [AI Agent Observability](https://outcomeschool.com/blog/ai-agent-observability)

### 390. You quantized your LLM, but accuracy dropped significantly. How do you minimize quantization loss?

Question: You quantized your LLM, but accuracy dropped significantly. How do you minimize quantization loss?

Answer: [How does Model Quantization work?](https://outcomeschool.com/blog/how-does-model-quantization-work)

### 391. One failing AI component can take down your entire platform. How do you design graceful degradation?

Question: One failing AI component can take down your entire platform. How do you design graceful degradation?

Answer: Not included in the repository.

## Evaluation and Testing

36 items. 15 include an answer link in the repository. 21 have no answer in the repository.

### 392. AI Agent Evaluation

Question: AI Agent Evaluation

Answer: [AI Agent Evaluation](https://outcomeschool.com/blog/ai-agent-evaluation)

### 393. LLM Evaluation

Question: LLM Evaluation

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 394. AI Agent Observability

Question: AI Agent Observability

Answer: [AI Agent Observability](https://outcomeschool.com/blog/ai-agent-observability)

### 395. What is evaluation-driven development for AI applications?

Question: What is evaluation-driven development for AI applications?

Answer: Not included in the repository.

### 396. Why is AI only as good as our definition of done?

Question: Why is AI only as good as our definition of done?

Answer: [AI Is Only as Good as Our Definition of Done](https://outcomeschool.com/blog/ai-is-only-as-good-as-our-definition-of-done)

### 397. How do you evaluate LLM outputs? What metrics do you use?

Question: How do you evaluate LLM outputs? What metrics do you use?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 398. Explain BLEU, ROUGE, and BERTScore. When would you use each?

Question: Explain BLEU, ROUGE, and BERTScore. When would you use each?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 399. What is G-Eval, and how does it use LLMs for evaluation?

Question: What is G-Eval, and how does it use LLMs for evaluation?

Answer: [LLM as a Judge](https://outcomeschool.com/blog/llm-as-a-judge)

### 400. What is LLM-as-a-judge evaluation, and what are its limitations?

Question: What is LLM-as-a-judge evaluation, and what are its limitations?

Answer: [LLM as a Judge](https://outcomeschool.com/blog/llm-as-a-judge)

### 401. How do you conduct human evaluation for AI systems?

Question: How do you conduct human evaluation for AI systems?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 402. What is red teaming, and how do you red team an LLM application?

Question: What is red teaming, and how do you red team an LLM application?

Answer: Not included in the repository.

### 403. How do you detect and measure hallucinations in LLM outputs?

Question: How do you detect and measure hallucinations in LLM outputs?

Answer: Not included in the repository.

### 404. What is adversarial testing for AI systems?

Question: What is adversarial testing for AI systems?

Answer: Not included in the repository.

### 405. How do you build a regression test suite for AI applications?

Question: How do you build a regression test suite for AI applications?

Answer: Not included in the repository.

### 406. What are benchmark suites (MMLU, HumanEval, GSM8K), and how do you interpret them?

Question: What are benchmark suites (MMLU, HumanEval, GSM8K), and how do you interpret them?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 407. What is benchmark contamination, and how do you guard against it?

Question: What is benchmark contamination, and how do you guard against it?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 408. Your new model version scores higher on every benchmark, but users say it got worse. Why does this happen, and how do you find the problem?

Question: Your new model version scores higher on every benchmark, but users say it got worse. Why does this happen, and how do you find the problem?

Answer: Not included in the repository.

### 409. How do you evaluate a RAG system end-to-end?

Question: How do you evaluate a RAG system end-to-end?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation) and [How do you evaluate a RAG system?](https://outcomeschool.com/blog/rag-evaluation)

### 410. How do you evaluate the quality of AI agents?

Question: How do you evaluate the quality of AI agents?

Answer: [AI Agent Evaluation](https://outcomeschool.com/blog/ai-agent-evaluation)

### 411. How would you evaluate an autonomous coding agent? Why can SWE-bench pass rates be misleading?

Question: How would you evaluate an autonomous coding agent? Why can SWE-bench pass rates be misleading?

Answer: [AI Agent Evaluation](https://outcomeschool.com/blog/ai-agent-evaluation)

### 412. What is the difference between offline and online evaluation for AI systems?

Question: What is the difference between offline and online evaluation for AI systems?

Answer: Not included in the repository.

### 413. How do you measure factual consistency in LLM outputs?

Question: How do you measure factual consistency in LLM outputs?

Answer: Not included in the repository.

### 414. How do you evaluate multi-turn conversation quality?

Question: How do you evaluate multi-turn conversation quality?

Answer: Not included in the repository.

### 415. What is the role of golden datasets in AI evaluation?

Question: What is the role of golden datasets in AI evaluation?

Answer: Not included in the repository.

### 416. How do you build an eval set when there is no labelled ground truth and domain experts are expensive?

Question: How do you build an eval set when there is no labelled ground truth and domain experts are expensive?

Answer: Not included in the repository.

### 417. How do you implement continuous evaluation for production AI systems?

Question: How do you implement continuous evaluation for production AI systems?

Answer: Not included in the repository.

### 418. How do you evaluate bias in AI model outputs?

Question: How do you evaluate bias in AI model outputs?

Answer: Not included in the repository.

### 419. How do you compare two models or prompts in a statistically rigorous way?

Question: How do you compare two models or prompts in a statistically rigorous way?

Answer: Not included in the repository.

### 420. How do you evaluate the robustness of an LLM application across input variations?

Question: How do you evaluate the robustness of an LLM application across input variations?

Answer: Not included in the repository.

### 421. What are the key differences between evaluating traditional ML vs LLM applications?

Question: What are the key differences between evaluating traditional ML vs LLM applications?

Answer: Not included in the repository.

### 422. How do you set up an evaluation framework from scratch for a new LLM application?

Question: How do you set up an evaluation framework from scratch for a new LLM application?

Answer: [LLM Evaluation](https://outcomeschool.com/blog/llm-evaluation)

### 423. Your model passes one fairness metric but fails another. How do you handle conflicting audit results?

Question: Your model passes one fairness metric but fails another. How do you handle conflicting audit results?

Answer: Not included in the repository.

### 424. Your model was fair at deployment, but became biased 6 months later. How do you monitor continuously?

Question: Your model was fair at deployment, but became biased 6 months later. How do you monitor continuously?

Answer: Not included in the repository.

### 425. An external auditor cannot reproduce your model's results. How do you ensure audit reproducibility?

Question: An external auditor cannot reproduce your model's results. How do you ensure audit reproducibility?

Answer: Not included in the repository.

### 426. How do you structure red teaming for an LLM chatbot before launch?

Question: How do you structure red teaming for an LLM chatbot before launch?

Answer: Not included in the repository.

### 427. How do you red team a multimodal model where text-only safety tests miss cross-modal attacks?

Question: How do you red team a multimodal model where text-only safety tests miss cross-modal attacks?

Answer: Not included in the repository.

## AI Safety, Ethics, and Responsible AI

47 items. 12 include an answer link in the repository. 35 have no answer in the repository.

### 428. What are hallucinations in LLMs, and how do you mitigate them?

Question: What are hallucinations in LLMs, and how do you mitigate them?

Answer: [Why Do LLMs Hallucinate? The Token-Level Explanation](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation)

### 429. What is prompt injection, and what are the different types (direct, indirect)?

Question: What is prompt injection, and what are the different types (direct, indirect)?

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms)

### 430. How do you implement input and output guardrails for AI systems?

Question: How do you implement input and output guardrails for AI systems?

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 431. What is AI alignment, and why is it important?

Question: What is AI alignment, and why is it important?

Answer: [Decoding InstructGPT](https://outcomeschool.com/blog/decoding-instructgpt) and [Reinforcement Learning from Human Feedback (RLHF)](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) and [What is AI alignment?](https://outcomeschool.com/blog/ai-alignment)

### 432. How do you detect and mitigate bias in AI systems?

Question: How do you detect and mitigate bias in AI systems?

Answer: Not included in the repository.

### 433. What are the key data privacy considerations (GDPR, CCPA) when building AI applications?

Question: What are the key data privacy considerations (GDPR, CCPA) when building AI applications?

Answer: Not included in the repository.

### 434. How do you handle PII in LLM inputs and outputs?

Question: How do you handle PII in LLM inputs and outputs?

Answer: Not included in the repository.

### 435. What is explainability in AI, and why does it matter?

Question: What is explainability in AI, and why does it matter?

Answer: [What is Explainable AI?](https://outcomeschool.com/blog/explainable-ai-xai)

### 436. What is the difference between interpretability and explainability?

Question: What is the difference between interpretability and explainability?

Answer: Not included in the repository.

### 437. What is mechanistic interpretability, and why do AI labs invest in it?

Question: What is mechanistic interpretability, and why do AI labs invest in it?

Answer: [How does Mechanistic Interpretability work?](https://outcomeschool.com/blog/mechanistic-interpretability)

### 438. What are sparse autoencoders (SAEs), and how do they help us interpret LLMs?

Question: What are sparse autoencoders (SAEs), and how do they help us interpret LLMs?

Answer: [What are Sparse Autoencoders (SAEs)? How They Find Features Inside LLMs](https://outcomeschool.com/blog/sparse-autoencoder-sae)

### 439. How do you build trust with users in AI-powered applications?

Question: How do you build trust with users in AI-powered applications?

Answer: Not included in the repository.

### 440. What are adversarial attacks on AI systems, and how do you defend against them?

Question: What are adversarial attacks on AI systems, and how do you defend against them?

Answer: Not included in the repository.

### 441. What is data poisoning, and how can it affect AI models?

Question: What is data poisoning, and how can it affect AI models?

Answer: [What is data poisoning in AI?](https://outcomeschool.com/blog/data-poisoning)

### 442. How do you implement content safety filters for AI-generated content?

Question: How do you implement content safety filters for AI-generated content?

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 443. What is responsible AI, and what frameworks exist for implementing it?

Question: What is responsible AI, and what frameworks exist for implementing it?

Answer: Not included in the repository.

### 444. How do you handle copyright and intellectual property concerns with AI-generated content?

Question: How do you handle copyright and intellectual property concerns with AI-generated content?

Answer: Not included in the repository.

### 445. What is the EU AI Act, and how does it affect AI engineering?

Question: What is the EU AI Act, and how does it affect AI engineering?

Answer: Not included in the repository.

### 446. How do you implement audit trails and logging for AI decisions?

Question: How do you implement audit trails and logging for AI decisions?

Answer: Not included in the repository.

### 447. What is model card documentation, and why is it important?

Question: What is model card documentation, and why is it important?

Answer: Not included in the repository.

### 448. How do you handle misuse and abuse of AI systems in production?

Question: How do you handle misuse and abuse of AI systems in production?

Answer: Not included in the repository.

### 449. What is differential privacy, and how can it be applied during model training?

Question: What is differential privacy, and how can it be applied during model training?

Answer: Not included in the repository.

### 450. What is federated learning, and how does it protect data privacy?

Question: What is federated learning, and how does it protect data privacy?

Answer: [How does Federated Learning train without raw data?](https://outcomeschool.com/blog/federated-learning)

### 451. How would you design an AI incident response plan?

Question: How would you design an AI incident response plan?

Answer: Not included in the repository.

### 452. What is the NIST AI Risk Management Framework (AI RMF)?

Question: What is the NIST AI Risk Management Framework (AI RMF)?

Answer: Not included in the repository.

### 453. Your healthcare chatbot gives medical diagnoses it should not make. How do you add safety guardrails?

Question: Your healthcare chatbot gives medical diagnoses it should not make. How do you add safety guardrails?

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 454. Your AI system is reproducing copyrighted material verbatim. How do you prevent this?

Question: Your AI system is reproducing copyrighted material verbatim. How do you prevent this?

Answer: Not included in the repository.

### 455. Your resume screening AI rejects more female candidates for engineering roles. How do you fix gender bias?

Question: Your resume screening AI rejects more female candidates for engineering roles. How do you fix gender bias?

Answer: Not included in the repository.

### 456. Your AI model passes bias checks by gender and race separately, but fails for intersectional groups. How do you handle it?

Question: Your AI model passes bias checks by gender and race separately, but fails for intersectional groups. How do you handle it?

Answer: Not included in the repository.

### 457. Your AI denied a loan, and the customer demands a GDPR explanation. How do you provide one?

Question: Your AI denied a loan, and the customer demands a GDPR explanation. How do you provide one?

Answer: Not included in the repository.

### 458. A user invokes the right to be forgotten, but their data is in your model weights. How do you comply?

Question: A user invokes the right to be forgotten, but their data is in your model weights. How do you comply?

Answer: Not included in the repository.

### 459. The EU AI Act may classify your AI system as high-risk. How do you comply?

Question: The EU AI Act may classify your AI system as high-risk. How do you comply?

Answer: Not included in the repository.

### 460. Your differentially private model lost significant accuracy. How do you balance privacy and utility?

Question: Your differentially private model lost significant accuracy. How do you balance privacy and utility?

Answer: Not included in the repository.

### 461. One malicious participant is poisoning your federated learning model. How do you defend against it?

Question: One malicious participant is poisoning your federated learning model. How do you defend against it?

Answer: Not included in the repository.

### 462. Your AI hiring model uses proxy features for protected attributes. How do you eliminate proxy discrimination?

Question: Your AI hiring model uses proxy features for protected attributes. How do you eliminate proxy discrimination?

Answer: Not included in the repository.

### 463. Your predictive model creates a feedback loop of biased outcomes. How do you break it?

Question: Your predictive model creates a feedback loop of biased outcomes. How do you break it?

Answer: Not included in the repository.

### 464. Your AI generates fake news images. How do you implement watermarking for AI-generated content?

Question: Your AI generates fake news images. How do you implement watermarking for AI-generated content?

Answer: [How Does LLM Watermarking Work?](https://outcomeschool.com/blog/how-does-llm-watermarking-work)

### 465. Your AI denies a service, and the user has no way to challenge it. How do you design an appeals process?

Question: Your AI denies a service, and the user has no way to challenge it. How do you design an appeals process?

Answer: Not included in the repository.

### 466. An auditor asks why your AI rejected a request 6 months ago, and you have no logs. How do you build audit trails?

Question: An auditor asks why your AI rejected a request 6 months ago, and you have no logs. How do you build audit trails?

Answer: Not included in the repository.

### 467. You removed PII, but users were re-identified from anonymized data. How do you prevent re-identification?

Question: You removed PII, but users were re-identified from anonymized data. How do you prevent re-identification?

Answer: Not included in the repository.

### 468. A pre-trained model from an open-source repo may contain a hidden backdoor. How do you detect it?

Question: A pre-trained model from an open-source repo may contain a hidden backdoor. How do you detect it?

Answer: Not included in the repository.

### 469. Your LLM's training data was deliberately poisoned by an adversary. How do you respond?

Question: Your LLM's training data was deliberately poisoned by an adversary. How do you respond?

Answer: Not included in the repository.

### 470. Your AI mental health chatbot gave harmful advice to a user in crisis. How do you mitigate harm?

Question: Your AI mental health chatbot gave harmful advice to a user in crisis. How do you mitigate harm?

Answer: Not included in the repository.

### 471. Your AI system caused incorrect critical decisions. How do you run a blameless post-mortem?

Question: Your AI system caused incorrect critical decisions. How do you run a blameless post-mortem?

Answer: Not included in the repository.

### 472. Radiologists agree with AI 98% of the time, even when it is wrong. How do you prevent human over-reliance on AI?

Question: Radiologists agree with AI 98% of the time, even when it is wrong. How do you prevent human over-reliance on AI?

Answer: Not included in the repository.

### 473. Your content moderation flags normal cultural expressions as offensive in other markets. How do you adapt cross-culturally?

Question: Your content moderation flags normal cultural expressions as offensive in other markets. How do you adapt cross-culturally?

Answer: Not included in the repository.

### 474. Your AI training produces massive carbon emissions. How do you reduce environmental impact?

Question: Your AI training produces massive carbon emissions. How do you reduce environmental impact?

Answer: Not included in the repository.

## Multimodal AI

61 items. 44 include an answer link in the repository. 17 have no answer in the repository.

### 475. What are Multimodal AI models, and how do they process different types of data?

Question: What are Multimodal AI models, and how do they process different types of data?

Answer: [Multimodal AI](https://outcomeschool.com/blog/multimodal-ai)

### 476. How do vision-language models process images?

Question: How do vision-language models process images?

Answer: [Multimodal AI](https://outcomeschool.com/blog/multimodal-ai) and [How does a Vision-Language Model (VLM) work?](https://outcomeschool.com/blog/vision-language-model-vlm)

### 477. What is a Vision-Language-Action (VLA) model, and how does it work?

Question: What is a Vision-Language-Action (VLA) model, and how does it work?

Answer: [What are Vision-Language-Action (VLA) Models and How Do They Work?](https://outcomeschool.com/blog/vision-language-action-model-vla)

### 478. How do LLMs process audio or speech input?

Question: How do LLMs process audio or speech input?

Answer: [How does an LLM learn to understand speech with an audio encoder and adapter?](https://outcomeschool.com/blog/audio-encoder-and-adapter)

### 479. How do Image Embeddings work?

Question: How do Image Embeddings work?

Answer: [How do Image Embeddings work?](https://outcomeschool.com/blog/how-do-image-embeddings-work)

### 480. How does CLIP work, and why is it important for multi-modal AI?

Question: How does CLIP work, and why is it important for multi-modal AI?

Answer: [How does CLIP work? Connecting Images and Text](https://outcomeschool.com/blog/contrastive-language-image-pretraining-clip), [What is Contrastive Learning?](https://outcomeschool.com/blog/contrastive-learning), and [How do Image Embeddings work?](https://outcomeschool.com/blog/how-do-image-embeddings-work)

### 481. What are the key architectures for multi-modal models?

Question: What are the key architectures for multi-modal models?

Answer: [Multimodal AI](https://outcomeschool.com/blog/multimodal-ai)

### 482. How does image generation work with diffusion models (Stable Diffusion, DALL-E, Flux)?

Question: How does image generation work with diffusion models (Stable Diffusion, DALL-E, Flux)?

Answer: [Diffusion Models](https://outcomeschool.com/blog/diffusion-models)

### 483. What is text-to-speech (TTS), and what models are used for it?

Question: What is text-to-speech (TTS), and what models are used for it?

Answer: [How does a TTS model start speaking before the full sentence arrives?](https://outcomeschool.com/blog/streaming-tts)

### 484. How does speech-to-text (Whisper) work?

Question: How does speech-to-text (Whisper) work?

Answer: Not included in the repository.

### 485. How do you make a Transformer-based ASR model work in streaming mode?

Question: How do you make a Transformer-based ASR model work in streaming mode?

Answer: [How does chunked attention make a speech encoder stream?](https://outcomeschool.com/blog/chunked-attention-in-speech-encoders)

### 486. Budget the end-to-end latency for a real-time voice agent (VAD, ASR, LLM, TTS, network). Where does the time go?

Question: Budget the end-to-end latency for a real-time voice agent (VAD, ASR, LLM, TTS, network). Where does the time go?

Answer: [Design a Real-Time Voice AI Agent](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent), [How do you build a latency budget for a voice AI agent?](https://outcomeschool.com/blog/voice-agent-latency-budget), [How does the voice-to-voice latency of a voice agent get measured?](https://outcomeschool.com/blog/voice-to-voice-latency) and [Why does the time-to-first-audio matter more than total response time?](https://outcomeschool.com/blog/time-to-first-audio)

### 487. What is turn-taking in a voice AI agent, and how does it detect when the user has finished speaking?

Question: What is turn-taking in a voice AI agent, and how does it detect when the user has finished speaking?

Answer: [What is turn-taking in a voice AI agent?](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent), [How does endpointing decide when the user has finished speaking?](https://outcomeschool.com/blog/endpointing-in-voice-agents), [How do silence-based and model-based turn detection differ?](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection), [How does dynamic endpointing adapt to how fast a user talks?](https://outcomeschool.com/blog/dynamic-endpointing), [How does a voice agent handle long pauses when the user is thinking?](https://outcomeschool.com/blog/long-pauses-in-voice-agents), [Why does a voice agent cut people off mid-sentence?](https://outcomeschool.com/blog/voice-agents-cutting-users-off) and [How does Voice Activity Projection (VAP) predict who speaks next?](https://outcomeschool.com/blog/voice-activity-projection-vap)

### 488. How does sentence chunking reduce the latency of a voice agent?

Question: How does sentence chunking reduce the latency of a voice agent?

Answer: [How does sentence chunking feed LLM output into TTS faster?](https://outcomeschool.com/blog/sentence-chunking-for-tts)

### 489. What is speculative (preemptive) LLM generation in a voice agent, and how does it reduce latency?

Question: What is speculative (preemptive) LLM generation in a voice agent, and how does it reduce latency?

Answer: [How does speculative LLM generation start replying before the user finishes?](https://outcomeschool.com/blog/speculative-generation-in-voice-agents)

### 490. What are filler phrases in a voice agent, and how do they hide the latency of a tool call?

Question: What are filler phrases in a voice agent, and how do they hide the latency of a tool call?

Answer: [How do filler phrases hide latency in a voice agent?](https://outcomeschool.com/blog/filler-phrases-in-voice-agents)

### 491. How do you handle a slow or long-running tool call in a voice agent?

Question: How do you handle a slow or long-running tool call in a voice agent?

Answer: [How does a voice agent hide the delay of a slow tool call?](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents)

### 492. How is writing a system prompt for a voice agent different from writing one for a text chatbot?

Question: How is writing a system prompt for a voice agent different from writing one for a text chatbot?

Answer: [How do you write a system prompt for a voice agent, not a chat bot?](https://outcomeschool.com/blog/voice-agent-system-prompt)

### 493. How does function calling (tool calling) work in a voice agent?

Question: How does function calling (tool calling) work in a voice agent?

Answer: [How does function calling work in a voice AI agent?](https://outcomeschool.com/blog/function-calling-in-voice-agents)

### 494. How do you reliably capture structured inputs like dates, phone numbers, and addresses in a voice agent?

Question: How do you reliably capture structured inputs like dates, phone numbers, and addresses in a voice agent?

Answer: [How does a voice agent handle structured inputs like dates, numbers, and addresses?](https://outcomeschool.com/blog/structured-inputs-in-voice-agents)

### 495. What is SSML, and how do you use it to control how a voice agent speaks?

Question: What is SSML, and how do you use it to control how a voice agent speaks?

Answer: [How does SSML control how a voice agent speaks?](https://outcomeschool.com/blog/speech-synthesis-markup-language-ssml)

### 496. How do you make a TTS model pronounce names, brands, and acronyms correctly?

Question: How do you make a TTS model pronounce names, brands, and acronyms correctly?

Answer: [How do pronunciation dictionaries fix how TTS says names and brands?](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts)

### 497. How do you control the emotion, speed, and speaking style of a TTS voice?

Question: How do you control the emotion, speed, and speaking style of a TTS voice?

Answer: [How does a TTS model control emotion, speed, and style from a text prompt?](https://outcomeschool.com/blog/tts-emotion-and-style-control)

### 498. How do you fine-tune a TTS model on a custom voice, and when would you use zero-shot voice cloning instead?

Question: How do you fine-tune a TTS model on a custom voice, and when would you use zero-shot voice cloning instead?

Answer: [How do you fine-tune a TTS model on a new voice?](https://outcomeschool.com/blog/tts-voice-fine-tuning)

### 499. How do you reduce hallucinations like skipped words, repeated words, and strange sounds in a TTS model?

Question: How do you reduce hallucinations like skipped words, repeated words, and strange sounds in a TTS model?

Answer: [How does preference optimization (DPO) fix TTS mistakes?](https://outcomeschool.com/blog/dpo-for-tts)

### 500. How do you improve ASR accuracy on domain-specific words like product names, medicine names, and people's names?

Question: How do you improve ASR accuracy on domain-specific words like product names, medicine names, and people's names?

Answer: [How does keyword boosting help ASR recognize domain words?](https://outcomeschool.com/blog/keyword-boosting-in-asr) and [How does contextual biasing teach ASR to recognize rare words?](https://outcomeschool.com/blog/contextual-biasing-in-asr)

### 501. How do you fine-tune an ASR model like Whisper on a new domain or accent?

Question: How do you fine-tune an ASR model like Whisper on a new domain or accent?

Answer: [How do you fine-tune an ASR model on a new domain or accent?](https://outcomeschool.com/blog/asr-fine-tuning)

### 502. How do you make a voice agent work well with different accents and noisy environments?

Question: How do you make a voice agent work well with different accents and noisy environments?

Answer: [How does a voice agent handle accents and noisy environments?](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents)

### 503. How do you handle a user who switches languages in the middle of a call in a voice agent?

Question: How do you handle a user who switches languages in the middle of a call in a voice agent?

Answer: [How does a voice agent detect and switch the user's language mid-call?](https://outcomeschool.com/blog/language-switching-in-voice-agents)

### 504. How do you detect the user's emotion and make a voice agent respond with the right tone?

Question: How do you detect the user's emotion and make a voice agent respond with the right tone?

Answer: [How does a voice agent match its tone and emotion to the user?](https://outcomeschool.com/blog/emotion-matching-in-voice-agents)

### 505. How do you handle speech recognition (ASR) errors in a voice agent?

Question: How do you handle speech recognition (ASR) errors in a voice agent?

Answer: [How does a voice agent confirm and correct misheard information?](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents)

### 506. How do you handle barge-in (user interruptions) in a voice agent?

Question: How do you handle barge-in (user interruptions) in a voice agent?

Answer: [Design a Real-Time Voice AI Agent](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent), [What is turn-taking in a voice AI agent?](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent), [What is barge-in in a voice AI agent?](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent), [How does a voice agent tell a real interruption from a cough or background noise?](https://outcomeschool.com/blog/interruption-vs-background-noise) , [How does a voice agent stop speaking instantly when interrupted?](https://outcomeschool.com/blog/stopping-speech-on-interruption), [How does a voice agent truncate its memory to only what the user actually heard?](https://outcomeschool.com/blog/truncating-context-on-interruption), [How does a voice agent recover from a false interruption?](https://outcomeschool.com/blog/false-interruption-recovery) and [How does a voice agent handle the user and agent talking at the same time?](https://outcomeschool.com/blog/overlapping-speech-in-voice-agents)

### 507. Cascaded ASR + LLM + TTS vs native speech-to-speech models: what are the trade-offs?

Question: Cascaded ASR + LLM + TTS vs native speech-to-speech models: what are the trade-offs?

Answer: [Design a Real-Time Voice AI Agent](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent) and [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech)

### 508. What is the difference between half-duplex and full-duplex voice agents?

Question: What is the difference between half-duplex and full-duplex voice agents?

Answer: [How do half-duplex and full-duplex voice agents differ?](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents)

### 509. WebRTC vs WebSocket for a voice agent: which would you use, and why?

Question: WebRTC vs WebSocket for a voice agent: which would you use, and why?

Answer: [How do WebRTC and WebSocket differ for voice AI agents?](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai)

### 510. What is the difference between SIP and RTP?

Question: What is the difference between SIP and RTP?

Answer: [How do SIP and RTP carry a phone call to a voice agent?](https://outcomeschool.com/blog/sip-and-rtp)

### 511. Why does speech recognition perform worse on phone calls, and how do you improve it?

Question: Why does speech recognition perform worse on phone calls, and how do you improve it?

Answer: [Why does phone audio make speech recognition worse?](https://outcomeschool.com/blog/phone-audio-and-speech-recognition)

### 512. How do you detect whether an outbound call was answered by a human or a voicemail?

Question: How do you detect whether an outbound call was answered by a human or a voicemail?

Answer: [How does voicemail and answering machine detection work?](https://outcomeschool.com/blog/answering-machine-detection)

### 513. How do you evaluate a voice AI agent? What metrics do you track?

Question: How do you evaluate a voice AI agent? What metrics do you track?

Answer: [How do you evaluate a voice AI agent?](https://outcomeschool.com/blog/voice-agent-evaluation) and [What metrics matter for a production voice agent?](https://outcomeschool.com/blog/voice-agent-metrics)

### 514. How do you implement guardrails in a real-time voice agent without adding latency?

Question: How do you implement guardrails in a real-time voice agent without adding latency?

Answer: [How do guardrails keep a voice agent safe on live calls?](https://outcomeschool.com/blog/voice-agent-guardrails)

### 515. How do you scale a voice agent to handle thousands of concurrent calls?

Question: How do you scale a voice agent to handle thousands of concurrent calls?

Answer: [How do you scale a voice AI agent to thousands of concurrent calls?](https://outcomeschool.com/blog/scaling-voice-agents)

### 516. What drives the cost per minute of a voice agent, and how do you reduce it?

Question: What drives the cost per minute of a voice agent, and how do you reduce it?

Answer: [What drives the cost per minute of a voice AI agent?](https://outcomeschool.com/blog/voice-agent-cost-per-minute)

### 517. What is multi-modal RAG, and how does it differ from text-only RAG?

Question: What is multi-modal RAG, and how does it differ from text-only RAG?

Answer: Not included in the repository.

### 518. How do you build a system that processes both images and text?

Question: How do you build a system that processes both images and text?

Answer: [Multimodal AI](https://outcomeschool.com/blog/multimodal-ai)

### 519. What are multi-modal embeddings, and how are they used for cross-modal search?

Question: What are multi-modal embeddings, and how are they used for cross-modal search?

Answer: [Multimodal AI](https://outcomeschool.com/blog/multimodal-ai)

### 520. How do you evaluate multi-modal AI systems?

Question: How do you evaluate multi-modal AI systems?

Answer: Not included in the repository.

### 521. What are the challenges of real-time multi-modal AI processing?

Question: What are the challenges of real-time multi-modal AI processing?

Answer: Not included in the repository.

### 522. How do you handle video understanding with AI?

Question: How do you handle video understanding with AI?

Answer: Not included in the repository.

### 523. What is visual question answering (VQA)?

Question: What is visual question answering (VQA)?

Answer: Not included in the repository.

### 524. What is document understanding, and how do models parse documents with layouts?

Question: What is document understanding, and how do models parse documents with layouts?

Answer: Not included in the repository.

### 525. How do you fine-tune a vision-language model?

Question: How do you fine-tune a vision-language model?

Answer: Not included in the repository.

### 526. What are the latency and cost considerations for multi-modal AI in production?

Question: What are the latency and cost considerations for multi-modal AI in production?

Answer: Not included in the repository.

### 527. How do you handle multi-modal content moderation?

Question: How do you handle multi-modal content moderation?

Answer: Not included in the repository.

### 528. What is text-to-video generation, and what are the current state-of-the-art approaches?

Question: What is text-to-video generation, and what are the current state-of-the-art approaches?

Answer: [How does text-to-video generation work?](https://outcomeschool.com/blog/text-to-video-generation)

### 529. Explain Multimodal Fusion Techniques: Early Fusion vs Late Fusion.

Question: Explain Multimodal Fusion Techniques: Early Fusion vs Late Fusion.

Answer: Not included in the repository.

### 530. Your vision-language model generates factually incorrect image descriptions. How do you fix it?

Question: Your vision-language model generates factually incorrect image descriptions. How do you fix it?

Answer: Not included in the repository.

### 531. Your VLM answers single-image questions but fails on multi-page documents. How do you fix it?

Question: Your VLM answers single-image questions but fails on multi-page documents. How do you fix it?

Answer: Not included in the repository.

### 532. Your multimodal LLM ignores the image and generates descriptions from text alone. How do you fix it?

Question: Your multimodal LLM ignores the image and generates descriptions from text alone. How do you fix it?

Answer: Not included in the repository.

### 533. Your diffusion model ignores precise control requirements in text prompts. How do you improve controllability?

Question: Your diffusion model ignores precise control requirements in text prompts. How do you improve controllability?

Answer: Not included in the repository.

### 534. Your diffusion model generates sharp but repetitive images. How do you balance quality vs diversity?

Question: Your diffusion model generates sharp but repetitive images. How do you balance quality vs diversity?

Answer: Not included in the repository.

### 535. Your diffusion model takes too long per image. How do you speed up sampling?

Question: Your diffusion model takes too long per image. How do you speed up sampling?

Answer: Not included in the repository.

## AI Infrastructure and Scalability

39 items. 27 include an answer link in the repository. 12 have no answer in the repository.

### 536. How do you improve inference speed in production LLM deployments?

Question: How do you improve inference speed in production LLM deployments?

Answer: [LLM Inference Optimization](https://www.youtube.com/watch?v=jV2sCj4lHYk)

### 537. LLM optimization techniques

Question: LLM optimization techniques

Answer: [LLM optimization techniques](https://www.linkedin.com/posts/pallavi-shekhar_5-llm-optimization-techniques-lets-understand-activity-7442067281532325888-4aOS)

### 538. How do you select GPUs for LLM inference?

Question: How do you select GPUs for LLM inference?

Answer: [How does a GPU work for Deep Learning?](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning)

### 539. How does a GPU work for Deep Learning?

Question: How does a GPU work for Deep Learning?

Answer: [How does a GPU work for Deep Learning?](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning)

### 540. How do CUDA Kernels work?

Question: How do CUDA Kernels work?

Answer: [How do CUDA Kernels work?](https://outcomeschool.com/blog/how-do-cuda-kernels-work)

### 541. How does a Google TPU work?

Question: How does a Google TPU work?

Answer: [How does a Google TPU work?](https://outcomeschool.com/blog/how-does-a-google-tpu-work)

### 542. How does an LPU work?

Question: How does an LPU work?

Answer: [How does an LPU work?](https://outcomeschool.com/blog/how-does-an-lpu-work)

### 543. How does an NPU work?

Question: How does an NPU work?

Answer: [How does an NPU work?](https://outcomeschool.com/blog/neural-processing-unit-npu)

### 544. Estimate the GPU memory needed to serve a 70B model (weights, KV cache, activations). Does it fit on a single 80 GB GPU?

Question: Estimate the GPU memory needed to serve a 70B model (weights, KV cache, activations). Does it fit on a single 80 GB GPU?

Answer: [How does an LLM use GPU memory?](https://outcomeschool.com/blog/llm-gpu-memory) and [How Much GPU Memory Does a 70B Model Need?](https://outcomeschool.com/blog/gpu-memory-for-70b-model)

### 545. Do the roofline math: how many tokens/sec can one H100 produce for a 70B model at batch size 1?

Question: Do the roofline math: how many tokens/sec can one H100 produce for a 70B model at batch size 1?

Answer: Not included in the repository.

### 546. What is model parallelism vs data parallelism in distributed training?

Question: What is model parallelism vs data parallelism in distributed training?

Answer: [How does distributed training work?](https://outcomeschool.com/blog/distributed-training)

### 547. What is tensor parallelism, and how does it help serve large models?

Question: What is tensor parallelism, and how does it help serve large models?

Answer: Not included in the repository.

### 548. What is pipeline parallelism?

Question: What is pipeline parallelism?

Answer: [How does distributed training work?](https://outcomeschool.com/blog/distributed-training)

### 549. What is mixed precision training, and why is it used?

Question: What is mixed precision training, and why is it used?

Answer: [How does Mixed Precision Training work?](https://outcomeschool.com/blog/mixed-precision-training)

### 550. What is gradient checkpointing, and how does it trade compute for memory?

Question: What is gradient checkpointing, and how does it trade compute for memory?

Answer: [How does Gradient Checkpointing trade compute for memory?](https://outcomeschool.com/blog/gradient-checkpointing)

### 551. How does continuous batching improve LLM inference throughput?

Question: How does continuous batching improve LLM inference throughput?

Answer: [Continuous Batching in LLMs](https://outcomeschool.com/blog/continuous-batching-in-llms)

### 552. What is speculative decoding, and how does it speed up inference?

Question: What is speculative decoding, and how does it speed up inference?

Answer: [Speculative Decoding](https://outcomeschool.com/blog/speculative-decoding)

### 553. How does Medusa (multi-head speculative decoding) work?

Question: How does Medusa (multi-head speculative decoding) work?

Answer: [Medusa - Multi-Head Speculative Decoding](https://outcomeschool.com/blog/decoding-medusa)

### 554. How does EAGLE (feature-level speculative decoding) work?

Question: How does EAGLE (feature-level speculative decoding) work?

Answer: [EAGLE - Feature-Level Speculative Decoding](https://outcomeschool.com/blog/decoding-eagle)

### 555. What is N-gram Speculation in LLMs, and how does it speed up generation?

Question: What is N-gram Speculation in LLMs, and how does it speed up generation?

Answer: [N-gram Speculation in LLMs](https://outcomeschool.com/blog/n-gram-speculation-in-llms)

### 556. What is Multi-Token Prediction (MTP), and how does it speed up inference?

Question: What is Multi-Token Prediction (MTP), and how does it speed up inference?

Answer: [Multi-Token Prediction (MTP)](https://outcomeschool.com/blog/multi-token-prediction-mtp)

### 557. What is KV cache, and how do you manage memory for it?

Question: What is KV cache, and how do you manage memory for it?

Answer: [What is KV Cache in LLMs?](https://outcomeschool.com/blog/kv-cache-in-llms)

### 558. What is Paged Attention?

Question: What is Paged Attention?

Answer: [Paged Attention in LLMs](https://outcomeschool.com/blog/paged-attention-in-llms)

### 559. How does GGUF work?

Question: How does GGUF work?

Answer: [How does GGUF work?](https://outcomeschool.com/blog/how-does-gguf-work)

### 560. How do you optimize inference for edge and mobile deployment?

Question: How do you optimize inference for edge and mobile deployment?

Answer: [How does llama.cpp run LLMs on everyday hardware?](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware) and [How does Model Quantization work?](https://outcomeschool.com/blog/how-does-model-quantization-work)

### 561. What is model quantization (INT8, INT4, FP16, BF16), and how does it affect quality?

Question: What is model quantization (INT8, INT4, FP16, BF16), and how does it affect quality?

Answer: Explained in this video: [AI Engineering Explained: LLM, RAG, MCP, Agent, Fine-Tuning, Quantization](https://www.youtube.com/watch?v=lnfWvX66FUk) and [How does Model Quantization work?](https://outcomeschool.com/blog/how-does-model-quantization-work) and [Q4 vs Q5 vs Q8: Which Quantization Should You Use?](https://outcomeschool.com/blog/q4-vs-q5-vs-q8-quantization)

### 562. How do you implement auto-scaling for AI workloads?

Question: How do you implement auto-scaling for AI workloads?

Answer: Not included in the repository.

### 563. What is the role of load balancing in AI serving infrastructure?

Question: What is the role of load balancing in AI serving infrastructure?

Answer: Not included in the repository.

### 564. How do you manage GPU memory for serving multiple models?

Question: How do you manage GPU memory for serving multiple models?

Answer: Not included in the repository.

### 565. What is model sharding, and when would you use it?

Question: What is model sharding, and when would you use it?

Answer: Not included in the repository.

### 566. How do you implement request queuing and priority scheduling for AI services?

Question: How do you implement request queuing and priority scheduling for AI services?

Answer: Not included in the repository.

### 567. What are the cost trade-offs between self-hosted and API-based AI inference?

Question: What are the cost trade-offs between self-hosted and API-based AI inference?

Answer: Not included in the repository.

### 568. How do you handle cold start latency for serverless AI deployments?

Question: How do you handle cold start latency for serverless AI deployments?

Answer: Not included in the repository.

### 569. How do you implement model caching to reduce redundant computations?

Question: How do you implement model caching to reduce redundant computations?

Answer: [How does Prompt Caching work?](https://outcomeschool.com/blog/how-does-prompt-caching-work)

### 570. What is the difference between synchronous and asynchronous inference, and when do you use each?

Question: What is the difference between synchronous and asynchronous inference, and when do you use each?

Answer: Not included in the repository.

### 571. What is FSDP (Fully Sharded Data Parallel), and how does it differ from DeepSpeed ZeRO?

Question: What is FSDP (Fully Sharded Data Parallel), and how does it differ from DeepSpeed ZeRO?

Answer: Not included in the repository.

### 572. What are TTFT, TPOT, and throughput, and how do they trade against each other?

Question: What are TTFT, TPOT, and throughput, and how do they trade against each other?

Answer: [Prefill vs Decode: LLM Inference Optimization](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization)

### 573. How do you monitor and profile LLM inference in production (TTFT, inter-token latency, GPU utilization)?

Question: How do you monitor and profile LLM inference in production (TTFT, inter-token latency, GPU utilization)?

Answer: Not included in the repository.

### 574. What is model routing at the infrastructure level, and how do you route requests based on complexity and cost?

Question: What is model routing at the infrastructure level, and how do you route requests based on complexity and cost?

Answer: [LLM Routing](https://outcomeschool.com/blog/llm-routing)

## Coding and Practical Implementation

32 items. 21 include an answer link in the repository. 11 have no answer in the repository.

### 575. Implement a basic RAG pipeline using an embedding model and a vector database.

Question: Implement a basic RAG pipeline using an embedding model and a vector database.

Answer: Not included in the repository.

### 576. Build a simple AI agent with tool use (e.g., calculator, web search).

Question: Build a simple AI agent with tool use (e.g., calculator, web search).

Answer: [ReAct Agent](https://outcomeschool.com/blog/react-agent)

### 577. Implement semantic search using embeddings and cosine similarity.

Question: Implement semantic search using embeddings and cosine similarity.

Answer: [How does Semantic Search work?](https://outcomeschool.com/blog/how-does-semantic-search-work) and [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work)

### 578. Write code for different text chunking strategies (fixed-size, recursive, semantic).

Question: Write code for different text chunking strategies (fixed-size, recursive, semantic).

Answer: [Chunking Strategies for RAG](https://outcomeschool.com/blog/chunking-strategies-for-rag)

### 579. Implement a prompt template system with variable substitution.

Question: Implement a prompt template system with variable substitution.

Answer: Not included in the repository.

### 580. Build an evaluation pipeline for LLM outputs using LLM-as-a-judge.

Question: Build an evaluation pipeline for LLM outputs using LLM-as-a-judge.

Answer: [LLM as a Judge](https://outcomeschool.com/blog/llm-as-a-judge)

### 581. Implement streaming responses for an LLM API.

Question: Implement streaming responses for an LLM API.

Answer: [How does Token Streaming work?](https://outcomeschool.com/blog/how-does-token-streaming-work)

### 582. Build a simple vector similarity search from scratch.

Question: Build a simple vector similarity search from scratch.

Answer: [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work)

### 583. Implement a conversation memory system for a chatbot (sliding window, summary, buffer).

Question: Implement a conversation memory system for a chatbot (sliding window, summary, buffer).

Answer: [AI Agent Memory](https://outcomeschool.com/blog/ai-agent-memory)

### 584. Write code to detect and handle hallucinations in LLM outputs.

Question: Write code to detect and handle hallucinations in LLM outputs.

Answer: Not included in the repository.

### 585. Implement a retry mechanism with exponential backoff for LLM API calls.

Question: Implement a retry mechanism with exponential backoff for LLM API calls.

Answer: Not included in the repository.

### 586. Write a function calling (tool use) handler for an LLM API.

Question: Write a function calling (tool use) handler for an LLM API.

Answer: [How does Function Calling work in LLMs?](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms)

### 587. Implement a simple re-ranker for search results.

Question: Implement a simple re-ranker for search results.

Answer: [How does a Reranker work?](https://outcomeschool.com/blog/how-does-a-reranker-work)

### 588. Build a basic document parser that extracts text from PDFs and splits it into chunks.

Question: Build a basic document parser that extracts text from PDFs and splits it into chunks.

Answer: [Chunking Strategies for RAG](https://outcomeschool.com/blog/chunking-strategies-for-rag)

### 589. Implement cosine similarity, dot product, and Euclidean distance functions from scratch.

Question: Implement cosine similarity, dot product, and Euclidean distance functions from scratch.

Answer: [How does a Vector Database work?](https://outcomeschool.com/blog/how-does-a-vector-database-work)

### 590. Write code to implement token counting and context window management.

Question: Write code to implement token counting and context window management.

Answer: Not included in the repository.

### 591. Build a simple prompt versioning system.

Question: Build a simple prompt versioning system.

Answer: Not included in the repository.

### 592. Implement a caching layer for LLM responses.

Question: Implement a caching layer for LLM responses.

Answer: Not included in the repository.

### 593. Implement semantic caching for LLM queries (cache responses for semantically similar queries).

Question: Implement semantic caching for LLM queries (cache responses for semantically similar queries).

Answer: [How does Semantic Caching work?](https://outcomeschool.com/blog/how-does-semantic-caching-work)

### 594. Write code to detect prompt injection attempts in user inputs.

Question: Write code to detect prompt injection attempts in user inputs.

Answer: [Prompt Injection in LLMs](https://outcomeschool.com/blog/prompt-injection-in-llms)

### 595. Implement an LLM output guardrails system that checks for off-topic responses and PII leakage.

Question: Implement an LLM output guardrails system that checks for off-topic responses and PII leakage.

Answer: [How do LLM guardrails work?](https://outcomeschool.com/blog/how-do-llm-guardrails-work)

### 596. Build a multi-agent system where agents have different roles and collaborate on a task.

Question: Build a multi-agent system where agents have different roles and collaborate on a task.

Answer: [Multi-Agent Systems](https://outcomeschool.com/blog/multi-agent-systems)

### 597. Implement scaled dot-product attention with a causal mask from scratch (NumPy or PyTorch).

Question: Implement scaled dot-product attention with a causal mask from scratch (NumPy or PyTorch).

Answer: [Math behind Attention - Q, K, and V](https://outcomeschool.com/blog/math-behind-attention-qkv) and [Causal Masking in Attention](https://outcomeschool.com/blog/causal-masking-in-attention)

### 598. Implement multi-head attention, then convert it to grouped-query attention.

Question: Implement multi-head attention, then convert it to grouped-query attention.

Answer: [Multi-Head Attention in Transformers](https://outcomeschool.com/blog/multi-head-attention-in-transformers) and [Grouped Query Attention](https://outcomeschool.com/blog/grouped-query-attention)

### 599. Implement a KV cache and single-step decode for causal multi-head attention.

Question: Implement a KV cache and single-step decode for causal multi-head attention.

Answer: [What is KV Cache in LLMs?](https://outcomeschool.com/blog/kv-cache-in-llms)

### 600. Implement BPE (Byte Pair Encoding) training and encoding from scratch.

Question: Implement BPE (Byte Pair Encoding) training and encoding from scratch.

Answer: [Byte Pair Encoding](https://outcomeschool.com/blog/bpe-in-llms)

### 601. Implement top-k, top-p, and temperature sampling over a logits vector.

Question: Implement top-k, top-p, and temperature sampling over a logits vector.

Answer: Not included in the repository.

### 602. Implement an LRU cache with O(1) get/put, then add per-entry TTL.

Question: Implement an LRU cache with O(1) get/put, then add per-entry TTL.

Answer: Not included in the repository.

### 603. Implement a token-bucket rate limiter for an LLM API where cost scales with tokens, then make it distributed.

Question: Implement a token-bucket rate limiter for an LLM API where cost scales with tokens, then make it distributed.

Answer: Not included in the repository.

### 604. Write an async batch processor that runs an LLM call over 50,000 documents with a concurrency limit, retries with jitter, and error isolation.

Question: Write an async batch processor that runs an LLM call over 50,000 documents with a concurrency limit, retries with jitter, and error isolation.

Answer: Not included in the repository.

### 605. Write a streaming SSE parser for LLM token streams that handles arbitrary chunk boundaries.

Question: Write a streaming SSE parser for LLM token streams that handles arbitrary chunk boundaries.

Answer: [How does Token Streaming work?](https://outcomeschool.com/blog/how-does-token-streaming-work)

### 606. Implement a minimal agent loop with tool dispatch, error handling, and a step budget.

Question: Implement a minimal agent loop with tool dispatch, error handling, and a step budget.

Answer: [AI Agent Loop](https://outcomeschool.com/blog/ai-agent-loop)

## Behavioral and Scenario-Based Questions

22 items. 1 include an answer link in the repository. 21 have no answer in the repository.

### 607. What is AI Engineering, and how does it differ from Machine Learning Engineering?

Question: What is AI Engineering, and how does it differ from Machine Learning Engineering?

Answer: Not included in the repository.

### 608. How do you decide whether a problem needs AI or a traditional software solution?

Question: How do you decide whether a problem needs AI or a traditional software solution?

Answer: Not included in the repository.

### 609. How do you measure the ROI of an AI feature?

Question: How do you measure the ROI of an AI feature?

Answer: Not included in the repository.

### 610. How do you handle hallucinations when they occur in a production AI system?

Question: How do you handle hallucinations when they occur in a production AI system?

Answer: Not included in the repository.

### 611. How do you decide between using an LLM API vs self-hosting an open-source model?

Question: How do you decide between using an LLM API vs self-hosting an open-source model?

Answer: [Open-Source LLM vs Closed LLM](https://outcomeschool.com/blog/open-source-llm-vs-closed-llm)

### 612. How do you manage stakeholder expectations for AI projects?

Question: How do you manage stakeholder expectations for AI projects?

Answer: Not included in the repository.

### 613. Describe your approach to debugging a poor-performing RAG system.

Question: Describe your approach to debugging a poor-performing RAG system.

Answer: Not included in the repository.

### 614. How do you stay current with the rapidly evolving AI landscape?

Question: How do you stay current with the rapidly evolving AI landscape?

Answer: Not included in the repository.

### 615. How do you balance innovation with reliability in AI systems?

Question: How do you balance innovation with reliability in AI systems?

Answer: Not included in the repository.

### 616. Tell me about a challenging AI project you worked on. What was the problem? What approach did you take? What trade-offs did you make? What was the outcome?

Question: Tell me about a challenging AI project you worked on. What was the problem? What approach did you take? What trade-offs did you make? What was the outcome?

Answer: Not included in the repository.

### 617. How would you handle a situation where an AI model produces biased or harmful outputs in production?

Question: How would you handle a situation where an AI model produces biased or harmful outputs in production?

Answer: Not included in the repository.

### 618. How do you approach cost optimization for an AI system that's exceeding budget?

Question: How do you approach cost optimization for an AI system that's exceeding budget?

Answer: Not included in the repository.

### 619. Describe a time when you had to choose between model accuracy and latency. How did you make the decision?

Question: Describe a time when you had to choose between model accuracy and latency. How did you make the decision?

Answer: Not included in the repository.

### 620. How would you handle a situation where your AI system's quality degrades over time?

Question: How would you handle a situation where your AI system's quality degrades over time?

Answer: Not included in the repository.

### 621. How do you communicate AI limitations to non-technical stakeholders?

Question: How do you communicate AI limitations to non-technical stakeholders?

Answer: Not included in the repository.

### 622. How would you approach building an AI feature with limited labeled data?

Question: How would you approach building an AI feature with limited labeled data?

Answer: Not included in the repository.

### 623. Describe your experience working with cross-functional teams on AI projects.

Question: Describe your experience working with cross-functional teams on AI projects.

Answer: Not included in the repository.

### 624. Where do you see AI engineering heading in the next 3-5 years?

Question: Where do you see AI engineering heading in the next 3-5 years?

Answer: Not included in the repository.

### 625. Why are you interested in this AI engineering role?

Question: Why are you interested in this AI engineering role?

Answer: Not included in the repository.

### 626. Your PM wants to ship an AI feature with a 15% hallucination rate on edge cases. How do you communicate the risk?

Question: Your PM wants to ship an AI feature with a 15% hallucination rate on edge cases. How do you communicate the risk?

Answer: Not included in the repository.

### 627. A non-technical executive asks why your AI feature cannot be 100% accurate. How do you explain LLM limitations?

Question: A non-technical executive asks why your AI feature cannot be 100% accurate. How do you explain LLM limitations?

Answer: Not included in the repository.

### 628. You need to choose between a complex agentic system that scores 15% better on benchmarks, or a simpler RAG pipeline that is easier to maintain. How do you decide?

Question: You need to choose between a complex agentic system that scores 15% better on benchmarks, or a simpler RAG pipeline that is easier to maintain. How do you decide?

Answer: Not included in the repository.

## License notice from the repository

The README ends with this notice:

```
   Copyright (C) 2026 Outcome School

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

The full license text is in the repository file `LICENSE` and at http://www.apache.org/licenses/LICENSE-2.0.
