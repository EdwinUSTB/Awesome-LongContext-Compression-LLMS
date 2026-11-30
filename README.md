# 👀Awesome Long Context  Compression LLMS👀

“Attention is Expensive, Storage is Cheap, Selection is Hard”: A Survey of Memory Mechanisms for Long-Context Compression in LLMs

**Contributions:**
1. Reframes long-context compression as a memory management problem for inference-time compute allocation.
2. Proposes a unified framework based on compute-active memory and compute-inactive memory.
3. Characterizes long-context compression through an information lifecycle: write, store, select, compress, activate, inject, update, and forget.
4. Summarizes key trade-offs, evaluation dimensions, and open problems, including selection mechanisms, dynamic compression, joint optimization of short-term and long-term memory, interpretability, and controllable forgetting.

## Contents

- [Short-term Memory Compression](#short-term-memory-compression)
  - [Prompt / Activation Compression](#prompt--activation-compression)
  - [KV Cache Compression and Eviction](#kv-cache-compression-and-eviction)
  - [Architecture and Serving-Level Memory Optimization](#architecture-and-serving-level-memory-optimization)
- [Long-term Memory Compression](#long-term-memory-compression)
  - [Agent and Conversational Memory](#agent-and-conversational-memory)
  - [RAG and External Knowledge Memory](#rag-and-external-knowledge-memory)
  - [Recurrent / Compressive Model Memory](#recurrent--compressive-model-memory)
  - [Agent Skill and Reflection Memory](#agent-skill-and-reflection-memory)
- [Notes](#notes)



## Short-term Memory Compression

Short-term memory refers to compute-active context: prompt tokens, hidden states, attention state, and KV cache that directly participate in prefill/decode.

### Prompt / Activation Compression

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| LLMLingua | [LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models](https://arxiv.org/abs/2310.05736) | EMNLP 2023 | [microsoft/LLMLingua](https://github.com/microsoft/LLMLingua) | Official |
| LongLLMLingua | [LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression](https://arxiv.org/abs/2310.06839) | ACL 2024 | [microsoft/LLMLingua](https://github.com/microsoft/LLMLingua) | Official |
| Selective Context | [Compressing Context to Enhance Inference Efficiency of Large Language Models](https://arxiv.org/abs/2310.06201) | EMNLP 2023 | [liyucheng09/Selective_Context](https://github.com/liyucheng09/Selective_Context) | Official |
| Gist Tokens | [Learning to Compress Prompts with Gist Tokens](https://arxiv.org/abs/2304.08467) | NeurIPS 2023 | [jayelm/gisting](https://github.com/jayelm/gisting) | Official |
| AutoCompressors | [Adapting Language Models to Compress Contexts](https://arxiv.org/abs/2305.14788) | EMNLP 2023 | [princeton-nlp/AutoCompressors](https://github.com/princeton-nlp/AutoCompressors) | Official |
| Activation Beacon | [Long Context Compression with Activation Beacon](https://arxiv.org/abs/2401.03462) | ICLR 2025 | [FlagOpen/FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) | Official |
| Infini-attention | [Leave No Context Behind: Efficient Infinite Context Transformers with Infini-attention](https://arxiv.org/abs/2404.07143) | arXiv 2024 | [a-r-r-o-w/infini-attention](https://github.com/a-r-r-o-w/infini-attention) | Unofficial |
| Knowing When to Stop | [Knowing When to Stop: Efficient Context Processing via Latent Sufficiency Signals](https://arxiv.org/abs/2502.01025) | NeurIPS 2025 | [ruoyuxie/when-to-stop](https://github.com/ruoyuxie/when-to-stop) | Official |

### KV Cache Compression and Eviction

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| H2O | [H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models](https://arxiv.org/abs/2306.14048) | NeurIPS 2023 | [FMInference/H2O](https://github.com/FMInference/H2O) | Official |
| Scissorhands | [Scissorhands: Exploiting the Persistence of Importance Hypothesis for LLM KV Cache Compression at Test Time](https://arxiv.org/abs/2305.17118) | NeurIPS 2023 | - | Not found |
| StreamingLLM | [Efficient Streaming Language Models with Attention Sinks](https://arxiv.org/abs/2309.17453) | ICLR 2024 | [mit-han-lab/streaming-llm](https://github.com/mit-han-lab/streaming-llm) | Official |
| SnapKV | [SnapKV: LLM Knows What You are Looking for Before Generation](https://arxiv.org/abs/2404.14469) | ACL 2024 | [FasterDecoding/SnapKV](https://github.com/FasterDecoding/SnapKV) | Official |
| HeadKV | [Not All Heads Matter: A Head-Level KV Cache Compression Method with Integrated Retrieval and Reasoning](https://arxiv.org/abs/2410.19258) | arXiv 2024 | [FYYFU/HeadKV](https://github.com/FYYFU/HeadKV) | Official |
| FastKV | [FastKV: KV Cache Compression for Fast Long-Context Processing with Token-Selective Propagation](https://arxiv.org/abs/2502.01068) | arXiv 2025 | [dongwonjo/FastKV](https://github.com/dongwonjo/FastKV) | Official |
| MiniCache | [MiniCache: KV Cache Compression in Depth Dimension for Large Language Models](https://arxiv.org/abs/2405.14366) | NeurIPS 2024 | - | Not found |
| LeanKV | [Unifying KV Cache Compression for Large Language Models with LeanKV](https://arxiv.org/abs/2412.03131) | arXiv 2024 | - | Not found |
| xKV | [xKV: Cross-Layer SVD for KV-Cache Compression](https://arxiv.org/abs/2503.18893) | arXiv 2025 | [abdelfattah-lab/xKV](https://github.com/abdelfattah-lab/xKV) | Official |
| KVzip | [KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction](https://arxiv.org/abs/2505.23416) | NeurIPS 2025 | [snu-mllab/KVzip](https://github.com/snu-mllab/KVzip) | Official |
| EchoKV | [EchoKV: Efficient KV Cache Compression via Similarity-Based Reconstruction](https://arxiv.org/abs/2603.22910) | arXiv 2026 | [noforit/EchoKV](https://github.com/noforit/EchoKV) | Reported |
| Lossless KV Cache Compression to 2% | [Lossless KV Cache Compression to 2%](https://arxiv.org/abs/2410.15252) | arXiv 2024 | - | Not found |
| KV-Compress | [KV-Compress: Paged KV-Cache Compression with Variable Compression Rates per Attention Head](https://arxiv.org/abs/2410.00161) | arXiv 2024 | [IsaacRe/vllm-kvcompress](https://github.com/IsaacRe/vllm-kvcompress) | Official |
| ShotKV | [Can LLMs Maintain Fundamental Abilities under KV Cache Compression?](https://arxiv.org/abs/2502.01941) | arXiv 2025 | - | Not found |

### Architecture and Serving-Level Memory Optimization

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| Multi-Query Attention (MQA) | [Fast Transformer Decoding: One Write-Head is All You Need](https://arxiv.org/abs/1911.02150) | NeurIPS 2019 | - | Not paper-specific |
| Grouped-Query Attention (GQA) | [GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints](https://arxiv.org/abs/2305.13245) | EMNLP 2023 | [fkodom/grouped-query-attention-pytorch](https://github.com/fkodom/grouped-query-attention-pytorch) | Unofficial |
| LongRoPE | [LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens](https://arxiv.org/abs/2402.13753) | ICML 2024 | [microsoft/LongRoPE](https://github.com/microsoft/LongRoPE) | Official |
| Mamba | [Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752) | COLM 2024 | [state-spaces/mamba](https://github.com/state-spaces/mamba) | Official |
| Hymba | [Hymba: A Hybrid-head Architecture for Small Language Models](https://arxiv.org/abs/2411.13676) | arXiv 2024 | [NVlabs/hymba](https://github.com/NVlabs/hymba) | Official |
| DeepSeek-V2 / MLA | [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model](https://arxiv.org/abs/2405.04434) | arXiv 2024 | [deepseek-ai/DeepSeek-V2](https://github.com/deepseek-ai/DeepSeek-V2) | Official |
| DeepSeek-V3 | [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) | arXiv 2024 | [deepseek-ai/DeepSeek-V3](https://github.com/deepseek-ai/DeepSeek-V3) | Official |
| vLLM / PagedAttention | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) | SOSP 2023 | [vllm-project/vllm](https://github.com/vllm-project/vllm) | Official |
| InfLLM | [InfLLM: Training-Free Long-Context Extrapolation for LLMs with an Efficient Context Memory](https://arxiv.org/abs/2402.04617) | arXiv 2024 | [thunlp/InfLLM](https://github.com/thunlp/InfLLM) | Official |
| Jenga | [Jenga: Effective Memory Management for Serving LLM with Heterogeneity](https://arxiv.org/abs/2503.18292) | arXiv 2025 | - | Not found |
| MemAgent | [MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent](https://openreview.net/forum?id=k5nIOvYGCL) / [arXiv](https://arxiv.org/abs/2507.02259) | ICLR 2026 | - | Not found |
| MEM1 | [MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents](https://openreview.net/forum?id=XY8AaxDSLb) / [arXiv](https://arxiv.org/abs/2506.15841) | ICLR 2026 | [MIT-MI/MEM1](https://github.com/MIT-MI/MEM1) | Official |
| Cartridges | [Cartridges: Lightweight and General-Purpose Long Context Representations via Self-Study](https://openreview.net/forum?id=0k5w8O0SNg) / [arXiv](https://arxiv.org/abs/2506.06266) | ICLR 2026 | - | Not found |
| UltraMemV2 | [UltraMemV2: Memory Networks Scaling to 120B Parameters with Superior Long-Context Learning](https://openreview.net/forum?id=QWuXU0qNX0) / [arXiv](https://arxiv.org/abs/2508.18756) | ICLR 2026 | - | Not found |

## Long-term Memory Compression

Long-term memory refers to compute-inactive context outside the current attention window: vector stores, document indexes, graph memory, episodic memory, semantic memory, and external memory banks.

### Agent and Conversational Memory

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| MemoryBank | [MemoryBank: Enhancing Large Language Models with Long-Term Memory](https://arxiv.org/abs/2305.10250) | arXiv 2023 | [zhongwanjun/MemoryBank-SiliconFriend](https://github.com/zhongwanjun/MemoryBank-SiliconFriend) | Official |
| MemGPT | [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) | arXiv 2023 | [cpacker/MemGPT](https://github.com/cpacker/MemGPT) | Official |
| RecMem / RecMind | [RecMind: Large Language Model Powered Agent for Recommendation](https://arxiv.org/abs/2408.05611) | arXiv 2024 | - | Not found |
| MIRROR | [MIRROR: A Memory Framework for Long-term Conversational Agents](https://arxiv.org/abs/2407.18224) | arXiv 2024 | - | Not found |
| MemoryOS | [Memory OS of AI Agent](https://arxiv.org/abs/2506.06326) | EMNLP 2025 | [BAI-LAB/MemoryOS](https://github.com/BAI-LAB/MemoryOS) | Official |
| REMem | [REMem: Reasoning with Episodic Memory in Language Agent](https://openreview.net/forum?id=fugnQxbvMm) | ICLR 2026 | - | Not found |

### RAG and External Knowledge Memory

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| RAG | [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | NeurIPS 2020 | - | Not paper-specific |
| RECOMP | [RECOMP: Improving Retrieval-Augmented LMs with Compression and Selective Augmentation](https://arxiv.org/abs/2310.04408) | EMNLP 2023 | [carriex/recomp](https://github.com/carriex/recomp) | Official |
| xRAG | [xRAG: Extreme Context Compression for Retrieval-Augmented Generation with One Token](https://arxiv.org/abs/2405.13792) | ACL 2024 | [Hannibal046/xRAG](https://github.com/Hannibal046/xRAG) | Official |
| HippoRAG | [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831) | NeurIPS 2024 | [OSU-NLP-Group/HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | Official |
| HippoRAG 2 | [From RAG to Memory: Non-Parametric Continual Learning for Large Language Models](https://arxiv.org/abs/2501.10031) | arXiv 2025 | [OSU-NLP-Group/HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | Official |
| LongMem | [Augmenting Language Models with Long-Term Memory](https://arxiv.org/abs/2306.07174) | ACL 2024 | [Victorwz/LongMem](https://github.com/Victorwz/LongMem) | Official |
| RETRO | [Improving Language Models by Retrieving from Trillions of Tokens](https://arxiv.org/abs/2112.04426) | ICML 2022 | [lucidrains/RETRO-pytorch](https://github.com/lucidrains/RETRO-pytorch) | Unofficial |

### Recurrent / Compressive Model Memory

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| Transformer-XL | [Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context](https://arxiv.org/abs/1901.02860) | ACL 2019 | [kimiyoung/transformer-xl](https://github.com/kimiyoung/transformer-xl) | Official |
| Compressive Transformer | [Compressive Transformers for Long-Range Sequence Modelling](https://arxiv.org/abs/1911.05507) | ICLR 2020 | [lucidrains/compressive-transformer-pytorch](https://github.com/lucidrains/compressive-transformer-pytorch) | Unofficial |
| Recurrent Memory Transformer (RMT) | [Recurrent Memory Transformer](https://arxiv.org/abs/2207.06881) | NeurIPS 2022 | [lucidrains/recurrent-memory-transformer-pytorch](https://github.com/lucidrains/recurrent-memory-transformer-pytorch) | Unofficial |

### Agent Skill and Reflection Memory

| Method | Paper | Venue / Year | Code | Status |
| --- | --- | --- | --- | --- |
| Generative Agents | [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) | UIST 2023 | [joonspk-research/generative_agents](https://github.com/joonspk-research/generative_agents) | Official |
| Voyager | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291) | arXiv 2023 | [MineDojo/Voyager](https://github.com/MineDojo/Voyager) | Official |
| Reflexion | [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) | NeurIPS 2023 | [noahshinn/reflexion](https://github.com/noahshinn/reflexion) | Official |

## Notes

- `Official` means the paper, project page, GitHub README, or indexed paper page explicitly points to that repository.
- `Unofficial` means the repository implements the paper but was not found to be released by the original authors.
- `Reported` means a code repository was found from secondary indexing/search results, but the paper page was not directly verified to include it.
- `Not found` means I did not find a public GitHub repository clearly tied to the paper during this pass.
- PDF link corrections:
  - Selective Context appears in the PDF with an older/inconsistent arXiv identifier; the indexed EMNLP paper is linked above.
  - HeadKV appears in the PDF as `2410.10529`, but the matching HeadKV paper/code found online is `2410.19258`.
  - MemoryOS appears in the PDF as `2501.06326`, but the matching paper/code found online is `2506.06326`.
  - Jenga appears in the PDF as `2502.13145`, but the matching LLM serving memory paper found online is `2503.18292`.
