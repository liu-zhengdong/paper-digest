# 每日 AI 论文

生成时间：2026-12-07 08:13 UTC  ·  共 29 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. CodeV: Taming Video Generation via Agentic Coding

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, planning
- 作者：Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.07890) · [PDF](https://arxiv.org/pdf/2612.07890) · [HF](https://huggingface.co/papers/2612.07890)

Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, compositional constraints, particularly in achieving fine-grained intent alignment, accurate and expressive motion dynamics, and persistent scene--state consistency across shots and viewpoints. To address these challenges, we…

## 2. MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

- 分数：29.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：memory, coding, spec
- 作者：Xunhao Lai, Vito Zhang, Yufeng Yang, Weiqi Xu, Xiaoyu He, Xiaolong Li, Yanxi Wu, Haichao Zhu, Qingliang Zhang, Da Chen, Zihang Ma, Xingyi Han, Yulong Ao, Songquan Zhu, Jinkai Hu, Zhaowu Pan, Zekun Li, Jiayao Li, Ziyao Ren, Simin Xiong, Jingkai Zhou, Haohai Sun, Pengyu Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.07395) · [PDF](https://arxiv.org/pdf/2612.07395) · [HF](https://huggingface.co/papers/2612.07395)

Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is…

## 3. Inverse VFX: Recovering Executable Effect Trees from Text and Video

- 分数：27.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language, coding, retrieval
- 作者：Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.03822) · [PDF](https://arxiv.org/pdf/2612.03822) · [HF](https://huggingface.co/papers/2612.03822)

Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film remain challenging. Video generators output pixels that cannot be edited, and large language models (LLMs) that write engine code face a vast interface in which errors often pass silently. To make effect generation executable and learnable, we cast it as an inverse problem: given…

## 4. Toward Social World Models: Emergent Stories and Playable Cinematic Worlds

- 分数：24.5  ·  HF 赞：25  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Zoooo Team, Zeyu Zhang, Xianghao Kong, Songlin Yang, Longji Huang, Mingchen Li, Xuyi Yang, Hohin Kwan, Shiqin Hou, Yudi Xie, Siyu Huang, Xuhuan Shen, Eddy Chen, Lvmin Zhang, Anyi Rao
- 链接：[arXiv](https://arxiv.org/abs/2611.35062) · [PDF](https://arxiv.org/pdf/2611.35062) · [HF](https://huggingface.co/papers/2611.35062)

We envision social world models that sustain persistent, evolving virtual societies, where autonomous characters accumulate experiences, develop relationships, and create stories that people can watch, enter, and influence. Realizing this vision requires preserving the social causes and consequences that connect events, relationships, and user actions over time. We present Zoooo-WM, a step toward this vision built…

## 5. Robots Should Not Start Over

- 分数：23.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, language model
- 作者：Zeyu Lou, Yanhong Zeng, Shaohan Yu, Yong Wang, Ken Li, Jiazhe Wei, Wende Tan, Yujun Shen, Yukang Cao, Chenyang Si
- 链接：[arXiv](https://arxiv.org/abs/2612.05284) · [PDF](https://arxiv.org/pdf/2612.05284) · [HF](https://huggingface.co/papers/2612.05284)

A new task episode is not always a new problem. Past attempts may already hold the key to the robot's next success. Successes offer strategies to build on; failures, lessons to carry forward. Carrying these experiences into similar tasks lets the robot build on what came before, instead of starting over. We present SnowBall, a framework that turns past robot executions into reusable experience for a frozen…

## 6. EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars

- 分数：22.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Guangyuan Li, Shuolin Xu, Xiaoda Yang, Lei Zhao, Wei Xing, Xiaobin Hu, Shuicheng Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.05000) · [PDF](https://arxiv.org/pdf/2612.05000) · [HF](https://huggingface.co/papers/2612.05000)

Although existing streaming avatar methods support continuous audio-visual generation, they still face challenges in applications such as e-commerce advertising. These applications require avatars to switch between reference subjects and faithfully reproduce them when revisited, while maintaining avatar and background consistency. However, reference subject information may be lost as temporal context evolves, and…

## 7. VideoPkg: Bringing Code-as-Action to Small Video Agents

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, reinforcement learning, language model
- 作者：Chengqi Duan, Zhekai Chen, Donglei Yu, Auden, Yueman Feng, Zirun Guo, Weiyang Jin, Ruichuan An, Binxiao Xu, Steve Yves, Xihui Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.06392) · [PDF](https://arxiv.org/pdf/2612.06392) · [HF](https://huggingface.co/papers/2612.06392)

Code-as-Action enables video agents to gather evidence and perform computations through executable Python code. Small vision-language models offer faster inference and enable deployment on memory-constrained devices. However, small models often struggle to write reliable Python code for tasks such as extracting video clips and cropping frames, preventing them from obtaining the visual evidence needed for reasoning.…

## 8. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Minhyuk Hwang, Joonghyuk Shin, Jaesik Park
- 链接：[arXiv](https://arxiv.org/abs/2612.07628) · [PDF](https://arxiv.org/pdf/2612.07628) · [HF](https://huggingface.co/papers/2612.07628)

Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program…

## 9. ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yingpeng Ma, Yifei Leng, Yixin Huang, Yurun Chen, Chiyu Song, Shudong Liu, Jianing Zhao, Pu Shi, Xinyi Yang, Yafu Li, Jianhao Yan, Yun Luo, Dehan Kong, Derek F. Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.04464) · [PDF](https://arxiv.org/pdf/2612.04464) · [HF](https://huggingface.co/papers/2612.04464)

Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limited evidence of whether agents can reliably fulfill organizational responsibilities under these combined demands. We introduce ORGWorld, a…

## 10. ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Conghao Xiong, Chaofan Tao, Jierun Chen, Yuxin Jiang, Ruoyu Wang, Sidi Yang, Xiao-Hui Li, Lifeng Shang, Hao Chen, Joseph J. Y. Sung, Haoli Bai, Irwin King
- 链接：[arXiv](https://arxiv.org/abs/2612.03336) · [PDF](https://arxiv.org/pdf/2612.03336) · [HF](https://huggingface.co/papers/2612.03336)

Coding agents are moving from issue-level fixes to long-horizon development, but training environments with real-project complexity, clear goals, runnable workspaces, and reliable evaluation remain scarce. We introduce ProgramGen, a scalable and efficient pipeline that turns real repositories into such environments, where coding agents learn forward and reverse engineering. In forward mode, the agent implements a…

## 11. InterMo: Streaming Interactive Co-Speech Motion Generation via Speech-Motion Interleaving

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Jack Yu, Jiangtao Hu, Jamie, Leo Fung, Zhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.38824) · [PDF](https://arxiv.org/pdf/2611.38824) · [HF](https://huggingface.co/papers/2611.38824)

Interactive co-speech motion generation requires responding to both participants' speech and the preceding exchange while maintaining coherent motion as speech arrives. However, conditioning on separately encoded speech limits joint speech-motion context modeling, while training only on reference motion histories leaves generators unprepared for their own prediction errors. We present InterMo, a streaming framework…

## 12. Denoising Predictive Coding: End-to-End Generative World Models

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：coding, planning
- 作者：Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak
- 链接：[arXiv](https://arxiv.org/abs/2612.07941) · [PDF](https://arxiv.org/pdf/2612.07941) · [HF](https://huggingface.co/papers/2612.07941)

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features…

## 13. MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Gongjie Zhang, Lanting Zeng, Hang-Yu Fan, Zuping Xi, Xinyi Wu, Siquan Li, Yihe Huang, Quyu Kong, Panrong Tong, Hui Xue, Jianan Zhang, Steven Hoi, Jialing Tao, Geng Hong, Yue Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.07271) · [PDF](https://arxiv.org/pdf/2612.07271) · [HF](https://huggingface.co/papers/2612.07271)

Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive evaluation of safety and compliance remains lacking. Prior work has three limitations. First, existing benchmarks cover only subsets of…

## 14. WebVibe: Multimodal Interactive Website Generation via Reverse Synthesis and Visual Self-Distillation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model, large language, coding, spec
- 作者：Tianxiang Jiang, Sheng Xia, Yilin Long, Kanghui Tian, Linquan Wu, Yongheng Zhang, Daixian Liu, Di Yin, Yi Wang, Yu Qiao, Qinglong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.34292) · [PDF](https://arxiv.org/pdf/2611.34292) · [HF](https://huggingface.co/papers/2611.34292)

Although multimodal large language models translate single screenshots into static HTML, generating interactive functional websites from design specifications still struggles with multi-page routing and stateful widget transitions. Examining existing training pipelines reveals two bottlenecks: (1) in forward data synthesis (X -> Y), writing the specification X before code execution leaves unimplemented or altered…

## 15. WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model
- 作者：Chenting Xu, Chuang Peng, Zilin Guo, Qiang Lin, Yichen Liu, Tiankuo Yao, Mingqian Li, Zheng Ma, Zehuan Wu, Lewei Lu, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.02298) · [PDF](https://arxiv.org/pdf/2612.02298) · [HF](https://huggingface.co/papers/2612.02298)

Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported results. Furthermore, answer-only grading misses such failures in the execution process. Therefore, we address this with WebRelay, a…

## 16. GC-Motion: Streaming Text-to-Motion with Granularity-Aware Conditioning and Contact-Guided Decoding

- 分数：16.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Leo Fung, Jamie, Jack Yu, Zhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.38624) · [PDF](https://arxiv.org/pdf/2611.38624) · [HF](https://huggingface.co/papers/2611.38624)

Streaming text-to-motion generates continuous motion from instructions that arrive one at a time, without access to future prompts. Training such a model should assign each piece of text to the motion it describes, yet many motion datasets caption entire clips without marking where each action begins and ends. We present GC-Motion, a streaming text-to-motion framework that learns from annotations of different…

## 17. Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, Xiuying Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.04093) · [PDF](https://arxiv.org/pdf/2612.04093) · [HF](https://huggingface.co/papers/2612.04093)

Domain-specific models often make repeated prediction errors on certain inputs -- mistakes that are hard to fix when data and technical support are limited. Can large language models (LLMs) repair these models by editing their weights directly? To test this, we introduce Bench-DoReMi, a benchmark of 65 faulty models across seven domains and three modalities. By varying tool access and information disclosure, we…

## 18. NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Kunlun Zhu, Hongyi Du, Junyu Lu, Zhenhailong Wang, Cheng Qian, Zhongzhu Zhou, Malavika Venu, Xiangru Tang, Xiaomin Li, Pan Lu, Shang Zhu, Jiaxuan You, James Zou, Heng Ji, Gene Robinson
- 链接：[arXiv](https://arxiv.org/abs/2612.06455) · [PDF](https://arxiv.org/pdf/2612.06455) · [HF](https://huggingface.co/papers/2612.06455)

LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective…

## 19. ExecHMR: Transition-Aware Recovery of Robot-Executable Human Motion with Bidirectional Alignment

- 分数：15.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Jamie, Leo Fung, Jack Yu, Zhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.38651) · [PDF](https://arxiv.org/pdf/2611.38651) · [HF](https://huggingface.co/papers/2611.38651)

Human motion recovery (HMR) from monocular video enables humanoid robot imitation, yet existing methods prioritize pose accuracy without explicitly modeling the transition dynamics required for reliable robot execution. Recent post-hoc fine-tuning with simulation-based tracking feedback treats recovery fidelity and executability as separate objectives, although human motion and robot action describe the same…

## 20. BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Zheng Sun, Ge Wang, Mingkai Jia, Ziyue Zhu, Rui Zhang, Qiang He, Zhiqi Xiao, Yi Zhong, Quanxing Pan, Ye Tian, Lin Shao
- 链接：[arXiv](https://arxiv.org/abs/2612.07080) · [PDF](https://arxiv.org/pdf/2612.07080) · [HF](https://huggingface.co/papers/2612.07080)

The strongest entries on robot manipulation benchmarks spend their compute at inference, calling a large model at every step. We spend it at development time instead: coding agents write the robot controllers, and we scale per-task effort by forking parallel agent sessions. Under our protocol, Sprout-and-Graft, each task is owned by a long-running trunk session; when it stalls, fresh agents (sprouts) are forked from…

## 21. The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions

- 分数：13.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zeyu Jiang, Lai Man Po, Yuying Hao, Xinlong Sun, Xuyuan Xu, Guoping Gong, Yexin Wang, Xi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.05783) · [PDF](https://arxiv.org/pdf/2612.05783) · [HF](https://huggingface.co/papers/2612.05783)

Diffusion post-training typically relies on teacher scores or intermediate predictions, which are inaccessible for black-box generators and constrain the student to the teacher's distribution. Direct fine-tuning supervises forward-noised data, leaving the model's sampling states unsupervised. We propose Data-aligned Rollout Distribution Matching (DaRo), with supervision signals derived solely from target images.…

## 22. GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Angyuan Ma, Boyuan Wang, Bingyao Yu, Chaojun Ni, Fengnian Zhang, Guan Huang, Guo Li, Guosheng Zhao, Hao Huang, Haoyun Li, Jiwen Lu, Jiangnan Shao, Lingfeng Wang, Mingxuan Ma, Peng Li, Qiuping Deng, Songling Liu, Wentao Tan, Xinze Chen, Xiaojie Jin, Xiaoyu Tian, Xiaofeng Wang, Xinyu Zhou, Yifan Chang, Yanping Fu, Yiquan Gao, Yang Wang, Yun Ye, Zongyan Deng, Zihan Guan, Zhanqian Wu, Zhekai Wang, Zheng Zhu
- 链接：[arXiv](https://arxiv.org/abs/2611.40739) · [PDF](https://arxiv.org/pdf/2611.40739) · [HF](https://huggingface.co/papers/2611.40739)

Dexterous manipulation is essential for many real-world tasks, yet robots still struggle to achieve human-like agility under occlusion and complex hand-object interactions. World-action models (WAMs) offer a promising approach by jointly learning action generation and visual dynamics. However, robot demonstrations are costly and limited in diversity. Compared with gripper-based manipulation, dexterous manipulation…

## 23. Projective Steering of In Situ-Identified Attention Heads Improves Directional Relation Prediction in Vision-Language Models

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Patricia Stöhr, Hannah Kniesel, Timo Ropinski
- 链接：[arXiv](https://arxiv.org/abs/2611.38708) · [PDF](https://arxiv.org/pdf/2611.38708) · [HF](https://huggingface.co/papers/2611.38708)

Despite their strong general capabilities, vision-language models (VLMs) struggle to accurately predict directional relations such as left of, right of, above, below, in front of, and behind. Steering offers a lightweight way to improve model behavior at inference time without expensive weight optimization by shifting internal activations of selected model components (e.g., attention heads). Its effectiveness…

## 24. Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel
- 链接：[arXiv](https://arxiv.org/abs/2612.05610) · [PDF](https://arxiv.org/pdf/2612.05610) · [HF](https://huggingface.co/papers/2612.05610)

Dense correspondence between non-rigid 3D shapes remains challenging under large changes in pose and geometry, irregular sampling, and topological noise. In this work, we show that the spatiotemporal prior of a pretrained video model can be repurposed for this task. Our key insight is that a plausible visual transition must preserve the identity of parts as one shape morphs into the other, allowing correspondence to…

## 25. ProxyCam: Extreme-View Video Reshooting with Proxy Representation

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Seonggwan Ko, Cunjian Chen, Tien-Tsin Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.00794) · [PDF](https://arxiv.org/pdf/2612.00794) · [HF](https://huggingface.co/papers/2612.00794)

We propose ProxyCam, a proxy-conditioned framework for video reshooting under extreme viewpoint changes. This requires accurately inferring how scene content appears from a new viewpoint and synthesizing previously unseen regions while preserving consistency with the source video. Existing camera-conditioned methods struggle to infer target-view structure from ambiguous geometric cues, while reconstruction-based…

## 26. CoRe: Jointly Learning Contextual Representations for Understanding and Generation

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Hangke Sui, Chang Li, Yuyan Li, Mohammad Haris Baig, Daniel Ulbricht
- 链接：[arXiv](https://arxiv.org/abs/2611.31397) · [PDF](https://arxiv.org/pdf/2611.31397) · [HF](https://huggingface.co/papers/2611.31397)

We introduce CoRe, in which understanding and generation jointly shape one contextual representation for images and one for text, trained from scratch. Each representation is read for understanding, conditions the other modality, and is the space in which that modality is generated by a continuous flow from Gaussian noise. With 383M parameters trained on CC12M and no pretrained language model, text encoder, or VAE…

## 27. Synthetic Triangulation Matting for Translucent Color-Key Assets

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Muting Wang, Yicheng Xu, Jiayin Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.02063) · [PDF](https://arxiv.org/pdf/2612.02063) · [HF](https://huggingface.co/papers/2612.02063)

Translucent structures such as veils, glassware, and thin fabrics cannot be uniquely separated from a single uniform screen because three RGB channels must specify both foreground color and alpha. Classical triangulation resolves this ambiguity by photographing the subject against two known backgrounds, yet pre-generated illustration assets exist on one screen and cannot be reshot. We propose Synthetic Triangulation…

## 28. Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Xinghang Li, Jiahang Cao, Jun Guo, Jingen Qu, Jiaxi Song, Hang Lai, Qiwei Li, Long Qian, Yingbo Tang, Hongyu Yan, Xiaoshen Han, Xi Chen, Knagchen Lv, Yueze Wang, Zhengshen Zhang, Nan Sun, Jiayi Chen, Futeng Liu, Mengzhen Liu, Wanli Peng, Yunhong Wang, Caoyu Xia, Diyun Xiang, Hangjun Ye, Heng Qu, Huaping Liu, Tao Kong
- 链接：[arXiv](https://arxiv.org/abs/2612.01730) · [PDF](https://arxiv.org/pdf/2612.01730) · [HF](https://huggingface.co/papers/2612.01730)

Visual diversity is essential for learning robot policies from limited demonstrations, but language-controlled editing must preserve fine details and consistency across robot cameras. We present Xiaomi-Robotics-U1, a 34B-parameter autoregressive model for embodied multi-view editing. To our knowledge, U1 is the first general embodied editor to support shape-preserving transfer, replacement, addition, removal, and…

## 29. Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Jiangyong Huang, Yubin Hu, Mengya Liu, Song-Chun Zhu, Baoxiong Jia, Siyuan Huang, Nan Xue
- 链接：[arXiv](https://arxiv.org/abs/2612.07087) · [PDF](https://arxiv.org/pdf/2612.07087) · [HF](https://huggingface.co/papers/2612.07087)

World-action models (WAMs) seek to improve robot policies by generating future observations, but visual generative modeling is computationally costly and targets flow velocities along denoising trajectories rather than environmental changes relevant to robot actions. We therefore argue for directly learning visual latent dynamics (VLD), defined as feature differences across video frames in visual latent space. In…
