# Awesome Neuroscience for LLMs

**English** · [简体中文](README.zh-CN.md) · [Suggest a paper](CONTRIBUTING.md) · [CC BY 4.0](LICENSE.md)

How do ideas from neuroscience change what a language model remembers, learns or infers? This reading list connects each idea to a design choice and a comparison you can check.

> **Start here · Does selective memory improve reasoning?** [HOLA](#hola) retrieves more distant facts with the same cache budget. Its commonsense scores barely move. [Brain-guided LLM](#brain-guided-llm) tests reasoning directly by changing the supervision signal.

## Find a paper

| Bottleneck | Design question | Read first |
| --- | --- | --- |
| Long context | Which details deserve an exact copy? | [HOLA](#hola) |
| Sequence modeling | Which states should interact or change? | [SparseLA](#sparsela) · [Motif-Mamba](#motif-mamba) |
| Reasoning | Can brain recordings complement answer labels? | [Brain-guided LLM](#brain-guided-llm) |
| Continual learning | Which updates interfere with old tasks? | [DeltaHippo](#deltahippo) |
| Associative retrieval | How do partial cues recover distributed evidence? | [HippoRAG](#hipporag) · [HippoRAG 2](#hipporag-2) · [Nomi-Mem](#nomi-mem) |
| Embodied memory | How can spatial context guide a decision? | [BSC-Nav](#bsc-nav) |
| Instinct | Can repeated execution bypass step-by-step reasoning? | [Instinct](#instinct) |
| Memory reconstruction | Which details get lost when we retell an event? | [Compressive RAG](#compressive-rag) |

**How to read the evidence.** The first five entries change model computation or training. The next five modify the system around a model. The final study uses a model to investigate memory. [Recent neuroscience](#recent-neuroscience) has its own section. All numbers are author-reported. Each comparison applies to its own evaluation setup.

## Model architecture and training

### HOLA

arXiv · 2026 · [Paper](https://arxiv.org/abs/2607.02303) · [Code](https://github.com/scale-lab-ai/HOLA) · [Weights](https://huggingface.co/Wanyun/hola-340m) · [Recency baseline](https://huggingface.co/Wanyun/hola-recency-340m)

**What earns a place in a small cache?** HOLA pairs a compressed recurrent state with an exact key–value cache. Inspired by [complementary learning systems](https://pubmed.ncbi.nlm.nih.gov/7624455/), it prioritizes large gated prediction residuals. The matched baseline keeps the most recent entries.

On RULER S-NIAH-1 at 32k tokens, the 340M model scored **58%**, versus **24%** for the same cache capacity and read path with recency eviction. The recurrent baseline scored 14%. Across six commonsense tasks, HOLA and recency were effectively tied (42.85 vs. 43.17). See §4.2 and §4.4.

### SparseLA

Nature Communications · 2026 · [Paper](https://www.nature.com/articles/s41467-026-77929-8) · [Code](https://github.com/BICLab/Dendritic-Foundation-Model)

**How much state should a token update?** Drawing on [direction selectivity in dendrites](https://pubmed.ncbi.nlm.nih.gov/12192402/), SparseLA lets each input update a subset of memory branches. The hybrid SparseLA-H periodically adds self-attention.

Figure 6f reports a 60B hybrid trained at lengths up to **4M tokens** and tested on single-fact retrieval at **50M**. The longest test used a sparse grid of positions. It measures fact location, leaving multi-document synthesis at that length open.

### Motif-Mamba

NeurIPS · 2026 · [Paper](https://arxiv.org/abs/2608.00027) · [Results table (中文)](https://cebsit.cas.cn/xwen/kyjz/2026/202612/t20261207_8321975.html)

**Which recurrent connections help?** A low-rank route lets state dimensions exchange information. A second objective constrains the distribution of [three-node connection motifs](https://pubmed.ncbi.nlm.nih.gov/12399590/), an idea shared by network science and circuit analysis.

Across six language benchmarks, the 1.4B model averaged **60.8%** accuracy against Mamba's **59.7%**. That comparison bundles the added route and the motif constraint. To isolate the prior, hold the low-rank route fixed.

### Brain-guided LLM

Nature Machine Intelligence · 2026 · [Paper](https://www.nature.com/articles/s42256-026-01278-w) · [Open PDF](https://zhouchenlin.github.io/Publications/2026-NMI-Reasoning.pdf) · [Code and processed data](https://github.com/pkuxmq/Brain-guided_LLM) · [fMRI dataset](https://openneuro.org/datasets/ds003076)

**Can neural activity teach something answer labels miss?** Motivated by evidence that [language and reasoning can dissociate](https://www.nature.com/articles/s41586-024-07522-w), the authors map model activations to human fMRI responses. NARI steers hidden states during inference. NARF uses brain-guided targets during fine-tuning.

Adding NARF to label supervision improved accuracy by **2.2 percentage points on average** across ten models on premise permutations (Fig. 6a). The 13.2-point gain sometimes quoted is one model's best-of-five comparison on propositional reasoning (Fig. 6b). The main fMRI analysis used ten participants.

### DeltaHippo

arXiv · 2026 · [Paper](https://arxiv.org/abs/2611.01952) · [Code](https://github.com/kkt94/deltahippo)

**Can a model keep learning without replaying earlier examples?** Drawing on [hippocampal indexing](https://pubmed.ncbi.nlm.nih.gov/17696170/), DeltaHippo records directions in input space used by earlier tasks and constrains updates during full fine-tuning. The auxiliary memory is removed at inference.

With Llama-3.1-8B, final average accuracy on TACRED was **77.35%** versus **66.94%** with the backbone frozen after task one. The order reversed on CLINC150 (92.53% vs. 93.08%). Table 1 covers class-incremental tasks. The extra training memory remains a cost.

## Retrieval and embodied systems

### HippoRAG

NeurIPS · 2024 · [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html) · [Code](https://github.com/OSU-NLP-Group/HippoRAG)

**How can one cue recover evidence from several documents?** Inspired by [hippocampal indexing](https://pubmed.ncbi.nlm.nih.gov/17696170/), HippoRAG uses an LLM to extract a graph of facts and runs Personalized PageRank from query-linked nodes to rank passages.

The paper compares single-step graph retrieval with conventional and iterative retrieval on multi-hop questions. A useful diagnostic is whether all supporting passages appear together. Missing links during extraction can limit what graph search recovers.

### HippoRAG 2

ICML · 2025 · [Paper](https://proceedings.mlr.press/v267/gutierrez25a.html) · [Code](https://github.com/OSU-NLP-Group/HippoRAG)

**Does better association cost factual recall?** The second system keeps the graph walk, integrates passages more closely with the index and uses an LLM to select relevant facts at query time.

The authors evaluate factual retrieval, multi-hop association and sense-making separately. Compare the final system against dense retrieval on each task and account for both offline indexing and online model calls. Several components changed between versions.

### Nomi-Mem

arXiv · 2026 · [Paper](https://arxiv.org/abs/2612.06375)

**Can retrieved details revise the original cue?** A sparse associative index activates candidate topics. Dense evidence scores then feed back into the topic weights, drawing on reciprocal hippocampal–cortical interaction.

With GPT-4.1-mini as reader, mean QA F1 over LongMemEval, 2WikiMultiHopQA and MuSiQue was **50.76**, versus **45.44** for ThinkQE. Nomi-Mem trained on an 80/20 query split while ThinkQE ran training-free. This comparison does not isolate the feedback mechanism (§5, Table 2).

### BSC-Nav

Nature Communications · 2026 · [Paper](https://www.nature.com/articles/s41467-026-74358-5) · [Code](https://github.com/Heathcliff-saku/BSC-Nav)

**How does an agent distinguish two similar objects in different places?** Inspired by [cognitive maps](https://pubmed.ncbi.nlm.nih.gov/5124915/), BSC-Nav combines landmarks, routes and a world-centered representation of the environment with multimodal reasoning.

In the real-robot text-instance navigation ablation, success rose from **52%** with landmarks alone to **78%** with the full system. Removing the map also removes dense visual features. This measures the contribution of the combined module (Supplementary Fig. 5c).

### Instinct

**Can repeated execution bypass step-by-step reasoning?** Rather than invoking high-level planning on every step, [Code as Policies](https://arxiv.org/abs/2209.07753) compiles recurring skills into executable programs that react directly to sensory feedback—an engineering path toward instinct-like behavior.

- **Computer use — [SkillWeaver](https://arxiv.org/pdf/2504.07079#page=7) (2025):** An agent explores each website over 160 attempts, synthesizes parameterized Python functions and debugs them across inputs. With GPT-4o, success rose from **22.6%** to **29.8%** on WebArena, and averaged **40.2% → 56.2%** across four live websites. One site (automotive) remained at 11.1%, showing that site-specific practice does not guarantee cross-site transfer (Tables 1–2).
- **Robotic manipulation — [Pixel Code Policy](https://arxiv.org/abs/2611.40331) (2026 · [Code](https://github.com/Jianghanxiao/PixelCodePolicy)):** Generates visual-motor programs from human demonstrations. Across the same 20 initial placements on a real-robot pin-insertion task, programs from 1, 10 and 50 demonstrations succeeded **0, 10 and 19 times** (0%, 50%, 95%) without neural inference at run time. This is a single-task ablation, and upfront synthesis cost averaged 3.8 hours and 112M tokens across 13 ALOHA tasks ([pp. 5–7](https://jianghanxiao.github.io/pixel-code-policy/assets/files/pixel_code_policy.pdf#page=6)).
- **Autonomous practice — [Playful Agentic Robot Learning](https://arxiv.org/pdf/2606.19419#page=8) (2026):** Lets a robot choose its own practice tasks in simulation to grow a skill library. With the same test-time CaP-Agent0 on LIBERO-PRO, success was **23.2%** without practice, **24.7%** after 50 random practice rounds, and **32.3%** after 50 rounds prioritizing rare yet learnable combinations. Gains are reported in simulation and depend heavily on how practice tasks are selected (Table 4).

## Modeling human memory

### Compressive RAG

Nature Communications · 2026 · [Paper](https://www.nature.com/articles/s41467-026-74357-6) · [Simulations](https://github.com/ellie-as/hippocampal-neocortical-RAG)

**Which details survive a compressed memory?** This computational model uses a language model to reconstruct an episode from its gist. A complementary memory retains phrases that the gist alone makes hard to predict.

Figure 3 compares storage length and reconstruction similarity for stories. This tests a hypothesis about human memory. Reconstructing a similar story can still change a decisive fact, so a question-answering application needs a separate factual test.

## Recent neuroscience

These studies describe biological systems. The links in the first column lead to the original research. A shared concept alone cannot establish that a particular algorithm implements the biological mechanism.

| Study | Observation | Limit of the inference |
| --- | --- | --- |
| [Relational inference](https://www.nature.com/articles/s41562-026-02627-w) · Nature Human Behaviour, 2026 | Participants reused a relationship pattern with new characters. In a separate intervention study with 20 participants, temporary modulation of hippocampal activity disrupted structure-based inference. | Evidence for a causal contribution in this task leaves the best computational representation open. |
| [Disentangled representations](https://www.nature.com/articles/s41593-026-02491-x) · Nature Neuroscience, 2026 | In mice, patterns of co-activity in hippocampal cell assemblies separated aspects of experience, including time and context. | Animal population recordings alone cannot select a representation for language models. |
| [Hippocampal–cortical timing](https://pubmed.ncbi.nlm.nih.gov/42296965/) · Neuron, 2026 | During repeated picture learning, coupled ripples shifted from the hippocampus leading to the neocortex leading from the second day onward. | Timing gives no direct readout of which information was transferred. |

## Contributing

[Suggest a paper or correct a result](CONTRIBUTING.md). An especially useful contribution identifies a control that changes how a result should be interpreted.

Last reviewed 2026-12-14 · [License](LICENSE.md)
