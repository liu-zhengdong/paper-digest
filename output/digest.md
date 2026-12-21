# 每日 AI 论文

生成时间：2026-12-21 05:41 UTC  ·  共 9 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents

- 分数：24.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Hengjie Zhu, Yongxin Wang, Dayan Wu, Jingxuan Yu, Sijia Yao, Siyuan Liu, Peng Fu, Zheng Lin, Weiping Wang, Ruqian Shi, Sicheng Zhou, Zhiyong Cao
- 链接：[arXiv](https://arxiv.org/abs/2612.28863) · [PDF](https://arxiv.org/pdf/2612.28863) · [HF](https://huggingface.co/papers/2612.28863)

Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEnv-Bench, a counterfactual benchmark of 93 scripting, systems, and data-engineering tasks paired across baseline and single-variable shifted…

## 2. vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, large language
- 作者：Hengbin Zhang, Dong Du, Erhu Feng, Ming Fu, Yubin Xia, Haibo Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.20556) · [PDF](https://arxiv.org/pdf/2612.20556) · [HF](https://huggingface.co/papers/2612.20556)

Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. Bugs in a harness can silently corrupt agent reasoning and local execution. E.g., mis-paired tool results can cause repeated work that burns tokens without progress, while unrevoked tool calls can modify files after user cancellation. Preventing these failures requires async safety, a new correctness property we…

## 3. Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, coding, spec
- 作者：Weize Liu, Yunhao Wang, Zongxia Li, Chen Qian, Chengcheng Xu, Jiangtao Guan, Feng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.29491) · [PDF](https://arxiv.org/pdf/2612.29491) · [HF](https://huggingface.co/papers/2612.29491)

Long-horizon agent trajectories are expensive to obtain because most existing pipelines synthesize them in manually engineered executable environments. We present Web2LongTraj, a corpus-first pipeline that mines natural web corpora for real multi-step problem-solving records and compiles them into source-grounded agent trajectories, with actions and outcomes constrained by the source and observations audited for…

## 4. PITA: Unified Multimodal Flow Modeling in Raw Pixel Space

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, coding, spec, planning
- 作者：Yi Zhang, Run Luo, Xiaohao Liu, Jiaheng Wei, Lu Wang, Xiaobo Xia
- 链接：[arXiv](https://arxiv.org/abs/2612.30448) · [PDF](https://arxiv.org/pdf/2612.30448) · [HF](https://huggingface.co/papers/2612.30448)

Unified continuous multimodal flows model images and text inside a single flow-matching Transformer, yet existing methods still operate in frozen latent spaces through external visual codecs. This design imposes a single-encoder trade-off between spatial structure and semantics, adds deployment overhead, and relies on lossy fixed-resolution representations. In this work, we propose PITA, a unified continuous…

## 5. WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, coding, spec
- 作者：Yang Zhou, Zixuan Huang, Sunzhu Li, Guiyong Zheng, Zhimin Yang, Zhengyang Cai, Yongqiang He, Shunyu Liu, Peiliang Li, Kaixuan Wang, Xiaozhi Chen, Yuxiang Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.30215) · [PDF](https://arxiv.org/pdf/2612.30215) · [HF](https://huggingface.co/papers/2612.30215)

Recent advances in embodied AI demonstrate the navigation capabilities of vision-language models (VLMs). However, many specialized vision-and-language navigation (VLN) systems use fixed, task-specific interaction loops, limiting their ability to adapt to complex, long-horizon navigation and to general-purpose tasks beyond navigation. Even with a harness designed to help them complete navigation tasks, frontier VLMs…

## 6. Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Derek Li, Shaopeng Guo, Chen Zhong, Zhenhang Weng, Siyu Qi, Qianyi Sun, Kaiyang Guo, Longfei Li, Yingxue Zhang, Feng Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.10994) · [PDF](https://arxiv.org/pdf/2612.10994) · [HF](https://huggingface.co/papers/2612.10994)

Environment scaling expands the set of executable tasks available for training terminal agents. We introduce Recursive Task Evolution (RTE), which uses a model's attempts on existing tasks to decide what to build next. A terminal agent's attempts can reveal operations it misses and intermediate states where it could use more practice. Recursive Task Evolution uses these signals to decide what new training tasks…

## 7. LQ-Molecule: Modeling all-atom biomolecular dynamics

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Yi Wang, Xincheng Zeng, Sihao Yuan, Shimian Li, Tianyu Zhao, Yilin Han, Zhixiang Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.11317) · [PDF](https://arxiv.org/pdf/2612.11317) · [HF](https://huggingface.co/papers/2612.11317)

Advances in biomolecular structure prediction have transformed structural biology, yet understanding the finite-temperature dynamics underlying molecular recognition, conformational transitions and biological function remains a central challenge. Here we introduce LQ-Molecule, a non-Markovian generative model of all-atom dynamics for proteins, non-covalent protein-ligand complexes and nucleic acids. Inspired by the…

## 8. Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, spec, planning
- 作者：Zhaolin Sun, Fengyu Yang, Sifan Zhou, Ziyao Zeng, Zhi Tao, Zequn Qin, Hanbin Zhao, Hui Qian, Alex Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.22483) · [PDF](https://arxiv.org/pdf/2612.22483) · [HF](https://huggingface.co/papers/2612.22483)

Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-MapX, a robot-use agent whose perception, planning and manipulation share one state: a metric 3D point cloud built online from RGB wrist-camera motion, without a…

## 9. CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, tool use, evaluation, benchmark, coding, spec, planning
- 作者：Lin Zhang, Zhuoming Liu, Zhuoran Yu, Yue Fan, Xinyi Wang, Bangzheng Li, Zefan Cai, Yixuan Ren, Zhenggang Tang, Yin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.19738) · [PDF](https://arxiv.org/pdf/2612.19738) · [HF](https://huggingface.co/papers/2612.19738)

Executable digital scene replicas for a target scene provide scalable environments for data generation, model training, and interactive experimentation. Coding agents offer a promising route to building these scene replicas by combining visual observation, code generation, and tool use. A useful scene replica requires not only 3D/4D visual fidelity, but also faithful responses to new inputs and reliable support for…
