# 每日 AI 论文

生成时间：2026-12-22 06:44 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. Demystifying Thinking With Images

- 分数：34.0  ·  HF 赞：142  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark
- 作者：Bingyang Wang, Xinyan Velocity Yu, Yunjie Tian, Haozheng Luo, Di Fu, Nuno Vasconcelos, Yijiang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.12272) · [PDF](https://arxiv.org/pdf/2612.12272) · [HF](https://huggingface.co/papers/2612.12272)

Thinking With Images (TWI) -- grounding a region, focusing on it through a cropped view, and referring to that view in subsequent reasoning -- is now a standard component of multimodal intelligence. With supervised fine-tuning (SFT) and reinforcement learning (RL), TWI consistently improves performance across a wide range of benchmarks. Despite its effectiveness, the mechanism behind these improvements is poorly…

## 2. Delta3R: Delta Memory for Streaming 3D Reconstruction

- 分数：34.0  ·  HF 赞：82  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Yang Liu, Zhenwei Wang, Yijia Guo, Pengfei Wang, Chenjie Cao, Junta Wu, Penghao Zhao, Jinhao Zhang, Junran Peng, Tengfei Wang, Chunchao Guo, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.31363) · [PDF](https://arxiv.org/pdf/2612.31363) · [HF](https://huggingface.co/papers/2612.31363)

Streaming 3D reconstruction recovers camera poses and scene geometry online from video streams. Its central challenge is to preserve long- and short-range geometric evidence with bounded memory and per-frame computation, while limiting error accumulation over long sequences. To address this challenge, we present Delta3R, a streaming reconstruction model built around Frame-wise Delta Attention (FDA). FDA jointly…

## 3. TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents

- 分数：34.0  ·  HF 赞：45  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Hengjie Zhu, Yongxin Wang, Dayan Wu, Jingxuan Yu, Sijia Yao, Siyuan Liu, Peng Fu, Zheng Lin, Weiping Wang, Ruqian Shi, Sicheng Zhou, Zhiyong Cao
- 链接：[arXiv](https://arxiv.org/abs/2612.28863) · [PDF](https://arxiv.org/pdf/2612.28863) · [HF](https://huggingface.co/papers/2612.28863)

Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEnv-Bench, a counterfactual benchmark of 93 scripting, systems, and data-engineering tasks paired across baseline and single-variable shifted…

## 4. Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training

- 分数：34.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, coding, spec
- 作者：Weize Liu, Yunhao Wang, Zongxia Li, Chen Qian, Chengcheng Xu, Jiangtao Guan, Feng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.29491) · [PDF](https://arxiv.org/pdf/2612.29491) · [HF](https://huggingface.co/papers/2612.29491)

Long-horizon agent trajectories are expensive to obtain because most existing pipelines synthesize them in manually engineered executable environments. We present Web2LongTraj, a corpus-first pipeline that mines natural web corpora for real multi-step problem-solving records and compiles them into source-grounded agent trajectories, with actions and outcomes constrained by the source and observations audited for…

## 5. Can Video Generation Models Really Learn to Reason?

- 分数：32.0  ·  HF 赞：59  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Hongji Chen, Jingqi Tong, Hangcheng Li, Mingzhe Li, Yurong Mou, Yongzhuo Yang, Haowei Zhang, Zile Wang, Zhide Xie, Shenling Qiu, Ke Chen, Xiaomeng Hu, Chenglin Li, Shihan Dou, Hokin Deng, Yining Zheng, Tsung-Yi Ho, Jun Zhao, Xinchi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.19990) · [PDF](https://arxiv.org/pdf/2612.19990) · [HF](https://huggingface.co/papers/2612.19990)

Recent studies suggest that pretrained video generation models already have visual reasoning potential, and apply post-training to develop generalizable reasoning. Yet a core question remains: can video generation models really learn to reason through post-training, or do they merely fit familiar task patterns? To answer this, we build VideoGym to train and evaluate models across seven generalization levels. It…

## 6. PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?

- 分数：32.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Shangxu Ren, Qiguang Chen, Yao Lai, Jinhao Liu, Liangbo Lei, Ethan Qin, Carl Che, Fanqing Meng, Mengkang Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.31262) · [PDF](https://arxiv.org/pdf/2612.31262) · [HF](https://huggingface.co/papers/2612.31262)

While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in…

## 7. Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents

- 分数：30.0  ·  HF 赞：68  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Derek Li, Shaopeng Guo, Chen Zhong, Zhenhang Weng, Siyu Qi, Qianyi Sun, Kaiyang Guo, Longfei Li, Yingxue Zhang, Feng Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.10994) · [PDF](https://arxiv.org/pdf/2612.10994) · [HF](https://huggingface.co/papers/2612.10994)

Environment scaling expands the set of executable tasks available for training terminal agents. We introduce Recursive Task Evolution (RTE), which uses a model's attempts on existing tasks to decide what to build next. A terminal agent's attempts can reveal operations it misses and intermediate states where it could use more practice. Recursive Task Evolution uses these signals to decide what new training tasks…

## 8. CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery

- 分数：29.0  ·  HF 赞：30  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Yiyang Chen, Longfei Chen, Junjie Li, Zihan Wang, Keyun Luo, Jiaming Wang, Long Wang, XiaoFeng Wang, Chao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.18102) · [PDF](https://arxiv.org/pdf/2612.18102) · [HF](https://huggingface.co/papers/2612.18102)

LLM agents are increasingly used to audit software repositories, yet benchmarking agentic vulnerability discovery is limited by its data sources: evaluations on known CVEs risk pre-training contamination, and existing synthetic corpora often lack realism. More fundamentally, with inflexible designs and outcome-only evaluation, prior benchmarks mostly reveal which models find more vulnerabilities, while providing…

## 9. Native-RUA: Learning to Use Robots Beyond Action Policies

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, language model
- 作者：Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen, Fan Xie, Xiaoyang Tang, Yaokun Li, Yuhan Zhou, Xingyu Lai, Zeyu Lu, Xiangyuan Xue, Fan Wu, Yunyi Li, Zexiang Liu, Fei Kang, Mengyin An, Yaohui Wang, Wanli Ouyang, Yang Liu, Yangguang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28879) · [PDF](https://arxiv.org/pdf/2612.28879) · [HF](https://huggingface.co/papers/2612.28879)

Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to…

## 10. PITA: Unified Multimodal Flow Modeling in Raw Pixel Space

- 分数：26.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, coding, spec, planning
- 作者：Yi Zhang, Run Luo, Xiaohao Liu, Jiaheng Wei, Lu Wang, Xiaobo Xia
- 链接：[arXiv](https://arxiv.org/abs/2612.30448) · [PDF](https://arxiv.org/pdf/2612.30448) · [HF](https://huggingface.co/papers/2612.30448)

Unified continuous multimodal flows model images and text inside a single flow-matching Transformer, yet existing methods still operate in frozen latent spaces through external visual codecs. This design imposes a single-encoder trade-off between spatial structure and semantics, adds deployment overhead, and relies on lossy fixed-resolution representations. In this work, we propose PITA, a unified continuous…

## 11. vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, large language
- 作者：Hengbin Zhang, Dong Du, Erhu Feng, Ming Fu, Yubin Xia, Haibo Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.20556) · [PDF](https://arxiv.org/pdf/2612.20556) · [HF](https://huggingface.co/papers/2612.20556)

Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. Bugs in a harness can silently corrupt agent reasoning and local execution. E.g., mis-paired tool results can cause repeated work that burns tokens without progress, while unrevoked tool calls can modify files after user cancellation. Preventing these failures requires async safety, a new correctness property we…

## 12. Can Weight-Space Programming Replace GRPO for LLM Post-Training?

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, language model, coding, spec
- 作者：Kuiye Ding, Zhen Huang, Han Chen, Ying Zhang, Lu Qin, Hanchen Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.25872) · [PDF](https://arxiv.org/pdf/2612.25872) · [HF](https://huggingface.co/papers/2612.25872)

Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP against GRPO under a matched protocol across language models and four reasoning benchmarks, introducing the Format-Content Split (FCS) to…

## 13. Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation

- 分数：21.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Shuai Yang, Tianyu Wang, Jiuxiang Gu, Shaoteng Liu, Hanwen Jiang, Haodong Li, Xiangyan Liu, Tong Wu, Chongjian Ge
- 链接：[arXiv](https://arxiv.org/abs/2612.33569) · [PDF](https://arxiv.org/pdf/2612.33569) · [HF](https://huggingface.co/papers/2612.33569)

Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support. We present Embodied Studio, an agent-driven platform that turns task…

## 14. WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention

- 分数：21.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Pengfei Wang, Zhenwei Wang, Yijia Guo, Yang Liu, Hao Yu, Junta Wu, Penghao Zhao, Jinhao Zhang, Tengfei Wang, Lei Zhang, Chunchao Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.30758) · [PDF](https://arxiv.org/pdf/2612.30758) · [HF](https://huggingface.co/papers/2612.30758)

Feed-forward reconstruction models such as VGGT perform well on small- and medium-scale scenes but degrade in both accuracy and efficiency on large-scale scenes, largely due to the use of global attention, whose cost grows quadratically with the number of views. We present WorldMirror 3, a feed-forward model that remains accurate, generalizable, and efficient from small to large scenes with thousands of views. Our…

## 15. MiaodaBench: Benchmarking End-to-End Application Construction

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding
- 作者：Daxiang Dong, Haoran Wang, Chunhua Luo, Haifeng Zhang, Yuxuan Li, Hengshan Liu, Xiao Su, Wenyu Zhang, Lun Tian, Mingyang Dai, Longwei Li, Cheng Ju, Wei Tang, Guqi Peng, Guangxiang Zhu, Jianmin Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.32326) · [PDF](https://arxiv.org/pdf/2612.32326) · [HF](https://huggingface.co/papers/2612.32326)

Coding agents increasingly build complete applications from natural-language prompts, yet existing benchmarks evaluate function synthesis, repository issue fixing, or single-page web generation under holistic preference, leaving end-to-end delivery of runnable, well-designed applications unmeasured. We present MiaodaBench, distilled under strict desensitization and deduplication from production traffic of Miaoda, a…

## 16. CoTWatch: Activation Oracles as Chain-of-Thought Monitors

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Danial Namazifard, Peter Schneider-Kamp, Lukas Galke Poech
- 链接：[arXiv](https://arxiv.org/abs/2612.30946) · [PDF](https://arxiv.org/pdf/2612.30946) · [HF](https://huggingface.co/papers/2612.30946)

Activation oracles (AOs) are models trained to answer natural-language questions about a model's activations. Here, we investigate to what extent activation oracles are suitable as chain-of-thought (CoT) monitors to flag potentially dangerous reasoning traces. Crucially, we study AOs' efficacy on CoT-related tasks, whether AOs are able to extract more information than surfaced in the reasoning trace, and to what…

## 17. LQ-Molecule: Modeling all-atom biomolecular dynamics

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Yi Wang, Xincheng Zeng, Sihao Yuan, Shimian Li, Tianyu Zhao, Yilin Han, Zhixiang Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.11317) · [PDF](https://arxiv.org/pdf/2612.11317) · [HF](https://huggingface.co/papers/2612.11317)

Advances in biomolecular structure prediction have transformed structural biology, yet understanding the finite-temperature dynamics underlying molecular recognition, conformational transitions and biological function remains a central challenge. Here we introduce LQ-Molecule, a non-Markovian generative model of all-atom dynamics for proteins, non-covalent protein-ligand complexes and nucleic acids. Inspired by the…

## 18. TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language, coding, spec
- 作者：Ruixuan An, Zeyu Zhang, Xinxin Tang, Dong Gong
- 链接：[arXiv](https://arxiv.org/abs/2612.27680) · [PDF](https://arxiv.org/pdf/2612.27680) · [HF](https://huggingface.co/papers/2612.27680)

Agentic reflection improves the reliability of large language models (LLMs) by chaining generation, feedback, and refinement stages over a shared context, while multiplying their inference cost. However, efficient agentic reflection faces two coupled challenges: inference engines run each stage as an independent request, causing redundant prefill of the shared context, and accelerating redundant decoding under KV…

## 19. Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, spec, planning
- 作者：Zhaolin Sun, Fengyu Yang, Sifan Zhou, Ziyao Zeng, Zhi Tao, Zequn Qin, Hanbin Zhao, Hui Qian, Alex Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.22483) · [PDF](https://arxiv.org/pdf/2612.22483) · [HF](https://huggingface.co/papers/2612.22483)

Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-MapX, a robot-use agent whose perception, planning and manipulation share one state: a metric 3D point cloud built online from RGB wrist-camera motion, without a…

## 20. SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, large language, spec
- 作者：Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack
- 链接：[arXiv](https://arxiv.org/abs/2612.31328) · [PDF](https://arxiv.org/pdf/2612.31328) · [HF](https://huggingface.co/papers/2612.31328)

Online reinforcement learning (RL) has driven progress in large language model (LLM) agents, but building and running RL environments that faithfully simulate real-world workflows has become a bottleneck. We propose SOLO, a framework for on-policy RL from recorded interactions (i.e., offline trajectories) without building or simulating such environments. Our key idea is to turn offline trajectories into…

## 21. WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, coding, spec
- 作者：Yang Zhou, Zixuan Huang, Sunzhu Li, Guiyong Zheng, Zhimin Yang, Zhengyang Cai, Yongqiang He, Shunyu Liu, Peiliang Li, Kaixuan Wang, Xiaozhi Chen, Yuxiang Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.30215) · [PDF](https://arxiv.org/pdf/2612.30215) · [HF](https://huggingface.co/papers/2612.30215)

Recent advances in embodied AI demonstrate the navigation capabilities of vision-language models (VLMs). However, many specialized vision-and-language navigation (VLN) systems use fixed, task-specific interaction loops, limiting their ability to adapt to complex, long-horizon navigation and to general-purpose tasks beyond navigation. Even with a harness designed to help them complete navigation tasks, frontier VLMs…

## 22. Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Qiliang Liang, Jianyong Xia, Kewen Zhu, Zhihao Li, Zhong Liang, Zongchao Chen, Ran Le, Yang Song, Tao Zhang, Yunfang Wu, Yang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.25624) · [PDF](https://arxiv.org/pdf/2612.25624) · [HF](https://huggingface.co/papers/2612.25624)

Coding agents increasingly build repositories whose code becomes the starting point for future work, yet benchmarks usually score only passing immediate tests. This overlooks verbose, duplicated, or tangled spaghetti code until a later maintainer must understand or extend it. To measure downstream maintainability directly, we present SpaghettiCodeBench, a two-stage benchmark that decouples from-zero repository…

## 23. SelfLoop-RL: Separating Accuracy Gains from Token Savings in Looped Language Models

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model
- 作者：Ming Xu, Yiding Sun, Lingxiang Hu, Linfang Shang, Ning Zheng, Wei Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.28220) · [PDF](https://arxiv.org/pdf/2612.28220) · [HF](https://huggingface.co/papers/2612.28220)

Shorter reasoning traces can improve accuracy and reduce inference cost, but do these gains come from the same problems? We find that the problems driving accuracy gains are largely distinct from those driving token savings, and that a common evaluation practice obscures this split: reusing a baseline response to both group problems by budget exhaustion and score accuracy adds a within-baseline term that can reverse…

## 24. CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, tool use, evaluation, benchmark, coding, spec, planning
- 作者：Lin Zhang, Zhuoming Liu, Zhuoran Yu, Yue Fan, Xinyi Wang, Bangzheng Li, Zefan Cai, Yixuan Ren, Zhenggang Tang, Yin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.19738) · [PDF](https://arxiv.org/pdf/2612.19738) · [HF](https://huggingface.co/papers/2612.19738)

Executable digital scene replicas for a target scene provide scalable environments for data generation, model training, and interactive experimentation. Coding agents offer a promising route to building these scene replicas by combining visual observation, code generation, and tool use. A useful scene replica requires not only 3D/4D visual fidelity, but also faithful responses to new inputs and reliable support for…

## 25. Spinning Straw into Gold: Small Amounts of Synthetic Derivations Improve Reasoning in Instruction-Tuned Models

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model
- 作者：Filipe Laitenberger, Dawid Jan Kopiczko, Patrick Haller, Yuki M Asano, Alan Akbik
- 链接：[arXiv](https://arxiv.org/abs/2612.04365) · [PDF](https://arxiv.org/pdf/2612.04365) · [HF](https://huggingface.co/papers/2612.04365)

Synthetic instruction-tuning data is usually written by another language model. We study the opposite extreme, multi-hop deduction problems and solutions written by a short program, which are correct by construction and contain no world knowledge. Replacing 5-40% of an instruction-tuning mixture with such documents raises the accuracy of Qwen2.5-7B on ProofWriter at depth 3 by up to 15 points, above Qwen2.5-14B and…

## 26. From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, memory, language model, large language, spec
- 作者：Ruishan Fang, Xin Ye, Huaisheng Zhu, Bowen Ding, Jingang Wang, Zhengyu Chen, Tao Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.33053) · [PDF](https://arxiv.org/pdf/2612.33053) · [HF](https://huggingface.co/papers/2612.33053)

Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and…

## 27. Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：evaluation, language model, spec
- 作者：Jinyu Tian
- 链接：[arXiv](https://arxiv.org/abs/2612.30317) · [PDF](https://arxiv.org/pdf/2612.30317) · [HF](https://huggingface.co/papers/2612.30317)

Small-scale language model pretraining routinely guides billion-parameter recipe and architecture choices, yet cost-saving shortcuts often obscure random seed noise. Separating genuine gains from seed noise hinges on three sequential questions: whether cross-seed variance can be estimated from one run, which random sources multi-seed runs must vary, and when few-seed proxy rankings support scaling up. Combining…

## 28. Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model
- 作者：Yuxuan Yan, Shiqi Jiang, Siru Chen, Ruichun Ma, Yifan Yang, Xin Ding, Ting Cao, Qianqian Yang, Zhiguo Shi, Yuanchao Shu
- 链接：[arXiv](https://arxiv.org/abs/2612.30218) · [PDF](https://arxiv.org/pdf/2612.30218) · [HF](https://huggingface.co/papers/2612.30218)

General embodied navigation requires a robot to understand requests in any form and reach the right place in any environment. We present Etak, which combines an off-the-shelf vision-language model (VLM) and an off-the-shelf VLN model. At its core is Evolving Associative Memory (EAM), built on the insight that environment knowledge should stay close to raw experience and evolve with every task. EAM keeps the robot's…

## 29. Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Lai Wei, Xiangyu Zou, Linghe Kong, Weiran Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.32252) · [PDF](https://arxiv.org/pdf/2612.32252) · [HF](https://huggingface.co/papers/2612.32252)

In November 2026, Levent Alpöge released a proof of the Riemann hypothesis developed with Claude, ending a 167-year search. The accompanying library spans more than 17 million lines of Lean. Replaying a proof in this library up to a chosen step recovers both the goal and the facts available to prove it. We use this context to turn intermediate theorems and unfinished proofs into training problems. Four teacher…

## 30. Privacy-Preserving Video Understanding with Small Vision-Language Models

- 分数：15.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Carlos Hinojosa, Jhon Lopez, Bernard Ghanem
- 链接：[arXiv](https://arxiv.org/abs/2612.08468) · [PDF](https://arxiv.org/pdf/2612.08468) · [HF](https://huggingface.co/papers/2612.08468)

Recent advances in vision-language models (VLMs) enable smart home systems to understand human activities. Collaborative inference keeps raw video local by sending an embedding from the device to the cloud. However, this embedding can still reveal identity, location, and links across recordings. We propose a privacy-preserving framework in which a small on-device VLM encoder learns to produce privacy-protected video…

## 31. RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Connor Dunlop, Pinar Yanardag
- 链接：[arXiv](https://arxiv.org/abs/2612.29448) · [PDF](https://arxiv.org/pdf/2612.29448) · [HF](https://huggingface.co/papers/2612.29448)

Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires.…

## 32. Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Wenxu Jia, Zihan Zhang, Yongbo He, Yihang Zhang, Linjun Li, Wenshi Chen, Tao Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.19105) · [PDF](https://arxiv.org/pdf/2612.19105) · [HF](https://huggingface.co/papers/2612.19105)

Omni models possess diverse perceptual capabilities, yet whether they can jointly use the evidence required by a question and distinguish it from cross-modal distractions remains insufficiently understood. To assess this ability, we introduce OEABench, a fine-grained evidence attribution benchmark comprising 5,154 questions across ten directed tasks involving visual content, speech semantics, non-speech sounds, and…

## 33. jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：benchmark, retrieval
- 作者：Florian Hönicke, Saba Sturua, Quentin Herreros, Michael Günther, Andreas Koukounas, Georgios Mastrapas, Mohammad Kalim Akram, Maximilian Werk, Han Xiao
- 链接：[arXiv](https://arxiv.org/abs/2612.31221) · [PDF](https://arxiv.org/pdf/2612.31221) · [HF](https://huggingface.co/papers/2612.31221)

We introduce jina-embeddings-v5.1-omni-nano (0.95B parameters) and jina-embeddings-v5.1-omni-small (1.56B), two omni-modal embedding models for text, image, documents, video and audio. We evaluate both models on five benchmarks spanning text, image, audio, video and mixed modalities (MTEB Multilingual v2, MIEB, MAEB, MVEB and MMEB-V3). We extend jina-embeddings-v5-omni through staged continued training while…

## 34. Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Jinyu Tian
- 链接：[arXiv](https://arxiv.org/abs/2612.30467) · [PDF](https://arxiv.org/pdf/2612.30467) · [HF](https://huggingface.co/papers/2612.30467)

Does weight averaging of fine-tuned language models genuinely combine each parent's specialized knowledge, or does it preserve shared capabilities while quietly erasing branch-exclusive facts? We investigate this retention asymmetry, where flat loss barriers and strong overall scores mask selective forgetting: a merged Llama-3-8B checkpoint beats both parents on aggregate candidate-strip accuracy while losing 33-49%…

## 35. Cloning Atari Worlds: Learning Games in the Weights

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, evaluation
- 作者：Zaishuo Xia, Shawheen Naderi, Weyl Lu, Yubei Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.13841) · [PDF](https://arxiv.org/pdf/2612.13841) · [HF](https://huggingface.co/papers/2612.13841)

Can a world model clone Atari games inside its weights faithfully enough to replace the original simulator? Such a clone would turn interaction data into a reusable environment for sustained play and policy learning. We introduce Cloning Atari Worlds (Claws), which learns neural game simulators from interaction data. Evaluation with agents unseen during world-model training covers 17,290 complete episodes across 26…

## 36. ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Remy Sabathier, David Novotny, Niloy J. Mitra, Tom Monnier
- 链接：[arXiv](https://arxiv.org/abs/2612.29558) · [PDF](https://arxiv.org/pdf/2612.29558) · [HF](https://huggingface.co/papers/2612.29558)

Animating a 3D asset should change how it moves, not what it is. Yet recent feed-forward video-to-4D methods either regenerate the 3D latent of the asset at every frame, which is costly and lets its shape degrade, or only generate motion specific to mesh vertices or 3D Gaussians. We introduce ActionMeshV2, which animates a given 3D asset to follow the motion of a video, by building on generic VecSet latents of…

## 37. Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：T. J. Barton, DX Research Group
- 链接：[arXiv](https://arxiv.org/abs/2612.29781) · [PDF](https://arxiv.org/pdf/2612.29781) · [HF](https://huggingface.co/papers/2612.29781)

Current autonomous research systems follow two designs: single-model extended thinking that runs one continuous reasoning trace for hours per problem, or context-engineered multi-agent loops that pass growing narrative summaries across turns. We audit 809 long-context sessions (74,175 planner steps, 123,786 tool calls) and 44 cross-platform transcripts (82.14 MB). Exact file-edit recall stays flat through 510k…

## 38. StateFlow: Modeling Out-of-Sight State Evolution of Video World Model

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Sihui Ji, Tianyu Wang, Shaoteng Liu, Chongjian GE, Zonglin Di, Zhe Lin, Hengshuang Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.31529) · [PDF](https://arxiv.org/pdf/2612.31529) · [HF](https://huggingface.co/papers/2612.31529)

Current world models can predict future videos conditioned on control signals and historical observations, but mostly focus on static scenes and fail to model how the world evolves out of sight. We study Out-of-Sight State Evolution, predicting how previously observed states have progressed when they return to view, requiring plausible state evolution and consistent static attributes. To address this, we propose…

## 39. GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, coding
- 作者：Qi Wu, Tarasha Khurana, Deva Ramanan, Khiem Vuong
- 链接：[arXiv](https://arxiv.org/abs/2612.22925) · [PDF](https://arxiv.org/pdf/2612.22925) · [HF](https://huggingface.co/papers/2612.22925)

Most multi-view feed-forward 3D reconstruction models build on image encoders pretrained through self-distillation (e.g., DINO). We show that video diffusion models offer a stronger foundation for scaling 3D reconstruction, delivering greater gains in geometric accuracy as pretrained model capacity increases. Video generation provides scalable self-supervision for learning relationships across observations, but…

## 40. Division-Free Resultants, All-Density Modular Subset-Sum, and Algebraic Syzygies on Elliptic Curves

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：T. J. Barton
- 链接：[arXiv](https://arxiv.org/abs/2612.29654) · [PDF](https://arxiv.org/pdf/2612.29654) · [HF](https://huggingface.co/papers/2612.29654)

Using invariant-gated multi-model discovery paired with bare-kernel Lean 4.37.0 verification (11 standalone zero-import modules, 2,032 machine-checked theorems), we establish six results across symbolic computation, subset-sum algorithms, elliptic-curve summation ideals, integer straight-line programs, and combinatorics on words: (1) Division-free resultant circuits over arbitrary commutative rings computing the…

## 41. ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Zikai Wang, Zhilu Zhang, Zhixiong Ma, Hongzhi Zhang, Hui Li, Wangmeng Zuo
- 链接：[arXiv](https://arxiv.org/abs/2612.31059) · [PDF](https://arxiv.org/pdf/2612.31059) · [HF](https://huggingface.co/papers/2612.31059)

Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis. However, existing agents rely primarily on visual checks, ungrounded self-assessments, or coarse execution signals, making it difficult to validate coupled modeling assumptions and pinpoint error sources. We present ExecWorld, an agentic framework that closes the refinement loop…

## 42. Waifu2D: We Animate Illustrations For You

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hanke Chen, Bo Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.20310) · [PDF](https://arxiv.org/pdf/2612.20310) · [HF](https://huggingface.co/papers/2612.20310)

In VTubing, visual novels and 2D games, illustrated characters are animated through hand-built rigs. An artist cuts the image into layers and keyframes how each deforms. Image-to-video models skip this labor but output fixed clips that cannot react to input. We present Waifu2D, an agentic system that turns one illustration into an executable, interactive 2D character by using a generated video as a motion reference.…

## 43. Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reinforcement learning
- 作者：Zhenglin Wan, Jiayu Chen, Weijia Mao, Pengfei Zhou, Wangbo Zhao, Fangyuan Kong, Pengfei Wan, Kun Gai, Yang You
- 链接：[arXiv](https://arxiv.org/abs/2612.26994) · [PDF](https://arxiv.org/pdf/2612.26994) · [HF](https://huggingface.co/papers/2612.26994)

Reinforcement learning (RL) is emerging as a powerful way to push visual generation beyond the capabilities acquired through pretraining. Yet scaling diffusion RL remains challenging: training can be prohibitively inefficient, highly sensitive to hyperparameters, or unexpectedly unstable. Despite rapid algorithmic progress, a fundamental understanding of what makes diffusion RL efficient, stable, and scalable…

## 44. Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Junqi Yang, Dongping Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.19876) · [PDF](https://arxiv.org/pdf/2612.19876) · [HF](https://huggingface.co/papers/2612.19876)

Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip…

## 45. Learning Spatial-Pyramid Visual Representations for Autoregressive Image Generation

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Jinhua Zhang, Leheng Zhang, Wei Long, Zihong Zhang, Xinchun Ji, Xun Jiang, Shuhang Gu
- 链接：[arXiv](https://arxiv.org/abs/2612.30465) · [PDF](https://arxiv.org/pdf/2612.30465) · [HF](https://huggingface.co/papers/2612.30465)

Autoregressive image generation relies on two coupled components: visual token representation and token distribution modeling. Many existing tokenizers preserve spatial correspondence through single-scale grids or aggregate global information with flat sequences, leaving the organization of tokens across spatial granularities largely unexplored. Although end-to-end training aligns representation learning with…

## 46. Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Ming Xu, Yiding Sun, Linfang Shang, Lingxiang Hu, Ning Zheng, Wei Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.30884) · [PDF](https://arxiv.org/pdf/2612.30884) · [HF](https://huggingface.co/papers/2612.30884)

Advertisers sometimes refer to a campaign by an account they no longer use. Our support assistant needs the old account ID to find the campaign, but recommending that account would be a mistake. We deployed a long-term memory system that distinguishes additions from replacements at write time. It keeps superseded records searchable and links them to their successors, so a query mentioning an old ID can retrieve the…

## 47. Remember Before You Sharpen: Memory-Routed Test-Time Prompt Tuning for Calibrated VLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, retrieval
- 作者：Hariseetharam Gunduboina, Biplab Banerjee
- 链接：[arXiv](https://arxiv.org/abs/2612.33449) · [PDF](https://arxiv.org/pdf/2612.33449) · [HF](https://huggingface.co/papers/2612.33449)

Test-Time Prompt Tuning (TPT) adapts Vision-Language Models (VLMs) at inference without any labelled target data, yet its standard entropy-based objective treats every test sample identically: it sharpens predictions indiscriminately, producing overconfident errors on ambiguous or out-of-distribution inputs and degrading confidence calibration. We present CR-TPT (Continuously Routed Test-Time Prompt Tuning), a…

## 48. Score-Stratified Risk Control for Large Language Models under Distribution Shift

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Yuanchang Ye, Zhiyuan Wang, Hao Cheng, Weiyu Chen, Bhavya Kailkhura, Yu Liu, Kaidi Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.33482) · [PDF](https://arxiv.org/pdf/2612.33482) · [HF](https://huggingface.co/papers/2612.33482)

Risk guarantees for selective prediction in large language models (LLMs) may fail under distribution shift, even when the conditional error rate at each uncertainty score remains unchanged. Yet existing approaches often depend on density ratio estimation, whose errors can compromise risk guarantees or substantially reduce acceptance. We propose Score-Stratified Risk Control (S$^2$RC), a framework that transfers risk…

## 49. How Reliable Are LLMs on Arabic Content? A Survey of Hallucination

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Aisha Alansari, Hamzah Luqman
- 链接：[arXiv](https://arxiv.org/abs/2612.33513) · [PDF](https://arxiv.org/pdf/2612.33513) · [HF](https://huggingface.co/papers/2612.33513)

The emergence of large language models (LLMs) has reshaped the landscape of natural language generation (NLG), extending high-quality text-generation capabilities beyond English into many languages, including Arabic. Despite the breakthroughs of LLMs, they remain susceptible to hallucination, which is the generation of fabricated, distorted, or unsupported information and poses a major challenge to the reliability…

## 50. FrontierSpatial: Holistic Evaluation of Spatial Reasoning in Large Multimodal Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language
- 作者：Wahid Faisal, Azmine Toushik Wasi, Mohammed Eunus Ali, Md Rizwan Parvez
- 链接：[arXiv](https://arxiv.org/abs/2612.33522) · [PDF](https://arxiv.org/pdf/2612.33522) · [HF](https://huggingface.co/papers/2612.33522)

Spatial reasoning is foundational to intelligent systems, yet its evaluation in multi-modal large language models (MLLMs) remains fragmented across narrow benchmarks that test isolated skills. We introduce FrontierSpatial, a unified bench- mark and evaluation framework for large-scale spatial reasoning. We consolidate 22 existing datasets into 7,838 questions paired with 11,825 images, organizedinto 7 categories, 19…

## 51. Beyond Correctness: Measuring Reasoning Diversity in Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, coding, retrieval
- 作者：Itai Mondshine, Ido Amos, Liat Ein-Dor, Guy Uziel, Ateret Anaby Tavor, Roy Schwartz
- 链接：[arXiv](https://arxiv.org/abs/2612.33618) · [PDF](https://arxiv.org/pdf/2612.33618) · [HF](https://huggingface.co/papers/2612.33618)

Reasoning benchmarks are evaluated primarily with correctness-based metrics such as pass@k, which measure whether a model can solve a problem but not whether its solutions use different strategies, e.g., solving a quadratic equation by factoring or by the quadratic formula. We study this overlooked dimension as reasoning diversity: the ability to solve the same problem in multiple valid ways. Automatic metrics…

## 52. Videopus: Parallel Multimodal Evidence Seeking for Long-Horizon Video Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Chengyu Fang, Chunguang Qie, Zhihan Yin, Dongdong Yang, Chunming He, Xing Zhou, Xiu Li, Hengshuang Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.33620) · [PDF](https://arxiv.org/pdf/2612.33620) · [HF](https://huggingface.co/papers/2612.33620)

Long-horizon video understanding requires models to locate sparse evidence across extended timelines while preserving the visual detail needed for accurate reasoning. Existing agentic systems often inspect candidate intervals sequentially, repeatedly processing an interaction history. Moreover, local observations are usually summarized in text, making it difficult for the global reasoner to verify fine-grained…

## 53. UConStance: From Utterance-Level to Evidence-Grounded User-Level Conversational Stance Detection

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Yifan Xiang, Bin Liang, Yuqi Huang, Ruifeng Xu, Kam-Fai Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.33653) · [PDF](https://arxiv.org/pdf/2612.33653) · [HF](https://huggingface.co/papers/2612.33653)

Conversational stance detection aims to interpret attitudes toward specific targets in discussions, yet understanding a user's overall stance requires identifying evidence across turns rather than in an isolated utterance. However, existing studies largely focus on utterance-level stance toward predefined topics or entities, leaving users' overall stances in the conversation and their evidence underexplored. To…

## 54. SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者： SingVL Team, Yichen Bai, Jialun Cai, Zhihao Chen, Liangbo He, Yan Hong, Lan Li, Siyuan Li, Wei Li, Yan Li, Zongyi Li, Zhongcai Lyu, Chuanbiao Song, Taoyang Wang, Chao Xu, Zeyu Yan, Xiaofei Yin, Linhan Cao, Xinran Duan, Yatai Li, Zhiheng Li, Ziheng Peng, Haozhan Shen, Lai Wei, Beibei Zhang, Yunxiang Zhang, Yujie Zhou, Jun Lan, Weiqiang Wang, Shuheng Zhou, Huijia Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.33738) · [PDF](https://arxiv.org/pdf/2612.33738) · [HF](https://huggingface.co/papers/2612.33738)

General multimodal competence can coexist with weak local perception, temporal reasoning, perturbed-text recognition, and domain-knowledge application. Improving these abilities separately does not ensure that a single model can use them together. We present SingVL, a unified multimodal model that preserves general capabilities while strengthening and integrating specialist abilities in perception, reasoning, and…

## 55. Recursive Autonomous Science through Self-Improving Agent Harnessing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, planning
- 作者：Yibo Wen, Maojiang Su, Jiale Chen, Ali ElSheikh, Weimin Wu, Chenwei Wu, Mohit Bansal, Han Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.33746) · [PDF](https://arxiv.org/pdf/2612.33746) · [HF](https://huggingface.co/papers/2612.33746)

Autonomous scientific discovery depends not only on language models but also on the harnesses of prompts, skills, and code that guide experimental design and predictive modeling. These harnesses are mostly hand-engineered. Recent methods evolve harnesses automatically, but only on software and reasoning tasks with cheap, reliable feedback, not on costly, noisy experimental campaigns. We introduce Recursive…

## 56. Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, retrieval
- 作者：Johanna Angulo, Hector Espinos-Morato, Víctor Yeste
- 链接：[arXiv](https://arxiv.org/abs/2612.33757) · [PDF](https://arxiv.org/pdf/2612.33757) · [HF](https://huggingface.co/papers/2612.33757)

Clinical AI benchmarks, including those for rare-disease gene prioritisation, are often transcribed from published case reports that may already be curated into the knowledge resources the evaluated tools read; this matters even when each publication contributes one case. When several cases share a publication, they are also not independent. We present an evaluation framework that measures this annotation overlap…

## 57. Could a large language model have reached the podium of the International Timetabling Competition 2021? Short answer: almost

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding
- 作者：Roberto Maria Rosati
- 链接：[arXiv](https://arxiv.org/abs/2612.33763) · [PDF](https://arxiv.org/pdf/2612.33763) · [HF](https://huggingface.co/papers/2612.33763)

We investigate whether a large language model (LLM), working as a coding agent with limited human supervision, can design a competitive solver for the sports timetabling problem of the International Timetabling Competition 2021 (ITC2021), a hard combinatorial optimization problem. In our main experiment, an agent designed and implemented a solver under the same conditions as the competition participants. Evaluated…

## 58. HOP-CAT: Higher-Order Profile-Constrained Adaptive Testing for Efficient Multidomain LLM Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Chengyuan Yao, Weixuan Xiao, Renzhe Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.33769) · [PDF](https://arxiv.org/pdf/2612.33769) · [HF](https://huggingface.co/papers/2612.33769)

Evaluating large language models (LLMs) on modern benchmarks often requires answering a large number of questions (items), making evaluation costly. Existing efficient evaluation methods typically reduce this burden by selecting small subsets of items to estimate overall benchmark scores or preserve model rankings. However, multidomain benchmarks are also used to assess performance in individual domains. Accurate…

## 59. MARGENT: Measuring the Marginal Value of Delegation in Agentic Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Yuning Yang, Jingxuan Li, Yizhou Zhao, Linfan Zhang, Longhao Jin, Manling Li, Han Liu, Ying Nian Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.33775) · [PDF](https://arxiv.org/pdf/2612.33775) · [HF](https://huggingface.co/papers/2612.33775)

Agentic systems increasingly rely on specialized agents to improve reasoning, but each additional interaction consumes computation and may leave an answer unchanged or even corrupt a correct one. Existing systems often follow fixed interaction patterns or select calls using query features and model confidence. These signals do not directly establish whether another agent can improve the candidate answer already…

## 60. MedDriftWM: One-Step Medical World Models via Multi-Positive Drifting for Treatment Planning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec, planning
- 作者：Md Rifat Ur Rahman, Md Abtahi Majeed Chowdhury
- 链接：[arXiv](https://arxiv.org/abs/2612.33778) · [PDF](https://arxiv.org/pdf/2612.33778) · [HF](https://huggingface.co/papers/2612.33778)

Choosing a cancer treatment means comparing how a tumor would evolve under each option, yet a retrospective cohort records only one treatment and one follow-up scan per patient. Medical world models tackle this by generating treatment-conditioned follow-up images and scoring them for outcome, but current models rely on multi-step diffusion, so each simulated follow-up costs tens to hundreds of network evaluations,…

## 61. Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, language model, coding
- 作者：Xiaowen Qiu, Qinhong Zhou, Diyi Hu, Keyue Jiang, Zeyuan Yang, Yuncong Yang, Jiaben Chen, Hongxin Zhang, Chunru Lin, Aneesh Sathe, Yian Wang, Sunli Chen, David Held, Jiajun Wu, Thomas L. Griffiths, Yejin Choi, Wojciech Matusik, Joshua B. Tenenbaum, Hanqing Zeng, Chuang Gan
- 链接：[arXiv](https://arxiv.org/abs/2612.33800) · [PDF](https://arxiv.org/pdf/2612.33800) · [HF](https://huggingface.co/papers/2612.33800)

In the digital world, general-purpose coding agents devise, execute, and refine their own solutions over multiple turns. To bring that same flexibility to robot control, we introduce PRIME, a framework for multi-turn reinforcement learning (RL) in programmable physical worlds where both tasks and actions are programs. At each turn, the agent writes and executes Python to decide what to measure from raw RGB-D…

## 62. Back to the Roots? Rethinking Multilingual LLMs through Foundational Learner Vocabulary

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec, retrieval
- 作者：Mir Tafseer Nayeem, Davood Rafiei
- 链接：[arXiv](https://arxiv.org/abs/2612.33806) · [PDF](https://arxiv.org/pdf/2612.33806) · [HF](https://huggingface.co/papers/2612.33806)

Multilingual large language models increasingly serve users across languages, yet their tokenizers fragment the lexical core: the words learners encounter first and rely on most. We introduce a human-centered and pedagogically grounded perspective connecting LLM vocabulary to language learner vocabulary through LexCore, a 105-language foundational learner-vocabulary lexicon covering approximately 86.2% of the…

## 63. Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled Projection Rendering

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language
- 作者：Qianli Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.33823) · [PDF](https://arxiv.org/pdf/2612.33823) · [HF](https://huggingface.co/papers/2612.33823)

Traditional text-to-video (T2V) pipelines use Multimodal Large Language Models (MLLMs) merely as external prompt expanders, distilling rich reasoning into flat 1D text strings that are re-encoded by text encoders before entering Video Diffusion Transformers (DiTs). This paper introduces the Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS), a novel paradigm where the MLLM acts as the central…

## 64. CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, retrieval
- 作者：Kai-Lin Yang, Kumail Alhamoud, Angela Li, Yung-Hui Li, Wen-Huang Cheng, Hong-Han Shuai
- 链接：[arXiv](https://arxiv.org/abs/2612.33835) · [PDF](https://arxiv.org/pdf/2612.33835) · [HF](https://huggingface.co/papers/2612.33835)

Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability. Existing unlearning methods rely on retraining or finetuning, which is costly and risks catastrophic forgetting. We propose Contrastive Residual Embedding Decoding (CRED), an inference-time framework for API-level suppression of restricted…

## 65. Multi-agent co-design of numerical algorithms and scientific software

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding
- 作者：Xujian Wang, Yuyang Wu, Zexuan Wei, Xingqun Gao, Ilkwon Cho, Runtian Gao, Taoyu Niu, Lei Fang, Yihan Shao, Olexandr Isayev, Junmei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.33868) · [PDF](https://arxiv.org/pdf/2612.33868) · [HF](https://huggingface.co/papers/2612.33868)

The range of phenomena accessible to numerical simulation depends on the methods available in scientific software and the scales at which they can be applied. We developed ATLAS, a multi-agent framework that uses large language models to co-design numerical algorithms and software around scientific objectives, with independent verification of numerical and physical properties. Across 51 scientific computing tasks,…

## 66. EmbodiMind: Advancing Physical Intelligence with Dense Learning through Bidirectional Self-Improvement

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, planning
- 作者：Zhangye Lin, Hao Xu, Pengcheng Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.33875) · [PDF](https://arxiv.org/pdf/2612.33875) · [HF](https://huggingface.co/papers/2612.33875)

Demonstrations in the RoboCasa365 kitchen benchmark show how people perform tasks but often leave the criteria for judging each step implicit. We introduce EmbodiMind, a framework for embodied dense learning built on Bidirectional Self-Improvement (BSI). Robots learn these criteria from video, use them to improve their actions, and refine them through practice. We use a vision-language model to analyze kitchen…

## 67. LiveRefer: Towards Object-Centric Streaming Video Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, spec, retrieval
- 作者：Yizhen Jia, Zhiyuan Qi, Yue Feng, Qijia Lu, Zheshuo Chen, Cong Pan, Huazhu Fu, Wentong Li, Jie Qin
- 链接：[arXiv](https://arxiv.org/abs/2612.33881) · [PDF](https://arxiv.org/pdf/2612.33881) · [HF](https://huggingface.co/papers/2612.33881)

Existing video multimodal large language models typically reason about holistic scenes and events with access to complete videos, leaving object-centric understanding under streaming video access underexplored. We introduce \textbf{Object-Centric Streaming Video Understanding (OC-SVU)}, a task requiring models to answer questions about user-specified objects at arbitrary timestamps in a video stream. We identify…

## 68. Grounding Radiology Reports through Test-Time Latent Adaptation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, coding, spec
- 作者：Shengkun Yan, Shu Luo, Yingjun Du, Mengchen Qian, Xiaobing Pei, Cees G. M. Snoek, Fumin Guo, Lianbo Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.33887) · [PDF](https://arxiv.org/pdf/2612.33887) · [HF](https://huggingface.co/papers/2612.33887)

Generating factual radiology reports requires aligning clinical statements with image evidence. A common approach allocates additional test-time computation to sampling and reranking reports from a frozen vision-language model. We identify a coverage-quality gap in this approach: larger candidate pools recover more correct findings, yet these gains do not reliably translate into more factual selected reports. This…

## 69. Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Li Wan, Wentao Lu, Jesse Clark
- 链接：[arXiv](https://arxiv.org/abs/2612.33910) · [PDF](https://arxiv.org/pdf/2612.33910) · [HF](https://huggingface.co/papers/2612.33910)

Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass. Uno trains low-rank adapters (LoRA) so that the model drafts its own future tokens without a separate drafter, and it was demonstrated on a dense 8B model with full attention layers. Hybrid models with a mixture of attention and recurrent layers are now widely used.…

## 70. KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, tool-use, memory, reasoning, coding
- 作者：Yaroslav Kharkov, Ferhat Erata, Behrooz Omidvar-Tehrani, Rajdeep Mukherjee
- 链接：[arXiv](https://arxiv.org/abs/2612.33911) · [PDF](https://arxiv.org/pdf/2612.33911) · [HF](https://huggingface.co/papers/2612.33911)

Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks. Coupled through events and shared state, these components determine what a model observes and which actions take effect. Checking their correctness contracts requires reasoning about subtle edge cases that can elude unit tests. We present KiroLean, a…

## 71. FoGen-QA: a literature-grounded benchmark for evaluating large language models in forensic genetics

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec, retrieval
- 作者：Ao Cheng, Shengqiu Qu, Qiushuo Wu, Meili Lv, Shanshan Wei, Jingchun Xu, Yuting Zhang, Qiuyun Yang, Xiameng Chen, Shiwei Xiao, Chao Song, Weibo Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.33913) · [PDF](https://arxiv.org/pdf/2612.33913) · [HF](https://huggingface.co/papers/2612.33913)

Forensic genetics researchers often need to know what a particular study found under specific experimental conditions. We developed FoGen-QA to assess how accurately large language models (LLMs) report these findings. The benchmark comprises 7,410 multiple-choice questions and 500 open-ended questions covering general knowledge (GK100) and findings from individual studies (G400). We evaluated four open-weight and…

## 72. LawBranch: Branch-Aware Evaluation of Multi-Turn Legal Consultation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, language model, large language, spec, planning
- 作者：Hui Liu, Yifan Bai, Xuhan Li, Ruixuan Yang, Kecheng Chen, Xinghao Jiang, Jianfeng Xu, Haoliang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.33931) · [PDF](https://arxiv.org/pdf/2612.33931) · [HF](https://huggingface.co/papers/2612.33931)

Large language models (LLMs) hold promise for making legal consultation more accessible. In realistic legal consultation, however, user queries are often initially underspecified and incomplete, so legal experts must ask clarification questions over multiple turns to elicit missing legal facts. Since different answers can lead to substantially different legal reasoning and advice, existing benchmarks, which…

## 73. SpaCE-Eval: A Benchmark for Real-World Multi-Modal Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language
- 作者：Xuyou Yang, Yucheng Zhao, Wenxuan Zhang, Immanuel Koh
- 链接：[arXiv](https://arxiv.org/abs/2612.33932) · [PDF](https://arxiv.org/pdf/2612.33932) · [HF](https://huggingface.co/papers/2612.33932)

Multi-modal Large Language Models (MLLMs) represent a significant advancement in artificial intelligence. Among the growing capabilities exhibited by MLLMs, abilities to understand and reason in real-world environments stand out as particularly vital as a fundamental prerequisite for a wide array of real-world applications. The current methods for evaluating MLLMs often fall short in their ability to comprehensively…

## 74. PartGround: Benchmarking, Analyzing, and Improving VLM-Based 3D Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, spec, planning
- 作者：Peizhou Cao, Xinyu Lian, Weixin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.33941) · [PDF](https://arxiv.org/pdf/2612.33941) · [HF](https://huggingface.co/papers/2612.33941)

Vision-Language Models (VLMs) can generate editable 3D assets through code, complementing diffusion-based methods. Whole-object similarity alone cannot establish component, material, and relational fidelity in an assembled asset. To address this evaluation need, we introduce PartGround-Bench for reconstruction from reference images and supplied part specifications, with 1,195 manually annotated objects selected from…

## 75. ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding, spec, planning
- 作者：Deyao Hong, Yixuan Shi, Yuchun Chen, Jiayi Jiang, Chengxing Xie, Wenyi Li, Zheng Jiang, Erle Zhu, Junxiao Yang, Bo Zhang, Mingyu Su, Mingju Gao, Yizhe Chi, Xiangyang Wang, Youjie Zheng, Kaicheng Yang, Tianwei Luo, Xinyu Liu, Hengchang Liu, Junhao Wang, Yuchen Fan, Bingxiang He, Cheng Qian, Shulin Tian, Sitian Tu, Haonian Ji, Huichi Zhou, Mengyue Yang, Lingrui Mei, Huaxiu Yao, Kaisen Yang, Calvin Xiao, Huan-ang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.33947) · [PDF](https://arxiv.org/pdf/2612.33947) · [HF](https://huggingface.co/papers/2612.33947)

Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-box reconstruction to CLI tools, or evaluate isolated UI rendering rather than complete end-to-end workflows. To close this gap, we…

## 76. MedDoX: Multi-Agent Experience Learning for Document-Grounded Clinical Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language, retrieval
- 作者：Siqing Li, Luming Yang, Yixia Li, Hong-Yu Zhou, Guanhua Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.33962) · [PDF](https://arxiv.org/pdf/2612.33962) · [HF](https://huggingface.co/papers/2612.33962)

Although large language models (LLMs) achieve impressive performance on medical question answering, real-world clinical reasoning requires integrating external documents, yet fine-tuning and snippet-based retrieval methods fail to provide sufficient contextual information. We propose MedDoX, an agentic framework that transforms medical documents into an expandable repository of reasoning experience. Inspired by…

## 77. Seeing the Past or Reading the Label? Claim-Level Measurement of Text Reliance and Error Propagation in VLM Descriptions of Historical Photographs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Lin Du, Haolin Li, Deqian Kong, Zhuangzhuang Song
- 链接：[arXiv](https://arxiv.org/abs/2612.33987) · [PDF](https://arxiv.org/pdf/2612.33987) · [HF](https://huggingface.co/papers/2612.33987)

National libraries and archives hold millions of under-catalogued historical images. Whether a vision-language model (VLM) sees the photograph or just reads its printed caption can determine whether AI cataloguing enriches the historical record or quietly corrupts it. Pixel-grounded faithfulness metrics cannot score knowledge-bound claims ("completed in 1928"), and no historical-image benchmark verifies individual…

## 78. Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language, coding, spec
- 作者：Hongcheng Liu, Donghua Cai, Yuxin Liu, Yunfei Chu, Xun Gong, Yiheng Chen, Yuhao Wang, Yusheng Liao, Qize Yang, Jin Xu, Yu Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.33997) · [PDF](https://arxiv.org/pdf/2612.33997) · [HF](https://huggingface.co/papers/2612.33997)

Large language model (LLM) agents can substantially support collaborative work by assisting with coding, document editing, and content creation. However, when teams discuss changes around shared artifacts, users must still consolidate their evolving decisions into explicit instructions before delegating edits to agents, adding effort and delaying execution. This raises a key question: can agents infer and implement…

## 79. Where Thought Meets the World: Anatomy of Embodied Agent Harnesses

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, spec
- 作者：Runyang Xia, Ziyi Zhang, Zihan Zhang, Linan Yue, Huirui Xu, Can Xie, Yizhi Wang, Yichen Xiao, Weibo Gao, Qisheng Su, Dongnan Gui, Zubin Zheng, Chenlong Yin, Shijie Lian, Bin Yu, Yao Zhang, Haishan Liu, Junli Ren, Shuo Tao, Yun Lin, Qiuzhi Liu, Kai Hu, Zhirui Zhang, Shimin Di, Lei Feng, Dengbao Wang, Jingdong Wang, Kai Chen, Yichao Du, Shuo Ren, Jiajun Zhang, Min-Ling Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.33998) · [PDF](https://arxiv.org/pdf/2612.33998) · [HF](https://huggingface.co/papers/2612.33998)

Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness. Unlike purely digital agent harnesses in discrete, largely reversible software…

## 80. Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reinforcement learning, language model, large language, spec, retrieval
- 作者：Yurui Chang, Zhengyuan Shen, Han Xie, Yunyi Zhang, Soumya Sanyal, Zheng Qi, Harper Hua, Eti Rastogi, Sheng Guan, Shuai Wang, Jonathan Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.33999) · [PDF](https://arxiv.org/pdf/2612.33999) · [HF](https://huggingface.co/papers/2612.33999)

External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively. However, relying on external memory makes agent performance dependent on retrieving appropriate memories, while noisy or conflicting guidance may lead to incorrect actions. Memory consolidation offers an alternative by selectively transferring experience that…

## 81. T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec, retrieval
- 作者：Jinying Xiao, Bin Ji, Jianling Li, Xiaopeng Li, Shasha Li, Xiaodong Liu, Jun Ma, Luxiang Guo, Jie Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.34037) · [PDF](https://arxiv.org/pdf/2612.34037) · [HF](https://huggingface.co/papers/2612.34037)

Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time. Although recent memory systems improve memory organization and temporal maintenance, their retrieval mechanisms often continue to prioritize semantic relevance. Consequently, retrieved records may be topically relevant yet have been superseded by later updates. To address these…

## 82. Do LLMs and Coding Agents Know What to Ignore? An Empirical Study of Restricted and Outdated Information

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding
- 作者：Oussama Ben Sghaier, Kebin Delcourt, Houari Sahraoui
- 链接：[arXiv](https://arxiv.org/abs/2612.34047) · [PDF](https://arxiv.org/pdf/2612.34047) · [HF](https://huggingface.co/papers/2612.34047)

Large Language Models (LLMs) and coding agents increasingly operate in software engineering environments containing contextual artifacts such as test suites, execution traces, and intermediate outputs. While these artifacts can assist task completion, they may also be irrelevant, outdated, or explicitly restricted. This creates a tension between exploiting available information and following alignment constraints.…

## 83. Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, large language, retrieval
- 作者：Jinying Xiao, Bin Ji, Xiaopeng Li, Jianling Li, Xiaodong Liu, Jun Ma, Chao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.34056) · [PDF](https://arxiv.org/pdf/2612.34056) · [HF](https://huggingface.co/papers/2612.34056)

Long-term LLM agents should recover and combine evidence distributed across extended interaction histories. Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories. However, these operations can weaken cross topic associations and fail to preserve temporal or entity connections, leaving multi-step queries with incomplete evidence chains. We propose Super-Mem, a…

## 84. A Data-Centric Perspective on the Lifecycle of Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, spec, retrieval
- 作者：Jun Rao, Xuebo Liu, Haotian Yan, Junjie Shen, Haosi Mo, Yanghaopeng Dong, Zihao Yan, Ziyi Wang, Zhilin Li, Xiaojun Meng, Zixiong Yu, Liqun Deng, Jiansheng Wei, Yunhe Wang, Min Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.34128) · [PDF](https://arxiv.org/pdf/2612.34128) · [HF](https://huggingface.co/papers/2612.34128)

Data decisions shape every stage of large language model (LLM) development, from pretraining corpora to the external context retrieved during inference. This survey organizes data-centric LLM research around three operational questions: what data resources or environments are available, how examples are created or selected, and how the model consumes them. These questions define a three-tier framework comprising…

## 85. REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, coding, spec
- 作者：Qian Xu, Feng Zhang, Wenhao Li, Yuhao Shen, Jinyang Wu, Yifei Xia, Haofeng Xu, Kun Chen, Jun Zhang, Mengsi Lyu, Zhou You, Ruidi Zhu, Lingxiao Wang, Tiezhu Gao, Yonghua Lin, Zhuo Chen, Xiaoyong Du
- 链接：[arXiv](https://arxiv.org/abs/2612.34146) · [PDF](https://arxiv.org/pdf/2612.34146) · [HF](https://huggingface.co/papers/2612.34146)

Bidirectional diffusion language models repeatedly recompute key-value (KV) states for long prompts during generation, incurring substantial inference cost. Sparse attention and cache reuse reduce this cost; adapting models to these approximate states helps preserve generation quality. We propose REPRISE, which distills a frozen dense teacher into a student using sparse attention and reused caches. Selective replay…

## 86. DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec, planning
- 作者：Xuehan Hou, Hongyu Zhang, Ailing Zhang, Ruochong Zheng, Yufan Deng, Yuxin Qin, Mulan Yang, Chang Liu, Jie Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.34196) · [PDF](https://arxiv.org/pdf/2612.34196) · [HF](https://huggingface.co/papers/2612.34196)

Multi-action human video generation aims to produce a video where a character performs a coherent sequence of multiple actions from reference images and textual prompts. Existing Image-to-Video (I2V) models often fail to produce complete, logically ordered motions due to inherent difficulties in complex temporal reasoning. In this work, we present DemoChain, a novel decoupled paradigm that reframes this problem by…

## 87. When Specifications Are Only Partially Formalized: Towards Reliable Clinical Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, coding, spec
- 作者：Fucheng Niu, Songtao Jiang, Qinxin Wu, Tianxiang Hu, Yuan Wang, Shangde Gao, Hualiang Wang, Zuozhu Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.34198) · [PDF](https://arxiv.org/pdf/2612.34198) · [HF](https://huggingface.co/papers/2612.34198)

Modern coding agents succeed when their environments provide reliable, machine-checkable feedback that can constrain model behavior. Software development exemplifies this regime: executable artifacts, compilation, testing, and execution create dense feedback signals that make actions verifiable and correctable. Clinical reasoning presents a different challenge. Clinical guidelines provide rich specifications, but…

## 88. AgenticDTCO: LLM-Guided Design-Technology Co-Optimization with Partial Cell Characterization and In-Loop Instance-Level Vt Assignment

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language
- 作者：Guoyao Cheng, Baokang Peng, Lining Zhang, Runsheng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.34201) · [PDF](https://arxiv.org/pdf/2612.34201) · [HF](https://huggingface.co/papers/2612.34201)

Design-technology co-optimization (DTCO) improves system power and performance, but each technology setting requires a costly cell-to-system EDA evaluation. Existing searches select candidates and allocate budgets by preset rules and defer threshold voltage ($V_{\mathrm{t}}$) assignment until after the technology search, so they cannot follow the results as they arrive. We therefore present AgenticDTCO, in which a…

## 89. A Complexity-Aware and Multidimensional Benchmark for Evaluating Large Language Models in Clinical Decision-Making and Hospital Operations

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding, spec
- 作者：Jiahui Niu, Xin Ma, Lizhou Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.34210) · [PDF](https://arxiv.org/pdf/2612.34210) · [HF](https://huggingface.co/papers/2612.34210)

Large language models (LLMs) are increasingly explored for clinical decision support and hospital operations, but their ability to solve medical problems with distinct computational structures remains unclear. We developed a complexity-aware benchmark encoding decision tasks through entities, attributes, rules, constraints, and outputs. It covers nine task families spanning polynomial-time (P), NP-complete…

## 90. MLLM-guided Visible-Event Moving Object Detection with Motion-Discriminative Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Qianjun Zhang, Jie Liao, Hao Zhou, Wanan Liu, Donghai Zhai, Xu Zhang, Jin Yuan, Zichen Xu, Shuai Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.34218) · [PDF](https://arxiv.org/pdf/2612.34218) · [HF](https://huggingface.co/papers/2612.34218)

Compared with conventional object detection, moving object detection (MOD) requires distinguishing moving targets from stationary objects, which often appear as confusing distractors. Existing MOD methods primarily focus on visible-event feature fusion, while overlooking motion-discriminative representations, leading to false detections of stationary objects. To address these challenges, we propose MotionDet, a…

## 91. Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language
- 作者：Da-Yi Wu, Xuyang Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.34239) · [PDF](https://arxiv.org/pdf/2612.34239) · [HF](https://huggingface.co/papers/2612.34239)

Compressing a large language model into a smaller student trades away capability, but it is rarely clear which capability is lost or why. We study this with Progressive Fold Compression~(\pfc): we distill Qwen3-4B into recurrent-depth students that share and iterate a block of middle layers, storing 22.6\% fewer parameters. A controlled ladder of four models trained under one recipe attributes the MMLU gap, step by…

## 92. OGen: Ontology-Grounded Generative UI in Enterprise Design Systems via Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Seonghyeon Cho, Chanjun Park
- 链接：[arXiv](https://arxiv.org/abs/2612.34248) · [PDF](https://arxiv.org/pdf/2612.34248) · [HF](https://huggingface.co/papers/2612.34248)

For enterprises to adopt Generative UI, generated interfaces must consistently adhere to their design systems. Yet large language models incur high inference costs, while pre-designing UIs for all user scenarios is impractical. To address this, we propose OGen, an end-to-end framework that structures design systems as ontologies and supports UI generation within registered design systems using on-device small…

## 93. RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, spec, retrieval
- 作者：Seonho An, Min-Soo Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.34253) · [PDF](https://arxiv.org/pdf/2612.34253) · [HF](https://huggingface.co/papers/2612.34253)

Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly…

## 94. VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, language model, large language, coding, spec
- 作者：Lai Wei, Yatai Li, Junhao Zhou, Xing Wang, Jin Wang, Xiaoyu Chen, Xuerui Qiu, Xiangyu Zou, Jun Lan, Huijia Zhu, Weiqiang Wang, Yue Wang, Linghe Kong, Weiran Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.34255) · [PDF](https://arxiv.org/pdf/2612.34255) · [HF](https://huggingface.co/papers/2612.34255)

Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source or correct in isolation. In contrast, programs offer an explicit, compositional alternative. Building on this explicit representation,…

## 95. More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, retrieval
- 作者：Zi-Ao Ma, Liyan Liu, Zhijing Wu, Xiaohan Yu, Lang Mei, Chong Chen, Li Huang, Chao Feng, Jinchao Ma, Sichen Kang, Siyu Mo, Eric Tao, Xian-Ling Mao
- 链接：[arXiv](https://arxiv.org/abs/2612.34262) · [PDF](https://arxiv.org/pdf/2612.34262) · [HF](https://huggingface.co/papers/2612.34262)

Multimodal deep search agents are increasingly post-trained on complex synthetic tasks designed to demand iterative retrieval and multi-step reasoning across visual and textual web evidence. Existing synthesis methods typically organize interconnected evidence into multi-step solution structures, deriving questions via structural constraints and solver-based filtering to promote task difficulty. However, evidence…

## 96. Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Juil Koo, Jia-Wei Liu, Fu-Jen Chu, Shengyi Qian, Minhyuk Sung, Zhaoen Su
- 链接：[arXiv](https://arxiv.org/abs/2612.29867) · [PDF](https://arxiv.org/pdf/2612.29867) · [HF](https://huggingface.co/papers/2612.29867)

We introduce Drift-WAM, a method for training one-step world-action models (WAMs) without a pretrained multi-step teacher. Recent efficient WAMs compute video features in a single pass, but iterative action sampling still dominates latency, and sampling actions in one step lowers the success rate on RoboTwin 2.0 from 93.1% to 68.9%. We address this drop by tailoring each branch's objective to its role in one-step…

## 97. Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Quan Dao, Mamshad Nayeem Rizve, Prem Seetharaman, Naji Khosravan
- 链接：[arXiv](https://arxiv.org/abs/2612.32684) · [PDF](https://arxiv.org/pdf/2612.32684) · [HF](https://huggingface.co/papers/2612.32684)

Video diffusion models generate in the latent space from a separately trained autoencoder. Therefore, their outputs can never be sharper than what autoencoder reconstructs. Although generating raw pixels removes this ceiling, pixel-space models learn semantics slowly and training pixel video from scratch is extremely expensive. We instead turn a pretrained latent video model into a pixel-space model, keeping its…

## 98. FPD-KG: LLM-Scored Frontier Posterior Distillation for Efficient Knowledge Graph Question Answering

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Haihui Liu, Yanzeng Li, Jialun Zhong, Wenhua Wang, Tian Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.33447) · [PDF](https://arxiv.org/pdf/2612.33447) · [HF](https://huggingface.co/papers/2612.33447)

Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost. Distilling this capability into a lightweight model is challenging: answer-only supervision does not guide local graph decisions, while single-path imitation is brittle because multiple answer-reaching…

## 99. Harness Transferability in LLM Agents: What Transfers, Across What, and How Should We Measure It?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, coding
- 作者：Qi Liu, Yao Yu, Yulin Wang, Xiaoyang Yuan, Zhi Huang, Bangjie Deng, Xiaoxuan Lu, Jiayue Meng, Yuhong Kan, Haoming Chen, Chengge Wen, Zhenda Li, Renee Jia, Liying Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.33451) · [PDF](https://arxiv.org/pdf/2612.33451) · [HF](https://huggingface.co/papers/2612.33451)

When developers replace the language model in an agent, how much of the surrounding software, or harness, should they keep? We examine how the answer depends on what developers reuse and how much they can adapt it. We assess reporting in 35 studies and extract 22 target comparisons from 17 of them. Fifteen evaluate frozen artifacts. In two coding studies, moving a complete harness to another model family improved…

## 100. ContAff: Measuring Interaction Responsiveness in Contact-Aligned 3D Affordance Grounding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Tianming Xu, Ziyi Wang, Xinshun Wang, Jianian Gong, Yuqi Su, Yiwei Wang, Yujun Cai, Mengyuan Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.33503) · [PDF](https://arxiv.org/pdf/2612.33503) · [HF](https://huggingface.co/papers/2612.33503)

An interaction image reveals not only what an object affords, but where that affordance is realized through contact. Yet current benchmarks score interactions independently, so a model can perform well while producing nearly the same plausible heatmap for different contacts on the same object. Such a model follows an object prior, not the depicted interaction. We call this missing ability interaction responsiveness.…

## 101. CineDirector: Grounding Narrative Progression in Observation for Multi-Shot Video Generation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Anqi Li, Junhao Du, Xinyuan Chen, Guo Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.33548) · [PDF](https://arxiv.org/pdf/2612.33548) · [HF](https://huggingface.co/papers/2612.33548)

Multi-shot video generation increasingly aims to tell a story across shots like a film scene. Recent generators keep characters and environments recognizable across cuts, but a consistent narrative also requires events to occur in order and their resulting states to persist across shots. Existing systems follow the plan, so a partially rendered action counts as completed and a state a later shot breaks goes…

## 102. Localized Deep Neural Actor-Critic for Decentralized Multi-Agent Reinforcement Learning: Finite-Time Global Convergence Guarantees

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Wenbin Wang, Zhiyao Zhang, Jingjuan Huang, Jia Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.33575) · [PDF](https://arxiv.org/pdf/2612.33575) · [HF](https://huggingface.co/papers/2612.33575)

Reinforcement learning on decentralized multi-agent systems is limited by a global state-action space that grows exponentially with the number of agents. Even a local action-value can depend on the whole of it, but local dynamics and a localized policy limit how fast that dependence spreads outward. Over such a policy class, the influence of a distant agent on a local action-value diminishes exponentially with graph…

## 103. LLM-Guided Factor Evolution via Fertility-Aware Selection and Structured Program Variation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Ruitao Feng, Qinhong Lin, Hongwei Mo, Yukun Chen, Zhongliang Yang, Linna Zhou, Binjie Fei, Jiaqi Liu, Yu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.33636) · [PDF](https://arxiv.org/pdf/2612.33636) · [HF](https://huggingface.co/papers/2612.33636)

Large language models can discover alpha factors by translating financial hypotheses into executable programs and revising them under evaluation feedback. However, two fundamental limitations constrain this evolution: fitness-based parent selection ignores lineage stagnation, concentrating effort on parents whose offspring plateau, and single-implementation proposals force enumeration of alternatives that joint…

## 104. Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, retrieval
- 作者：Maria Ivanova, Vitaly Kadulin, Dmitrii Babaev
- 链接：[arXiv](https://arxiv.org/abs/2612.33656) · [PDF](https://arxiv.org/pdf/2612.33656) · [HF](https://huggingface.co/papers/2612.33656)

Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured performance. In a six-benchmark audit of 11{,}861 sampled query-code pairs, between 58.9% and 92.6% of candidates marked as relevant by…

## 105. Executed Feedback, Verified Fidelity, and Retained Lessons: Evaluating Agentic Translation of GEOS Dynamical-Core Routines from Fortran to JAX with ATOM-Translate

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec
- 作者：Jordan A. Caraballo-Vega, Mark L. Carroll, Jennifer Sleeman, Jenelle Millison, Alexander Chen, Jian Li, Roger Hill, Alexander Kerr, Melanie J. Frost, John L. Schnase
- 链接：[arXiv](https://arxiv.org/abs/2612.33732) · [PDF](https://arxiv.org/pdf/2612.33732) · [HF](https://huggingface.co/papers/2612.33732)

Modernizing Earth system model software requires numerical verification, measured performance gains, and reusable knowledge. We present the first part of a multi-part study of ATOM-Translate, a framework in NASA's Agentic Translation and Orchestration of Models (ATOM) project. (1) Across 28 trials on five GEOS FV3 dynamical-core tasks, a single agent using numerical repair matched the specialist team's…

## 106. Fast and Accurate 2:4 Pruning with Per-Block Column Permutations

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding
- 作者：Zitong Li, Zijun Sun, Yanning Shen, Aparna Chandramowlishwaran
- 链接：[arXiv](https://arxiv.org/abs/2612.33774) · [PDF](https://arxiv.org/pdf/2612.33774) · [HF](https://huggingface.co/papers/2612.33774)

Semi-structured 2:4 sparsity is the only weight-sparsity pattern that GPUs accelerate across both prefill and decoding, but pruning a large language model to 2:4 loses far more accuracy than 50\% unstructured pruning. This loss comes from collisions where multiple important weights fall into the same group of four. Existing channel-permutation methods reduce these collisions, but they share a single permutation…

## 107. Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, language model, spec
- 作者：Niclas Dern, Shengrui Lyu, Kamal Ndousse
- 链接：[arXiv](https://arxiv.org/abs/2612.33811) · [PDF](https://arxiv.org/pdf/2612.33811) · [HF](https://huggingface.co/papers/2612.33811)

Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted…

## 108. Is a Decision Model a Less Biased Judge Than Its Backbone?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model
- 作者：Mohammed Samiuddin, Maaz Malik, Mohammed Abdul Wahab, Tasneem Bano Rehman
- 链接：[arXiv](https://arxiv.org/abs/2612.33819) · [PDF](https://arxiv.org/pdf/2612.33819) · [HF](https://huggingface.co/papers/2612.33819)

Language models are used as judges to pick the better of two answers, but such judges are biased. A decision model is a language model trained further to return a probability for each option instead of writing text; the model it was trained from is its backbone. To find out whether a decision model is a less biased judge than its backbone, we compare Cloudflare's Clef-flash with Qwen3.5-9B, and Clef with…

## 109. SyntDiaLLM: Syntax-aware Continual Pre-training for Dialects of English

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model
- 作者：Rashini Liyanarachchi, Aditya Joshi, Diptesh Kanojia
- 链接：[arXiv](https://arxiv.org/abs/2612.33838) · [PDF](https://arxiv.org/pdf/2612.33838) · [HF](https://huggingface.co/papers/2612.33838)

We present a syntax-aware approach to continually pre-train language models for dialects of English: SYNTDIALLM. It combines next-token prediction,multi-token lookahead (t + 2),and dependency tree-depth supervision with progressive dialect exposure (15%, 40%, and 75% of the training mix). Utilising the Australian, Singaporean, Nigerian, and US English corpora from the International Corpus of English, we first…

## 110. Barycentric Prototype Learning for Multilingual EEG Speech Decoding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, coding, spec
- 作者：Jung-Sun Lee, Ha-Na Jo, Eunyeong Ko
- 链接：[arXiv](https://arxiv.org/abs/2612.33839) · [PDF](https://arxiv.org/pdf/2612.33839) · [HF](https://huggingface.co/papers/2612.33839)

Multilingual speech decoding from electroencephalogram signals requires a classifier that can accommodate different label inventories, not only a reusable neural encoder. We propose UniSpeechEEG, a barycentric speech intent prototype framework built on a pretrained electroencephalogram (EEG) foundation encoder. Its idea is to generate dataset-specific classifier prototypes from a shared speech-label graph rather…

## 111. Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, spec
- 作者：Zesen Liu, Yuxuan Guo, Ranjie Duan, Richeng Xuan, Zhichao Hu, Dongdong She
- 链接：[arXiv](https://arxiv.org/abs/2612.33934) · [PDF](https://arxiv.org/pdf/2612.33934) · [HF](https://huggingface.co/papers/2612.33934)

Tool-using LLM agents can violate safety constraints while pursuing legitimate goals, even without adversarial inputs. We identify self-reinforcing failure (SRF), in which an agent makes an unsupported claim, later treats that claim as confirmation, and uses it to justify an unsafe action. We model agentic inference as information flow and formulate reasoning noninterference with respect to external support. Earlier…

## 112. Beyond Visual Recognition: Image-Defined Traversal in Vision-Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, retrieval
- 作者：Clara Petrova, Marin Soljačić
- 链接：[arXiv](https://arxiv.org/abs/2612.33940) · [PDF](https://arxiv.org/pdf/2612.33940) · [HF](https://huggingface.co/papers/2612.33940)

We investigate image-defined traversal through tasks that vary in how readily their visual instructions can be verbalized and how far their processing orders depart from conventional spatial traversal. Our behavioral tasks range from glyph-conditioned branching to visual-key retrieval, symbolic traversal, and non-raster processing of natural-image grids. In behavioral evaluations, Gemini 3.1 Pro exhibits traversal…

## 113. WorldOPD: On-Policy Distillation for Agents in Teacher-Simulated Worlds

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Cehao Yang, Rui Zhao, Ziyi He, Xiaojun Wu, Jing Yi, Jian Guo, Hui Xiong
- 链接：[arXiv](https://arxiv.org/abs/2612.33946) · [PDF](https://arxiv.org/pdf/2612.33946) · [HF](https://huggingface.co/papers/2612.33946)

In on-policy distillation (OPD), a student agent learns from a teacher's token-level feedback on its own actions. The student's next decision, however, depends on how the environment responds. A recorded trajectory cannot supply that response when the student takes a different action, and building an environment for every domain is costly. Can the same teacher generate the world in which the agent learns? We…

## 114. Let Tokens Compete Across Frames: Event-Structured Visual Memory Compression for VLN

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Weitao An, Guangtao Lv, Chenghao Xu, Xu Yang, Cheng Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.33969) · [PDF](https://arxiv.org/pdf/2612.33969) · [HF](https://huggingface.co/papers/2612.33969)

In vision-language navigation (VLN) with vision-language-action (VLA) models, agents must continually make timely decisions under a limited context budget. Existing efficient VLN systems often compress time through sparse frame selection, while visual-token pruning methods reduce within-frame content according to relevance or redundancy. This frame-then-token treatment can allocate capacity to repeated views,…

## 115. Building Reliable Enterprise AI Systems: Retrieval, Tool Use and Agentic Decisions in Financial Reports

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, retrieval
- 作者：Alina Khaybullina
- 链接：[arXiv](https://arxiv.org/abs/2612.33978) · [PDF](https://arxiv.org/pdf/2612.33978) · [HF](https://huggingface.co/papers/2612.33978)

When should a document answering system retrieve more evidence? We evaluate hybrid retrieval on 2,150 table-only or prose-only questions from FinQA and TAT-QA. We then compare fixed and model-directed retrieval with a frozen Qwen3.5-4B. On 32 FinQA questions, direct answers matched two references, tool-assisted answers matched 11 and adding a second page matched 13. The agent never requested more evidence and…

## 116. HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, retrieval
- 作者：Ruoxiao Sun, Xiaobao Wang, Zhiliang Xia, Bingdao Feng, Dongxiao He, Longbiao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.34002) · [PDF](https://arxiv.org/pdf/2612.34002) · [HF](https://huggingface.co/papers/2612.34002)

Graph-based retrieval-augmented generation (GraphRAG) has advanced multi-hop retrieval by exploiting structured knowledge to discover interconnected evidence. Hypergraph-based RAG further extends this paradigm by modeling higher-order semantic dependencies beyond pairwise graphs. However, existing hypergraph-based RAG methods primarily treat hypergraphs as static structural carriers rather than learnable retrieval…

## 117. EHRDyn: A Benchmark for Offline Reinforcement Learning from EHRs with Complementary Simulators

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, evaluation, benchmark
- 作者：Yunsung Chung, Han Feng, Nassir Marrouche, Jihun Hamm
- 链接：[arXiv](https://arxiv.org/abs/2612.34020) · [PDF](https://arxiv.org/pdf/2612.34020) · [HF](https://huggingface.co/papers/2612.34020)

Electronic health records show how well a model predicts what followed a treatment. A policy that uses the model may choose a different treatment whose outcome the record leaves unknown. EHRDyn tests whether forecast accuracy and estimates from logged decisions identify better policies in offline reinforcement learning. We pair five intensive care tasks from MIMIC-IV with two simulator families on the same four-hour…

## 118. From Claims to Evidence: Auditing the Reliability of LLM-as-a-Judge Evaluation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, spec
- 作者：Leon Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.34021) · [PDF](https://arxiv.org/pdf/2612.34021) · [HF](https://huggingface.co/papers/2612.34021)

When can a language model's preference for one response over another support a claim of system improvement? We audit two aspects of pairwise evaluation using synthetic records from an offline teaching lab. First, we ask whether consistent judgments satisfy the stated criteria. A simulated judge selects the same answer in both presentation orders for nine of 12 diagnostic pairs. Only one of those nine decisions…

## 119. When Tool-Using Agents Write After Verification

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec
- 作者：Zehua Zhang, Han Zhang, Shiyuan Wang, Weilun Liu, Yifan Yang, Lanyu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.34054) · [PDF](https://arxiv.org/pdf/2612.34054) · [HF](https://huggingface.co/papers/2612.34054)

Once the required evidence is available, a tool-using agent can keep checking, submit the wrong update, or reach the target and fail to finish. We introduce a paired evaluation at the first opportunity to write after verification. It scores the first decision and follows the same continuations to their native environment outcome and strict completion. In a four-arm experiment with 480 continuations from 40 retail…

## 120. Value-Flow DPO: Single-Stage Preference Optimization Provably Equivalent to RLHF

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, language model, spec
- 作者：Tian Xu, Bohan Yang, Chenyang Wang, Runze Wang, Zhiheng Yao, Yi-Chen Li, Pengyuan Wang, Yang Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.34066) · [PDF](https://arxiv.org/pdf/2612.34066) · [HF](https://huggingface.co/papers/2612.34066)

Direct preference optimization (DPO) aligns language models in a single training stage, offering a simpler and more stable alternative to the two-stage pipeline of reinforcement learning from human feedback (RLHF). Yet despite being derived from the RLHF objective, DPO fails to reproduce the desirable properties of RLHF: it learns only from offline preference data without on-policy learning, and it does not…
