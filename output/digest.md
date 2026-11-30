# 每日 AI 论文

生成时间：2026-11-30 08:23 UTC  ·  共 37 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization

- 分数：34.0  ·  HF 赞：65  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model
- 作者：Mingda Zhang, Yuanhao Dong, Qiang Huang, Rui Qian, Yanjin Li, Zhenyu Liu, Xiao Huang, Zihao Yang, Jian Wang, Pinjia He, Xiaoying Tang
- 链接：[arXiv](https://arxiv.org/abs/2611.24578) · [PDF](https://arxiv.org/pdf/2611.24578) · [HF](https://huggingface.co/papers/2611.24578)

Recursive self-improvement (RSI) is moving from the harness of prompts and tools around a base model toward the model itself. However, existing RSI still faces key challenges, including harness-bound gains that stay outside the base model, black-box supervision that reads only the model's outputs, and imprecise edits whose site and strength are fixed in advance. To address these challenges, we propose BaseRSI, a new…

## 2. LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction

- 分数：34.0  ·  HF 赞：50  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark
- 作者：Jiaming Wang, Yufei Chen, Jiangtao Wu, Zhiqi Bai, Ziming Pan, Yanghai Wang, Fangqi Zhu, Chengting Yu, Liangyu Yuan, Qinghe Wang, Jiaxin Xie, Wenbo Su, Zhaoxiang Zhang, Jiaheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.36088) · [PDF](https://arxiv.org/pdf/2611.36088) · [HF](https://huggingface.co/papers/2611.36088)

Short-term visual quality and action following offer limited evidence of whether an interactive world model remains reliable during extended use. We introduce LongWM-Bench, a benchmark of 300 tasks with target rollout durations of 60-180 seconds. Two task suites evaluate sustained control and revisit memory through combined inputs, repeated changes in control, and six families of trajectories with delayed and…

## 3. MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?

- 分数：32.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：benchmark, coding, spec
- 作者：Ming Ma, Wenhao Hu, Qichao Wang, Yuhao Wang, Junpeng Zhao, Qiyi Wang, Fangrui Zhang, Zhiqian Lai, Shanxin Guan, Haoyi Pei, Hongan Chen, Rui Gong
- 链接：[arXiv](https://arxiv.org/abs/2611.32172) · [PDF](https://arxiv.org/pdf/2611.32172) · [HF](https://huggingface.co/papers/2611.32172)

MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day work. We release its first subset, MediaStormBench-CameraLog (CameraLogBench), on a common foundational task in footage ingest and initial color grading: identifying the Log curve of a clip without metadata. Cameras record Log footage by compressing a wide range of scene light…

## 4. LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model

- 分数：31.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, spec
- 作者：1 Team, Junhao Shen, Mingqi Gao, Zishan Xu, Enjun Du, Zirong Chen, Xinye Li, Jinyang Huang, Zhanqiu Zhang, Yiwen Guo, Hong Cheng
- 链接：[arXiv](https://arxiv.org/abs/2611.37375) · [PDF](https://arxiv.org/pdf/2611.37375) · [HF](https://huggingface.co/papers/2611.37375)

A visual agent acts on what it sees, and needs to observe at each step to make fast and scene-grounded decisions. However, existing System-1 decision models risk disrupting visual-semantic representations through reused vocabulary tokens, struggle to capture option interactions without order sensitivity, and scale poorly to large option sets. Thus, we introduce LightDecision-1, a family of 4B and 27B open-vocabulary…

## 5. EponaX: Recipes for Training and Deploying World-Action Models in the Real World

- 分数：30.0  ·  HF 赞：78  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Mingxiao Li, Zhijian Shu, Wei Yin, Jiawei Xu, Mingkai Jia, Alan Liang, Zhizhou Zhong, Shiyao Li, Dongyue Lu, Liang Yue, Zeyuan Xu, Kaicheng Zhang, Xiao-Xiao Long, Lingdong Kong, Qian Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.35081) · [PDF](https://arxiv.org/pdf/2611.35081) · [HF](https://huggingface.co/papers/2611.35081)

World-action models promise to turn predictive scene representations directly into driving decisions. Deploying these models on real vehicles requires processing multi-camera context and long-horizon dynamics within the onboard computation budget. The planner must also retrieve the right evidence as its trajectory hypothesis evolves. We introduce EponaX, which scales world-action modeling by rethinking how driving…

## 6. Maco-RL: Scaling Agent Capabilities with Mixed-Task Reinforcement Learning

- 分数：30.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Jiacheng Zhang, Qixing Zhou, Haiyang Wang, Qipeng Gu, Shuzhe Wu, Feiyang Pan, Lue Fan, Dandan Tu, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.34703) · [PDF](https://arxiv.org/pdf/2611.34703) · [HF](https://huggingface.co/papers/2611.34703)

Mixed-task reinforcement learning (MixRL) directly trains a unified policy across domains to continually expand agent capabilities without training separate specialists or requiring an extra distillation stage. Despite its appeal, scaling MixRL poses significant challenges in achieving stable and efficient mixed-task learning, effectively allocating rollout compute, and supporting continual domain expansion. To…

## 7. SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems

- 分数：27.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, language model, large language
- 作者：Jiarui Guo, Jinkai Zhang, Yuanhong Yu, Yongchen Zai, Futang Zhu, Ruizhen Hu, Sida Peng, Xiaowei Zhou
- 链接：[arXiv](https://arxiv.org/abs/2611.29912) · [PDF](https://arxiv.org/pdf/2611.29912) · [HF](https://huggingface.co/papers/2611.29912)

This paper addresses the challenge of scene-level memory design for efficient navigation across sessions and successive object goals. Recent methods commonly represent a scene using scene graphs or image--text records. However, dense scene-graph representations impose substantial reasoning and context overhead on multimodal large language models, while image--text records cannot be directly converted into executable…

## 8. WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration

- 分数：23.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation
- 作者：Kwunhang Wong, Yang Bai, Qingyang Bao, Liudi Yang, Chenzhi Liu, Jiehong Lin, Wei Huang, Lin Li, Ziyuan Liu, Yujie Yang, Gitta Kutyniok, Zhongrui Wang, Xiaojuan Qi
- 链接：[arXiv](https://arxiv.org/abs/2611.34043) · [PDF](https://arxiv.org/pdf/2611.34043) · [HF](https://huggingface.co/papers/2611.34043)

A robot learning from one human demonstration may rarely succeed on its own, leaving reinforcement learning (RL) with little reward feedback. We introduce WISER-RL ({W}ake--sleep policy improvement loop, {I}mitation, and {S}elective {E}xperience {R}eplay), a composite reinforcement learning framework that turns assisted practice into autonomous control. During wake, GPTDAgger monitors disagreement among actions…

## 9. LEAP: Lean as Policy for Verifiable Robot Control

- 分数：23.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Weichen Fan, Kairui Hu, Haiwen Diao, Siyuan Hu, Ziyi Wang, Ziqi Huang, Ziwei Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.36564) · [PDF](https://arxiv.org/pdf/2611.36564) · [HF](https://huggingface.co/papers/2611.36564)

A manipulation task such as picking up a mug admits many valid actions: the mug can be grasped by its handle or its rim and lifted along countless paths. Yet vision-language-action models, Code-as-Policies and human teleoperation each generate a single action whose validity is found only by running it on the robot. We argue for the opposite order: first define all valid actions, then choose one. We introduce LEAP…

## 10. MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory

- 分数：23.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, memory, coding, retrieval
- 作者：Ming Lin, Li Yin, Zehuan Huang, Yuzhen Wang, Yang-Tian Sun, Haoran Feng, Jianyi Zhang, Zhenghao Song, Hongxing Fan, Yan-Pei Cao, Lu Sheng
- 链接：[arXiv](https://arxiv.org/abs/2611.37359) · [PDF](https://arxiv.org/pdf/2611.37359) · [HF](https://huggingface.co/papers/2611.37359)

Code-driven world models use coding agents and engines to control world evolution, while video models synthesize appearance. However, persistent world state alone does not ensure consistent appearance beyond a streaming renderer's recent context. We present MemoRenderer, a generative world renderer with geometry-aligned visual memory. Engine-provided normal and instance maps constrain scene structure, while world…

## 11. RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, language model, planning
- 作者：Liyang Li, Mingyu Liu, Xiaoman Li, Zhiyue Zhao, Jin-Chuan Shi, Canyu Zhao, Haokai Zhang, Jinyuan Tian, Linhao Zhong, Hao Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2611.32016) · [PDF](https://arxiv.org/pdf/2611.32016) · [HF](https://huggingface.co/papers/2611.32016)

Agentic harnesses enable frontier vision-language models (VLMs) to manipulate robots through perception, planning, and control tools, yet achieving comparable performance with compact open-weight VLMs remains challenging. We present RoboHarness-RL, an agentic reinforcement learning framework for improving VLM-based robot manipulation through tool calls. Starting from supervised fine-tuning on successful teacher…

## 12. More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation

- 分数：19.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：retrieval
- 作者：Shaoping Huang, Chenhui Hu, Zhuoran Jin, Jiachun Li, Chenhao Yuan, Tianyi Men, Shizhu He, Jun Zhao
- 链接：[arXiv](https://arxiv.org/abs/2611.36826) · [PDF](https://arxiv.org/pdf/2611.36826) · [HF](https://huggingface.co/papers/2611.36826)

On-policy distillation (OPD) trains a student by asking a teacher to score the student's own generated response. Privileged OPD additionally gives the teacher gold answers or supporting evidence, with the natural expectation that more information yields better supervision. Unlike supervised fine-tuning, however, OPD updates the student's sampled tokens rather than the teacher's answer. We uncover a counterintuitive…

## 13. MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds

- 分数：19.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, language model, spec
- 作者：Yonghao Yu, Ruihan Yu, Sho Kuno, Muyao Niu, Yu-Ju Tsai, Zheng-Hui Huang, Fengbo Lan, Guixu Lin, Runyi Li, Chuanhao Li, Ming-Hsuan Yang, Kaipeng Zhang, Zhixiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.36484) · [PDF](https://arxiv.org/pdf/2611.36484) · [HF](https://huggingface.co/papers/2611.36484)

Agents that build 3D worlds need assets they can inspect, edit and reuse through code, yet dense generators such as TRELLIS.2 and Pixal3D produce hundreds of thousands to millions of triangles from one image. We present MeshAxiom, an agent-native 3D foundation stack for building programmable worlds from explicit low-polygon meshes. Its geometry backend, MeshAxiom-Base, generates vertices and triangles from a single…

## 14. Agent Learning from Single-Feedback Deployment Experience

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning
- 作者：Rong-Xi Tan, Yizhuo Li, Wenjie Wang, Xiaoye Qu, Qiwei Chen, Tong Zhu, Yun Luo, Zhi Wang, Chao Qian, Yu Cheng, Yang Yang, Yafu Li
- 链接：[arXiv](https://arxiv.org/abs/2611.35765) · [PDF](https://arxiv.org/pdf/2611.35765) · [HF](https://huggingface.co/papers/2611.35765)

The success of LLM agents has attracted growing interest in deploying small-size, self-hosted models to serve as user assistants for everyday work. After deployment, users would like these assistants to improve as they work. In practice, however, tasks arrive sequentially, and users cannot be expected to repeatedly evaluate different attempts at the same task. A common approach is to adapt memories or skills in the…

## 15. Endogenous and Exogenous Memory for World Action Models

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Zerui Gong, Marina Barannikov, Zhonghua Wu, Shanshan Lu, Junjie Gao, Zhe Yang, Jinglin He, Quanzhou Li, Weijie Qiao, Qinyue Li, Qingyi Tao, Chen Change Loy
- 链接：[arXiv](https://arxiv.org/abs/2611.35690) · [PDF](https://arxiv.org/pdf/2611.35690) · [HF](https://huggingface.co/papers/2611.35690)

World action models (WAMs) are effective at short-horizon manipulation skills, but extending them to long-horizon tasks requires remembering earlier information that is no longer visible. Existing methods typically either retain all past frames, or compress frames by their position in the episode rather than by their content, or select what to keep by content but rely on additional supervision. Moreover, even when…

## 16. DSArena: Evaluating LLMs as Data Science Agents through Human Preferences

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Maojun Sun, Jian Huang, Ruijian Han, Yancheng Yuan
- 链接：[arXiv](https://arxiv.org/abs/2611.36888) · [PDF](https://arxiv.org/pdf/2611.36888) · [HF](https://huggingface.co/papers/2611.36888)

Large language model (LLM)-based data science agents show strong potential for automating end-to-end analytical workflows, yet evaluating their performance remains challenging because real-world problems are open-ended and rarely have a single correct solution. Existing benchmarks rely largely on rule-based checks or LLM judges, capturing only a partial view of what users value. We introduce DSArena, an online…

## 17. μ-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Qihao Lin, Guanxu Chen, Shuhang Zheng, Xiaoya Lu, Jingyi Yang, Terumi Chiba, Wenyi Yu, Chao Zhang, Zhuan Shi, Jing Shao
- 链接：[arXiv](https://arxiv.org/abs/2611.34920) · [PDF](https://arxiv.org/pdf/2611.34920) · [HF](https://huggingface.co/papers/2611.34920)

Voice agents in shared spaces must satisfy interdependent multi-user requests while upholding per-user authority, privacy, and task constraints. Existing evaluations offer limited coverage when participants react throughout a session. We introduce μ-Bench, a benchmark for joint task completion in closed-loop, full-duplex multi-user voice interaction. Simulated participants act from isolated profiles of goals,…

## 18. Bathys: Advancing Deep Search Agents

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, tool use, reinforcement learning, evaluation, spec, retrieval
- 作者：Zixuan Chen, Shengyou Yuan, Nang Yuan, Ming Ma, Zelin Xiao, Lin Zhou, Siyuan Luo, Jiaqi Su, Chengrui Wu, Tiankuo Yao, Nairong Zheng, Cong Pang, Jiapeng Luo
- 链接：[arXiv](https://arxiv.org/abs/2611.32660) · [PDF](https://arxiv.org/pdf/2611.32660) · [HF](https://huggingface.co/papers/2611.32660)

Deep search is a critical capability for agents tackling complex, open-ended tasks, where solving a problem requires iterative information gathering, query reformulation, and evidence-based verification rather than a single retrieval step. To address these requirements, we present Bathys 9B and 27B deep search agents built around a training framework that spans verifiable question synthesis, post-training, and…

## 19. SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, coding, spec, planning
- 作者：Ruiqi Xie, Tianchen Zhao, Yiran Shi, Feng Gao, Chao Yu, Qingmin Liao, Yu Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.36361) · [PDF](https://arxiv.org/pdf/2611.36361) · [HF](https://huggingface.co/papers/2611.36361)

Large generative robot policies often adopt asynchronous inference to reduce execution latency, but this introduces generation discrepancy: actions are generated from observations obtained before all previously predicted actions have been executed. Although existing methods attempt to mitigate this discrepancy through calibration during action generation, there lacks feedback from newer observations affected by…

## 20. VASP: Visual-anchored Agent for Scientific Poster Generation

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark
- 作者：Huihan Wang, Jiatian Chen, Yiming Li, Siyuan Zhang, Yanhui Hong, Nan Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.36048) · [PDF](https://arxiv.org/pdf/2611.36048) · [HF](https://huggingface.co/papers/2611.36048)

Scientific poster generation condenses a paper into a single page, where visual evidence must remain legible and clearly support the paper's central claims. Existing approaches exhibit two mismatches: a layout mismatch, in which text arrangements or templates constrain visual evidence regardless of its scientific importance, and an execution mismatch, in which models estimate geometry that programs can compute…

## 21. VideoCoS: When Do Executable World States Help Video Reasoning and Generation?

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reasoning, planning
- 作者：Shoubin Yu, Daeun Lee, Zun Wang, Han Lin, Yue Zhang, Mohit Bansal
- 链接：[arXiv](https://arxiv.org/abs/2611.35375) · [PDF](https://arxiv.org/pdf/2611.35375) · [HF](https://huggingface.co/papers/2611.35375)

Video reasoning and generation often depend on the underlying world state, e.g., scene entities, their spatial layouts, and object and camera motion. We investigate whether and when representing this state as an executable program improves video reasoning, generation, and embodied planning. We introduce a unified read-write formulation that casts reasoning as state queries and generation as state edits, alongside…

## 22. ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision

- 分数：14.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：-
- 作者：Cao Zhuo, Zhang Yingsheng, Qi Zekun, Chen Xuchuan, Li Zekai, Liu Dairu, Yu Ruixi, Niu Luyang, Wang He, Yi Li
- 链接：[arXiv](https://arxiv.org/abs/2611.37854) · [PDF](https://arxiv.org/pdf/2611.37854) · [HF](https://huggingface.co/papers/2611.37854)

Vision-language-action and world-action models have advanced robotic manipulation by learning from large-scale demonstrations. Yet extending this recipe to humanoids is challenging: whole-body demonstrations are scarce, and imperfect motion can compromise balance. We argue that whole-body intelligence should instead be built from the body up, establishing reliable motor capabilities before introducing language and…

## 23. You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, coding, retrieval
- 作者：Donghoon Han, SungHyun Moon, SeungJae Lee
- 链接：[arXiv](https://arxiv.org/abs/2611.35672) · [PDF](https://arxiv.org/pdf/2611.35672) · [HF](https://huggingface.co/papers/2611.35672)

Adapting a deployed retrieval encoder can improve domain quality while degrading general retrieval and making existing corpus embeddings incompatible. We introduce Complementary Subspace Expansion (CoSE), which preserves the frozen encoder's output and appends a complementary channel trained with both blended and standalone retrieval losses. An inference-time blending weight controls the domain--general trade-off,…

## 24. Steering Automated Scientific Discovery via Audited Epistemic Exploration

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Fangxu Yu, Tao Feng, Xuying Ning, Haolin Yang, Jiaxuan You, Tianyi Zhou
- 链接：[arXiv](https://arxiv.org/abs/2611.25214) · [PDF](https://arxiv.org/pdf/2611.25214) · [HF](https://huggingface.co/papers/2611.25214)

Scientific discovery requires revisiting the hypotheses in light of new evidence and identifying promising directions beyond those already explored. However, research agents often make claims that are not supported by their observations, explore a narrow hypothesis space, and retain beliefs despite recognizing conflicting evidence. These failures motivate the search for an explicit epistemic state that captures both…

## 25. RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Sicheng Yang, Song Fei, Tian Ye, Jianan Sun, Bin Chen, Yu Wang, Lei Zhu
- 链接：[arXiv](https://arxiv.org/abs/2611.35700) · [PDF](https://arxiv.org/pdf/2611.35700) · [HF](https://huggingface.co/papers/2611.35700)

Jointly performing motion deblurring and image signal processing on RAW measurements is challenging. Progress is limited by insufficient scene, motion, and camera diversity in paired datasets, while existing methods have yet to fully exploit pretrained generative priors for this joint task. We present RawMoment, which brings together motion supervision from real videos and the visual knowledge of a pretrained…

## 26. StereoHand: Geometry-Aware Hand Motion Reconstruction from Egocentric Stereo Videos

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Kerui Ren, Linning Xu, Tenghui Wang, Weipeng Zhong, Kaiwen Song, Mulin Yu, Tao Lu, Bo Dai
- 链接：[arXiv](https://arxiv.org/abs/2611.36203) · [PDF](https://arxiv.org/pdf/2611.36203) · [HF](https://huggingface.co/papers/2611.36203)

Recovering metric world-space hand motion from egocentric video provides essential geometric demonstrations for embodied learning. Monocular approaches achieve plausible 2D alignment but incur centimeter-scale errors in absolute 3D position, whereas calibrated stereo remains vulnerable to camera tracking drift that corrupts world-space trajectories. To overcome both limitations, we present StereoHand, a unified…

## 27. Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion

- 分数：12.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：-
- 作者：Rui Chen, Yue Gong, Xiang Li, Dongliang Shao, Le Zhang, Jun Huang, Xiaochao Qu, Luoqi Liu, Junlin Hu, Ting Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.37846) · [PDF](https://arxiv.org/pdf/2611.37846) · [HF](https://huggingface.co/papers/2611.37846)

Extracting editable object assets from a single image requires completing occluded regions, disentangling intrinsic properties, and removing object-induced background effects. Existing layering methods retain environment-dependent appearance, while inverse rendering typically estimates visible-surface attributes without completing occluded object regions. To address these limitations, we introduce IntrinsicPairs, a…

## 28. Revisiting RadioGalaxyNET: modern detectors for radio galaxy detection and host identification

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Argo Saakyan
- 链接：[arXiv](https://arxiv.org/abs/2611.29798) · [PDF](https://arxiv.org/pdf/2611.29798) · [HF](https://huggingface.co/papers/2611.29798)

RadioGalaxyNET is the public benchmark for finding extended radio galaxies in EMU pilot-survey images, classifying them and locating their infrared hosts. Its best published results date from 2023: 54.5 box AP (Gal-YOLOv8) and 48.1 host keypoint AP (Gal-DINO). We train three current detectors, D-FINE-seg, YOLO26-pose and RF-DETR, on the same data and score them with the benchmark's own evaluation code, which…

## 29. KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Ivan Kirillov, Denis Parkhomenko, Andrey Shutkin, Kirill Chernyshev, David Chikovani, Kirill Malakhov, Azat Saginbaev, Alexander Ivanov, Ivan Mikheev, Egor Silvestrov, Valeria Kobenko, Ilya Vasiliev, Ilya Trushkin, Vladimir Chernyy, Konstantin Zakharov
- 链接：[arXiv](https://arxiv.org/abs/2611.36545) · [PDF](https://arxiv.org/pdf/2611.36545) · [HF](https://huggingface.co/papers/2611.36545)

State-of-the-art results in multimodal generation are achieved by Latent Diffusion Models (LDM), which rely on continuous representations of source media. Such representations should carry features of original data distribution, be compact enough for later computations and overall denoising predisposition (e.g. in flow matching approach). This report presents KVAE-3.0, set of tokenizers for audio/image/video domains…

## 30. MaLiang: Painting Playable Game Worlds from Numbers

- 分数：11.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zhiyang Deng, Shushan Xu, Yeying Jin
- 链接：[arXiv](https://arxiv.org/abs/2611.35782) · [PDF](https://arxiv.org/pdf/2611.35782) · [HF](https://huggingface.co/papers/2611.35782)

Recent playable video generation systems use a simulator to update the game state and a video model to render it. These systems typically condition the video model on proxy footage, such as low-poly or color-coded frames, that must first be rendered in a game engine. We present MaLiang, which conditions a video diffusion transformer directly on a per-pixel integer map representing the scene, characters, body parts,…

## 31. LeanWAM: Learning Latent World Action Models from Frozen Video Models

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Shaolong Li, Hongze Fu, Joyce Chai, Yinpei Dai
- 链接：[arXiv](https://arxiv.org/abs/2611.31740) · [PDF](https://arxiv.org/pdf/2611.31740) · [HF](https://huggingface.co/papers/2611.31740)

World action models (WAMs) typically adapt large pretrained video generators to jointly predict future observations and robot actions, incurring substantial training and deployment costs. However, it remains unclear which future representations a policy actually needs and how compactly they can be represented. Our probing study shows that complementary future representations can be compressed into a few tokens while…

## 32. TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Samuel Teodoro, Soo Ye Kim, Jihyong Oh, Munchurl Kim
- 链接：[arXiv](https://arxiv.org/abs/2611.35430) · [PDF](https://arxiv.org/pdf/2611.35430) · [HF](https://huggingface.co/papers/2611.35430)

Instruction-based video editing changes a clip with words, and reference images show what words cannot describe. Moreover, users often ask for several edits at once, some with references. Existing editors drop or entangle instructions and their references, and training them to compose edits means rebuilding compositional data for every new task. We instead compose edits zero-shot with a frozen single-instruction…

## 33. DecisionReplay: A Corpus and Offline Simulator for Ensembling Decision Models

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Dean Ariel, Seffi Cohen
- 链接：[arXiv](https://arxiv.org/abs/2611.34627) · [PDF](https://arxiv.org/pdf/2611.34627) · [HF](https://huggingface.co/papers/2611.34627)

Comparing ensembles, routers and cascades requires the output of every model on every item, and its cost. Stored collections built for routing keep no per-option probabilities. We provide a dataset on which ensemble methods, routers and cascades are simulated quickly, without new model calls. DecisionReplay holds the probability vectors of 17 commercial decision models, endpoints that return a probability for every…

## 34. Same Seed, Different Picture? Deciding Early at Low Resolution for Seed-Faithful Few-Step Flow Sampling

- 分数：9.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：-
- 作者：Huiran Duan, Weilun Feng, Yuqi Li, Yingli Tian
- 链接：[arXiv](https://arxiv.org/abs/2611.30728) · [PDF](https://arxiv.org/pdf/2611.30728) · [HF](https://huggingface.co/papers/2611.30728)

Few-step samplers make large text-to-image flow models fast, but from the same noise they no longer generate the image of the standard 50-step sampler. Subjects, attributes and layout change, not just fine detail. We trace this loss of seed fidelity to the start of sampling. The coarse part of the initial noise decides coarse structure first, while the noise level is still above 0.9. Few-step samplers cross this…

## 35. FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning

- 分数：9.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zhiyang Guo, Yanni Zhang, Hanlei Guo, Haolin Lu, Alan Zhao, Ran Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.35735) · [PDF](https://arxiv.org/pdf/2611.35735) · [HF](https://huggingface.co/papers/2611.35735)

Video relighting enables creators to reshape the mood and visual emphasis of captured footage. However, existing methods lack real-time visual feedback, limit editing flexibility, and struggle with precise spatiotemporal control, while scarce real-world pairs hinder realistic generation. To address these challenges, we present FiatLux, an interactive video relighting system built around Lightgram---a pixel-aligned…

## 36. Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Mengzhe Geng, Guanqi Zhu, Yehui Tang, Xin Chen
- 链接：[arXiv](https://arxiv.org/abs/2611.35051) · [PDF](https://arxiv.org/pdf/2611.35051) · [HF](https://huggingface.co/papers/2611.35051)

Model-generated answers can expand multimodal training data but can also turn wrong answers into supervision. A gate is a complete rule for deciding which candidates enter an update; a checker is one model-based component of that rule. A gate can reject wrong answers while changing which examples enter training, so gate quality and update utility are separate measurements. We study this measurement problem by…

## 37. Data Center Constructions in the United States: When and How does Local Resistance Succeed?

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jason Miklian
- 链接：[arXiv](https://arxiv.org/abs/2611.35260) · [PDF](https://arxiv.org/pdf/2611.35260) · [HF](https://huggingface.co/papers/2611.35260)

Residents across the United States are organizing against data centers proposed by the world's largest companies. Local governments have adopted 603 moratoria and other restrictions in 445 different counties through October 2026, most this year. Firms pitch the projects by offering jobs and tax revenue, while residents bear the brunt of the facilities' power demand, water use, noise, and societal consequences,…
