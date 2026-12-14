# Awesome Neuroscience for LLMs

[English](README.md) · **简体中文** · [推荐论文](CONTRIBUTING.md) · [CC BY 4.0](LICENSE.md)

脑科学如何改变语言模型记忆、学习和推理的方式？这份综述将每个机制对应到具体的算法改动，并提供可以核查的实验对照。

> **从一个问题读起 · 记得更准，推理就会更好吗？** [HOLA](#hola) 在相同缓存预算下找回了更多远处的事实，常识任务分数却几乎没变。[Brain-guided LLM](#brain-guided-llm) 则改变监督信号，直接检验推理表现。

## 按研究问题查找

| 模型瓶颈 | 关键问题 | 推荐阅读 |
| --- | --- | --- |
| 长上下文 | 哪些细节值得精确保留？ | [HOLA](#hola) |
| 序列建模 | 哪些状态应当交互或更新？ | [SparseLA](#sparsela) · [Motif-Mamba](#motif-mamba) |
| 推理 | 人脑信号能否补充答案标签？ | [Brain-guided LLM](#brain-guided-llm) |
| 持续学习 | 哪些更新会干扰旧任务？ | [DeltaHippo](#deltahippo) |
| 联想检索 | 如何由局部线索找回分散的证据？ | [HippoRAG](#hipporag) · [HippoRAG 2](#hipporag-2) · [Nomi-Mem](#nomi-mem) |
| 具身记忆 | 空间情境如何影响行动？ | [BSC-Nav](#bsc-nav) |
| 本能 | 反复执行后，AI 能否绕过逐步推理直接行动？ | [本能](#本能) |
| 记忆重建 | 复述一段经历会丢失哪些细节？ | [Compressive RAG](#compressive-rag) |

**如何理解证据。** 前五项工作改变模型计算或训练方式，接下来五项改变外围系统，最后一项用模型研究记忆。[近期脑科学发现](#近期脑科学发现)单独列出。所有数字均来自论文作者报告，尚未独立复现，比较限于各自的实验设置。

## 模型架构与训练

### HOLA

arXiv · 2026 · [论文](https://arxiv.org/abs/2607.02303) · [代码](https://github.com/scale-lab-ai/HOLA) · [权重](https://huggingface.co/Wanyun/hola-340m) · [最近项对照](https://huggingface.co/Wanyun/hola-recency-340m)

**容量有限时，该留下什么？** 受[互补学习系统](https://pubmed.ncbi.nlm.nih.gov/7624455/)启发，HOLA 用循环状态压缩历史，另用精确键值缓存保存门控后预测残差较大的内容。对照组优先保留最近的条目。

在 RULER 的 32k 单针检索 S-NIAH-1 上，340M 模型得分 **58%**，同容量、同读取方式的最近项对照为 **24%**，仅用循环状态为 14%。六项常识任务均分却接近持平，HOLA 为 42.85，最近项对照为 43.17。见论文 §4.2、§4.4。

### SparseLA

Nature Communications · 2026 · [论文](https://www.nature.com/articles/s41467-026-77929-8) · [代码](https://github.com/BICLab/Dendritic-Foundation-Model)

**一个 token 应该更新多少状态？** 借鉴[树突对输入方向的选择性响应](https://pubmed.ncbi.nlm.nih.gov/12192402/)，SparseLA 让每次输入只更新部分记忆分支。混合版本 SparseLA-H 周期性加入自注意力。

图 6f 中，60B 混合模型的训练窗口逐步扩到 **400 万 token**，单条事实定位测试外推到 **5000 万**。超长测试采样位置较稀，同等长度的多文档综合推理仍待验证。

### Motif-Mamba

NeurIPS · 2026 · [论文](https://arxiv.org/abs/2608.00027) · [研究团队说明与结果表](https://cebsit.cas.cn/xwen/kyjz/2026/202612/t20261207_8321975.html)

**哪些循环连接值得保留？** 低秩通路让状态各维度交换信息，额外目标约束[三节点连接基元](https://pubmed.ncbi.nlm.nih.gov/12399590/)的分布。这一概念来自网络科学，也用于神经环路分析。

1.4B 模型在六项语言基准上平均准确率为 **60.8%**，Mamba 为 **59.7%**。这个对比同时改变了低秩通路和基元约束。要单独评价结构先验，需固定低秩通路。

### Brain-guided LLM

Nature Machine Intelligence · 2026 · [论文](https://www.nature.com/articles/s42256-026-01278-w) · [全文 PDF](https://zhouchenlin.github.io/Publications/2026-NMI-Reasoning.pdf) · [代码与处理后数据](https://github.com/pkuxmq/Brain-guided_LLM) · [fMRI 数据集](https://openneuro.org/datasets/ds003076)

**人脑活动能补充答案标签遗漏的信息吗？** 受[语言与推理功能可分离的证据](https://www.nature.com/articles/s41586-024-07522-w)启发，研究者把模型激活映射到人类 fMRI 响应。NARI 在推理时调整隐藏状态，NARF 在微调时引入脑信号引导的目标。

在改变前提顺序的逻辑题上，十个模型加入 NARF 后，相对仅用标签监督的平均准确率提高 **2.2 个百分点**（图 6a）。13.2 个百分点来自单个模型在命题推理任务上两组各取五次最佳值的比较（图 6b）。主要脑成像分析纳入十人。

### DeltaHippo

arXiv · 2026 · [论文](https://arxiv.org/abs/2611.01952) · [代码](https://github.com/kkt94/deltahippo)

**不重放旧样本，模型能否继续学习？** 借鉴[海马体索引理论](https://pubmed.ncbi.nlm.nih.gov/17696170/)，DeltaHippo 记录旧任务依赖的输入空间方向，在全量微调时限制更新。推理时移除辅助记忆。

Llama-3.1-8B 在 TACRED 上的最终平均准确率为 **77.35%**，首个任务后冻结主干的对照为 **66.94%**。CLINC150 上顺序反过来，分别为 92.53% 和 93.08%。表 1 的范围是类别增量学习，训练还有额外存储开销。

## 检索与具身系统

### HippoRAG

NeurIPS · 2024 · [论文](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html) · [代码](https://github.com/OSU-NLP-Group/HippoRAG)

**一条线索如何唤起多篇文档中的证据？** 受[海马体索引理论](https://pubmed.ncbi.nlm.nih.gov/17696170/)启发，HippoRAG 用语言模型抽取事实图，从问题对应的节点出发，用个性化 PageRank 排序段落。

原论文在多跳问答上比较单次图检索、常规检索和多轮检索。复核时值得检查全部支撑段落能否同时命中。抽取阶段漏掉的关系也会影响后续检索。

### HippoRAG 2

ICML · 2025 · [论文](https://proceedings.mlr.press/v267/gutierrez25a.html) · [代码](https://github.com/OSU-NLP-Group/HippoRAG)

**加强联想会损害简单事实召回吗？** 第二版保留图上的随机游走，更紧密地整合原文段落，并在查询时借助语言模型筛选相关事实。

作者分开评测事实检索、多跳联想和复杂上下文理解。比较向量检索时，应分别查看三类任务，并同时计算离线建索引与在线调用模型的成本。两版之间改变了多个组件。

### Nomi-Mem

arXiv · 2026 · [论文](https://arxiv.org/abs/2612.06375)

**检索出的细节能反过来纠正联想吗？** 借鉴海马体与新皮层的双向交互，先用稀疏索引激活候选主题，再用细粒度证据的评分反向修正主题权重。

统一由 GPT-4.1-mini 回答时，LongMemEval、2WikiMultiHopQA 和 MuSiQue 三项问答平均 F1 为 **50.76**，ThinkQE 为 **45.44**。Nomi-Mem 按查询做 80/20 划分并训练，ThinkQE 免训练。仅凭此对比无法确定反馈本身的收益（§5，表 2）。

### BSC-Nav

Nature Communications · 2026 · [论文](https://www.nature.com/articles/s41467-026-74358-5) · [代码](https://github.com/Heathcliff-saku/BSC-Nav)

**两个相似物体出现在不同位置，智能体怎样区分？** 受[认知地图](https://pubmed.ncbi.nlm.nih.gov/5124915/)启发，BSC-Nav 把地标、路线和以环境为参照的空间布局结合起来，供多模态模型决策。

在真机文本指定目标导航消融中，只有地标记忆的成功率为 **52%**，完整系统为 **78%**。移除地图也会移除稠密视觉特征，差异反映了组合模块的贡献（补充图 5c）。

### 本能

**反复执行后，AI 能否绕过逐步推理直接行动？** [Code as Policies（代码即策略）](https://arxiv.org/abs/2209.07753)将反复试错与推理得到的经验固化为可执行程序，由感知与环境反馈直接驱动动作，使 AI 在执行时无需重新规划，形成类似本能的底层行动能力。

- **电脑操作 · [SkillWeaver](https://arxiv.org/pdf/2504.07079#page=7)（2025）**：让智能体在每个网站做 160 轮探索与测试，将成功交互写成带参数和前提的 Python 函数。同一 GPT-4o 在 WebArena 上成功率从 **22.6%** 升至 **29.8%**，四个真实站点平均从 **40.2%** 升至 **56.2%**；但其中汽车站点停留在 11.1%，原站点练习不能保证跨站迁移（表 1、2）。
- **机器人操作 · [Pixel Code Policy](https://arxiv.org/abs/2611.40331)（2026 · [代码](https://github.com/Jianghanxiao/PixelCodePolicy)）**：从人类示范中生成视觉运动程序。真机插细销在同一组 20 个测试摆位上，1、10、50 次示范生成的程序分别成功 **0、10、19 次**（0%、50%、95%），部署时无需神经网络推理。这是单项任务消融，且前期生成成本较高（13 项 ALOHA 任务平均耗时 3.8 小时、1.12 亿 token，见[第 5–7 页](https://jianghanxiao.github.io/pixel-code-policy/assets/files/pixel_code_policy.pdf#page=6)）。
- **自主练习 · [Playful Agentic Robot Learning](https://arxiv.org/pdf/2606.19419#page=8)（2026）**：在仿真中让机器人自主选择练习任务并积累技能库。固定测试时的 CaP-Agent0，在 LIBERO-PRO 上无预练为 **23.2%**，随机练 50 轮为 **24.7%**，优先挑少见且有希望学会的组合练 50 轮升至 **32.3%**。结果来自仿真，同等轮数的收益高度依赖任务选择策略（表 4）。

## 用模型研究人类记忆

### Compressive RAG

Nature Communications · 2026 · [论文](https://www.nature.com/articles/s41467-026-74357-6) · [模拟代码](https://github.com/ellie-as/hippocampal-neocortical-RAG)

**压缩一段经历时，哪些细节值得留下？** 这个计算模型用语言模型根据大意重建事件，另存那些仅靠大意难以预测的短语。

图 3 比较故事存储长度与重建相似度，用于检验人类记忆假设。重建故事即使整体相似，也可能改掉关键事实。用于问答时还需单独验证事实准确率。

## 近期脑科学发现

以下工作直接研究生物系统。第一列链接至原始研究。概念相似本身不足以证明某个算法实现了对应的生物机制。

| 研究 | 主要发现 | 证据边界 |
| --- | --- | --- |
| [关系结构推断](https://www.nature.com/articles/s41562-026-02627-w) · Nature Human Behaviour，2026 | 参与者在角色更换后能复用先前的关系模式。在另一项 20 人干预实验中，短暂调节海马体活动后，基于结构的推断变差。 | 这项任务提供了因果证据，哪种计算表征最合适仍待验证。 |
| [经验变量的解耦表征](https://www.nature.com/articles/s41593-026-02491-x) · Nature Neuroscience，2026 | 小鼠海马体细胞群的共同活动呈现出可分离的时间、情境等信息。 | 仅凭动物的神经活动记录无法确定语言模型应采用的表征。 |
| [海马体与新皮层的活动时序](https://pubmed.ncbi.nlm.nih.gov/42296965/) · Neuron，2026 | 在重复图片学习中，从第二天起，耦合涟漪事件从海马体领先转为新皮层领先。 | 信号时序无法直接揭示两者之间传递了什么信息。 |

## 参与贡献

欢迎[推荐论文或修正实验结果](CONTRIBUTING.md)。如果某个对照实验会改变我们对结果的理解，请指出它在论文中的位置。

最近核对日期 2026-12-14 · [内容许可](LICENSE.md)
