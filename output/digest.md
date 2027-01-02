# 每日 AI 论文

生成时间：2027-01-02 06:17 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. MetaEnv: Learning to Build an Agent-Native World

- 分数：34.0  ·  HF 赞：45  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Zihao Li, Sirui Chen, Xuying Ning, Tianxin Wei, Xiyuan Yang, Jingrui He
- 链接：[arXiv](https://arxiv.org/abs/2612.39189) · [PDF](https://arxiv.org/pdf/2612.39189) · [HF](https://huggingface.co/papers/2612.39189)

While much of AI agent research asks how agents can adapt to the real world, the world is not necessarily well-suited to AI agents. We advance an alternative perspective that the world itself can be adapted to better support AI agents. We introduce Agentic World Optimization, a new optimization paradigm that adapts the interconnected ecosystem of human-oriented environments to the distinct capabilities and…

## 2. ABForge: Advancing Experimental Reasoning in LLMs from Verification Targets to Controlled Ablation Design

- 分数：30.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, benchmark, spec
- 作者：Cai Xu, Zheyuan Yang, Yilun Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.49973) · [PDF](https://arxiv.org/pdf/2612.49973) · [HF](https://huggingface.co/papers/2612.49973)

Ablation studies test which components of a method are responsible for its results. Designing one requires two decisions: what to test, and how to test it with a controlled comparison that changes only the target factor. We formulate these decisions as two tasks, Ablation Objective Identification and Ablation Experiment Synthesis, and present ABForge, a post-training framework for both. ABForge reconstructs complete…

## 3. ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction

- 分数：29.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, language model, coding
- 作者：Yingbo Xiao, Zhenyu Li, Bin Hu, Liujia Ma, Zhengwentai Sun, Mutian Xu, Yuantao Chen, Jiahao Chang, Xiaoguang Han
- 链接：[arXiv](https://arxiv.org/abs/2612.48539) · [PDF](https://arxiv.org/pdf/2612.48539) · [HF](https://huggingface.co/papers/2612.48539)

Coding agents can reconstruct an indoor scene as an executable program, in which every object, material and light remains editable. However, open-weight vision-language models (VLMs) still trail closed models in geometric accuracy. Coding every object from scratch makes the task harder, because rigid free-form objects are difficult to express in code and take many render-and-compare edits to approximate. We argue…

## 4. DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models

- 分数：28.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Junyu Zhang, Mingtong Zhang, Runpei Dong, Xialin He, Edison Zhu, Yuchen Zhou, Saurabh Gupta, C. Karen Liu, Dhruv Shah, Huan Zhang, Jiayuan Mao
- 链接：[arXiv](https://arxiv.org/abs/2612.51192) · [PDF](https://arxiv.org/pdf/2612.51192) · [HF](https://huggingface.co/papers/2612.51192)

We aim to unlock the full potential of world-action models (WAMs) in transferring their rich video knowledge of physical interactions and language grounding to robotic actions, particularly for generalization to unseen tasks. Our approach builds on two insights: (1) adapting WAMs to imagine successful video futures can also improve their action predictions, and (2) the correctness of imagined videos is easier to…

## 5. webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Xuanwang Zhang, Yuteng Han, Xinyu Liu, Junze Zhu, Kaiyuan Peng, Yumeng Zhang, Kunze Meng, Yanquan Chen, Mingyu Pei, Zheng Ma, Lewei Lu, Zhen Wu, Xinyu Dai
- 链接：[arXiv](https://arxiv.org/abs/2612.44359) · [PDF](https://arxiv.org/pdf/2612.44359) · [HF](https://huggingface.co/papers/2612.44359)

Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repositories, yet building complete real-world applications from scratch remains an open challenge. Existing software-development benchmarks assess only partial aspects of this capability through requirement-driven generation and screenshot-based interface cloning. Their evaluations emphasize visual…

## 6. Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, tool use, language model, planning
- 作者：Weifeng Lin, Xuecheng Wu, Ruiqi Yan, Chaojun Ni, Haotian Hou, Ganlong Zhao, Yuning Zhang, Yufei Liu, Hao Li, Huangxuan Lin, Xuanyao Tian, Yitao Huang, Siyuan Huang, Jianbo Liu, Xiaogang Wang, Hongsheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.47935) · [PDF](https://arxiv.org/pdf/2612.47935) · [HF](https://huggingface.co/papers/2612.47935)

Robot Use Agents (RUAs) enable vision-language models (VLMs) to control robots through closed-loop planning, tool use, and verification, but calling a large VLM at every control step is slow and costly. Pairing a frontier VLM (System 2) with a fast action policy (System 1) promises lower runtime and cost, yet existing hierarchical RUAs still face instruction mismatch, frequent and costly VLM verification, and poor…

## 7. Compiling Omni-Modality via Unified Programmatic Representation

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, language model, large language, spec
- 作者：Yanlin Li, Hongzhan Lin, Meng Luo, Mong-Li Lee, Wynne Hsu
- 链接：[arXiv](https://arxiv.org/abs/2612.48314) · [PDF](https://arxiv.org/pdf/2612.48314) · [HF](https://huggingface.co/papers/2612.48314)

Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over into every output. However, unified models leave the two semantically misaligned, while agentic systems connect them through prompts whose…

## 8. HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, coding, spec
- 作者：Yan Jiang, Yanran Tang, Ruihong Qiu, Zi Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.47860) · [PDF](https://arxiv.org/pdf/2612.47860) · [HF](https://huggingface.co/papers/2612.47860)

Recent advances in diffusion large language models (dLLMs) enable efficient block-based generation in single-domain settings, where blocks have fixed sizes and tokens within each block are denoised jointly. However, directly extending fixed-size block decoding to multi-domain scenarios is challenging because different domains naturally favour different block size strategies and no single size performs best across…

## 9. CausalMix: Benchmarking Hybrid Causal Discovery with Language Models

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：context window, evaluation, benchmark, language model, large language
- 作者：Yuen Chen, Hari Sundaram, Han Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.47348) · [PDF](https://arxiv.org/pdf/2612.47348) · [HF](https://huggingface.co/papers/2612.47348)

Classical causal discovery methods infer structure from numerical data. Large language models (LLMs) can also draw on prior knowledge about variables and causal mechanisms. Does combining these sources improve graph recovery? When variable names and samples suggest the same graph, a correct prediction alone cannot reveal which source the model used. We formalize hybrid causal discovery as graph recovery from…

## 10. Tracing the Evidence: Faithful Token Attribution Through Vision-Language Reasoning

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, benchmark, language model, spec
- 作者：Bowen Yuan, Danny Wang, Ruihong Qiu, Zijian Wang, Zi Huang
- 链接：[arXiv](https://arxiv.org/abs/2609.37656) · [PDF](https://arxiv.org/pdf/2609.37656) · [HF](https://huggingface.co/papers/2609.37656)

Large vision-language models (LVLMs) exhibit strong reasoning capabilities, yet the visual and textual evidence supporting the generated responses remains difficult to identify. Faithful token attribution explains an LVLM's response by assigning scores that rank image and prompt tokens by how much the model relies on them, such that removing higher-ranked tokens causes the likelihood of the generated response to…

## 11. The Return of Classical Operators: Medical Image Segmentation in the LLM Era

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：language model, large language
- 作者：Qing Xu, Zhen Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50249) · [PDF](https://arxiv.org/pdf/2612.50249) · [HF](https://huggingface.co/papers/2612.50249)

Deep neural networks have dominated medical image segmentation for a decade, yet their segmentation knowledge is implicit in millions of parameters, making each decision difficult to trace and correct. Classical operators express this knowledge explicitly as formulas, but were set aside because every formula had to be designed by hand. We argue that they were constrained not only by their expressiveness, but also by…

## 12. Remembering Can Cause Forgetting, and Should: Retrieval-Induced Inhibition Against Proactive Interference in LLMs

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory, benchmark, language model, retrieval
- 作者：Arya Fayyazi, Saeid Shokoufa, Seyedarmin Azizi, Erfan Baghaei Portaghloo, Mehdi Kamal, Massoud Pedram
- 链接：[arXiv](https://arxiv.org/abs/2612.48018) · [PDF](https://arxiv.org/pdf/2612.48018) · [HF](https://huggingface.co/papers/2612.48018)

When a fact changes within a text, a language model should give the latest value, but it often gives an old one. The more often the fact has changed, the worse this proactive interference becomes, and prompting barely helps. Human memory has a remedy: retrieving one memory suppresses the competing memories that it brings up. We turn this principle into retrieval-induced inhibition (RII), a change to the attention of…

## 13. ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Eyüpcan Çelik, Mehmet Kemal Güllü
- 链接：[arXiv](https://arxiv.org/abs/2612.51060) · [PDF](https://arxiv.org/pdf/2612.51060) · [HF](https://huggingface.co/papers/2612.51060)

The growing concerns regarding data privacy have propelled Federated Learning (FL) as a leading distributed machine learning paradigm, eliminating the need for centralized data pools. However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks. To address these threats, this study proposes a novel…

## 14. PAVE: Paired Asymmetric Views for Efficient and Unified Medical Image Representation Learning

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Yiming Ma, Vicky Goh, Sebastien Ourselin, Michela Antonelli
- 链接：[arXiv](https://arxiv.org/abs/2612.49350) · [PDF](https://arxiv.org/pdf/2612.49350) · [HF](https://huggingface.co/papers/2612.49350)

DINOv3's multi-crop recipe makes its continued self-supervised learning (SSL) costly on high-resolution medical images. We introduce PAVE (Paired Asymmetric Views for Efficient continued SSL), which eliminates local crops and pairs a masked global view with an overlapping full-context view, reusing one grid of teacher patch targets for both. In the masked view, the student encodes only visible patches, and a…

## 15. Dropout Forcing: Unbiased Historical Regularization for Minute-Scale Video Generation

- 分数：12.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zanwei Zhou, Yizhen Zhang, Xijun Wang, Xiaobo Shu, Ziheng Chen, Yuchi Xu, Wenbo Su, Wei Shen, Bo Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.49296) · [PDF](https://arxiv.org/pdf/2612.49296) · [HF](https://huggingface.co/papers/2612.49296)

Autoregressive video generators rely on previously generated frames to maintain temporal continuity, yet this cached history also propagates generation errors into future predictions. To prevent models from over-relying on imperfect history, we introduce \ours{}, a simple historical regularization method for long-horizon video generation. Directly dropping a fixed subset of historical key-value (KV) tokens during…

## 16. MatDuet: Agentic Procedural Material Extraction from Generative Video Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Chong Zeng, Xuanda Yang, Lvmin Zhang, Miloš Hašan, Maneesh Agrawala
- 链接：[arXiv](https://arxiv.org/abs/2612.49288) · [PDF](https://arxiv.org/pdf/2612.49288) · [HF](https://huggingface.co/papers/2612.49288)

Procedural materials are editable programs that generate surface appearance at arbitrary resolution, but authoring them requires substantial expertise. Generating them automatically is a challenging problem that involves both discrete program design and continuous parameter fitting. We introduce MatDuet, which generates executable procedural shader programs from an image of a material and/or a text prompt. In our…

## 17. In Search of Lost Consistency in Dataset Distillation

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Dingcheng Duan, Haoyang Liu, Weichen Zhou, Kaijie Zhu, Yilin Xia, Nuno Vasconcelos, Yijiang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.43762) · [PDF](https://arxiv.org/pdf/2612.43762) · [HF](https://huggingface.co/papers/2612.43762)

Dataset Distillation (DD) condenses large datasets into compact synthetic ones, promising comparable performance at a fraction of the training cost. This would make hyperparameter optimization and neural architecture search feasible even for increasingly large foundation models. Recent DD methods report impressive accuracy, but does dataset distillation truly deliver on its promises? We argue that accuracy alone is…

## 18. It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers

- 分数：11.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zengyi Wo, Yukang Cao, Shiyu Zhang, Zeyu Lou, Chengjing Yuan, Wende Tan, ZY Cui, Jingkang Yang, Shiqi Yang, Liang Wang, Chenyang Si
- 链接：[arXiv](https://arxiv.org/abs/2612.51119) · [PDF](https://arxiv.org/pdf/2612.51119) · [HF](https://huggingface.co/papers/2612.51119)

A failed trial reveals where a vision-language-action (VLA) policy struggles but offers no example of a better action. We introduce RoboITT, a post-training method that replays a failed trial at two points. A proactive takeover teaches prevention before the first visible error. A reactive takeover teaches recovery at error onset. We reset and replay to the selected state. In simulation, the frozen policy or a…

## 19. Serbian Parliament 2013-2022: 2,150.7 Hours of Speech with the Time of Every Word and Every Letter

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Dejan Čugalj
- 链接：[arXiv](https://arxiv.org/abs/2612.49429) · [PDF](https://arxiv.org/pdf/2612.49429) · [HF](https://huggingface.co/papers/2612.49429)

We present a set of 2,150.7 hours of Serbian parliamentary speech in 457,865 pieces, made from 419 sitting days of the National Assembly of the Republic of Serbia between 2013-08-30 and 2022-12-26. The set holds only days that are not in the Serbian ParlaSpeech corpus and keeps its columns, so the two can be used together. The text is the official stenographic record, or the text of ParlaMint for days whose record…

## 20. Teaching LLMs to Know What They Don't Know Before They Try

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, large language
- 作者：Chuang Zhang, Yihao Wei, Zhiming Ma, Henan Wang, Junyi Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.50123) · [PDF](https://arxiv.org/pdf/2612.50123) · [HF](https://huggingface.co/papers/2612.50123)

Large language models (LLMs) frequently produce confident yet incorrect answers, particularly after reinforcement learning (RL) post-training. Existing confidence calibration methods either require costly repeated sampling or couple confidence estimation with answer generation, limiting their practical applicability. In this paper, we propose Reinforcement Learning with Confidence Calibration (RLCC), a training…

## 21. Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec
- 作者：A. F. M. Farhad, Sukanta Nath, Dipta Dhar, Md Sadman Hafiz
- 链接：[arXiv](https://arxiv.org/abs/2612.50131) · [PDF](https://arxiv.org/pdf/2612.50131) · [HF](https://huggingface.co/papers/2612.50131)

Large language models (LLMs) are increasingly proposed as diagnostic assistants in industrial automation, yet their ability to execute deterministic physical rules remains insufficiently evaluated at the reasoning-step level. This study addresses fine-grained fault diagnosis using the AI4I 2020 benchmark dataset, covering five machine failure modes with differing arithmetic complexity. We propose a five-stage…

## 22. When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Beichen Huang, Zongxi Li, Haoran Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.50226) · [PDF](https://arxiv.org/pdf/2612.50226) · [HF](https://huggingface.co/papers/2612.50226)

Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or revisions shift. Overlap-based pruners pass inapplicable turns, whereas LLM filters over-prune history or add high latency. Probing ten models across four architectures uncovers Late-Layer Applicability Collapse: although late reranker layers…

## 23. Safety $\times$ Security: AgentS$^2$Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Wenjie Xiao, Xinhong Duan, Sicheng He, Qingren Zhang, Biyu Zhou, Dongqin Liu, Wei Mi, Hongbin Shi, Xuehai Tang, Songlin Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.50228) · [PDF](https://arxiv.org/pdf/2612.50228) · [HF](https://huggingface.co/papers/2612.50228)

The integration of AI agents into information systems introduces attack surfaces where agent safety failures and software vulnerabilities can interact across system components. Existing benchmarks largely evaluate these risks in isolation, leaving their interactions in end-to-end business workflows underexplored. We introduce AgentS$^2$Range, a benchmark for evaluating long-horizon autonomous cyberattacks on…

## 24. Cross-modal drifting

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec, retrieval
- 作者：Felipe Colombelli, Jen-Hung Wang, Kevin Smith, Gisele Miranda
- 链接：[arXiv](https://arxiv.org/abs/2612.50266) · [PDF](https://arxiv.org/pdf/2612.50266) · [HF](https://huggingface.co/papers/2612.50266)

Learning a conditional distribution from paired modalities can be challenging when each source observation has only one observed target. For conditional drifting, using that single paired target as the empirical target specifies a point mass rather than the population-conditional. We introduce cross-modal drifting (CMD), a framework that constructs a conditional target proxy from the paired targets of nearby source…

## 25. Ontology World Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, reasoning, evaluation, language model, large language, spec, retrieval
- 作者：Jingyuan Wang, Dayan Pan, Lin William Cong, Xiaojian Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50332) · [PDF](https://arxiv.org/pdf/2612.50332) · [HF](https://huggingface.co/papers/2612.50332)

Large language model (LLM) agents are increasingly capable of reasoning, tool use, and multi-step task execution, yet their reliability in external environments remains limited by the lack of an explicit, unified representation of the world in which they operate. Existing approaches expose environmental information through prompts, tool descriptions, retrieval, protocols, and experience, leaving the global…

## 26. Benchmarking vision-language models for coding iRAP road attributes from street imagery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, coding
- 作者：Zhi Hern Tom, Seyed Sina Mohri, Neema Nassir, Shanika Karunaseker
- 链接：[arXiv](https://arxiv.org/abs/2612.50339) · [PDF](https://arxiv.org/pdf/2612.50339) · [HF](https://huggingface.co/papers/2612.50339)

Proactive road safety assessments under the International Road Assessment Programme (iRAP) code infrastructure on every 100-m segment, but manual coding from street imagery is slow, costly and hard to scale. Severe class imbalance also lets automated coders score well on average while missing rare, hazardous configurations. We test whether locally fine-tuned open vision-language models (VLMs) automate prescribed…

## 27. LLM Reasoning within Hierarchical Task Planning for UAV Teams under Unreliable Communication

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, planning
- 作者：Jonah McFadden, Lianqi Yuan, Stanislav Ponomarev, Bishal Thapa, Christopher Brinton
- 链接：[arXiv](https://arxiv.org/abs/2612.50345) · [PDF](https://arxiv.org/pdf/2612.50345) · [HF](https://huggingface.co/papers/2612.50345)

Teams of unmanned aerial vehicles (UAVs) often operate in conditions with unreliable communication and semantic information that is difficult to automatically incorporate into a conventional task planner. Existing task planners typically assume complete knowledge of the mission or reliable communication, whereas agents based on large language models (LLMs) plan unreliably and coordinate through verbose…

## 28. Preserving decisions when shortening rating scales in language evaluation benchmarks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Bin Wen, Xinyu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50351) · [PDF](https://arxiv.org/pdf/2612.50351) · [HF](https://huggingface.co/papers/2612.50351)

A benchmark can retain a separate annotation from every judge and still lose the distinctions that users need. We examine this problem when a five-point rating scale is shortened to four categories for release. Using fixed language model judgments, we compare all four adjacent merges and evaluate the selected mapping on held-out sources. Seven models rated 277 research ideas in the Research Idea Novelty Judgment…

## 29. Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, coding
- 作者：Yunjia Xi, Di Yin, Qiang Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.50393) · [PDF](https://arxiv.org/pdf/2612.50393) · [HF](https://huggingface.co/papers/2612.50393)

Hybrid linear-attention models replace most full-attention layers with linear attention to cut decoding KV-cache memory, yet long-context prefill still propagates every prompt token through all layers. Cross-layer cache sharing enables early-exit prefill at an intermediate layer, but existing designs target only full-attention or sparse-attention models. On hybrid linear-attention backbones, directly sharing their…

## 30. Arena-OM: Agent Harness for Ontology Matching Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language
- 作者：Zhangcheng Qiang
- 链接：[arXiv](https://arxiv.org/abs/2612.50420) · [PDF](https://arxiv.org/pdf/2612.50420) · [HF](https://huggingface.co/papers/2612.50420)

Ontology matching (OM) is a key technique for achieving ontology interoperability. While many OM systems have been developed over the years, OM evaluation has become critical. The variety of OM systems, with different programming languages and customised settings, makes it difficult to conduct fair comparisons. In this paper, we propose Arena-OM, an agentic platform for OM evaluation. Arena-OM adopts harness…

## 31. The Materials Scientist Agent: Reinforcement Learning for Crystal Discovery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, language model
- 作者：Alfonso Amayuelas, Andy Xu, Shuyi Jia, Stephen D. Wilson, William Yang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50434) · [PDF](https://arxiv.org/pdf/2612.50434) · [HF](https://huggingface.co/papers/2612.50434)

Discovering new inorganic crystals can be seen as a search problem, where the evaluation reveals if a candidate is stable, but not how to improve it. For this purpose, we develop an LLM-based agent and train a 4B model to do targeted materials search. We give the model computational tools, have it propose candidates in a Wyckoff representation, check their novelty, and evaluate their stability and properties over…

## 32. What Aggregate Accuracy Hides in Multimodal Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, language model, spec, retrieval
- 作者：Congwen Liang, Quan Zhou, Yaoyu Jiang, Zijun Long
- 链接：[arXiv](https://arxiv.org/abs/2612.50504) · [PDF](https://arxiv.org/pdf/2612.50504) · [HF](https://huggingface.co/papers/2612.50504)

A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory. Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning. Direct inspection of stored textual claims neither generalizes across graphs, layered summaries, and visual pointers nor captures how retrieved images…

## 33. The Turandot Protocol for Self-Renewing Reasoning Benchmarks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, planning
- 作者：Jens Lehmann, Sahar Vahdati
- 链接：[arXiv](https://arxiv.org/abs/2612.50506) · [PDF](https://arxiv.org/pdf/2612.50506) · [HF](https://huggingface.co/papers/2612.50506)

Fixed reasoning benchmarks can quickly saturate as language models improve, and published problems may enter the pretraining data of later models. We investigate whether increasingly capable models can generate progressively more challenging reasoning problems for their peers. In Turandot, our self-renewing protocol for evaluating reasoning in language models, participants both write and solve problems, and…

## 34. A Codebook for Benchmark Lineage: Coding What Changes When a Benchmark Is Built from Another

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, coding
- 作者：Xinyi Liu, Ziqin Xu, Jiaguo Feng, David A. Smith
- 链接：[arXiv](https://arxiv.org/abs/2612.50530) · [PDF](https://arxiv.org/pdf/2612.50530) · [HF](https://huggingface.co/papers/2612.50530)

New benchmarks are often built from older ones. Their items are selected, translated, reformatted or relabelled, increasingly with the help of language models. Existing documentation frameworks mainly describe where a benchmark's data came from and under what licence. We present a codebook that records what each derivation step changed about the evaluation. Each step is an edge between two nodes. The two ends are…

## 35. EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, planning, retrieval
- 作者：Beichen Huang, Zongxi Li, Haoran Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.50633) · [PDF](https://arxiv.org/pdf/2612.50633) · [HF](https://huggingface.co/papers/2612.50633)

Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning. This dependence creates a sharp mismatch when one smaller local model must handle both memory construction and question answering. Across ten settings spanning three open-weight families, five published memory systems underperform raw-turn retrieval in 39 of 50 comparisons,…

## 36. What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Hadi Al Khansa, Chaymaa Abbas, Mariette Awad
- 链接：[arXiv](https://arxiv.org/abs/2612.50644) · [PDF](https://arxiv.org/pdf/2612.50644) · [HF](https://huggingface.co/papers/2612.50644)

As Large Language Models (LLMs) become more capable and are increasingly used in practical applications, reliable evaluation becomes more important. Benchmarks are the main method used to compare models across commonsense reasoning, knowledge, mathematics, summarization, programming, and more recent reasoning tasks. However, the results presented by benchmarks are highly dependent on the benchmarks selected and on…

## 37. Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Satanu Ghosh, Collin Holgate, Neal R. Brodnik, Doug Downey, Samantha Daly, Tresa M. Pollock, Samuel Carton
- 链接：[arXiv](https://arxiv.org/abs/2612.50677) · [PDF](https://arxiv.org/pdf/2612.50677) · [HF](https://huggingface.co/papers/2612.50677)

Large language model (LLM)-based agentic workflows for autonomous scientific discovery hold enormous potential for accelerating science, but produce solutions that are difficult for scientists to verify or reason over. Multiobjective Pareto learning offers a potential solution: an agent that iteratively explores the Pareto frontier of a problem can reveal trends, trade-offs, and knowledge gaps in the solution space.…

## 38. Beyond First-Success Stopping: Unbiased Estimation of Pass@k Curves

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, coding
- 作者：Jinchen Guan, Kangcheng Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.50708) · [PDF](https://arxiv.org/pdf/2612.50708) · [HF](https://huggingface.co/papers/2612.50708)

Repeated sampling can substantially improve the performance of large language models on reasoning and coding tasks. Measuring these gains through the pass@k curve can require millions of generations. Extrapolating from a fitted distribution risks bias. Stopping at the first success preserves unbiasedness but exhausts the budget for every unsolved problem. Can we stop some of these runs early without biasing any…

## 39. PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation, language model
- 作者：Ruslan Berdichevsky, Oded Ovadia, Elad Ben-Zaken, Roei Zigelman
- 链接：[arXiv](https://arxiv.org/abs/2612.50731) · [PDF](https://arxiv.org/pdf/2612.50731) · [HF](https://huggingface.co/papers/2612.50731)

Leading language models increasingly use sparse mixture-of-experts (MoE) architectures, which can shift the bottleneck from computation to memory, and expert pruning can relieve it at a potential cost to accuracy or generalization. We introduce PURGE, a reconstruction-driven method for joint expert selection that accounts for native rerouting and gate renormalization. For each layer, PURGE solves a convex relaxation…

## 40. The Universal Alphabet: LLMs' Solution to Multilinguality

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Aadi Palnitkar
- 链接：[arXiv](https://arxiv.org/abs/2612.50743) · [PDF](https://arxiv.org/pdf/2612.50743) · [HF](https://huggingface.co/papers/2612.50743)

Large Language Models (LLMs) have, as they have grown larger, come to perform well across many languages. The best current LLMs perform very well on a wide variety of multilingual benchmarks, but we do not know how they manage to cope with these varied languages, with all their varied structures and ways of writing. Some sharing of representations across languages has been found, even early in pretraining, along…

## 41. FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Loris Bergeron, Jérôme François, Radu State, Jean Hilger
- 链接：[arXiv](https://arxiv.org/abs/2612.50755) · [PDF](https://arxiv.org/pdf/2612.50755) · [HF](https://huggingface.co/papers/2612.50755)

Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, write quantamental stock reviews that combine quantitative models with fundamental analysis. Each claim is linked to retrieved evidence. Two…

## 42. CAPRE: Counterfactual-Augmented Path-Based Reasoning for Extrapolative Link Prediction on Temporal Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, evaluation, benchmark
- 作者：Dang Huynh, Minh Khau, Thanh Le, Bac Le
- 链接：[arXiv](https://arxiv.org/abs/2612.50890) · [PDF](https://arxiv.org/pdf/2612.50890) · [HF](https://huggingface.co/papers/2612.50890)

Temporal knowledge graphs have tremendous potential for applications, yet the approaches taken to perform link prediction on them continue to suffer from either degrading performance at distant timesteps for history-based interaction forecasting methods or ineffectiveness against over-squashed neighbors for reinforcement learning-based path reasoning algorithms, let alone the temporal embeddings, which are incapable…

## 43. More Than Meets the Eye: Measuring Logical Reasoning Beyond a Single Accuracy

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Xingyi Li, MarkX Qian, Yiran Wang, Junfeng Yan, Biao Wu, Yiheng Li, Jin Jiang, Wenhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50908) · [PDF](https://arxiv.org/pdf/2612.50908) · [HF](https://huggingface.co/papers/2612.50908)

An increasing number of large language models (LLMs) have achieved high accuracy on existing logical reasoning benchmarks, demonstrating impressive performance. However, producing the correct answer does not necessarily imply that a model can reliably identify and respond to the logical relations underlying a problem. Recent studies have highlighted the limitations of using overall accuracy as the primary measure of…

## 44. LoFaR: Understanding RoPE and Extending Models Far Beyond Their Training Length Efficiently

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, context window, benchmark, coding, retrieval
- 作者：Yintao Tai, Weixian Waylon Li, Antonio Vergari, Frank Keller
- 链接：[arXiv](https://arxiv.org/abs/2612.50938) · [PDF](https://arxiv.org/pdf/2612.50938) · [HF](https://huggingface.co/papers/2612.50938)

Rotary position embedding (RoPE) rotates bands of query and key embeddings at frequencies spanning several orders of magnitude. In this work, we ask whether all bands in RoPE are always necessary. For each band and context distance, we analyze whether a model uses it to keep track of position or content, or does not use it at all. We find that for distant tokens, high- and mid-frequency bands can be omitted, and for…

## 45. Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Fan Yang, Junsong Wu, Yihui Cai, Chenyang Fu, Ruiyuan Zhang, Xianyang Liu, Ge Yan, Qian Feng, Xinyang Han, Jiankai Sun, Guanchu Wang, Boyi Li, Tianyu Shi, Zhenya Lin, Guang Chen, Weinan Zhang, Xia Hu, Jun Wang, Shangding Gu
- 链接：[arXiv](https://arxiv.org/abs/2612.50975) · [PDF](https://arxiv.org/pdf/2612.50975) · [HF](https://huggingface.co/papers/2612.50975)

Recent advances in physical recursive self-improvement (RSI) have demonstrated the potential of robot-use agent (RUA) to improve autonomously through physical interaction. However, systematic evaluation remains challenging because existing methods typically rely on their own frameworks. Moreover, prior evaluations primarily focus on task performance, overlooking how agents improve and whether prior experience…

## 46. Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Hongwei Zhang, Xixin Wu, Helen Meng
- 链接：[arXiv](https://arxiv.org/abs/2612.50984) · [PDF](https://arxiv.org/pdf/2612.50984) · [HF](https://huggingface.co/papers/2612.50984)

When two language models are evaluated on the same benchmark subset, their scores generally do not reveal how often exactly one model succeeds. We quantify how omitting this disagreement count limits the probability of identifying the full-benchmark winner. For a prespecified pair evaluated on a uniform sample drawn without replacement, we derive a finite-sample upper bound on the power of any test that uses only…

## 47. Neural Space Programming: Compiling Natural Language into Biological Neural System

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, language model, large language, spec
- 作者：Yuxiang Wei, Zundong Wu, Weiyu Sun, Qizhen Lan, Yanteng Zhang, Vince D. Calhoun
- 链接：[arXiv](https://arxiv.org/abs/2612.50985) · [PDF](https://arxiv.org/pdf/2612.50985) · [HF](https://huggingface.co/papers/2612.50985)

We introduce Neural Space Programming (NSP), in which frontier large language models (LLMs) translate written behavioral descriptions into standalone simulated biological neural systems. The LLM writes compact wiring code for neurons and synapses, compiled once into a static network that acts independently in simulation. Without gradient training, frontier GPT and Gemini models synthesize complete neural systems…

## 48. OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, context window, reinforcement learning, benchmark
- 作者：Haoran Luo, Shangyang Wu, Ziyue Zhu, Qika Lin, Jiapu Wang, Siqiang Luo, Luu Anh Tuan
- 链接：[arXiv](https://arxiv.org/abs/2612.50992) · [PDF](https://arxiv.org/pdf/2612.50992) · [HF](https://huggingface.co/papers/2612.50992)

Omni-modal agents answer questions from text corpora, knowledge bases, long documents and audio-video streams, reading their evidence natively as pixels, pages, frames and sound. Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context compaction, but still face challenges in window saturation before the call budget, evidence lost to…

## 49. SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, context window, benchmark, language model, large language
- 作者：Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, Yu Feng, Luu Anh Tuan
- 链接：[arXiv](https://arxiv.org/abs/2612.51000) · [PDF](https://arxiv.org/pdf/2612.51000) · [HF](https://huggingface.co/papers/2612.51000)

Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the…

## 50. Peacodec: Automatic Compressor Discovery with AI

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Dongyin Hu, Mingmin Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.51042) · [PDF](https://arxiv.org/pdf/2612.51042) · [HF](https://huggingface.co/papers/2612.51042)

Scalable learning for AI and sensing poses new challenges for efficient storage and transfer that existing approaches fail to fully address. We present Peacodec, an open-source tool with which AI agents automatically discover compressors. Provided with representative data from a target modality, a rate-fidelity specification, and a time budget, Peacodec guides an agent to discover an expert-level compressor. The…

## 51. PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, benchmark
- 作者：Zheng Jiang, Fang Niu, Deyao Hong, Yong Yan, Houde Qian, Bo Peng, Huan-ang Gao, Lifeng Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.51073) · [PDF](https://arxiv.org/pdf/2612.51073) · [HF](https://huggingface.co/papers/2612.51073)

AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable benchmark for evaluating persistent personal agents in real computer environments. Built over 46 persistent personal worlds (each seeded…

## 52. Understanding the Principles and Techniques of Efficient LLM Inference

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, coding, spec
- 作者：Zhenyu Wang, Shahriar Nirjon
- 链接：[arXiv](https://arxiv.org/abs/2612.51084) · [PDF](https://arxiv.org/pdf/2612.51084) · [HF](https://huggingface.co/papers/2612.51084)

On the same phone, a language model can process a prompt faster on the GPU and generate subsequent tokens faster on the CPU. On a server, batch size offers a way to balance aggregate throughput and responsiveness for individual users. We analyze how computation and memory traffic shape large language model (LLM) inference on CPUs, GPUs, and heterogeneous systems. Our analysis establishes a handoff threshold below…

## 53. Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu, Ge Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.51095) · [PDF](https://arxiv.org/pdf/2612.51095) · [HF](https://huggingface.co/papers/2612.51095)

Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed from depth measurements and camera calibration, making them vulnerable to sensor errors and degraded visual inputs in…

## 54. Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language
- 作者：Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.51117) · [PDF](https://arxiv.org/pdf/2612.51117) · [HF](https://huggingface.co/papers/2612.51117)

State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is…

## 55. Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, context window, reasoning, benchmark, retrieval
- 作者：Oliver Zahn
- 链接：[arXiv](https://arxiv.org/abs/2612.51130) · [PDF](https://arxiv.org/pdf/2612.51130) · [HF](https://huggingface.co/papers/2612.51130)

Frontier models meet long inputs by widening the context window. Complementary learning systems theory predicts that a transformer alone is incomplete: like a neocortex without a hippocampus, one substrate cannot serve both fast episodic recall and slow generalization. In Sapience, a replaceable transformer reader works beside a persistent, versioned store that keeps what it has read, records which facts replaced…

## 56. Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain, Aman Chadha, Amitava Das
- 链接：[arXiv](https://arxiv.org/abs/2612.51184) · [PDF](https://arxiv.org/pdf/2612.51184) · [HF](https://huggingface.co/papers/2612.51184)

Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation as a controlled behavioral probe: responses generated by a 7B instruction-tuned model are held fixed and evaluated by…

## 57. Successful, but Lucky: Policy-Free Physical Health Checks and Repair for Robot Demonstrations

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jie Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.36489) · [PDF](https://arxiv.org/pdf/2612.36489) · [HF](https://huggingface.co/papers/2612.36489)

Imitation-learning datasets record whether a demonstration succeeded, not whether that success holds if the object becomes slightly heavier or contact more slippery. Because such physical deviations are routine in manipulation, fragile training data weaken downstream policies under physical shifts. We show that fragile successes are widespread and harmful, and present an end-to-end, policy-free physical health-check…

## 58. ACGaussian: Atlas-Compressed Object Semantics for 3D Gaussian Splatting

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Xu Wang, Haojie Chen, Lingzhuo Liu, Qiudan Zhang, Yun Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.41929) · [PDF](https://arxiv.org/pdf/2612.41929) · [HF](https://huggingface.co/papers/2612.41929)

Semantic 3D Gaussian Splatting (3DGS) attaches high-dimensional features to Gaussian primitives but also brings critical challenges such as excessive storage overhead and limited transmission bandwidth. Existing compact-field methods typically redesign field construction, whereas generic vector codecs ignore the 3D structure shared by feature rows. In this paper, we develop ACGaussian, a post-hoc codec that…

## 59. Agentic Data Quality Control for Geospatial In-Situ Time Series

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, spec
- 作者：Patrick Ebel, Oleg Zlydenko, Amitay Sicherman, Justin Ginnetti, Frederik Kratzert, Grey Nearing, Gila Loike, Deborah Cohen, Shmulik Fronman, Reuven Sayag, Avinatan Hassidim, Yossi Matias, Martin Gauch
- 链接：[arXiv](https://arxiv.org/abs/2612.50152) · [PDF](https://arxiv.org/pdf/2612.50152) · [HF](https://huggingface.co/papers/2612.50152)

Global in-situ sensor networks provide essential observations for environmental modeling and forecasting, yet station records suffer from diverse quality defects requiring careful preprocessing. Here we introduce an unsupervised two-stage detect-and-classify pipeline for automated quality control in geospatial in-situ time series. First, modular and interpretable programmatic detectors flag candidate anomalies.…

## 60. E-CONAN Framework for Evaluating Textual Generative Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Khloud Al Jallad, Nada Ghneim, Ghaida Rebdawi
- 链接：[arXiv](https://arxiv.org/abs/2612.50213) · [PDF](https://arxiv.org/pdf/2612.50213) · [HF](https://huggingface.co/papers/2612.50213)

Evaluating large language models (LLMs) remains a significant challenge, as conventional lexical evaluation metrics often fail to capture semantic equivalence and linguistic variations in generated text, while human evaluation remains costly, subjective, and difficult to scale. Building on our previous work introducing E-CONAN, a semantic evaluation framework initially developed for text simplification, this study…

## 61. CHAT: Automated, constrained and hard-label attacks on tabular models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Roy Lahmy, Daniel Deutch, Mahmood Sharif
- 链接：[arXiv](https://arxiv.org/abs/2612.50258) · [PDF](https://arxiv.org/pdf/2612.50258) · [HF](https://huggingface.co/papers/2612.50258)

Evaluating tabular models' adversarial robustness is particularly challenging, as input perturbations must satisfy domain constraints (i.e., semantic relationships between features) to reflect realistic samples. Most existing attacks rely on manually created constraints which are inherently limited. Moreover, as they rely on model gradients or output scores, existing attacks are inadequate for practical settings…

## 62. Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Reshabh K Sharma, Gaurav Mittal, Yu Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.50281) · [PDF](https://arxiv.org/pdf/2612.50281) · [HF](https://huggingface.co/papers/2612.50281)

Computer-use and web agents act on the user interface of a desktop or a browser through clicks, scrolls, keystrokes, and other native input events. They are evaluated almost entirely by task success through a hand-written predicate over the final state of the environment or an LLM judge that reads the agent's trace. The resulting pass-or-fail bit hides how two passing agents or two failing agents differ in behavior.…

## 63. From Adjacency to Similarity: Mitigating Periodic Weak Spots in Compressed Sparse Attention Indexers

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Zecheng Tang, Peijie Diao, Jiaye Fu, Xinyao Rao, Liuxuan Sun, Minjun Yu, Qiu Shen, Wei Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50290) · [PDF](https://arxiv.org/pdf/2612.50290) · [HF](https://huggingface.co/papers/2612.50290)

Recent large language models (LLMs) use sparse attention for efficient long-context inference, with lightweight indexers selecting relevant keys for each query. Compressing adjacent keys into a single index key further reduces indexing cost, but it might introduce periodic weak spots: model performance can vary systematically as critical information shifts within a chunk and degrade substantially near chunk ends. We…

## 64. Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model
- 作者：Yuzhe Gu, Reva Agarwal, Andrew Tao, Benjamin Irving, Xiaoliang "David'' Wei, Yi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.50307) · [PDF](https://arxiv.org/pdf/2612.50307) · [HF](https://huggingface.co/papers/2612.50307)

Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. However, existing humanoid benchmarks focus mostly on motor skills, and their tasks are hand-crafted without a principled account of the abilities that a generalist should…

## 65. Gaia: Stress-Testing Programmatic Policies via Active Environment Shaping

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Jaymari Chua
- 链接：[arXiv](https://arxiv.org/abs/2612.50346) · [PDF](https://arxiv.org/pdf/2612.50346) · [HF](https://huggingface.co/papers/2612.50346)

Deterministic programmatic policies offer low latency and direct inspectability, but standard benchmarks often test them on fixed layouts, clean sensors, nominal physics, or non-adaptive attacks. We evaluate programmatic policies and interface wrappers across six executed benchmark suites covering procedural gridworlds, nonlinear CartPole control, adaptive L_inf digit perception, payment-invariant verification,…

## 66. A Structure-Aware Pre-trained Language Model Can Improve RNA Secondary Structure Prediction

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model
- 作者：Hao Wu, Hongtai Jing, Tao Shen, Sheng Xu, Yu Cheng, Siqi Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.50359) · [PDF](https://arxiv.org/pdf/2612.50359) · [HF](https://huggingface.co/papers/2612.50359)

Accurate prediction of RNA secondary structure is a fundamental yet challenging task in computational biology, crucial for deciphering RNA's functional capabilities. While recent deep learning methods show promise, they are often limited by their failure to explicitly integrate structural information during pre-training and by the scale of their models and datasets. Here, we introduce the Secondary Structure-Aware…

## 67. Many Heads, One Pass: When Are Calibrated LLM Probes Worth Their Cost?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Vivek Singh, Weijia Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50433) · [PDF](https://arxiv.org/pdf/2612.50433) · [HF](https://huggingface.co/papers/2612.50433)

Many applications need several classification decisions about the same input. One natural approach is to run a frozen large language model (LLM) once and train a small classifier on its hidden states for each decision. It is unclear when this is worth the cost of running the LLM. We study banks of calibrated linear probes, mainly on text, with small stress tests on images and video. We ask how accurate they are, how…

## 68. COVE: Concept Vocabulary Evolution for Streaming Continual Visual Instruction Tuning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Zixin Tong, Zhiqiang Gao, Yang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50699) · [PDF](https://arxiv.org/pdf/2612.50699) · [HF](https://huggingface.co/papers/2612.50699)

Continual Visual Instruction Tuning (CVIT) aims to enable multimodal large language models to continuously acquire new vision-language knowledge while retaining previously learned knowledge. Recent studies move toward more realistic streaming settings, where heterogeneous data arrive as interleaved and dynamically evolving distributions. In such streams, both the reuse of accumulated knowledge and the demand for…

## 69. Measuring and Improving Linguistic Competence in Minority Languages: A Case Study for Basque

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Jon F. Apaolaza, Izaskun Aldezabal, Inigo Lopez-Gazpio, Eneko Agirre, Mikel Artetxe
- 链接：[arXiv](https://arxiv.org/abs/2612.50701) · [PDF](https://arxiv.org/pdf/2612.50701) · [HF](https://huggingface.co/papers/2612.50701)

The linguistic competence of LLMs can significantly affect minority-language communities like Basque. Unlike with major languages, frequent non-standard usage can contaminate training data and compromise standard methods for building benchmarks of these capabilities. In this paper, we introduce the Basque Acceptability Test (BAT), a high-quality linguistic competence benchmark derived from official proficiency…

## 70. Can Semantic Variables Run Without the Original Network? Certificates and Complexity for Executable High-Level Programs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, spec
- 作者：Xin Zhang, Hanyao Zeng, Ruoyu Xu, Victor S. Sheng
- 链接：[arXiv](https://arxiv.org/abs/2612.50710) · [PDF](https://arxiv.org/pdf/2612.50710) · [HF](https://huggingface.co/papers/2612.50710)

Variables derived from a neural network are often used to explain, monitor, and steer it because they predict its behavior well. However, such variables may miss information needed for subsequent calculations, and conclusions from them may be wrong without warning. We use a stricter test. A high-level program using only given semantic variables must run without the original network and reproduce its transitions and…

## 71. Which Research Ideas Get Tested? Evidence from 98 NLP Proposals and 43 Project Reports

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding
- 作者：Zhenyu He, Yonghao Lu, Yiming Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50722) · [PDF](https://arxiv.org/pdf/2612.50722) · [HF](https://huggingface.co/papers/2612.50722)

How many distinct research directions are tested when researchers carry out proposals written by humans or generated by large language models? We reanalyze 98 proposals and 43 follow-up reports from a public NLP study. Grouping proposals by intervention and target outcome yields 71 research routes. The reports represent 37 routes and directly test 31 (43.7%). Under a rule assigning one focal route to each report,…

## 72. LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, planning
- 作者：Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi
- 链接：[arXiv](https://arxiv.org/abs/2612.50728) · [PDF](https://arxiv.org/pdf/2612.50728) · [HF](https://huggingface.co/papers/2612.50728)

End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills…

## 73. Graph-in-the-loop inference decouples graph fidelity from language-model scale at two model sizes

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, retrieval
- 作者：Pedram Fard, Jiazi Tian, Cameron Cagan, Chirag J. Patel, Hossein Estiri
- 链接：[arXiv](https://arxiv.org/abs/2612.50801) · [PDF](https://arxiv.org/pdf/2612.50801) · [HF](https://huggingface.co/papers/2612.50801)

Language models that estimate clinical risk can name outcomes that evidence does not support. We evaluated graph-in-the-loop, in which knowledge-graph edges compatible with a patient's record define the candidate answers, an empty set triggers abstention, and code attaches the citations of the selected edge. On a synthetic benchmark of environmental exposure risk, graph-in-the-loop produced no graph-unsupported…

## 74. LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding, spec
- 作者：Muhan Xiao, Shijian Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50820) · [PDF](https://arxiv.org/pdf/2612.50820) · [HF](https://huggingface.co/papers/2612.50820)

Looped language models reuse the same layers across depth, allowing a speculative decoder to verify one block while drafting the next. Starting early requires anticipating how many proposals the verifier will accept and which token it will emit next. Guessing this boundary incorrectly wastes the draft, while waiting leaves less time to prepare it. We introduce LoopDive, a speculative decoder built on the observation…

## 75. Mentioned Is Not Requested: An Action Gate for the JARVIS Desktop Assistant

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Ch ASV Raghavendra Rao, Yashwanth Devavarapu, Rakshitha Ireddi
- 链接：[arXiv](https://arxiv.org/abs/2612.50885) · [PDF](https://arxiv.org/pdf/2612.50885) · [HF](https://huggingface.co/papers/2612.50885)

A user tells a computer, "Lock the screen, wait, no don't", and it locks anyway. Another asks, "How do I turn on Bluetooth?", and instead of explaining, the assistant switches Bluetooth on. In both cases the assistant understood which feature was being talked about. What it missed is that nobody was asking for it. As assistants move from answering questions to controlling computers, this small misunderstanding can…

## 76. RAGossip: Inferring Document Membership in RAG through Target Fact Recovery

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, retrieval
- 作者：Zixuan Zhang, Jinxin Zuo, Yueming Lu, Fenghua Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50902) · [PDF](https://arxiv.org/pdf/2612.50902) · [HF](https://huggingface.co/papers/2612.50902)

A retrieval-augmented generation (RAG) service can reveal which documents an organization has indexed. Even when these documents are publicly available, their inclusion may expose undisclosed research interests or business plans. Inferring the membership of a particular document remains challenging when several sources support the same conclusion. We present RAGossip, a black-box membership inference attack that…

## 77. Back from the Future: Simulation-Grounded Foresight for Consequential Decisions with LLM Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, evaluation
- 作者：Gaole He, Yifan Zhang, Tianle Ren, Ying Huang, Brian Y. Lim
- 链接：[arXiv](https://arxiv.org/abs/2612.50913) · [PDF](https://arxiv.org/pdf/2612.50913) · [HF](https://huggingface.co/papers/2612.50913)

LLM agents are shifting AI from advising people to acting on their behalf through multi-step workflows. Agents with tool-use capabilities exemplify this shift, but consequential or irreversible actions warrant human approval. Approval alone does not ensure meaningful oversight: users often see agent proposals without information about downstream consequences. Assessing these proposals under epistemic uncertainty…

## 78. When Does Prediction Help Planning? A Survey of World Models for Language Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, planning
- 作者：Tusher Bhomik, Soumik Bhattacharjee
- 链接：[arXiv](https://arxiv.org/abs/2612.51004) · [PDF](https://arxiv.org/pdf/2612.51004) · [HF](https://huggingface.co/papers/2612.51004)

Language agents use world models to anticipate the consequences of actions, plan, and learn policies. It remains unclear how reliably predictive fidelity guides model selection. We classify 126 studies by world model construction, utilization, and application domain. We examine prediction metrics and conduct an exploratory synthesis of 1,431 pairwise comparisons from 41 studies. After excluding pairs in which…

## 79. DeepSeg Human-Curated PDAC (DHCP): A Human-Curated Benchmark Dataset for Image Segmentation Tasks

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Xin Xing, William Gasper, Zhikai Chi, Megan B. Wachsmann, Matteo Ligorio, Dario Ghersi
- 链接：[arXiv](https://arxiv.org/abs/2612.51005) · [PDF](https://arxiv.org/pdf/2612.51005) · [HF](https://huggingface.co/papers/2612.51005)

Digital pathology has the potential to transform clinical practice by enabling quantitative, reproducible characterization of tissue architecture from hematoxylin and eosin (H&E) stained whole-slide images (WSIs). However, progress in semantic segmentation -- a key step for many downstream analyses -- has been limited by the scarcity of large, densely annotated, and expertly curated datasets. This limitation is…

## 80. Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, retrieval
- 作者：Achira Lin, Chao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.51072) · [PDF](https://arxiv.org/pdf/2612.51072) · [HF](https://huggingface.co/papers/2612.51072)

Long-term memory systems have moved well beyond single-step retrieval, yet the retriever remains virtually the only reusable component, leaving strong mechanisms across systems unable to work together. We propose RED, a framework partitioning memory access by consumed inputs and output purpose into three independently designable, reusable units: Retrieve (R), Expand (E), and Decide (D). Changing the design unit…

## 81. LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, planning
- 作者：Ciem Cornelissen, Sam Leroux, Pieter Simoens
- 链接：[arXiv](https://arxiv.org/abs/2612.51122) · [PDF](https://arxiv.org/pdf/2612.51122) · [HF](https://huggingface.co/papers/2612.51122)

World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names the change between two frames with a discrete code, which takes the place of the action and teaches the encoder to keep track of the agent.…

## 82. LEGO SAM: Segment Any LEGO Model through Chain of Disassembly

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, retrieval
- 作者：Jiahao Ge, Hanyou Zheng, Runsong Zhu, Hao Xu, Chi-Wing Fu
- 链接：[arXiv](https://arxiv.org/abs/2612.51139) · [PDF](https://arxiv.org/pdf/2612.51139) · [HF](https://huggingface.co/papers/2612.51139)

This paper introduces LEGO SAM, the first 3D segmentation framework for partitioning LEGO models into semantic parts. To start, we formulate LEGO segmentation at atom level with our generalized LEGO-Atomizer to bypass ambiguities in brick-level semantics. We then design a training-free Chain-of-Disassembly (CoD) method to segment the atomized LEGO assemblies. Our method jointly leverages visual evidence from a 2D…

## 83. ReThink: Hierarchical Recurrent Thinking for Autonomous Research

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning
- 作者：Ming Yu, Zhicheng Zhang, Mingfu Liang, Xinyu Gu, Wenjie Lou, Yuqiang Li, Nanqing Dong, Chi Zhang, Xiaosong Wang, Shixiang Tang, Mengdi Liu, Zhangyang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.50127) · [PDF](https://arxiv.org/pdf/2612.50127) · [HF](https://huggingface.co/papers/2612.50127)

AI-for-AI (AI4AI) systems increasingly automate model development and research decisions, yet remain largely confined to local optimization rather than fundamental methodological innovation. We attribute this limitation to two key challenges: unstructured idea generation, which hinders agents from systematically inheriting and recombining prior research insights, and inadequate reward attribution, which makes it…

## 84. The Next Step in 3D Generation Post-Training

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Cao Duy, Hong-Phuc Lai, Anh Tran, Phong Nguyen
- 链接：[arXiv](https://arxiv.org/abs/2612.50153) · [PDF](https://arxiv.org/pdf/2612.50153) · [HF](https://huggingface.co/papers/2612.50153)

Post-training has become an effective approach for aligning generative models with human preferences and task-specific objectives, yet its application to 3D generation remains limited. Existing methods primarily target text-to-3D generation, support only specific model architectures, and rely on insufficiently justified reward and rendering designs, often yielding marginal improvements at substantial training cost.…

## 85. GROVE: Guiding Diverse Exploration for Autonomous Scientific Problem Solving

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, spec
- 作者：Ziyang Cheng, Fan Zhang, Zijing Liu, Hao Wang, Hong Cheng, Jeffrey Xu Yu, Yu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50156) · [PDF](https://arxiv.org/pdf/2612.50156) · [HF](https://huggingface.co/papers/2612.50156)

Autonomous research agents solve complex scientific tasks through iterative exploration to identify effective task-specific optimization strategies. However, despite structuring the research process via orchestration mechanisms such as tree expansion or parallel execution, existing systems still under-explore in practice due to limited initial coverage and premature convergence toward similar solutions.…

## 86. EvoCost: Cost-Effective Agents via Harness Self-Evolution

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark
- 作者：Meihao Fan, Yuxin Zhang, Ju Fan, Shaolei Zhang, Jie Song, Peng Li, Tieying Zhang, Jianjun Chen, Wu Xiang, Xiaoyong Du
- 链接：[arXiv](https://arxiv.org/abs/2612.50163) · [PDF](https://arxiv.org/pdf/2612.50163) · [HF](https://huggingface.co/papers/2612.50163)

LLM agents can incur substantial inference cost on complex tasks that require long interaction trajectories. Existing cost-saving methods mainly compress accumulated history or control execution stopping, but do not change the behavior that generates unnecessary interactions. We introduce EvoCost, a framework for cost-effective harness self-evolution that learns from execution experience to reduce unnecessary…

## 87. AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Chang Sun, Maria Spiropulu, Qibin Liu, Zehuan Zhang, Michael Chenxu Li, Wayne Luk, Jiangze Meng, Jiayang Li, Zhiqiang Que
- 链接：[arXiv](https://arxiv.org/abs/2612.50180) · [PDF](https://arxiv.org/pdf/2612.50180) · [HF](https://huggingface.co/papers/2612.50180)

Spiking neural networks (SNNs) are attractive for efficient and low-latency inference on FPGAs, but their recurrent dynamics pose challenges for both numerical optimization and hardware implementation. Quantization errors can alter neuron-state evolution and spike timing, while temporal mapping requires balancing latency, throughput, and resource utilization. This work presents AQSpike, an open-source…

## 88. SecondLook: Post-Hoc Self-Verification of Radiology Reports Generated by Vision-Language Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding
- 作者：Shrinidhi Sridhar, Adinath Madhavrao Dukre, Imran Razzak
- 链接：[arXiv](https://arxiv.org/abs/2612.50182) · [PDF](https://arxiv.org/pdf/2612.50182) · [HF](https://huggingface.co/papers/2612.50182)

Large vision-language models (LVLMs) often report findings unsupported by the reference report. Decoding methods counter this by contrasting the real and a perturbed image during generation, but we find this contrast is at chance at the word naming the finding (AUROC 0.53) and stronger at preceding qualifiers such as "mild" (0.66). Therefore, we propose SecondLook, which verifies each affirmed finding after…

## 89. Heuristic Learning for Time Series Forecasting: Beating Neural Forecasters with Code and Common Sense

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language
- 作者：Du Yin, Yue Tan, Lindong Xie, Jing Du, Xiachong Lin, Ruiyi Yang, Wilson Wongso, Toan Nguyen, Xiaobao Song, Hao Xue, Flora Salim
- 链接：[arXiv](https://arxiv.org/abs/2612.50186) · [PDF](https://arxiv.org/pdf/2612.50186) · [HF](https://huggingface.co/papers/2612.50186)

Neural networks forecast time series well because they learn the behaviour of real series from data. We ask whether a large language model (LLM) can write such knowledge down as a program instead. In HeurTS, the LLM reads the past of a dataset and writes a forecaster that contains no trained weights and runs without the LLM. The LLM knows sound methods but not always when they apply, so we let it study its early…

## 90. CounterGround3D: Probing and Improving 3D LMM Grounding with a Counterfactual Intervention Benchmark

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Quan Liu, Weihao Xuan, Junjue Wang, Naoto Yokoya, Ling Shao, Shijian Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.50188) · [PDF](https://arxiv.org/pdf/2612.50188) · [HF](https://huggingface.co/papers/2612.50188)

Reliable 3D grounding requires large multimodal models (LMMs) to base their predictions on the visual evidence present in the point cloud. However, existing 3D LMMs tend to be dominated by language priors and dataset-level correlations, while frequently neglecting visual input. We introduce CounterGround3D, a counterfactual intervention benchmark that directly evaluates whether model predictions track controlled…

## 91. MAGE: Matrix-Weighted Attention Graph Energies for LLM Family Fingerprinting

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language
- 作者：Taekyun Lee, Chanyeong Jeong, Younho Jin, Hyo-Sung Ahn
- 链接：[arXiv](https://arxiv.org/abs/2612.50197) · [PDF](https://arxiv.org/pdf/2612.50197) · [HF](https://huggingface.co/papers/2612.50197)

Limited transparency in large language model (LLM) development motivates provenance analysis to distinguish independently developed models from derivatives. We introduce Matrix-weighted Attention Graph Energies (MAGE), a framework for extracting attention metrics that can be used as model fingerprints. MAGE represents self-attention as a matrix-weighted graph, with tokens as nodes and attention-weighted value-output…

## 92. Backstop First: Empirical Failure Modes of Reasoning-DoS Defenses and the Role of Deterministic Caps

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, coding
- 作者：Chao Pan
- 链接：[arXiv](https://arxiv.org/abs/2612.50211) · [PDF](https://arxiv.org/pdf/2612.50211) · [HF](https://huggingface.co/papers/2612.50211)

Large Reasoning Models (LRMs) solve complex problems through extended chains of thought. However, variable-length decoding exposes serving systems to Reasoning Denial-of-Service (Reasoning-DoS) attacks, where prompt-only inputs inflate token usage and stall concurrent batches. Existing mitigations span six paradigms, including early-exit monitors, pre-reasoning routing and prompt auditing, external trajectory…

## 93. How Much Is Left to Learn? Predicting Model Accuracy Beyond the Learning Curve

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec
- 作者：Zhiyan Wang, Xinyi Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.50236) · [PDF](https://arxiv.org/pdf/2612.50236) · [HF](https://huggingface.co/papers/2612.50236)

How much would a forecasting model gain from a longer history or more observations per period? We estimate this learning surface from a small labelled pilot. For the population squared bias of ridge regression, we prove a sharp stability exponent for extrapolation. Two such curves can agree to within 0.3% of signal energy throughout the observed range yet differ by 29% at a sixteenfold reduction in penalty. Products…

## 94. ReCarve: Exact Unlearning When Shards Are Carved from the Data

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Md Kamran S Rashid, Malay Bhattacharyya
- 链接：[arXiv](https://arxiv.org/abs/2612.50250) · [PDF](https://arxiv.org/pdf/2612.50250) · [HF](https://huggingface.co/papers/2612.50250)

Machine unlearning removes the influence of specific training records from a model. Exact unlearning requires the result to equal a model retrained from scratch without them. To avoid full retraining, sharded methods such as SISA split the data into shards, train one model per shard, and retrain only the affected shard. This is exact because the partition is fixed in advance. Many systems, however, derive it from…

## 95. AgentBridge: Efficient State Synchronization in Cloud-Edge Agent Systems

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation
- 作者：Di Wu, Yining Jia, Jiawei Luo, Yizhou Han, Yijun Shen, Zheming Wang, Bo Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50305) · [PDF](https://arxiv.org/pdf/2612.50305) · [HF](https://huggingface.co/papers/2612.50305)

Cloud-edge agent systems rely on information exchange to coordinate task execution. However, existing approaches often fail to provide agents with the information they need when making decisions, leading to ineffective task delegation and delayed intervention. In this paper, we propose AgentBridge, a state synchronization layer that dynamically determines what information to synchronize between cloud and edge agents…

## 96. Risk-Regularized Spectral Recycling for Continual Low-Rank Adaptation

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Zeyang Zhang, Tieliang Gong, Junyan Lu, Jialun Wu, Hong Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50325) · [PDF](https://arxiv.org/pdf/2612.50325) · [HF](https://huggingface.co/papers/2612.50325)

Although low-rank adaptation (LoRA) is effective for continual learning, prevailing methods freeze retained output subspaces and decouple compression from adaptation, preventing safe direction reuse across disjoint input supports while permitting historical drift. To resolve this issue, we propose \textbf{R}isk-Regularized \textbf{S}pectral \textbf{R}ecycling (RSR-LoRA), which penalizes input-conditioned functional…

## 97. EntroMCU: A Hardware-Algorithm Vision for LLM Inference on Microcontrollers

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, spec
- 作者：Arnab Sanyal, Sandeep P. Chinchali, Gourav Datta
- 链接：[arXiv](https://arxiv.org/abs/2612.50328) · [PDF](https://arxiv.org/pdf/2612.50328) · [HF](https://huggingface.co/papers/2612.50328)

While small LLMs in the range of 100M-500M parameters have enabled on-device inference using edge GPUs, mobile SoCs, and even Pi-class systems, bare-metal microcontroller-based deployment remains open to this day for all models beyond a trivial size. The challenges include up to 1-2 MB of on-chip SRAM, no external DRAM, single in-order cores, low-power budgets of 10-100 mW, and an autoregressive loop causing a large…

## 98. Direct generation of stable catalyst surfaces from target reaction energetics

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, spec
- 作者：Junho Yang, Sihyun Joo, Jaejung Park, Bumsoo Park, Seungchul Lee, Yeon Sik Jung, Ohmin Kwon, Donghun Kim, Seungbum Hong
- 链接：[arXiv](https://arxiv.org/abs/2612.50338) · [PDF](https://arxiv.org/pdf/2612.50338) · [HF](https://huggingface.co/papers/2612.50338)

Computational catalyst discovery still relies on screening predefined structures. Generative models could accelerate this search by designing catalyst surfaces from target reaction energetics. For multistep reactions, however, a central challenge is to generate surfaces that simultaneously match target free energies for all intermediates while ensuring bulk and surface stability. Here we introduce SCALAR, combining…

## 99. A NetFlow Benchmark House of Cards? Cumulative Feature Ablation in Intrusion Detection

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Lilia-Eliana Popescu-Apreutesei, Mihai-Sorin Iosupescu, Sabina-Cristiana Necula
- 链接：[arXiv](https://arxiv.org/abs/2612.50347) · [PDF](https://arxiv.org/pdf/2612.50347) · [HF](https://huggingface.co/papers/2612.50347)

A field that separates attack traffic from benign traffic in flow-based network intrusion detection can also reflect the service layout or attack schedule of the benchmark. We examine how much of the reported NetFlow score survives the cumulative removal of service and protocol information, stack and application metadata, and absolute capture time. The study covers four benchmark families, three NetFlow generations…

## 100. PAREX: Gold-Free Answer-Preserving Early Exit for Reasoning Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark
- 作者：Ke Xiao, Qiyuan Wang, Christos Anagnostopoulos, Dongzhu Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.50363) · [PDF](https://arxiv.org/pdf/2612.50363) · [HF](https://huggingface.co/papers/2612.50363)

Large reasoning models often reach their eventual answer well before finishing long chain-of-thought traces, incurring substantial redundant computation during serving. Existing training-free early-exit heuristics rely on fixed thresholds on intermediate-answer confidence or cross-step answer consistency whose reliability drifts across models and tasks, while learning from service logs faces a partial-feedback…

## 101. Forget Not the "Not": Tracing and Boosting Negation in Unified Multimodal Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language
- 作者：Jiyoon Kim, Junha Park, Jaehui Hwang, Songkuk Kim, Jong-Seok Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.50392) · [PDF](https://arxiv.org/pdf/2612.50392) · [HF](https://huggingface.co/papers/2612.50392)

Unified multimodal models (UMMs) generate images with a large language model, yet they still ignore negation: asked for "a woman without sunglasses," they often draw the sunglasses. We analyze why UMMs fail on negation by tracing the negation cue (not, no, without) through their language backbone. To this end, we introduce a contribution score that traces an MLP neuron back to the value vector of each prompt token,…

## 102. More Steps Do Not Help: Overcoming Sampling Bias in Time-Series Diffusion Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec
- 作者：Du Yin, Estrid He, Julián Jerónimo Bañuelos, Yang Yang, Feng Hu, Yuchen Luo, Yue Tan, Hao Xue, Stephan Sigg, Flora Salim
- 链接：[arXiv](https://arxiv.org/abs/2612.50395) · [PDF](https://arxiv.org/pdf/2612.50395) · [HF](https://huggingface.co/papers/2612.50395)

Fast solvers for time-series diffusion models aim to match samplers of hundreds of steps in about 20 network evaluations. Across six model families and eleven data sets, we find that the best fast solver already does, yet in four families both it and the long samplers miss the mean and the power spectrum of real data. The main cause is that the sampling states drift away from the noised training data, whose mean and…

## 103. Adapt, Then Certify: Stage-Decoupled Selective Prediction with Knowledge Graph Foundation Models on Unseen Graphs

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec
- 作者：Xiaoli Yu, Chunlei Yu, Mao Wang, Jiamiao Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.50418) · [PDF](https://arxiv.org/pdf/2612.50418) · [HF](https://huggingface.co/papers/2612.50418)

Knowledge graph foundation models answer link-prediction queries on unseen graphs but do not indicate which answers are correct. A finite-sample certificate returns a subset of answers with a bounded error rate. Existing certified selection methods hold the model fixed, certifying few answers when top-ranked predictions are often wrong, whereas tuning on labeled queries consumes labels needed for certification. We…

## 104. Accurate imputations can yield biased statistical estimates

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Roy Seo, Minseo Kim, Eun-Sol Kim, for the Alzheimer's Disease Neuroimaging Initiative
- 链接：[arXiv](https://arxiv.org/abs/2612.50444) · [PDF](https://arxiv.org/pdf/2612.50444) · [HF](https://huggingface.co/papers/2612.50444)

Imputation is often evaluated through pointwise reconstruction error, although scientific inference depends on statistical properties of completed data. We benchmarked seven methods using 116,381 neuropsychological assessment visits across four datasets and 36 missingness settings. ReMasker achieved the lowest mean squared error in 34 settings, whereas a conditional diffusion model achieved the lowest continuous…

## 105. Reading CT Like a Radiologist: Agentic Discovery of Interpretable CT Findings

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, spec
- 作者：Shaohui Zhang, Pedro R. A. S. Bassi, Wenxuan Li, Xiaoxi Chen, Xinze Zhou, Chuntung Zhuang, Kang Wang, Yang Yang, Jiancheng Yang, Yaoyao Liu, Yingying Li, Jing Huang, Zongwei Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.50501) · [PDF](https://arxiv.org/pdf/2612.50501) · [HF](https://huggingface.co/papers/2612.50501)

Abdominal CT diagnosis rests on visual signs that radiologists judge by eye and describe in words, such as a dilated duct or a nodular liver surface. These words are not measurements: an uncertain sign can only be called "suspicious", and a report states only what its writer chose to name. We ask whether guidelines, literature, and reports can inspire quantitative imaging features that clinicians can check. Deep…

## 106. Measuring Stochastic Events in a Press Archive with Local Open-Weight Models: Validation without Human Labels

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding
- 作者：Bastián González-Bustamante
- 链接：[arXiv](https://arxiv.org/abs/2612.50527) · [PDF](https://arxiv.org/pdf/2612.50527) · [HF](https://huggingface.co/papers/2612.50527)

Research on cabinet politics treats protests, economic crises, scandals and natural disasters as shocks that can destabilise governments, but comparable event histories for presidential democracies are scarce and costly to code by hand. This paper examines whether open-weight language models deployed locally can measure these events in a historical press archive, and how such measures can be validated before human…

## 107. FlemingBench: How Many Scientific Discoveries Are Our AI Agents Missing?

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark
- 作者：Yiru Dong, ChengLin Dai, Jihuan Shang, Leijun Zhou, Yanke Yu, Zhihao Liu, Qu Xiang, Xuejun Wu, Buyue Qian, Xi Chen, Yaowei Zheng, Junhao Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.50532) · [PDF](https://arxiv.org/pdf/2612.50532) · [HF](https://huggingface.co/papers/2612.50532)

Alexander Fleming won a Nobel Prize for discovering penicillin after shifting his focus from bacteria to the mold that killed them. We call discovery beyond the original task ExDiscovery. How many such discoveries are AI agents missing as they work on scientific tasks? This question is hard to answer because we rarely know what discoveries are possible beyond the original task. We introduce FlemingBench, a benchmark…

## 108. Where to Focus Matters: Cubic Unfolding Interaction for Efficient Semi-Dense Feature Matching

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Leyang Wang, Kezhi Wang, Hao Zhao, Zonghai Chen, Qinglei Wang, Xingxing Zuo, Jikai Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50547) · [PDF](https://arxiv.org/pdf/2612.50547) · [HF](https://huggingface.co/papers/2612.50547)

Image feature matching establishes reliable correspondences across views and underpins camera pose estimation, 3D reconstruction, and visual localization. Recent detector-free methods improve accuracy through attention-based interaction, but such designs suffer from substantial computational redundancy. Mamba offers a linear-complexity alternative, yet existing scanning strategies are mainly designed for…

## 109. Low-Power GELU-Induced Dynamic Precision for Feed-Forward Networks in Transformers

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, coding
- 作者：Kai-Chieh Hsu, Tian-Sheuan Chang
- 链接：[arXiv](https://arxiv.org/abs/2612.50566) · [PDF](https://arxiv.org/pdf/2612.50566) · [HF](https://huggingface.co/papers/2612.50566)

Feed-forward networks (FFNs) consume a massive portion of the computation and memory budget in modern Transformers, yet dynamic mixed-precision techniques tailored to alleviate their overhead remain largely underexplored. Interestingly, the smooth activation functions (e.g., GELU) commonly utilized in FFNs feature low-derivative negative regions that can inherently tolerate larger quantization errors. Exploiting…

## 110. State Mamba: Spatiotemporal EEG State-Space Model with Dynamic Brain Alignment for Cross-Subject Representation

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, coding
- 作者：Weining Weng, Yang Gu, Yuan Ma, Yuchen Liu, Yingwei Zhang, Yiqiang Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50570) · [PDF](https://arxiv.org/pdf/2612.50570) · [HF](https://huggingface.co/papers/2612.50570)

Cross-subject EEG decoding remains a fundamental challenge due to substantial inter-subject variability in brain activity, which hinders the development of subject-independent EEG models. Despite progress in extracting cross-subject invariant features, existing studies neglect the shared neural responses that arise under similar cognitive or emotional states across individuals, limiting their ability to learn…

## 111. SnakeVLA: A Vision-Language-Action Model for Snake Robots

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, spec
- 作者：Yongdong Wang, Yuya Shimizu, Yusheng Wang, Jiaxu Wu, Tetsushi Kamegawa, Yuichiro Toda, Wei Wu, Shengbo Eben Li, Hajime Asama, Atsushi Yamashita, Takayuki Matsuno
- 链接：[arXiv](https://arxiv.org/abs/2612.50583) · [PDF](https://arxiv.org/pdf/2612.50583) · [HF](https://huggingface.co/papers/2612.50583)

Vision-Language-Action (VLA) models for wheeled, legged and aerial robots generally assume a base that carries the camera and follows a velocity command. Snake robots, which can enter narrow spaces in collapsed buildings, have no such base, and their joints swing the camera during locomotion. In this paper, we present SnakeVLA, the first VLA model for snake robots. A vision-language model trained from the low…

## 112. Shared Coordinates Between Names and Attribute Concepts in Language Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, spec
- 作者：Wenxuan Zhang, Hailiang Yang, Yang Cao, Yonghe Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.50594) · [PDF](https://arxiv.org/pdf/2612.50594) · [HF](https://huggingface.co/papers/2612.50594)

Given a person's name, language models can often recall facts such as their birthplace and occupation. Prior work has shown that these attributes can be decoded from name representations. Yet how does the model's representation of Marie Curie's occupation relate to its representation of physicist in isolation? The results show that names and the corresponding attribute concepts share coordinates. The same concept…

## 113. Sycophancy as Reweighting: An Interpretable Model of How LLMs Yield to Users

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language
- 作者：Daisuke Kikuta
- 链接：[arXiv](https://arxiv.org/abs/2612.50619) · [PDF](https://arxiv.org/pdf/2612.50619) · [HF](https://huggingface.co/papers/2612.50619)

LLM sycophancy refers to the tendency of large language models (LLMs) to change their answers to agree with users. Due to the stochastic nature of LLM outputs, sycophancy itself is probabilistic. In particular, our preliminary analysis reveals that LLM sycophancy is anchored to the LLM's own initial answer distribution. Based on this finding, we introduce a two-stage probabilistic model that decomposes the influence…

## 114. Linear graph optimal transport: theoretical guarantees and applications to graph comparison

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Dai Hai Nguyen, Jinchuan Liao, Hiroshi Mamitsuka, Atsuyoshi Nakamura
- 链接：[arXiv](https://arxiv.org/abs/2612.50630) · [PDF](https://arxiv.org/pdf/2612.50630) · [HF](https://huggingface.co/papers/2612.50630)

Graph optimal transport (GOT) and its filtered extension fGOT compare graphs through the Bures--Wasserstein distance between Gaussian distributions associated with the graphs, thereby capturing global spectral structure. However, pairwise node alignment is computationally expensive, and the resulting distances do not generally induce positive-definite kernels. We propose \textbf{linear fGOT}, which aligns each graph…

## 115. Supervise What You Certify: Stop-Harm Prediction for Early Stopping in Reasoning Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark
- 作者：Jie Wang, Hongxiang Peng, Longyi Liu, Gene Wen, Yuxing Han
- 链接：[arXiv](https://arxiv.org/abs/2612.50663) · [PDF](https://arxiv.org/pdf/2612.50663) · [HF](https://huggingface.co/papers/2612.50663)

Reasoning models gain accuracy by generating long chains of thought, but incur substantial inference cost and often continue reasoning after reaching a correct answer. Early stopping aims to remove redundant computation while limiting accuracy loss. Existing learned stoppers use supervision based on current-answer correctness, answer agreement, or later answer stability. These targets do not directly capture…

## 116. PoseAdapt: Pose-Conditioned Action Policy Learning with Test-Time Adaptation for Robotic Manipulation

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Jian Liu, Shujuan Chen, Jian Xiao, Junyao Song, Yuchang Zhu, Na Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.50682) · [PDF](https://arxiv.org/pdf/2612.50682) · [HF](https://huggingface.co/papers/2612.50682)

Imitation learning has shown strong potential for robotic manipulation, yet its deployment remains limited by insufficient geometric guidance and poor robustness to distribution shifts. Existing 3D visuomotor policies typically generate action chunks directly from the current scene point cloud, without an explicit manipulation-relevant condition that captures the global geometric relationship between the robot and…

## 117. LaMPlace: Learning to Optimize Cross-Stage Metrics in Macro Placement

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Zijie Geng, Jie Wang, Ziyan Liu, Siyuan Xu, Zhentao Tang, Shixiong Kai, Mingxuan Yuan, Jianye Hao, Feng Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.50688) · [PDF](https://arxiv.org/pdf/2612.50688) · [HF](https://huggingface.co/papers/2612.50688)

Machine learning techniques have shown great potential in enhancing macro placement, a critical stage in modern chip design. However, existing methods primarily focus on online optimization of intermediate surrogate metrics that are available at the current placement stage, rather than directly targeting the cross-stage metrics, such as the timing performance, that measure the final chip quality. This is mainly…

## 118. How Labels Can Make Language Models Overlook Answers in Their Own Notes

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model
- 作者：Weiye Yuan, Xue Yuan, Zishuo Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.50702) · [PDF](https://arxiv.org/pdf/2612.50702) · [HF](https://huggingface.co/papers/2612.50702)

Some language models write private notes between tags such as <think> and </think> before answering. When an application sends those notes back with a new question, the model can reply UNKNOWN even though they contain the answer. We write two-turn conversations, fix the notes, and change only the tags, testing twelve open-weight models from six families. On five models whose chat software normally drops past notes,…

## 119. Encoding Is Not Control: Which System-Prompt Rules Do Hybrid LLMs Read from Their Recurrent State?

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding
- 作者：Ariste Yougbaré, Eric Kambiré
- 链接：[arXiv](https://arxiv.org/abs/2612.50760) · [PDF](https://arxiv.org/pdf/2612.50760) · [HF](https://huggingface.co/papers/2612.50760)

Hybrid language models keep a KV cache in only a few attention layers and summarise the rest of the context in a fixed-size recurrent state, which makes it tempting to evict old tokens, including the system prompt, from the attention cache and rely on the state. We ask which system-prompt rules a hybrid actually reads from that state. Swapping states between prompts cannot by itself tell whether the state is…

## 120. The Language Model Proposes, the Swarm Refines: Automated Design of Optimization Algorithms

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model
- 作者：Camilo Chacón Sartori
- 链接：[arXiv](https://arxiv.org/abs/2612.50818) · [PDF](https://arxiv.org/pdf/2612.50818) · [HF](https://huggingface.co/papers/2612.50818)

Language models can write optimization algorithms, but in the usual loop every change costs a call. We present SwarmRefine, which separates writing from refining: the model only proposes algorithms, and a swarm of agents---programs with no language model, one per core---refines them without another call. The agents repair what does not run, test promising algorithms more and search their parameter values, first…
