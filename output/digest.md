# 每日 AI 论文

生成时间：2026-12-05 07:46 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. Agentic Geometric Perception

- 分数：40.0  ·  HF 赞：72  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning, benchmark, coding, spec
- 作者：Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.06322) · [PDF](https://arxiv.org/pdf/2612.06322) · [HF](https://huggingface.co/papers/2612.06322)

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning…

## 2. Time to Ground: Can GUI Grounding Match Human Efficiency?

- 分数：36.0  ·  HF 赞：267  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark
- 作者：Chenhao Dang, Jiahe Song, Tonghan Wang, Xiaoce Wang, Li Meng, Chuang Wang, Hengrui Kang, Zhutao Lv, Junyan Ye, Conghui He, Weijia Li
- 链接：[arXiv](https://arxiv.org/abs/2611.41659) · [PDF](https://arxiv.org/pdf/2611.41659) · [HF](https://huggingface.co/papers/2611.41659)

GUI tasks require repeated visual grounding, whose efficiency is key to completion time. Efficiency relative to humans matters for agents' practical value and adoption. High-performing agents often pursue accuracy through extended reasoning, zooming, and cropping at substantial latency costs, yet this trade-off lacks systematic human-referenced evaluation. We introduce ScreenSpot-Efficiency (SS-E), the most…

## 3. PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act

- 分数：36.0  ·  HF 赞：233  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Ran Chen, Haodong Wang, Haojian Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.00725) · [PDF](https://arxiv.org/pdf/2612.00725) · [HF](https://huggingface.co/papers/2612.00725)

As multimodal large language models (MLLMs) move from static perception into embodied agents, they must do more than interpret a curated frame: they must actively explore an environment, synthesize scattered clues, and act reliably as their own interventions reshape the world. Yet existing benchmarks rarely disentangle whether an agent fails to find evidence, reason over it, or execute multi-stage dependencies. We…

## 4. Recurloop Transformer: Superposition Across Depth and Tokens

- 分数：36.0  ·  HF 赞：116  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, coding
- 作者：Wenjun Feng, Yifei Shen, Hao Liu, Jinbo Sun, Haoxiang Guan, Guang Liang, Xiaoqian Cheng, Zhouchen Lin, Bin Shao, Jiyan He
- 链接：[arXiv](https://arxiv.org/abs/2612.03907) · [PDF](https://arxiv.org/pdf/2612.03907) · [HF](https://huggingface.co/papers/2612.03907)

Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple computation steps along the two orthogonal dimensions of autoregressive modeling. Vertical depth loops iterate shared layers within each…

## 5. Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents

- 分数：36.0  ·  HF 赞：32  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, benchmark, coding, planning
- 作者：Tiancheng Zhu, Mingjie Chen, Mingxue Zhang, Tian Gao, Rui Yang, Yuxuan Xi, Chaohui Xu, Shifeng Peng, Shuang Huang, Junhua Liu, Cong Liu, Guoping Hu, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.06137) · [PDF](https://arxiv.org/pdf/2612.06137) · [HF](https://huggingface.co/papers/2612.06137)

Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A…

## 6. From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training

- 分数：35.0  ·  HF 赞：38  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, reinforcement learning, evaluation, benchmark, spec
- 作者：Zhe Hu, Rui Jiang, Ying Chen, Zhifeng Gu, Chunyu Sun, Weizhen Li, Lei Yi, Wenwei Zhang, Jing Li, Yixiao Ge
- 链接：[arXiv](https://arxiv.org/abs/2612.05163) · [PDF](https://arxiv.org/pdf/2612.05163) · [HF](https://huggingface.co/papers/2612.05163)

Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution feedback. We introduce EviPilot, a VLM trained through a unified code-based harness that connects visual reasoning and environment…

## 7. USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation

- 分数：34.0  ·  HF 赞：40  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Chuanrui Zhang, Duomin Wang, Zaijia Yang, Lu Shi, Daquan Zhou, Ruihua Zhang, Ziwei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.03411) · [PDF](https://arxiv.org/pdf/2612.03411) · [HF](https://huggingface.co/papers/2612.03411)

Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically different parts. Existing generators cannot give every part of an object its own physical model. Even with the right physical models, an asset often fails to simulate stably, and prior methods repair it by simulating each object separately, so a fix found for one object does…

## 8. Grounded Policy Learning for Computer Use Agents

- 分数：33.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, large language, spec
- 作者：Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin
- 链接：[arXiv](https://arxiv.org/abs/2612.04357) · [PDF](https://arxiv.org/pdf/2612.04357) · [HF](https://huggingface.co/papers/2612.04357)

Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute this behavior to imitation learning on human demonstrations, in which nearly every action has its intended effect. The…

## 9. Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky

- 分数：32.0  ·  HF 赞：88  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Geon Yeong Park, Gayoung Lee, Jungho Lee, Minhyeok Heo, Minkyung Kwon, Hyunwook Choi, Junho Kim, Jong Chul Ye, Sujung Kim, Jin-Hwa Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.05086) · [PDF](https://arxiv.org/pdf/2612.05086) · [HF](https://huggingface.co/papers/2612.05086)

Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. A recent real-city world model, Seoul World Model (SWM1), renders long-range videos across Seoul from retrieved…

## 10. AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression

- 分数：30.0  ·  HF 赞：44  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yuchao Gu, Guian Fang, Yiren Song, Junyi Wu, Lan Chen, Jingyu Xin, Yuxin Jiang, Guanqi Zhan, Liming Lu, Junyu Chen, Wenhang Ge, Qi Mao, Yixuan Ye, Dongyue Lu, Junchao Huang, Mike Zheng Shou, Song Han, Han Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.05524) · [PDF](https://arxiv.org/pdf/2612.05524) · [HF](https://huggingface.co/papers/2612.05524)

Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior joint distillation methods such as AnyFlow still suffer from diversity loss. We attribute this to insufficient guidance within large transitions and the application of trajectory and distribution supervision to different states. To address…

## 11. WBench-Long: Benchmarking Interactive World Models from Minute to Hour

- 分数：29.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark
- 作者：Kaining Ying, Hengrui Hu, Siyu Ren, Fengjiao Chen, Xuezhi Cao, Henghui Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.05396) · [PDF](https://arxiv.org/pdf/2612.05396) · [HF](https://huggingface.co/papers/2612.05396)

Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120 environments, with durations from one minute to one hour. Our evaluation uses shared equal-duration inverse-action scripts, local motion estimation…

## 12. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

- 分数：29.5  ·  HF 赞：23  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, coding
- 作者：Tong Zheng, Yanshuo Chen, Xidong Wu, Zheng Zhang, Ruoqiao Wei, Meiqi Guo, Huiwen Bao, Rui Liu, Yisi Liu, Hance Su, Kelin Yu, Mingtian Tan, Tianxin Wei, Guannan Qu, Xinwu Cheng, Heng Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.05675) · [PDF](https://arxiv.org/pdf/2612.05675) · [HF](https://huggingface.co/papers/2612.05675)

Over the past week, frontier AI labs and independent researchers have reported a series of results suggesting that general-purpose AI agents can draw on knowledge of proteins to perform tasks ranging from sequence understanding to protein design. These demonstrations leave a basic question open: how reliably can coding agents predict three-dimensional protein structures from amino acid sequences across a…

## 13. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents

- 分数：28.5  ·  HF 赞：25  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, coding, spec, retrieval
- 作者：Zijian Chen, Gonçalo Faria, Jingming Zhuo, Rulin Shao, Shashank Gupta, Dongfu Jiang, Luke Zettlemoyer, Pang Wei Koh, Noah A. Smith, Faeze Brahman, Pradeep Dasigi, Akari Asai
- 链接：[arXiv](https://arxiv.org/abs/2612.02821) · [PDF](https://arxiv.org/pdf/2612.02821) · [HF](https://huggingface.co/papers/2612.02821)

Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that co-designs research tasks and simulated search environments…

## 14. Rethinking Active Perception with Passive VLMs

- 分数：27.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model
- 作者：Sangoh Lee, Sangwoo Mo, Wook-Shin Han
- 链接：[arXiv](https://arxiv.org/abs/2612.03306) · [PDF](https://arxiv.org/pdf/2612.03306) · [HF](https://huggingface.co/papers/2612.03306)

Vision-language models (VLMs) excel at interpreting what they see, but the evidence a question needs is often out of view, e.g., inside a closed container or behind an occluding object. Active perception acquires such missing evidence, yet choosing an informative action requires anticipating a view not yet seen. This choice often comes from an exploration strategy developed separately from the model that interprets…

## 15. ABot-World-0.5: Reliable Physical Intelligence via Scaling

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory
- 作者：Fan Jiang, Zhaoxu Sun, Mengchao Wang, Ziyu Zhu, Chiyu Wang, Yunpeng Zhang, Xue Zheng, Wenlin Liu, Yun Wang, Junfeng Ni, Mingju Gao, Hongyu Pan, Yilun Chen, Zhongxu Sun, Yandan Yang, Fei Yu, Zengye Ge, Mingchao Sun, Yu Liu, Yongchang Zhang, Zhicheng Liu, Zhe Gao, Tingbing Xu, Jiacheng Sui, Junnan Lai, Nianfei Fan, Shufeng Liu, Yuan Liu, Fei Lu, Mu Xu, Ning Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.05986) · [PDF](https://arxiv.org/pdf/2612.05986) · [HF](https://huggingface.co/papers/2612.05986)

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with…

## 16. Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing

- 分数：26.0  ·  HF 赞：28  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor
- 链接：[arXiv](https://arxiv.org/abs/2612.06310) · [PDF](https://arxiv.org/pdf/2612.06310) · [HF](https://huggingface.co/papers/2612.06310)

Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In…

## 17. AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition

- 分数：23.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Lan Luo, Haojia Wei, Jue Chen, Ziqi Ye, Xue Jiang, Zhihang Zhong, Yue Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.05439) · [PDF](https://arxiv.org/pdf/2612.05439) · [HF](https://huggingface.co/papers/2612.05439)

Fine-grained vehicle recognition has largely been studied from ground-level views, while vision systems for future three-dimensional traffic will need to recognize vehicles from a wider range of viewpoints. From the air, the visible parts, projected shape, and scale of fine details change, so cues that distinguish models on the ground may no longer be reliable. To study this shift, we introduce \datasetname, a…

## 18. CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, coding, spec
- 作者：Qize Yu, Hanzhen Zhang, Yue Chen, Jiarui Lu, Tianxing Chen, Siqiao Huang, Wenxuan Song, Minghua He, Yuran Wang, Junbo Niu, Zhengyu Jia, Zhihui Shang, Bowen Ping, Xianming Liu, Haoang Li, Ping Luo, Shuchang Zhou, Zijian Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.40817) · [PDF](https://arxiv.org/pdf/2611.40817) · [HF](https://huggingface.co/papers/2611.40817)

Representations matter. Frontier LLMs increasingly solve complex tasks by writing and executing code, raising the question of how visual inputs can be represented in the same medium. Reconstructing images and videos as executable programs makes appearance, geometry, and temporal dynamics explicit, yielding compositional representations that LLMs can directly inspect, reason over, and edit. Existing vision-to-code…

## 19. PixelProof: Visual Question Generation through Forward-Inverse Agreement

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, language model, large language, coding, spec
- 作者：Mohammad Reza Taesiri, Brandon Collins, Logan Bolton, JP Lewis, Anh Totti Nguyen
- 链接：[arXiv](https://arxiv.org/abs/2612.04657) · [PDF](https://arxiv.org/pdf/2612.04657) · [HF](https://huggingface.co/papers/2612.04657)

From pre-training on human-written tokens to reinforcement learning on verifiable rewards (RLVR), obtaining cheaply verifiable data is the fuel for current large language models. RLVR often works in mathematics and similar domains because the labels are verifiable by construction and establish a strong self-supervision loop that bootstraps model capabilities. Constructing this loop outside math domains, especially…

## 20. Programmatic Multimodal Memory: Learning to Read Long Videos with Code

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, benchmark, spec, retrieval
- 作者：Xuanming Shang, Yuhang Han, Yan Shu, Dingning Liu, Li Ding, Tao Qiang, Zhiqi Shao, Zequn Yang, Yanfeng Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.41408) · [PDF](https://arxiv.org/pdf/2611.41408) · [HF](https://huggingface.co/papers/2611.41408)

Answering questions about hours- or days-long videos requires finding a few seconds of evidence in recordings far longer than any model can read at once. Most memory systems decide what matters at write time. Before any question arrives, they consolidate the video into compressed memory banks or structured graphs and lose details that later questions need. We instead defer this decision to read time. Programmatic…

## 21. Compatible Multimodal Continual Learning Across Model Upgrades

- 分数：21.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Marco Garosi, Niccolò Biondi, Tatiana Tommasi, Massimiliano Mancini, Elisa Ricci
- 链接：[arXiv](https://arxiv.org/abs/2612.05233) · [PDF](https://arxiv.org/pdf/2612.05233) · [HF](https://huggingface.co/papers/2612.05233)

Continual learning systems are built to last, but their base models are not. As Multimodal Large Language Models improve, deployed systems must transfer acquired capabilities to new models without original task data. We introduce a new Continual Learning (CL) setting in which the base model is replaced mid-stream without past task data, and learning resumes. A successful upgrade achieves a compatible replacement:…

## 22. NetHack+: A Configurable Environment for Long-Horizon Agent Research

- 分数：21.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Jonathan Liu, Alex L. Zhang, Seth Karten
- 链接：[arXiv](https://arxiv.org/abs/2612.06161) · [PDF](https://arxiv.org/pdf/2612.06161) · [HF](https://huggingface.co/papers/2612.06161)

NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. As a result, we present NetHack+, an upgraded game engine with 17 settings for varying game difficulty, 2.1x the throughput of the NetHack…

## 23. TensorLean: Formal Verification of Production GPU Kernels

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface + arxiv
- 兴趣命中：memory, spec
- 作者：Wei Qiang, Ganxiang Yang, Yi Rong, Ronghui Gu
- 链接：[arXiv](https://arxiv.org/abs/2612.05654) · [PDF](https://arxiv.org/pdf/2612.05654) · [HF](https://huggingface.co/papers/2612.05654)

GPU kernels are the computational core of modern AI, yet a single correctness bug can silently corrupt frontier models and ML frameworks, putting training and inference at risk. Formal verification promises correctness across all inputs, launch configurations, and schedules, but it has never reached production GPU kernels. We present TensorLean, the first framework to formally verify production GPU kernels. To…

## 24. Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina
- 链接：[arXiv](https://arxiv.org/abs/2612.06293) · [PDF](https://arxiv.org/pdf/2612.06293) · [HF](https://huggingface.co/papers/2612.06293)

Many visual question answering (VQA) tasks on video depend on how specific objects move, change and interact, such as which one moved, what hit it, how many landed in a basket, or whether what happened was physically plausible. A person could answer such questions from a clip that shows only the objects, with everything else blanked out. Is that enough for a video language model (VLM), and if not, what else does it…

## 25. TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction

- 分数：20.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：memory, evaluation
- 作者：Duochao Shi, Weijie Wang, Donny Y. Chen, Huanyi Zheng, Jia-Wang Bian, Bohan Zhuang, Hao Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.04347) · [PDF](https://arxiv.org/pdf/2612.04347) · [HF](https://huggingface.co/papers/2612.04347)

Feed-forward reconstruction of urban driving scenes must aggregate synchronized multi-camera observations over long temporal horizons while preserving moving traffic participants. Existing methods often rely on global cross-view attention, whose quadratic cost becomes prohibitive for long driving clips. We present TTT-Drive, a local-to-global framework tailored to this structure: views synchronized at each timestep…

## 26. SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding

- 分数：20.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：coding, spec
- 作者：Yuye Li, Liulei Li, Ruoyu Qi, Guanghui Ren, Wei-Shi Zheng, Wenguan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.05210) · [PDF](https://arxiv.org/pdf/2612.05210) · [HF](https://huggingface.co/papers/2612.05210)

In world action models (WAMs) with cached video features, an action expert still generates each action chunk with ten sequential denoising steps, which dominate the inference time. Speculative decoding reduces this cost by letting a cheap draft propose the chunk and the original model, i.e., the teacher, verify it. However, it treats the draft and the teacher as alternatives, ignoring that an accepted draft can…

## 27. ZoomLynx: Learning to Zoom In on What Matters

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, spec
- 作者：Wei Wei, Dongzi Shi, Qize Yu, Xini Ding, Hongming Chen, Wenxuan Song, Minghua He, Bohan Zhou, Jiaqi Liang, Yuran Wang, Yue Chen, Lianrui Fan, Hao Li, Xianming Liu, Haoang Li, Ping Luo, Yi Zou, Shuchang Zhou
- 链接：[arXiv](https://arxiv.org/abs/2611.40816) · [PDF](https://arxiv.org/pdf/2611.40816) · [HF](https://huggingface.co/papers/2611.40816)

Active reasoning matters. High-resolution visual tasks require models to seek local evidence and adapt their next move to what they observe. Yet base vision-language models may repeat uninformative zoom calls without correcting localization or recognizing when to stop. Existing approaches compensate for localization errors through multi-round search, region refinement, and feedback verification, increasing inference…

## 28. Towards Training Your Language Flow Model from Scratch

- 分数：20.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, language model, coding
- 作者：Adnen Abdessaied, Ravichandra Addanki, Axel Sauer, Dustin Podell, Robin Rombach
- 链接：[arXiv](https://arxiv.org/abs/2612.06003) · [PDF](https://arxiv.org/pdf/2612.06003) · [HF](https://huggingface.co/papers/2612.06003)

We give a scalable recipe for training language flow models from scratch, geared toward the discrete nature of language and guided by an analysis of the noise level at which a token becomes decodable from its noisy embedding. With this recipe, we train FLUNG 8B with variational flow matching on roughly 1T text tokens and on open-source data only. In a controlled comparison at 1B scale, with identical data, tokenizer…

## 29. PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs

- 分数：20.0  ·  HF 赞：0  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning, evaluation, benchmark, language model, large language, spec
- 作者：Abduljalil Radman, Iram Fatima Aulakh, Ines Riahi, Zixin Guo, Jorma Laaksonen
- 链接：[arXiv](https://arxiv.org/abs/2612.05855) · [PDF](https://arxiv.org/pdf/2612.05855) · [HF](https://huggingface.co/papers/2612.05855)

Correct answers alone do not establish whether omni-modal large language models (omni-MLLMs) identify the audiovisual evidence supporting their predictions. We introduce PunctumOmni, a dataset constructed entirely with open-weight models that provides explicit supervision for temporal evidence grounding and answer prediction, together with PunctumOmni-Bench, a human-reviewed benchmark that jointly challenges both…

## 30. Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, benchmark, language model, spec
- 作者：Yuxiang Lai, Jike Zhong, Yu-Jhe Li, Lan Wang, Chengzhi Liu, Youbao Tang, Ming Li, Xi Xiao, Xiaofeng Yang, Liang Zhao, Zheda Mai, Ruixi Fan
- 链接：[arXiv](https://arxiv.org/abs/2611.34778) · [PDF](https://arxiv.org/pdf/2611.34778) · [HF](https://huggingface.co/papers/2611.34778)

Recent vision-language models (VLMs) can act as robot-use agents that understand diverse scenes and control robots through policy code and tools. However, they predict 3D gripper poses poorly even with extended reasoning, struggling with precise manipulation. Vision-language-action (VLA) and world-action (WAM) models are the opposite: they execute fast, smooth control on trained tasks, yet fail under domain shifts…

## 31. LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface + arxiv
- 兴趣命中：memory
- 作者：Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang, Cheng-Kuan Lin, Yu-Chee Tseng, Yu-Lun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.06318) · [PDF](https://arxiv.org/pdf/2612.06318) · [HF](https://huggingface.co/papers/2612.06318)

Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose…

## 32. Probabilistic Transformers for Generative Models

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Hyunsoo Lee, Jihwan Kim, Sanghyeok Chu, Jin Young Choi, Sungsu Hur, Bohyung Han
- 链接：[arXiv](https://arxiv.org/abs/2612.05810) · [PDF](https://arxiv.org/pdf/2612.05810) · [HF](https://huggingface.co/papers/2612.05810)

Transformers process information through deterministic token representations, leaving their associated uncertainty implicit. We introduce Probabilistic Transformers (ProbFormer), which explicitly represent and propagate token-level uncertainty without additional training. Each probabilistic token is modeled as a Gaussian centered at its original deterministic representation, with variance characterizing its…

## 33. Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, retrieval
- 作者：Runyu Chen, Peiwei Lin, Gaohui Liang, Li Luo, Liang Fan, Rongxin Gao, Xiaotong Tu, Yue Huang, Yuzhi Huang, Xinghao Ding, Kairun Wen
- 链接：[arXiv](https://arxiv.org/abs/2611.41695) · [PDF](https://arxiv.org/pdf/2611.41695) · [HF](https://huggingface.co/papers/2611.41695)

Understanding a physical scene from streaming egocentric video requires following how objects are handled, moved, and related to one another while the observer moves, often after the relevant objects have left view. Past observations may remain accurate records yet no longer describe the scene at the moment a question is asked. We introduce Dynamics-Claw, an agentic framework for streaming video understanding in the…

## 34. Rethinking Text Simplification Evaluation as Preference Learning

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Michele Papucci, Felice Dell'Orletta, Giulia Venturi
- 链接：[arXiv](https://arxiv.org/abs/2612.06254) · [PDF](https://arxiv.org/pdf/2612.06254) · [HF](https://huggingface.co/papers/2612.06254)

Learned evaluation metrics have recently become a promising direction for Text Simplification, yet they formulate evaluation as the prediction of absolute targets, such as human quality ratings, reading levels, or edit quality. We instead formulate simplification evaluation as a preference learning problem and introduce the SIMPLE Score (SImplicity Metric via Preference LEarning), a reference-free learned metric…

## 35. Variable-size Discovery and Representation of Atomic Propositions

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, spec, retrieval
- 作者：Francesco Ortame, Roberto Navigli
- 链接：[arXiv](https://arxiv.org/abs/2612.04123) · [PDF](https://arxiv.org/pdf/2612.04123) · [HF](https://huggingface.co/papers/2612.04123)

Sentence embeddings represent meaning as a single fixed-size vector, regardless of the complexity of the input sentence. This design compresses all propositional structure into a single point, losing part of the internal structure of the sentence in the process. To address this, we introduce Atomic Proposition Embeddings (APE) to dynamically discover and encode atomic propositions in sentences as variable-size bags…

## 36. Small Vision-Language Models Are Fast Self-Checking Pointing Decision Models

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, language model
- 作者：Geewook Kim
- 链接：[arXiv](https://arxiv.org/abs/2611.38866) · [PDF](https://arxiv.org/pdf/2611.38866) · [HF](https://huggingface.co/papers/2611.38866)

Robots, drones and web agents act by pointing, yet vision-language models (VLMs) point by generating coordinate tokens one at a time: each point costs a chain of dependent forward passes, and its token probabilities are only a rough guide to whether it is right. A decision model instead scores every answer in one forward pass and acts on the best one, but today's decision models for grounding choose among coarse…

## 37. TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Zaid Khan, Joykirat Singh, Runchu Tian, Justin Chih-Yao Chen, Akshay Nambi, Hyunji Lee, Elias Stengel-Eskin, Mohit Bansal
- 链接：[arXiv](https://arxiv.org/abs/2612.04874) · [PDF](https://arxiv.org/pdf/2612.04874) · [HF](https://huggingface.co/papers/2612.04874)

Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious problems in real software environments. Studying how reward hacking develops during RL is difficult with academic compute because existing open…

## 38. KnowinAgent-for-RoboDojo Technical Report

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, coding, spec
- 作者：Chunyang Zhang, Chenxu Wang, Yehang Zhang, Haojian Huang, Wenqian Li, Dan Qiao, Zhenqiu Zhou, Ruize Gao, Binghui Xie, Peiran Dong, Yingjie Xu, Leyi Wu, Bohan Zhou, Shiyuan Deng, Haozhi Wang, Han Yang, Chunchun Yang, Yangkai Wei, Tianyi Zhang, Kaiwen Zhou, Zexi Li, Yinchuan Li
- 链接：[arXiv](https://arxiv.org/abs/2612.01893) · [PDF](https://arxiv.org/pdf/2612.01893) · [HF](https://huggingface.co/papers/2612.01893)

We present KnowinAgent-for-RoboDojo (KARD), an embodied-agent harness for bimanual manipulation built around a fixed vision-language model (VLM) without demonstrations or weight updates. A coding agent controls both arms through short Python programs with immediate outcome checks, delegating fine contact alignment to a local agent under explicit step and motion limits. During scored practice, the agent edits…

## 39. GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language, planning
- 作者：Xiaoran Shang, Zhenyu Wu, Zonglin Li, Tianyao Cai, Qizhi Pei, Jinjie Gu, Feng Zhao, Lijun Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.05164) · [PDF](https://arxiv.org/pdf/2612.05164) · [HF](https://huggingface.co/papers/2612.05164)

Advancements in multimodal large language models (MLLMs) have sparked growing interest in their ability to perform long-horizon agentic tasks, with an increasing demand for rigorous evaluation of frontier agents over extended interactions. In this context, video games continue to serve as evaluation platforms due to their inherently diverse challenges, dynamic environments, and measurable outcomes. However, existing…

## 40. RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Merav Keidar, Tzofi Klinghoffer, Tomer Borreda, Or Litany
- 链接：[arXiv](https://arxiv.org/abs/2612.05501) · [PDF](https://arxiv.org/pdf/2612.05501) · [HF](https://huggingface.co/papers/2612.05501)

Generative simulators for driving produce mostly camera video, leaving out radar, which measures range and radial velocity directly, even in darkness and glare, where cameras degrade. Existing radar generators derive radar from camera or LiDAR data, so a radar scenario can be specified only through that sensor. In poor visibility, the camera carries too little of the scene to specify a safety-critical event such as…

## 41. What and Where: Side-Decoupled Language-Image Pre-Training

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Jinghua Hou, Zhe Liu, Yuxiang Lu, Zhenya Yang, Hengshuang Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.02243) · [PDF](https://arxiv.org/pdf/2612.02243) · [HF](https://huggingface.co/papers/2612.02243)

Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works attempt to enhance the spatial capability of CLIP-style vision encoders. However, by incorporating both semantic and spatial information into the same patch tokens, these methods ultimately end up…

## 42. Diffusion-Based View Synthesis Revisited

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.06207) · [PDF](https://arxiv.org/pdf/2612.06207) · [HF](https://huggingface.co/papers/2612.06207)

Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing…

## 43. SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, spec, planning
- 作者：Haoxiang Ma, Jiahao Jiang, Liqun He, Xiaoxu Xu, Yuxiang Zhou, Ziyan He, Jiafei Cao, Jiaqi Peng, Hangxu Liu, Guosheng Li, Zhaxizhuoma, Hongtao Zhang, Yili Tang, Yunsong Zhou, Yang Tian, Junhao Cai, Yangkun Zhu, Yuan Gao, Xing Gao, Dongzhan Zhou, Ming Zhou, Chunhua Shen, Yao Mu, Weinan Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.06090) · [PDF](https://arxiv.org/pdf/2612.06090) · [HF](https://huggingface.co/papers/2612.06090)

How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autoregressive reasoning. Within one autoregressive vision-language backbone, \ours models long visual history, multimodal embodied reasoning, and discrete actions in a shared token space, paired with a lightweight flow-matching decoder for low-latency continuous control.…

## 44. Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, benchmark, language model, spec, planning
- 作者：Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng
- 链接：[arXiv](https://arxiv.org/abs/2611.33145) · [PDF](https://arxiv.org/pdf/2611.33145) · [HF](https://huggingface.co/papers/2611.33145)

Embodied Spatial Reasoning (ESR) is central to deploying Vision-Language Models (VLMs) in real-world embodied tasks, yet remains inadequately evaluated. Existing benchmarks primarily assess spatial reasoning in static images or synthetic indoor environments, where semantic shortcuts often suffice, making it difficult to faithfully evaluate spatial reasoning capabilities in the wild. In light of this, we present Lost…

## 45. Same Answer, Different Evidence: Visual Dependence Rewards for Test-Time Reinforcement Learning

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, spec
- 作者：Zhen Zhang, Wenfang Sun, Cheng Li, Le Wu, Hefei Xu, Yingjun Du, Min Hou, Cees G. M. Snoek
- 链接：[arXiv](https://arxiv.org/abs/2611.40308) · [PDF](https://arxiv.org/pdf/2611.40308) · [HF](https://huggingface.co/papers/2611.40308)

Consensus-based test-time reinforcement learning adapts vision-language models on unlabeled test data by rewarding agreement among sampled answers. Yet responses with the same final answer can differ in their reliance on visual evidence: some draw on the image, while others arrive at that answer primarily through language priors. Answer-consensus rewards do not distinguish between them. Our key insight is that…

## 46. Native Draft Architectures for Speculative Decoding in the Coding Era

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, language model, coding, spec, retrieval
- 作者：Haoyang Su, Weiran Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.05048) · [PDF](https://arxiv.org/pdf/2612.05048) · [HF](https://huggingface.co/papers/2612.05048)

Modern AI increasingly relies on language model agents that solve tasks by iteratively generating and editing code. Repeatedly producing long code blocks makes token-by-token decoding a major latency bottleneck. Speculative decoding accelerates generation while preserving model outputs by combining a fast draft model with parallel target verification. Unlike natural language, executable code consists largely of…

## 47. Self-Reinforcing Creativity in Diffusion Generative Models

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Maya Vishnevsky, Shelly Golan, Guy Ohayon, Daniel Cohen-Or, Or Patashnik
- 链接：[arXiv](https://arxiv.org/abs/2612.06302) · [PDF](https://arxiv.org/pdf/2612.06302) · [HF](https://huggingface.co/papers/2612.06302)

Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a diffusion model to generate highly creative image samples that extend beyond its initial output distribution. This is…

## 48. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Jerry Xiong, Ying Shen, Ismini Lourentzou
- 链接：[arXiv](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) · [HF](https://huggingface.co/papers/2612.06312)

Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a…

## 49. Predict the Product, Not the Observation: Product-Level World Models for Coding Agents

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding
- 作者：Qingyao Li, Xinyi Dai, Di Yin, Xing Sun, Weiwen Liu, Weinan Zhang, Yong Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.04946) · [PDF](https://arxiv.org/pdf/2612.04946) · [HF](https://huggingface.co/papers/2612.04946)

World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an edit returns the same confirmation whether or not it fixes a bug, and local tests can disagree with official outcomes. We argue that world…

## 50. SkillVec: Extracting Composable Skills via Weight-Space Editing

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, language model, spec
- 作者：Rituraj Sharma, Noah Provenzano, Tu Vu
- 链接：[arXiv](https://arxiv.org/abs/2612.02295) · [PDF](https://arxiv.org/pdf/2612.02295) · [HF](https://huggingface.co/papers/2612.02295)

General-purpose LLM agents are increasingly expected to perform complex tasks that necessitate combining multiple specialized capabilities, which may be learned independently. While parameter-efficient adaptation methods such as LoRA offer a practical way to internalize individual skills as lightweight parameter updates, these adapters are not necessarily composable---directly combining them often suffers from…

## 51. Compiling Deterministic and Continuous Programs into Pretrained Transformer Weights

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Mark Marosi
- 链接：[arXiv](https://arxiv.org/abs/2612.04520) · [PDF](https://arxiv.org/pdf/2612.04520) · [HF](https://huggingface.co/papers/2612.04520)

Sparse Mixture-of-Experts (MoE) language models leave hundreds of routed experts inactive on calibration prose, creating dormant parameter banks inside pretrained weights. Here we introduce Dominant-Beacon Orthogonal Preemption, a closed-form, zero-gradient compilation method that embeds stateful deterministic and continuous programs exclusively inside calibration-cold experts while keeping every tensor shape, the…

## 52. InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, planning
- 作者：Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li, Joseph E. Gonzalez, Adam Yala, David M. Chan, XuDong Wang, Trevor Darrell
- 链接：[arXiv](https://arxiv.org/abs/2612.04415) · [PDF](https://arxiv.org/pdf/2612.04415) · [HF](https://huggingface.co/papers/2612.04415)

Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address this issue, we introduce InSync, the first reinforcement learning (RL) framework for agentic robotics to explicitly align System 2 planning…

## 53. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Yusuf Dalva, Arpit Bansal, Ashwini Pokle, Peyman Milanfar, Mauricio Delbracio
- 链接：[arXiv](https://arxiv.org/abs/2612.06314) · [PDF](https://arxiv.org/pdf/2612.06314) · [HF](https://huggingface.co/papers/2612.06314)

Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch…

## 54. LoongForge-Embodied: A Unified Framework for Training Heterogeneous Embodied Models

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, evaluation, spec
- 作者：LoongForge Team
- 链接：[arXiv](https://arxiv.org/abs/2611.25460) · [PDF](https://arxiv.org/pdf/2611.25460) · [HF](https://huggingface.co/papers/2611.25460)

Training Vision-Language-Action (VLA) models and World-Action Models (WAMs) is computationally expensive, while their heterogeneous architectures and fragmented training stacks make system optimizations difficult to reuse across models. To address these challenges, we present LoongForge-Embodied, a native-PyTorch framework that unifies and accelerates the training of heterogeneous embodied models. At its core,…

## 55. EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Zhifeng Gu, Ying Chen, Zhe Hu, Rui Jiang, Zhengjie Zhang, Lei Yi, Wenwei Zhang, Yixiao Ge, Bing Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.03276) · [PDF](https://arxiv.org/pdf/2612.03276) · [HF](https://huggingface.co/papers/2612.03276)

As environments and task demands change, previously useful experience may become less effective, requiring embodied agents to continually evolve their stored experience. Experiences are inherently interdependent: revising one can alter when and how others apply, calling for experiences and their relations to evolve together. We present EmbodiEvo, a self-improvement framework that uses execution feedback to drive…

## 56. DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation
- 作者：Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.06298) · [PDF](https://arxiv.org/pdf/2612.06298) · [HF](https://huggingface.co/papers/2612.06298)

Discrete diffusion has emerged as a competitive paradigm for visual generation, yet high-quality generation still relies on repeated refinement steps, limiting its use in low-latency interactive video generation. Compressing this process into a single forward pass is particularly challenging for video, where tens of thousands of categorical variables must jointly establish coherent spatial structure and temporal…

## 57. DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reinforcement learning, coding, spec
- 作者：Nikhil Bhendawade, Chris Bartels, Lokesh Boominathan, Seyed Mohsen Moosavi Dezfooli, Moin Nabi, Irina Belousova
- 链接：[arXiv](https://arxiv.org/abs/2612.04814) · [PDF](https://arxiv.org/pdf/2612.04814) · [HF](https://huggingface.co/papers/2612.04814)

Long-form generation is increasingly the dominant cost in high-throughput LLM serving and online reinforcement learning with verifiable rewards (RLVR). Speculative decoding increases token progress per target-model invocation by verifying multiple proposals in parallel, but at throughput-oriented batch sizes its effectiveness depends on keeping proposal and state overhead low as concurrency and context grow. Online…

## 58. Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, memory
- 作者：Weihao Tan, Zhiyuan Hu, Bairen Yi, Longtao Zheng, Yuze Ma, Wentao Zhang, Liyuan Tan, Rundong Wang, Huihui Li, Qi Xiong, Rui Huang, Hongnan Ma, Siyuan Li, Xinrun Wang, Bo An, Mengyue Yang, Yingtian Zou
- 链接：[arXiv](https://arxiv.org/abs/2612.02332) · [PDF](https://arxiv.org/pdf/2612.02332) · [HF](https://huggingface.co/papers/2612.02332)

We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute episodic history. Together with a custom serving engine, our Sliding-And-Sawtooth Hybrid (SASH) inference maintains this two-timescale…

## 59. IPE: Inverse Physics Engine for Video

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Nuo Chen, Bangya Liu, Jian Zhang, Guandao Yang, Wuyang Chen, Atlas Wang, Leonidas Guibas, Gordon Wetzstein, Zhiwen Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.06280) · [PDF](https://arxiv.org/pdf/2612.06280) · [HF](https://huggingface.co/papers/2612.06280)

We present IPE (Inverse Physics Engine), a feed-forward network that recovers pixel-aligned dense maps of motion-governing physical properties directly from real videos without fitting a simulator to each scene. While static visual cues merely bound an attribute within a plausible interval, pinpointing its exact value requires analyzing how that attribute shapes object dynamics across frames. Accordingly, IPE…

## 60. ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Nicolás Ugrinovic, Xiaoxuan Ma, Takaaki Shiratori, Kris Kitani
- 链接：[arXiv](https://arxiv.org/abs/2612.02599) · [PDF](https://arxiv.org/pdf/2612.02599) · [HF](https://huggingface.co/papers/2612.02599)

Reconstructing an outdoor driving scene requires assembling partially observed buildings, vehicles, and street objects into a coherent 3D world. We propose ARC3D, in which an LLM agent reconstructs such scenes from multi-view video and LiDAR as scene models that are complete, with geometry extending beyond the visible surfaces, and decomposable into separate object instances. Our key contribution is an agentic…

## 61. A transductive framework for boosting zero-shot out-of-distribution detection

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model, spec
- 作者：Matheus V. Todescato, Galadrielle Humblot-Renaux, Thomas B. Moeslund, Joel L. Carbonera
- 链接：[arXiv](https://arxiv.org/abs/2612.02323) · [PDF](https://arxiv.org/pdf/2612.02323) · [HF](https://huggingface.co/papers/2612.02323)

Zero-shot image classification approaches based on vision-language models (VLMs) typically follow the inductive inference paradigm, treating test samples independently. To compensate for the lack of labeled data, a growing body of work instead leverages information from the entire unlabeled test set to improve predictive performance - this is known as transduction. However, existing zero-shot transductive approaches…

## 62. Don't Test Where You Trained: Geographic Overlap Inflates End-to-End Driving Scores

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, planning
- 作者：Willi Poh, Kevin Rösch, Christoph Stiller
- 链接：[arXiv](https://arxiv.org/abs/2611.28177) · [PDF](https://arxiv.org/pdf/2611.28177) · [HF](https://huggingface.co/papers/2611.28177)

In NAVSIMv1, the standard benchmark for end-to-end driving, 89.6% of the test scenes lie within 4m of a training scene. We show that this geographic overlap inflates the reported scores. We propose a geographically disjoint split of NAVSIMv1 and an evaluation that compares models trained on either split on the same scenes, which neither has seen in training. All sensor-based models we test, DiffusionDrive, Latent…

## 63. Native Autoregressive Few-step Video Diffusion Model

- 分数：13.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：-
- 作者：Haoyu Wu, Weiyang Jin, Sijin Chen, Jun-hao Zhuang, Yaowei Li, Zihan Su, Songchun Zhang, Yuming Li, Zeyue Xue, Xihui Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.04334) · [PDF](https://arxiv.org/pdf/2612.04334) · [HF](https://huggingface.co/papers/2612.04334)

We study whether we can train a native autoregressive video generation model without bidirectional pretraining. Video is a causal visual representation for temporal evolution, yet the common practice of training autoregressive video generators starts from a bidirectional pretrained model, requiring an additional ODE-init stage to bridge the gap between bidirectional and AR models, yielding suboptimal performance.…

## 64. From Intervention to Skill: Evolving Small--large Language Model Collaboration

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Zhenning Shi, Ran Wei, Ning Song, Yongqi Li
- 链接：[arXiv](https://arxiv.org/abs/2612.05100) · [PDF](https://arxiv.org/pdf/2612.05100) · [HF](https://huggingface.co/papers/2612.05100)

Small--large language model collaboration improves inference efficiency by assigning routine decisions to a smaller model and invoking a stronger model when additional capability is needed. Existing approaches primarily optimize this allocation for the current interaction, leaving the value of a large-model intervention largely transient. We study whether past interventions can instead enable collaboration to…

## 65. PhysGenHOI: Physics-Conditioned Hand-Object Interaction Video Generation

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, spec
- 作者：Binzhu Xie, Sicheng Zhang, Hao Xu, Donghao Zhou, Muzammal Naseer, Pheng-Ann Heng, Shi Qiu
- 链接：[arXiv](https://arxiv.org/abs/2612.02329) · [PDF](https://arxiv.org/pdf/2612.02329) · [HF](https://huggingface.co/papers/2612.02329)

Video generation models synthesize visually plausible hand--object interactions, yet visual plausibility does not imply physical validity. How an object is manipulated by a hand depends on both the object's physical properties and the way the hand interacts with it. The same hand action can produce different object responses under different physical conditions. The challenge is therefore to generate hand actions and…

## 66. D^2RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, coding
- 作者：Jiyu Zhuang, Yongkun Du, Cheng Cui, Tingquan Gao, Changda Zhou, Xueqing Wang, Ting Sun, Yi Liu, Pinxuan Chen, Zhixian Li, Zhineng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.03383) · [PDF](https://arxiv.org/pdf/2612.03383) · [HF](https://huggingface.co/papers/2612.03383)

End-to-end document layout analysis jointly performs element localization and reading-order prediction (ROP) within a single forward pass and has attracted attention for its simplicity and efficiency. ROP, as a critical subtask, arranges layout elements into an intended sequence with human reading conventions. Existing methods model it in a single flat manner -- as one global permutation, or as a single global…

## 67. Seeing Through the Glare: A Multi-Source Benchmark and Ocular-Adaptive Pixel MeanFlow for Eyeglass Reflection Removal

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Tao Liu, Youwei Pang, Kailai Zhou, Jiaming Zuo, Hanqi Liu, Wei Ji, Peng-Tao Jiang, Xiaofeng Liu, Weisi Lin, Xiaoqi Zhao
- 链接：[arXiv](https://arxiv.org/abs/2610.10703) · [PDF](https://arxiv.org/pdf/2610.10703) · [HF](https://huggingface.co/papers/2610.10703)

Eyeglass reflection removal is important across smartphone imaging, video conferencing, and other face-centric visual applications. The task is challenging because reflections range from mild photometric contamination to severe ocular occlusion, requiring selective correction and plausible reconstruction without altering identity or natural appearance. Existing datasets cover limited reflection conditions,…

## 68. SleepVLM: A Rule-Grounded Vision-Language Model for Auditable Sleep Staging

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reasoning, language model
- 作者：Guifeng Deng, Pan Wang, Mengfan Niu, Jiquan Wang, Shuying Rao, Junyi Xie, Xi'ang Chen, Sha Zhao, Gang Pan, Wanjun Guo, Jianjun Li, Tao Li, Haiteng Jiang
- 链接：[arXiv](https://arxiv.org/abs/2603.26738) · [PDF](https://arxiv.org/pdf/2603.26738) · [HF](https://huggingface.co/papers/2603.26738)

Sleep staging is essential for sleep assessment and disorder diagnosis. In recent years, automatic sleep staging systems have achieved accuracy approaching that of human experts, but the black-box nature of their predictions hinders clinical trust and adoption. Existing interpretability methods offer partial insight into model behavior, but their outputs still require expert reinterpretation and do not provide a…

## 69. Copanion: Towards a Trustworthy Autonomous Research Agent

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Xiaohe Bo, Ruifeng Hu, Jianxun Lian, Haotian Li, Ji Zhu, Hao Liao, Xu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.04936) · [PDF](https://arxiv.org/pdf/2612.04936) · [HF](https://huggingface.co/papers/2612.04936)

Autonomous research is attracting growing interest, with promising progress toward accelerating scientific discovery and AI research and development. However, current systems can stagnate in local exploration and produce hallucinated or insufficiently validated findings. Their expanding research trajectories also make it difficult for researchers to assess progress, scrutinize evidence, and intervene effectively. To…

## 70. Nostos: Towards Place Permanence in Interactive World Generation

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Guoxi Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.04759) · [PDF](https://arxiv.org/pdf/2612.04759) · [HF](https://huggingface.co/papers/2612.04759)

When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for…

## 71. Sol^{3}: Accelerating Video Diffusion for Free via Hierarchical Sparse Attention Routing

- 分数：10.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：-
- 作者：Guoxin Fan, Weilun Feng, Chuanguang Yang, Mingqiang Wu, Xiaokun Liu, Jitao Lu, Zhulin An, Libo Huang, Boyu Diao, Di Gao, Yongjun Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.32562) · [PDF](https://arxiv.org/pdf/2611.32562) · [HF](https://huggingface.co/papers/2611.32562)

Sol-Attn (Sparsifying online attention) combines sparse exact computation with low-cost representative approximation to accelerate training-free inference in diffusion video models. However, intra-block attention can focus on only a few tokens. While preserving these key interactions exactly, the block-level decision incurs the cost of evaluating many low-response members. We propose Sol^{3}, a training-free…

## 72. Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Bagzhan Karl
- 链接：[arXiv](https://arxiv.org/abs/2612.05410) · [PDF](https://arxiv.org/pdf/2612.05410) · [HF](https://huggingface.co/papers/2612.05410)

Most text-to-speech systems are trained on read speech and sound like it: even, clean and a little too perfect. People talking to each other pause, hesitate, speed up and change pitch, and these habits are learned most easily from conversation, which rarely comes with transcripts. We present Caesura, an English text-to-speech model built in two stages. First, a 515M speech language model is pretrained without any…

## 73. A possible path towards intelligence

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Carlo A. Trugenberger, Tobias Hartung, M. Cristina Diamantini, Karl Jansen
- 链接：[arXiv](https://arxiv.org/abs/2612.02533) · [PDF](https://arxiv.org/pdf/2612.02533) · [HF](https://huggingface.co/papers/2612.02533)

How neural architecture supports simultaneously coherent computation and associations between distant concepts remains an open question. We propose that one crucial ingredient of intelligence is a critical neural network, poised at a structural phase transition between an extremely recurrent (large-world) and a completely random (small world) architecture. We present a toy model of such a critical network and a…

## 74. SPRINT: Scalable Private Retrieval with Indexed Neighbor Trees

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：retrieval
- 作者：Xuefeng Xu, Graham Cormode, Hakan Ferhatosmanoglu
- 链接：[arXiv](https://arxiv.org/abs/2612.04567) · [PDF](https://arxiv.org/pdf/2612.04567) · [HF](https://huggingface.co/papers/2612.04567)

Vector search is a core operation in systems for recommendation and retrieval-augmented generation, but query embeddings can reveal sensitive information. Private vector search must hide not only the query itself but also the data-dependent search path, while keeping retrieval accurate and affordable at scale. Existing private vector search methods either incur high server-side computation, require many rounds of…

## 75. Complete3D: Unified 3D Scene Reconstruction and Completion

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.03578) · [PDF](https://arxiv.org/pdf/2612.03578) · [HF](https://huggingface.co/papers/2612.03578)

Robot simulation and embodied AI require complete, faithful 3D environments, yet occlusions and limited viewpoint coverage leave real-world captures incomplete. Reconstruction methods recover observed surfaces but offer limited completion, while completion methods risk altering observed geometry. We present Complete3D, a unified framework for reconstruction and completion from captured or image-predicted point…

## 76. A Ground-Truth Lab Dataset for Testing How TLS Scanners Report ML-KEM Key Exchange

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Georgios Feretzakis, Alexandros Papaspyridis
- 链接：[arXiv](https://arxiv.org/abs/2612.05462) · [PDF](https://arxiv.org/pdf/2612.05462) · [HF](https://huggingface.co/papers/2612.05462)

Organisations migrating to post-quantum cryptography use TLS scanners to check whether their servers negotiate hybrid or post-quantum key exchange, but the scanners are rarely tested against servers whose behaviour is known. We present a small regression dataset: twelve lab endpoints (nginx with OpenSSL 3.5) whose behaviour labels were confirmed by two capture parsers and, where possible, two client implementations…

## 77. See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark, spec, planning
- 作者：Run Liu, Jiaxin Guo, Zhongwang Lun, Haosen Dong, Xuyi Yang, Chenxu Zhang, KaiKai Wang, Chen Yao, Xiaobin Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.05569) · [PDF](https://arxiv.org/pdf/2612.05569) · [HF](https://huggingface.co/papers/2612.05569)

Reinforcement learning (RL) enables GUI agents to learn to complete multi-step tasks using binary task-completion rewards. However, in long-horizon GUI tasks, outcome-based GRPO can reinforce incorrect actions in successful rollouts and penalize useful steps in failed ones. Moreover, identical terminal rewards within a rollout group yield zero advantages. Although step-level process rewards provide finer feedback,…

## 78. Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language, spec
- 作者：Bart Verhoef, Gertjan Burghouts, Ronald Poppe
- 链接：[arXiv](https://arxiv.org/abs/2612.05580) · [PDF](https://arxiv.org/pdf/2612.05580) · [HF](https://huggingface.co/papers/2612.05580)

Embodied Question Answering (EQA) challenges agents to explore an environment and select relevant visual information to answer questions posed in natural language. Current EQA systems predominantly use Vision-Language Models (VLMs) to handle perception, language understanding, and action, making it difficult to assess their capabilities in each individual dimension. In this work, we present a novel preprocessing…

## 79. SoK: Understanding the Gap Between Jailbreak Evaluation Scores and Attack Effectiveness

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Yuanwei Wu, Kanye Ye Wang, Yicheng Li, Nanjun Zhou, Yunlong Mao, Sheng Zhong
- 链接：[arXiv](https://arxiv.org/abs/2612.05583) · [PDF](https://arxiv.org/pdf/2612.05583) · [HF](https://huggingface.co/papers/2612.05583)

Jailbreak attacks use crafted prompts or interactions to make large language models (LLMs) generate responses that violate their safety policies. Reliable evaluation is essential for comparing attack effectiveness and assessing defenses, yet existing methods differ in their criteria, judgment procedures, and definitions of success. These differences make it difficult to distinguish genuine attack improvements from…

## 80. Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, retrieval
- 作者：Yicong Wu, Mingyuan Li, Hans Moen, Shaoxiong Ji
- 链接：[arXiv](https://arxiv.org/abs/2612.05599) · [PDF](https://arxiv.org/pdf/2612.05599) · [HF](https://huggingface.co/papers/2612.05599)

Interactive reasoning over gigapixel whole-slide images (WSIs) requires agents to seek visual evidence across vast regions and make decisions through multiple interactions. Training such agents is challenging, as coordinate-based navigation requires models to jointly handle spatial localization and diagnostic reasoning, with localization errors potentially affecting subsequent decisions. Meanwhile,…

## 81. PRProducer: Automated Video Creation with a Human-Like Creative Workflow

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：tool-use, language model, large language, spec
- 作者：Tingshu Mou, Jiayu Li, Xincheng Shuai, Wei Cheng, Yixiao Fang, Xianfang Zeng, Yuchen Zhang, Yiying Yang, Tiehua Zhang, Gang Yu, Xingjun Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.05608) · [PDF](https://arxiv.org/pdf/2612.05608) · [HF](https://huggingface.co/papers/2612.05608)

Video creation is a creative process central to applications such as advertising, marketing, and digital storytelling. However, building an automated system that faithfully translates user intentions into editable video projects remains challenging. Although recent approaches employ video generation models and multimodal large language models to assist video creation, they often simplify professional editing…

## 82. E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, reinforcement learning, benchmark
- 作者：Haoyue Zhang, Zeyu Liu, Jinghe Zhao, Hualei Zhang, Jie Zhang, Song Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.05645) · [PDF](https://arxiv.org/pdf/2612.05645) · [HF](https://huggingface.co/papers/2612.05645)

Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To…

## 83. Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, reasoning, evaluation, benchmark, language model, spec
- 作者：Xingyu Qian, Jiayang Xu, Yuelin Zhang, Songyou Li, Yufei Li, Jiacheng Cen, Dan Shen, Wenbing Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.05647) · [PDF](https://arxiv.org/pdf/2612.05647) · [HF](https://huggingface.co/papers/2612.05647)

Agentic reasoning segmentation enables vision-language models (VLMs) to interact with segmentation tools through spatial prompts and iterative feedback. In such systems, segmentation failures can arise at multiple stages, including target localization, prompt generation, mask prediction, and candidate selection. However, existing approaches often optimize agent tool-use strategies or segmentation models in…

## 84. Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Xinxin Zhang, Pu Zhao, Cheng Ji, Chao Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.05672) · [PDF](https://arxiv.org/pdf/2612.05672) · [HF](https://huggingface.co/papers/2612.05672)

With the widespread deployment of large language models (LLMs) in long-sequence generation, the core optimization objective is shifting from solely improving model quality to balancing generation performance with autoregressive decoding efficiency. Existing self-speculative decoding methods address this challenge by reusing the target model as its own drafter; however, most designs rely on coarse-grained depth or…

## 85. Guará 0.8B: A Small Language Model for Brazilian Contexts

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, retrieval
- 作者：Wandemberg Gibaut, Pedro Augusto Luiz
- 链接：[arXiv](https://arxiv.org/abs/2612.05680) · [PDF](https://arxiv.org/pdf/2612.05680) · [HF](https://huggingface.co/papers/2612.05680)

We present Guará 0.8B, a small language model for Brazilian contexts obtained through continued pretraining and instruction tuning of Qwen3.5 0.8B Base. Its recipe combines a configured 50-million-token Aurora-PT adaptation stage with one billion serialized instruction tokens, balancing general assistance, reasoning, code, tool-oriented interaction, retrieval, structured output, and Brazilian examination contexts.…

## 86. SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Giulia Foroni, Olivier Humbert, Marco Lorenzi
- 链接：[arXiv](https://arxiv.org/abs/2612.05696) · [PDF](https://arxiv.org/pdf/2612.05696) · [HF](https://huggingface.co/papers/2612.05696)

Prior elicitation from large language models offers a scalable alternative to expert driven Bayesian workflow, but no existing framework offers formal guarantees that elicited knowledge will not degrade downstream Bayesian inference. We introduce Sequentially Verified Prior Elicitation (SVIPE), an agentic framework in which a Querying Agent, an Expert Agent, and a Verifier Agent interact in a closed loop: each…

## 87. A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language, spec
- 作者：Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.05702) · [PDF](https://arxiv.org/pdf/2612.05702) · [HF](https://huggingface.co/papers/2612.05702)

Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine…

## 88. SiblingAttention: Efficient Prefill-Decode Attention Parallelism via Tensor-Vector Specialization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, language model, large language, spec
- 作者：Jianxing Xu, Yuanbo Wen, Yihan Wang, Jun Bi, Jianuo Xin, Xiyue Yu, Zidong Du, Qi Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.05716) · [PDF](https://arxiv.org/pdf/2612.05716) · [HF](https://huggingface.co/papers/2612.05716)

To improve GPU utilization, modern large language model (LLM) serving systems leverage hybrid batching and chunked prefill techniques to process prefill and decode requests together. While such batching naturally enables joint processing of prefill and decode tokens in the model's token-wise layers, attention requires dedicated techniques to exploit prefill-decode parallelism. POD-Attention enables concurrent…

## 89. RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, coding
- 作者：Tianyuan Wu, Wei Gao, Ruibo Fan, Chaokun Chang, Hanfeng Lu, Yuechen Tao, Yinghao Yu, Wei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.05815) · [PDF](https://arxiv.org/pdf/2612.05815) · [HF](https://huggingface.co/papers/2612.05815)

In agent-driven Recursive Self-Improvement (RSI), coding agents iteratively probe, rewrite, and benchmark schedulers, caches, and GPU kernels on a live LLM serving engine every few minutes. Existing engines (vLLM, SGLang, DeepInfer) bind mutable code to context-bound GPU weights, memory pools, communicators, and CUDA graphs, forcing 1-15.5 min restarts across 1-4 GPUs, while in-place patching and host dynamic…

## 90. Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Xing Gao, Jiantong Chen, Zihou Zhu, Yude Zou, Xinyu Li, Yifei Yao, Shuai Wang, Zhaoyang Lyu, Jiafei Cao, Jianming Ma, Guanbo Jiao, Yukai Wang, Jian Mao, Kaixu Chen, Xinyu Lian, Shengxin Zhang, Dong Wang, Dongzhan Zhou, Ning Gao, Haoxiang Ma, Ningyu Yan, Bin Zhao, Weinan Zhang, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.05836) · [PDF](https://arxiv.org/pdf/2612.05836) · [HF](https://huggingface.co/papers/2612.05836)

Completing a manipulation sequence does not guarantee wet-lab task success: an agent may still spill a reagent, miss a target mass, or overshoot a titration endpoint. We therefore introduce a 20-task dual-arm simulation benchmark, called WET-OP Bench, which couples manipulation with evolving experimental states. Tasks are organized around laboratory operations composed of shared atomic manipulation skills, spanning…

## 91. GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, coding, spec
- 作者：Fan Yang, Yipu Wang, Han Wang, Shurong Zheng, Zhaowen Li, Yidong Ma, Jiang Shao, Hao Wu, Chaoyang Zhao, Ming Tang, Feng-Long Xie, Xu Tang, Feilong Chen, Xiaolong Zheng, Jinqiao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.05871) · [PDF](https://arxiv.org/pdf/2612.05871) · [HF](https://huggingface.co/papers/2612.05871)

Embodied spatial reasoning requires vision-language models to interleave language with visual grounding primitives such as points, boxes, and trajectories. Autoregressive decoding produces these primitives one coordinate at a time, so each coordinate is committed before the rest of its primitive has been modeled and decoding steps grow with primitive length. Recent methods let these coordinates attend to each other…

## 92. MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, coding
- 作者：Yunhao Bai, Zhongwei Qiu, Guangyu Guo, Wenqi Zhong, Juntao Jiang, Qinji Yu, Tony C. W. Mok, Ling Zhang, Yan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.05872) · [PDF](https://arxiv.org/pdf/2612.05872) · [HF](https://huggingface.co/papers/2612.05872)

Decision models map inputs and predefined options directly to probabilities in a single pass, offering sub-second responses for time-critical clinical care. Yet existing benchmarks largely evaluate disconnected tasks on isolated text or images, obscuring whether single-pass scoring sustains calibrated probabilities across linked encounters and how visual evidence propagates to risk estimates. We introduce…

## 93. Diagnosing State Validity in Agent-Generated Code

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Abhishek Kaushik, Jordan Feldstein, Dalila Pîrvu, Krishnendu Ray, Leo Tsourides
- 链接：[arXiv](https://arxiv.org/abs/2612.05893) · [PDF](https://arxiv.org/pdf/2612.05893) · [HF](https://huggingface.co/papers/2612.05893)

In exact search and optimization, programs must decide which partial solutions to represent, update, and retain. An incorrect decision can remove information needed to reach the optimum, even when the program passes every hidden test. We examine fifteen programs written by coding agents for seven exact optimization tasks. Each passed every hidden test and received full verifier reward, yet each is incorrect on a…

## 94. ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, benchmark, language model, large language, spec
- 作者：Ziwei Yan, Yunkai Dang, Tianyu Ding, Qi Fan, Wenbin Li, Yang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.05939) · [PDF](https://arxiv.org/pdf/2612.05939) · [HF](https://huggingface.co/papers/2612.05939)

Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approached human visual reasoning ability, but processing high-resolution images remains challenging. Existing agent methods enhance the visual perception ability of MLLMs, and multi-agent systems further improve complex reasoning by splitting…

## 95. RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, spec
- 作者：Wenhao Lu, Josua Spisak, Jae Hee Lee, Stefan Wermter
- 链接：[arXiv](https://arxiv.org/abs/2612.06002) · [PDF](https://arxiv.org/pdf/2612.06002) · [HF](https://huggingface.co/papers/2612.06002)

Reinforcement learning from verifiable rewards (RLVR) can substantially improve the task performance of language and vision-language agents. Yet outcome gains do not reveal the quality of an agent's visible reasoning. In interactive settings, this concern extends across turns as observations and action outcomes accumulate, making it important to assess how reliably an agent maintains a running account of the ongoing…

## 96. CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Jiale Liu, Guanguan Ke, Shaokun Zhang, Xinchen Zhang, Huazheng Wang, Qingyun Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.06015) · [PDF](https://arxiv.org/pdf/2612.06015) · [HF](https://huggingface.co/papers/2612.06015)

Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical…

## 97. DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, coding
- 作者：Jiarui Liu, Weiyu Li, Xiao Chen, Zihao Zhang, Jiazheng Liu, Ping Tan
- 链接：[arXiv](https://arxiv.org/abs/2612.06105) · [PDF](https://arxiv.org/pdf/2612.06105) · [HF](https://huggingface.co/papers/2612.06105)

Agentic coding has made 3D modeling increasingly interactive, yet existing modeling agents rely primarily on procedural scripts and struggle to represent intricate free-form geometry. We present \method, a hybrid agentic 3D modeling framework that integrates native 3D generation as a first-class primitive alongside procedural modeling, linking high-level visual reasoning with geometry-aware manipulation through…

## 98. RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, coding
- 作者：Sihang Zhao, Chengjie Jiang, Jing Li, Yunqi Zhou, Jiafeng Yan, Jonathan Li
- 链接：[arXiv](https://arxiv.org/abs/2612.06109) · [PDF](https://arxiv.org/pdf/2612.06109) · [HF](https://huggingface.co/papers/2612.06109)

Processing ultra-high-resolution remote sensing images with multimodal large language models incurs substantial computational overhead due to long visual token sequences. Existing pruning methods typically remove visual tokens after the vision encoder, reducing the cost of downstream reasoning while leaving the visual encoding stage intact. Pruning at an intermediate vision encoder layer could further reduce this…

## 99. PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec, planning
- 作者：Xiaoye Wang, Yang Miao, Runyi Yang, Letian Shi, Deheng Zhang, Lei Sun, Luc Van Gool, Danda Pani Paudel
- 链接：[arXiv](https://arxiv.org/abs/2612.06124) · [PDF](https://arxiv.org/pdf/2612.06124) · [HF](https://huggingface.co/papers/2612.06124)

Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language…

## 100. StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language, spec
- 作者：Jingyang Lu, Jingwei Zhang, Jialin Yu, Ting Liu, Huang Xia, Ke Huang, Paul Zhou, Shawn Yang, Yang Chen, Huayi Li, Yulong Zhang, Zhixian Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.06134) · [PDF](https://arxiv.org/pdf/2612.06134) · [HF](https://huggingface.co/papers/2612.06134)

Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve…

## 101. USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, planning, retrieval
- 作者：Nathan Elger, Jun Zhou, Ben Torkian, Adam Frederiksen, Myk Milligan, Bob Doran, David Reddy, Beth Woods, Harry Jenkins, Chris Drake, Austin Blackwell, Paul Sagona
- 链接：[arXiv](https://arxiv.org/abs/2612.06141) · [PDF](https://arxiv.org/pdf/2612.06141) · [HF](https://huggingface.co/papers/2612.06141)

Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs. We characterize the platform through four representative workload families: academic question answering, agentic…

## 102. FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Chuiyun Wu, Pengfei Chen, Lingxi Xie, Xinyue Huo, Jiannan Ge, Kaiwen Duan, Jincheng Yang, Jiemin Fang, Xinggang Wang, Wenyu Liu, Qi Tian
- 链接：[arXiv](https://arxiv.org/abs/2612.06169) · [PDF](https://arxiv.org/pdf/2612.06169) · [HF](https://huggingface.co/papers/2612.06169)

Long-video question answering requires locating sparse visual evidence, but repeatedly processing long visual contexts is costly. We present FastLVU, a framework for efficient frame selection through reusable parametric memory. A recurrent hypernetwork constructs query-independent local and global memories with linear-complexity state updates. These memories are built without per-video gradient optimization and…

## 103. DarijaEEG: An EEG Corpus of Imagined and Articulated Speech in Moroccan Darija, with a Reproducible Decoding Benchmark

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, coding, spec
- 作者：Sanae Belfrouh, Fatima Zahra Salmam, Rahhal Errattahi, Owais Mujtaba Khanday, Mohamed Baha Ben Ticha, Marc Ouellet, Jose A. Gonzalez-Lopez
- 链接：[arXiv](https://arxiv.org/abs/2612.06184) · [PDF](https://arxiv.org/pdf/2612.06184) · [HF](https://huggingface.co/papers/2612.06184)

Objective. Imagined-speech brain-computer interfaces are evaluated almost entirely on Indo-European languages and on corpora recorded in a single session. We release DarijaEEG, to our knowledge the first EEG corpus of imagined and articulated speech in Moroccan Darija, together with a reproducible decoding benchmark. Approach. One native speaker produced fifteen care-giving words, imagined and articulated, fifteen…

## 104. On the use and limitations of large language models in historical scholarship

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, spec
- 作者：Holle Meding, Aurel Daugs
- 链接：[arXiv](https://arxiv.org/abs/2612.06215) · [PDF](https://arxiv.org/pdf/2612.06215) · [HF](https://huggingface.co/papers/2612.06215)

The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) informational presentism and Anglocentrism, (4) human alignment and content moderation, and (5) opacity. Against this backdrop, we demonstrate the potential of LLMs for Named Entity Recognition (NER) through a case study of…

## 105. QAPT: Question-Aware Path Tracing for Vision-Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Jiahui Fan, Matthias Nießner
- 链接：[arXiv](https://arxiv.org/abs/2612.06237) · [PDF](https://arxiv.org/pdf/2612.06237) · [HF](https://huggingface.co/papers/2612.06237)

Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tracing (PT) is increasingly adopted in such pipelines for higher-fidelity rendering, but at considerable sampling cost, especially for difficult light transports. We observe that a visually satisfying full rendering is…

## 106. PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis, Sadhana Kumaravel, Danish Contractor
- 链接：[arXiv](https://arxiv.org/abs/2612.06258) · [PDF](https://arxiv.org/pdf/2612.06258) · [HF](https://huggingface.co/papers/2612.06258)

Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. Reasoning…

## 107. FireAnt: Efficient on-device agentic phone control

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model
- 作者：Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, Motasem Alfarra, Dharmesh Tailor, Corrado Rainone, Davide Belli, Suparna S Nair, Christos Louizos, Jordi Ros-Giralt, Ork de Rooij, Arash Behboodi, Bence Major
- 链接：[arXiv](https://arxiv.org/abs/2612.06285) · [PDF](https://arxiv.org/pdf/2612.06285) · [HF](https://huggingface.co/papers/2612.06285)

Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those…

## 108. Learning to Learn Experiential Knowledge

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, spec
- 作者：Tong Chen, Teng Xiao, Mohan Cao, Chuanyang Jin, Faeze Brahman, Akari Asai, Hannaneh Hajishirzi, Luke Zettlemoyer
- 链接：[arXiv](https://arxiv.org/abs/2612.06319) · [PDF](https://arxiv.org/pdf/2612.06319) · [HF](https://huggingface.co/papers/2612.06319)

Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workflows are effective, they are insufficient alone: models often fail to abstract rules or procedures that are salient for…

## 109. Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-Ω

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Tsun-Yi Yang, Ishan Khatri, Michael Arthur Leopold Pearce, Jarrod Lewis Williams, Thomas J. Cashman
- 链接：[arXiv](https://arxiv.org/abs/2612.03699) · [PDF](https://arxiv.org/pdf/2612.03699) · [HF](https://huggingface.co/papers/2612.03699)

In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps. However, because these are aggregated over the whole image…

## 110. Multimodal Scaling Laws for Task & Data-Optimized Models of Visual Cortex

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Abdulkadir Gokce, Yingtian Tang, Martin Schrimpf
- 链接：[arXiv](https://arxiv.org/abs/2611.36740) · [PDF](https://arxiv.org/pdf/2611.36740) · [HF](https://huggingface.co/papers/2611.36740)

Task-optimized neural networks are the leading in-silico models of sensory cortex, yet the field lacks a unified understanding of which modeling choices drive improved brain alignment. Prior NeuroAI work is fragmented across datasets and modalities, making it difficult to determine robust scaling trends. Here, we systematically investigate the scaling laws of model-to-brain alignment across 8 neural datasets…

## 111. Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Hugo Schmutz, Hachem Kadri, Thierry Arti{è}res
- 链接：[arXiv](https://arxiv.org/abs/2612.05567) · [PDF](https://arxiv.org/pdf/2612.05567) · [HF](https://huggingface.co/papers/2612.05567)

We address the problem of evaluating machine learning models under a limited labelling budget in streaming environments, where data arrive sequentially. This setting is particularly critical for embedded and continuously deployed systems, such as autonomous driving or computer-aided diagnosis, where models must reliably assess their own performance online. We focus on a constrained online setting, where labelling…

## 112. Unified Physical-Digital Face Security across Lossy Channels

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Wenbo Xu, Ziqi Sheng, Wei Lu, Xiangyang Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.05590) · [PDF](https://arxiv.org/pdf/2612.05590) · [HF](https://huggingface.co/papers/2612.05590)

Practical facial authentication requires a single unified detector that generalizes across digital manipulations and physical presentation attacks while surviving lossy transmission channels. However, naive unification exposes two structural bottlenecks: (1) cross-task evidence suppression in joint training, where missing physical spoofing textures on digital or diffusion forgeries cause the physical branch to…

## 113. PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, planning
- 作者：Max de Leeuw, Cristoffer Leite, Indika Kumara
- 链接：[arXiv](https://arxiv.org/abs/2612.05593) · [PDF](https://arxiv.org/pdf/2612.05593) · [HF](https://huggingface.co/papers/2612.05593)

Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a…

## 114. An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, planning
- 作者：Anastasios Koukas, Shaina Raza, Laura Maruster, Christos Emmanouilidis
- 链接：[arXiv](https://arxiv.org/abs/2612.05633) · [PDF](https://arxiv.org/pdf/2612.05633) · [HF](https://huggingface.co/papers/2612.05633)

Agentic AI systems are increasingly deployed in manufacturing and maintenance environments governed by Standard Operating and Maintenance Procedures (SOPs/SMPs). As these systems begin to support operational decision-making, evaluating them to ensure that they behave safely, transparently, and in alignment with procedural logic becomes essential. We propose an evaluation approach that aligns with the agentic AI…

## 115. ReferClearly - Enabling Referring Segmentation on Specialized Domains with Expressions from Reinforcement Learning Enhanced VLMs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, language model, spec
- 作者：Tristan Piater, Björn Barz, Alexander Freytag, Florian Sprick, Joachim Denzler
- 链接：[arXiv](https://arxiv.org/abs/2612.05643) · [PDF](https://arxiv.org/pdf/2612.05643) · [HF](https://huggingface.co/papers/2612.05643)

Although referring image segmentation made recently remarkable progress on natural images, it is still far from being solved for specialized domains where reliable referring expressions are missing. A popular approach for overcoming this lack of textual data consists in leveraging Vision Language Models (VLMs) to generate synthetic training expressions. However, VLMs are known for generating imprecise referring…

## 116. When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model
- 作者：Aniello Raffaele Patrone
- 链接：[arXiv](https://arxiv.org/abs/2612.05650) · [PDF](https://arxiv.org/pdf/2612.05650) · [HF](https://huggingface.co/papers/2612.05650)

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start…

## 117. HarnessTax: How Much Does the Harness Matter for Coding Agents?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding
- 作者：Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia
- 链接：[arXiv](https://arxiv.org/abs/2612.05657) · [PDF](https://arxiv.org/pdf/2612.05657) · [HF](https://huggingface.co/papers/2612.05657)

Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect cost and success rate, and examine where the harness adds cost and when it changes what a model can solve. We evaluate eight models in three…

## 118. Trace-Aligned Diagnostics for Agentic AI Pipelines

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark
- 作者：Anastasios Koukas, Laura Maruster, Shaina Raza, Christos Emmanouilidis
- 链接：[arXiv](https://arxiv.org/abs/2612.05659) · [PDF](https://arxiv.org/pdf/2612.05659) · [HF](https://huggingface.co/papers/2612.05659)

Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rather than post-hoc, high-level explanations. To assess this requirement, we study trace-aligned diagnostics for monitoring and debugging…

## 119. Search Pathology Diagnosis for Automated Discovery

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, spec
- 作者：Alistair Cheong Liang Chuen, Zerui Chen, Soham Raychaudhuri, Seungone Kim, Young-Jun Lee, Dongyeop Kang
- 链接：[arXiv](https://arxiv.org/abs/2612.05687) · [PDF](https://arxiv.org/pdf/2612.05687) · [HF](https://huggingface.co/papers/2612.05687)

Automated Discovery Systems (ADSes) search for solution artifacts that optimize a task-specific metric. They are usually compared on the score of their best artifact, which reveals little about pathologies in the search. Reading the search trace can motivate targeted fixes and explain whether a change helped. We therefore introduce the provenance hypergraph, a system-agnostic abstraction for ADS search traces. A…

## 120. ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, spec
- 作者：Junyu Lu, Jinwei Liu, Shichao Weng, Yuhua Zhou, Cheng Qian, Haojie Luo, Wantong Zhang, Zhiqiang Wang, Zixuan Feng, Rongfeng Wang, Chuan Xiao, Shuyuan Zheng, Jinwei Du, Tiancheng Feng, Guanwu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.05720) · [PDF](https://arxiv.org/pdf/2612.05720) · [HF](https://huggingface.co/papers/2612.05720)

Online reinforcement learning (RL) can improve the diverse manipulation capabilities of pretrained vision-language-action (VLA) models, especially in millimeter-level precision alignment, but directly fine-tuning the full model online is expensive and can erode pretrained competence. RL Token (RLT) sidesteps this cost: it keeps the VLA frozen and learns a small actor-critic over a compact token readout of its…
