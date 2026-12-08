# 每日 AI 论文

生成时间：2026-12-08 10:55 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. CodeV: Taming Video Generation via Agentic Coding

- 分数：36.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, planning
- 作者：Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.07890) · [PDF](https://arxiv.org/pdf/2612.07890) · [HF](https://huggingface.co/papers/2612.07890)

Recent advances in video generation are shifting the paradigm from coarse-grained synthesis toward fine-grained directorial control. However, existing models still struggle to satisfy complex, compositional constraints, particularly in achieving fine-grained intent alignment, accurate and expressive motion dynamics, and persistent scene--state consistency across shots and viewpoints. To address these challenges, we…

## 2. Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds

- 分数：34.0  ·  HF 赞：90  ·  来源：huggingface + arxiv
- 兴趣命中：agent
- 作者：Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim, Jin-Hwa Kim, Dongyoon Han, Sangdoo Yun
- 链接：[arXiv](https://arxiv.org/abs/2612.11222) · [PDF](https://arxiv.org/pdf/2612.11222) · [HF](https://huggingface.co/papers/2612.11222)

For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks but not how its traffic moves. We present Seoul Drive Model, a programmable driving world model that grounds both the…

## 3. MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

- 分数：34.0  ·  HF 赞：53  ·  来源：huggingface
- 兴趣命中：memory, coding, spec
- 作者：Xunhao Lai, Vito Zhang, Yufeng Yang, Weiqi Xu, Xiaoyu He, Xiaolong Li, Yanxi Wu, Haichao Zhu, Qingliang Zhang, Da Chen, Zihang Ma, Xingyi Han, Yulong Ao, Songquan Zhu, Jinkai Hu, Zhaowu Pan, Zekun Li, Jiayao Li, Ziyao Ren, Simin Xiong, Jingkai Zhou, Haohai Sun, Pengyu Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.07395) · [PDF](https://arxiv.org/pdf/2612.07395) · [HF](https://huggingface.co/papers/2612.07395)

Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatically translate into end-to-end speedups. On modern GPUs, realized efficiency is governed by matrix-units arithmetic intensity, special-function hardware throughput, and the orchestration of computation, communication, and memory access. We present MiniMax Sparse Attention 2 (MSA2), which is…

## 4. ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

- 分数：32.0  ·  HF 赞：80  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yingpeng Ma, Yifei Leng, Yixin Huang, Yurun Chen, Chiyu Song, Shudong Liu, Jianing Zhao, Pu Shi, Xinyi Yang, Yafu Li, Jianhao Yan, Yun Luo, Dehan Kong, Derek F. Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.04464) · [PDF](https://arxiv.org/pdf/2612.04464) · [HF](https://huggingface.co/papers/2612.04464)

Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limited evidence of whether agents can reliably fulfill organizational responsibilities under these combined demands. We introduce ORGWorld, a…

## 5. Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots

- 分数：32.0  ·  HF 赞：80  ·  来源：huggingface
- 兴趣命中：memory, evaluation
- 作者：Shiyu Huang, Junjie He, Lianrui Fan, Qize Yu, Zetian Song, Wenxuan Song, Ieng Hou U, Peiyan Li, Yifan Xie, Jinkun Liu, Wen-Tse Chen, Huixuan Cheng, Ji Xie, Yue Chen, Yuran Wang, Kaixuan Wang, Hongming Chen, Jiadi You, Yiming Qin, Bowen Ping, Qiao Sun, Weijie Wang, Wenbo Zhang, Feng Chen, Akide Liu, Biao Wu, Haoxiao Wang, Chenyangguang Zhang, Feng Tian, Huichi Zhou, Yuxuan Huang, Lihui Niu, Jiangyou Zhu, Junjia Xu, Shuai Chen, Hanwu Liu, Jiaqi Zhang, Zeyu Zhang, Chang Liu, Zexi Li, Yifei Sun, Zizhe Xu, Jie Hu, Donny Y. Chen, Jiawang Bian, Chenjia Bai, Mengdi Xu, Yan Huang, Bin Fang, Yao Mu, Zhongyu Li, Xinhu Zheng, Haoang Li, Hongsheng Li, Jeff Schneider, Wenbo Ding, Ping Luo, Baoqiu Cui
- 链接：[arXiv](https://arxiv.org/abs/2612.05701) · [PDF](https://arxiv.org/pdf/2612.05701) · [HF](https://huggingface.co/papers/2612.05701)

We introduce Levels of Embodied Intelligence (LoEI), a six-level framework that describes how deployed embodied systems acquire and retain capabilities. The levels range from programmed control to improvement of the learning process itself, with task breadth reported alongside learning autonomy. Operating experience can change policies, executable skills, or persistent memory. A retained skill can improve later…

## 6. Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming

- 分数：30.0  ·  HF 赞：137  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.05429) · [PDF](https://arxiv.org/pdf/2612.05429) · [HF](https://huggingface.co/papers/2612.05429)

We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual references. Users can ask characters to move, handle objects, or change clothes and backgrounds during a stream. Vidu S3-Editing…

## 7. Inverse VFX: Recovering Executable Effect Trees from Text and Video

- 分数：29.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language, coding, retrieval
- 作者：Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.03822) · [PDF](https://arxiv.org/pdf/2612.03822) · [HF](https://huggingface.co/papers/2612.03822)

Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film remain challenging. Video generators output pixels that cannot be edited, and large language models (LLMs) that write engine code face a vast interface in which errors often pass silently. To make effect generation executable and learnable, we cast it as an inverse problem: given…

## 8. GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

- 分数：28.5  ·  HF 赞：25  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, coding, spec
- 作者：Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov, Aleksei Staroverov, Anatoly Onishchenko, Damir Shodiev, Artem Pshenitsyn, Andrei Spiridonov, Konstantin Soshin, Alexander Krapukhin, Viktoriia Zinkovich, Victoria Smirnova, Vlad Shakhuro, Dmitry Yudin, Aleksandr I. Panov, Alexey K. Kovalev, Tatiana Zemskova
- 链接：[arXiv](https://arxiv.org/abs/2612.02290) · [PDF](https://arxiv.org/pdf/2612.02290) · [HF](https://huggingface.co/papers/2612.02290)

Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to…

## 9. ManyUp: Multi-View Any Feature Upsampling

- 分数：28.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Hyeonseo Yu, Hyunah Ko, Mungyeom Kim, Jaewoo Jung, Honggyu An, Minseop Kwak, Jisang Han, Yeji Choi, Minkyeong Jeon, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.10935) · [PDF](https://arxiv.org/pdf/2612.10935) · [HF](https://huggingface.co/papers/2612.10935)

Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view inconsistency. Existing approaches address these issues in isolation. We introduce ManyUp (Multi-view Any Feature Upsampling), a feature-agnostic framework that jointly…

## 10. Toward Social World Models: Emergent Stories and Playable Cinematic Worlds

- 分数：27.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Zoooo Team, Zeyu Zhang, Xianghao Kong, Songlin Yang, Longji Huang, Mingchen Li, Xuyi Yang, Hohin Kwan, Shiqin Hou, Yudi Xie, Siyu Huang, Xuhuan Shen, Eddy Chen, Lvmin Zhang, Anyi Rao
- 链接：[arXiv](https://arxiv.org/abs/2611.35062) · [PDF](https://arxiv.org/pdf/2611.35062) · [HF](https://huggingface.co/papers/2611.35062)

We envision social world models that sustain persistent, evolving virtual societies, where autonomous characters accumulate experiences, develop relationships, and create stories that people can watch, enter, and influence. Realizing this vision requires preserving the social causes and consequences that connect events, relationships, and user actions over time. We present Zoooo-WM, a step toward this vision built…

## 11. PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

- 分数：27.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Minhyuk Hwang, Joonghyuk Shin, Jaesik Park
- 链接：[arXiv](https://arxiv.org/abs/2612.07628) · [PDF](https://arxiv.org/pdf/2612.07628) · [HF](https://huggingface.co/papers/2612.07628)

Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program…

## 12. ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

- 分数：27.0  ·  HF 赞：30  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Yichen Liu, Guodong Lv, Yintianrun Zhang, Quanwei Zhang, Shilong Li, Hongyu Zhang, Kewei Zhang, Zhengzhe Chen, Jiaming Liu, Leixing Wang, Feixiang Ruan, Daquan Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.11007) · [PDF](https://arxiv.org/pdf/2612.11007) · [HF](https://huggingface.co/papers/2612.11007)

Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and its usability across embodiments. We present ReEmbody, a framework for zero-shot cross-embodiment data transfer that…

## 13. VideoPkg: Bringing Code-as-Action to Small Video Agents

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, reinforcement learning, language model
- 作者：Chengqi Duan, Zhekai Chen, Donglei Yu, Auden, Yueman Feng, Zirun Guo, Weiyang Jin, Ruichuan An, Binxiao Xu, Steve Yves, Xihui Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.06392) · [PDF](https://arxiv.org/pdf/2612.06392) · [HF](https://huggingface.co/papers/2612.06392)

Code-as-Action enables video agents to gather evidence and perform computations through executable Python code. Small vision-language models offer faster inference and enable deployment on memory-constrained devices. However, small models often struggle to write reliable Python code for tasks such as extracting video clips and cropping frames, preventing them from obtaining the visual evidence needed for reasoning.…

## 14. VerticalExploit: Will Agents Exploit to Finish the Job?

- 分数：24.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Haolin Chen, Frank Wang, Leon Qi, Steve Brown, Deon Metelski, Tao Xia, Joonyul Lee, Bill Achenbach, Joey Kennedy, Qixuan Wang, Caiming Xiong, Bo Li, Weiran Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.08340) · [PDF](https://arxiv.org/pdf/2612.08340) · [HF](https://huggingface.co/papers/2612.08340)

Recent AI safety incidents show that AI agents sometimes pursue their tasks too persistently, regardless of security boundaries or system vulnerabilities. Although agents are increasingly deployed across industries, whether they do so in daily enterprise tasks, where the task is benign but completing it requires exploiting a vulnerability, remains insufficiently evaluated. To address this gap, we introduce…

## 15. Unified Continuous Diffusion for Multimodal Modeling

- 分数：24.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：benchmark, language model, spec
- 作者：Jiho Park, Sanghyun Lee, Junwan Kim, Seonghu Jeon, Seungyeon Back, Jungbin Cho, Deva Ramanan, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.06732) · [PDF](https://arxiv.org/pdf/2612.06732) · [HF](https://huggingface.co/papers/2612.06732)

Recent unified multimodal models (UMMs) unify the modalities but not how they are generated: they model language with autoregressive next-token prediction and vision with continuous diffusion, two distinct objectives that can compete during joint training. Advances in continuous diffusion language models have recently made it practical to generate text much like images, by denoising continuous text latents in…

## 16. Robots Should Not Start Over

- 分数：24.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, language model
- 作者：Zeyu Lou, Yanhong Zeng, Shaohan Yu, Yong Wang, Ken Li, Jiazhe Wei, Wende Tan, Yujun Shen, Yukang Cao, Chenyang Si
- 链接：[arXiv](https://arxiv.org/abs/2612.05284) · [PDF](https://arxiv.org/pdf/2612.05284) · [HF](https://huggingface.co/papers/2612.05284)

A new task episode is not always a new problem. Past attempts may already hold the key to the robot's next success. Successes offer strategies to build on; failures, lessons to carry forward. Carrying these experiences into similar tasks lets the robot build on what came before, instead of starting over. We present SnowBall, a framework that turns past robot executions into reusable experience for a frozen…

## 17. Asynchronous Agentic Poisoning

- 分数：24.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, spec
- 作者：Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.06851) · [PDF](https://arxiv.org/pdf/2612.06851) · [HF](https://huggingface.co/papers/2612.06851)

LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can…

## 18. LoopMax: Aggressive Speculative Decoding for Looped Transformers

- 分数：24.0  ·  HF 赞：12  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark, coding, spec
- 作者：Haiquan Lu, Zigeng Chen, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11533) · [PDF](https://arxiv.org/pdf/2612.11533) · [HF](https://huggingface.co/papers/2612.11533)

Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding can mitigate this bottleneck by using a fast draft model whose outputs are verified in parallel by the target LLM, but…

## 19. EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Guangyuan Li, Shuolin Xu, Xiaoda Yang, Lei Zhao, Wei Xing, Xiaobin Hu, Shuicheng Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.05000) · [PDF](https://arxiv.org/pdf/2612.05000) · [HF](https://huggingface.co/papers/2612.05000)

Although existing streaming avatar methods support continuous audio-visual generation, they still face challenges in applications such as e-commerce advertising. These applications require avatars to switch between reference subjects and faithfully reproduce them when revisited, while maintaining avatar and background consistency. However, reference subject information may be lost as temporal context evolves, and…

## 20. MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Gongjie Zhang, Lanting Zeng, Hang-Yu Fan, Zuping Xi, Xinyi Wu, Siquan Li, Yihe Huang, Quyu Kong, Panrong Tong, Hui Xue, Jianan Zhang, Steven Hoi, Jialing Tao, Geng Hong, Yue Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.07271) · [PDF](https://arxiv.org/pdf/2612.07271) · [HF](https://huggingface.co/papers/2612.07271)

Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive evaluation of safety and compliance remains lacking. Prior work has three limitations. First, existing benchmarks cover only subsets of…

## 21. WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild

- 分数：22.5  ·  HF 赞：9  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Shihao Wang, Zhiyuan Qi, Xinyu Wei, Yanjun Guo, Pengfei Wang, Xuyang Liu, Zhiding Yu, Lei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11709) · [PDF](https://arxiv.org/pdf/2612.11709) · [HF](https://huggingface.co/papers/2612.11709)

Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category names, points, boxes) to identify targets. Natural requests, by contrast, often specify targets implicitly: they describe objects by appearance and spatial relations, indicate them through intent, or compose multiple…

## 22. LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction

- 分数：22.5  ·  HF 赞：5  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning, language model, planning
- 作者：Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.11071) · [PDF](https://arxiv.org/pdf/2612.11071) · [HF](https://huggingface.co/papers/2612.11071)

Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and…

## 23. UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes

- 分数：22.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yuchen Xie, Weijie Wang, Zihui Gao, Qihang Cao, Jinghao Guo, Donny Y. Chen, Jiawang Bian
- 链接：[arXiv](https://arxiv.org/abs/2612.07585) · [PDF](https://arxiv.org/pdf/2612.07585) · [HF](https://huggingface.co/papers/2612.07585)

Recent 3D generative models mostly refine whole scenes through diffusion. Autoregressive models offer a complementary paradigm that builds Gaussian scenes step by step from what already exists. Yet the resulting scenes are neither recognizable nor complete, as they carry no semantics and rendering-driven fitting leaves occluded surfaces hollow. We introduce UniGaussianGPT, a unified autoregressive framework that…

## 24. BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation

- 分数：21.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Weikai Huang, An Yan, Luyu Yang, Jieyu Zhang, Ziqi Ma, Sijun Li, Jared Darlington, Hongqiao Chen, Bohao Chen, Chenhao Zheng, Letian Zhang, Silvio Savarese, Georgia Gkioxari, Zhongzheng Ren, Ranjay Krishna, Zeyuan Chen, Ran Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.04855) · [PDF](https://arxiv.org/pdf/2612.04855) · [HF](https://huggingface.co/papers/2612.04855)

Generating 3D assets from text, images, or multiple views requires reconciling semantic understanding with geometric precision. Yet existing 3D generators largely specialize in individual input modalities, and it remains unclear how to unify them without sacrificing generation quality. We introduce BLIP-3D, a unified model for text-to-3D, image-to-3D, and multi-view-to-3D generation. BLIP-3D conditions a shared…

## 25. Nanolize Code with Agents

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Yukang Chen, Weian Mao, Yi Ge, Tianhe Ren, Wei Huang, Bohan Zhang, Shuai Yang, Zhengqin Li, Shaoteng Liu, Zeming Li, Haotong Lin, Xihui Liu, Xiaojuan Qi, Song Han
- 链接：[arXiv](https://arxiv.org/abs/2612.10354) · [PDF](https://arxiv.org/pdf/2612.10354) · [HF](https://huggingface.co/papers/2612.10354)

Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply compressing line counts does not remove this structural clutter. We present nanolize, which rewrites software…

## 26. Knowledge Circuits for Knowledge Manipulation in Large Language Models

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：memory, reasoning, benchmark, language model, large language, spec
- 作者：Yunzhi Yao, Ningyu Zhang, Buqiang Xu, Hao Deng, Xu Wang, Shumin Deng, Mengru Wang, Xiang Wang, Huajun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.09775) · [PDF](https://arxiv.org/pdf/2612.09775) · [HF](https://huggingface.co/papers/2612.09775)

Knowledge editing aims to update the factual knowledge of large language models (LLMs) without full retraining, while preserving unrelated knowledge and general capabilities. Recent methods inspired by the 'FFN-as-memory' view have achieved promising results on single-hop factual editing. However, their edited knowledge often fails to generalize to downstream reasoning scenarios, particularly multi-hop questions…

## 27. MIRAGE: Unlocking Proactive Video Understanding from Image Streams

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：memory, long context, evaluation, benchmark
- 作者：Moritz Böhle, Hedi Ben Younes, Hala Chafik, Amélie Royer
- 链接：[arXiv](https://arxiv.org/abs/2612.11602) · [PDF](https://arxiv.org/pdf/2612.11602) · [HF](https://huggingface.co/papers/2612.11602)

A streaming video assistant must decide when to speak proactively, and remember what it has seen in the past in a memory-efficient manner. Learning when to speak or remain silent requires dense and fine-grained temporal annotation. To this end, we propose two complementary synthetic data generation pipelines which enable proactive behaviour when used as pre-finetuning: MIRAPIX turns existing image-text datasets into…

## 28. ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, tool use, memory, reasoning, spec
- 作者：Keda Tao, Yuxuan Wang, Zhenghao Xing, Minghao Han, Wenjie Du, Qize Yang, Yunfei Chu, Yangze Li, Pheng-Ann Heng, Jin Xu, Huan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.10424) · [PDF](https://arxiv.org/pdf/2612.10424) · [HF](https://huggingface.co/papers/2612.10424)

Long-form video understanding requires localizing and integrating sparse evidence within a constrained context budget, where passive perception offers limited flexibility for acquiring query-relevant observations. Although video agents inspired by "thinking with images" introduce interactive visual tools, many still rely on coarse initial frame scans to localize candidate regions, which has challenged the resolution…

## 29. The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions

- 分数：20.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zeyu Jiang, Lai Man Po, Yuying Hao, Xinlong Sun, Xuyuan Xu, Guoping Gong, Yexin Wang, Xi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.05783) · [PDF](https://arxiv.org/pdf/2612.05783) · [HF](https://huggingface.co/papers/2612.05783)

Diffusion post-training typically relies on teacher scores or intermediate predictions, which are inaccessible for black-box generators and constrain the student to the teacher's distribution. Direct fine-tuning supervises forward-noised data, leaving the model's sampling states unsupervised. We propose Data-aligned Rollout Distribution Matching (DaRo), with supervision signals derived solely from target images.…

## 30. Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide
- 链接：[arXiv](https://arxiv.org/abs/2612.10531) · [PDF](https://arxiv.org/pdf/2612.10531) · [HF](https://huggingface.co/papers/2612.10531)

Image-to-video (I2V) generation predicts how a scene evolves from an image and a text prompt. Current I2V models often generate incorrect motion despite realistic frames. On PisaBench, objects generated by Wan2.2-I2V-A14B take a median of 1.60,s to fall half of the real drop, against 0.23,s in the real videos. Five open-source models show three further failures: Inertia, ignoring opposite prompts; Confabulation,…

## 31. Denoising Predictive Coding: End-to-End Generative World Models

- 分数：19.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：coding, planning
- 作者：Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak
- 链接：[arXiv](https://arxiv.org/abs/2612.07941) · [PDF](https://arxiv.org/pdf/2612.07941) · [HF](https://huggingface.co/papers/2612.07941)

World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features…

## 32. RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Bingxuan Li, Siqi Song, Rui Yang, Jiarui Yao, Yizhuo Wu, Hanyang Chen, Chenyu Wan, Ziwen Chen, Mingru Zhu, Chinar Deshpande, Nan Huang, Yifan Shen, Huan Zhang, Tong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.00957) · [PDF](https://arxiv.org/pdf/2612.00957) · [HF](https://huggingface.co/papers/2612.00957)

Simulation is a proving ground for robot learning and evaluation, yet building high-fidelity simulated worlds still demands costly manual effort. Despite rapid gains in coding agents, it remains unclear whether they can turn real observations into physically valid environments where robots can reliably act. To address this gap, we introduce RoboSimReady, a benchmark for Simulation-Ready Real2Sim, spanning three…

## 33. Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, evaluation, benchmark
- 作者：Krzysztof Ociepa, Łukasz Flis, Krzysztof Wróbel, Adrian Gwoździej, Karol Jezierski, Igor Ciuciura
- 链接：[arXiv](https://arxiv.org/abs/2612.10041) · [PDF](https://arxiv.org/pdf/2612.10041) · [HF](https://huggingface.co/papers/2612.10041)

We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-upscaled 11B architecture and a multilingual continual pre-training stage shared with v3.1. We describe the training pipeline and evaluate…

## 34. Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds

- 分数：19.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, language model
- 作者：Chang Dong, Jiatong Xia, Wenxuan Song, Lishan Yang, Jiajun Liu, King Hang Wong, Fuhao Li, Yikai Qin, Wenze Wang, Mingjian Liang, Junlin Hao, Yue Chen, Yutao Ouyang, Wenbo Zhang, Huazhe Xu, Chao Yu, Hao Dong, Flood Sung, Xionghui Chen, Haoang Li, Shiyu Huang, Feras Dayoub, Minh Hoai, Lingqiao Liu, Mengdi Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.39809) · [PDF](https://arxiv.org/pdf/2611.39809) · [HF](https://huggingface.co/papers/2611.39809)

Embodied intelligence has long posed a formidable challenge and has often been regarded as distinct from the intelligence exhibited by language models. Yet frontier models' growing competence as virtual agents and their emerging ability to interact with physical environments suggest a closer connection between these forms of intelligence. We introduce Embodied Virtual-to-Real Agents (EVA), a conceptual framework for…

## 35. ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Conghao Xiong, Chaofan Tao, Jierun Chen, Yuxin Jiang, Ruoyu Wang, Sidi Yang, Xiao-Hui Li, Lifeng Shang, Hao Chen, Joseph J. Y. Sung, Haoli Bai, Irwin King
- 链接：[arXiv](https://arxiv.org/abs/2612.03336) · [PDF](https://arxiv.org/pdf/2612.03336) · [HF](https://huggingface.co/papers/2612.03336)

Coding agents are moving from issue-level fixes to long-horizon development, but training environments with real-project complexity, clear goals, runnable workspaces, and reliable evaluation remain scarce. We introduce ProgramGen, a scalable and efficient pipeline that turns real repositories into such environments, where coding agents learn forward and reverse engineering. In forward mode, the agent implements a…

## 36. CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：benchmark, retrieval
- 作者：Haoren Zheng, Ruisi Zhao, Zechuan Zhang, Zongxin Yang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.05662) · [PDF](https://arxiv.org/pdf/2612.05662) · [HF](https://huggingface.co/papers/2612.05662)

Query-based feed-forward 3D Gaussian reconstruction enables flexible primitive placement with a fixed query budget. Its effectiveness depends on allocating these queries to cover image observations and aggregating multi-view evidence through appropriate geometric relationships. We present CoReSplat, a Coverage-Aware Scaffold Refinement framework with two complementary designs. Angular Coverage Sampling (ACS)…

## 37. Three Types of Cost-Aware LLM Routing

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Guannan Lai, Gelin Bian, Jun-Peng Jiang, Han-Jia Ye
- 链接：[arXiv](https://arxiv.org/abs/2612.07500) · [PDF](https://arxiv.org/pdf/2612.07500) · [HF](https://huggingface.co/papers/2612.07500)

Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilities and inference costs without modifying model parameters. However, existing cost-aware routing methods often address…

## 38. WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling

- 分数：18.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, benchmark
- 作者：Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11702) · [PDF](https://arxiv.org/pdf/2612.11702) · [HF](https://huggingface.co/papers/2612.11702)

Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are…

## 39. Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Wenzheng Chang, Taiqiang Wu, Yuqi Xu, Yongfu Zhu, Zelin Peng, Ji Zhao, Shuai Dong, Wenpu Liu, Caoyuan Ma, Xuehui Wang, Ziyue Wang, Weichu Xie, Haiyuan Wan, Ngai Wong, Tong He, Wenqi Shao, Jiaqi Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.34397) · [PDF](https://arxiv.org/pdf/2611.34397) · [HF](https://huggingface.co/papers/2611.34397)

Multi-teacher on-policy distillation (MOPD) integrates separately trained domain specialists into a single unified model. Existing methods focus on refining the distillation procedure while initializing the student from a base model or a multi-domain SFT checkpoint, which leaves capability integration largely to distillation itself. Instead, we treat the starting point as a design variable and propose Unified MOPD…

## 40. AutoformBench: A Lean Formalization Benchmark for Advanced Mathematics

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Charles Arnal, Ahmad Rammal, Niket Patel, Fabian Gloeckle, Bartosz Piotrowski, Amaury Hayat, Julia Kempe, Rémi Munos, Vivien Cabannes
- 链接：[arXiv](https://arxiv.org/abs/2611.33165) · [PDF](https://arxiv.org/pdf/2611.33165) · [HF](https://huggingface.co/papers/2611.33165)

AI systems are increasingly capable of producing machine-checked Lean proofs of advanced mathematical results. Real mathematical formalization, however, is not isolated theorem proving: it requires building the definitions and intermediate lemmas that connect a result to a formal library. Existing evaluations often provide isolated theorem statements in settings where much of this supporting theory is already…

## 41. WebVibe: Multimodal Interactive Website Generation via Reverse Synthesis and Visual Self-Distillation

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model, large language, coding, spec
- 作者：Tianxiang Jiang, Sheng Xia, Yilin Long, Kanghui Tian, Linquan Wu, Yongheng Zhang, Daixian Liu, Di Yin, Yi Wang, Yu Qiao, Qinglong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.34292) · [PDF](https://arxiv.org/pdf/2611.34292) · [HF](https://huggingface.co/papers/2611.34292)

Although multimodal large language models translate single screenshots into static HTML, generating interactive functional websites from design specifications still struggles with multi-page routing and stateful widget transitions. Examining existing training pipelines reveals two bottlenecks: (1) in forward data synthesis (X -> Y), writing the specification X before code execution leaves unimplemented or altered…

## 42. PaperAvocado: Text-to-SVG Generation for Academic Illustrations

- 分数：18.0  ·  HF 赞：0  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning, benchmark, spec
- 作者：MarkX Qian, Biao Wu, Yiran Wang, Junfeng Yan, Jin Jiang, Meng Fang, Wenhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11037) · [PDF](https://arxiv.org/pdf/2612.11037) · [HF](https://huggingface.co/papers/2612.11037)

Academic methodology diagrams are widely used to illustrate model architectures and algorithmic workflows. However, existing generation methods often rely on raster images and iterative visual refinement, limiting editability and increasing inference costs. Although autoregressive models can generate SVG code directly, predicting graphical elements in a flat coordinate space often leads to overlapping modules,…

## 43. Level of Detail Attention: Allocating Resolution Instead of Sparsity

- 分数：17.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Daniel Goldstein, Masahiro Shimose, Eugene Cheah
- 链接：[arXiv](https://arxiv.org/abs/2612.06330) · [PDF](https://arxiv.org/pdf/2612.06330) · [HF](https://huggingface.co/papers/2612.06330)

Most sparse attention methods attend to a subset of keys, ignoring the rest and thereby amplifying any mistakes while entirely removing the ignored set from softmax normalization. We introduce Level of Detail (LoD) Attention, a training-free approximation to dense softmax attention that represents less important keys and values at reduced resolution instead of discarding them. For language inference, LoD requires no…

## 44. NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

- 分数：17.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Kunlun Zhu, Hongyi Du, Junyu Lu, Zhenhailong Wang, Cheng Qian, Zhongzhu Zhou, Malavika Venu, Xiangru Tang, Xiaomin Li, Pan Lu, Shang Zhu, Jiaxuan You, James Zou, Heng Ji, Gene Robinson
- 链接：[arXiv](https://arxiv.org/abs/2612.06455) · [PDF](https://arxiv.org/pdf/2612.06455) · [HF](https://huggingface.co/papers/2612.06455)

LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective…

## 45. VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Tianyi Zhang, Jinxi Li, Jianing Chen, Yafei Yang, Dongsheng Wang, Zihui Zhang, Shenxing Wei, Bo Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.11034) · [PDF](https://arxiv.org/pdf/2612.11034) · [HF](https://huggingface.co/papers/2612.11034)

Compositional 3D scene reconstruction from a single-view image faces a fundamental dilemma: prioritizing visual alignment induces severe physical interpenetration and instability, while enforcing physical constraints in isolation distorts appearance. To resolve this, we present VibeShaping, a new framework that achieves both visual fidelity and physical plausibility through in-scene geometric shaping. Our pipeline…

## 46. WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model
- 作者：Chenting Xu, Chuang Peng, Zilin Guo, Qiang Lin, Yichen Liu, Tiankuo Yao, Mingqian Li, Zheng Ma, Zehuan Wu, Lewei Lu, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.02298) · [PDF](https://arxiv.org/pdf/2612.02298) · [HF](https://huggingface.co/papers/2612.02298)

Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported results. Furthermore, answer-only grading misses such failures in the execution process. Therefore, we address this with WebRelay, a…

## 47. ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

- 分数：17.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jaehyeok Kim, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.07983) · [PDF](https://arxiv.org/pdf/2612.07983) · [HF](https://huggingface.co/papers/2612.07983)

Single-image amodal scene reconstruction requires complete object shapes that remain faithful to the observation and compatible with their surroundings. Independently generated shapes can exhibit geometric incompatibilities that pose and scale alignment alone cannot resolve, while monocular estimates can misrepresent the relative structure of partially occluded objects. We introduce ReGIC, a training-free framework…

## 48. GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos

- 分数：17.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Angyuan Ma, Boyuan Wang, Bingyao Yu, Chaojun Ni, Fengnian Zhang, Guan Huang, Guo Li, Guosheng Zhao, Hao Huang, Haoyun Li, Jiwen Lu, Jiangnan Shao, Lingfeng Wang, Mingxuan Ma, Peng Li, Qiuping Deng, Songling Liu, Wentao Tan, Xinze Chen, Xiaojie Jin, Xiaoyu Tian, Xiaofeng Wang, Xinyu Zhou, Yifan Chang, Yanping Fu, Yiquan Gao, Yang Wang, Yun Ye, Zongyan Deng, Zihan Guan, Zhanqian Wu, Zhekai Wang, Zheng Zhu
- 链接：[arXiv](https://arxiv.org/abs/2611.40739) · [PDF](https://arxiv.org/pdf/2611.40739) · [HF](https://huggingface.co/papers/2611.40739)

Dexterous manipulation is essential for many real-world tasks, yet robots still struggle to achieve human-like agility under occlusion and complex hand-object interactions. World-action models (WAMs) offer a promising approach by jointly learning action generation and visual dynamics. However, robot demonstrations are costly and limited in diversity. Compared with gripper-based manipulation, dexterous manipulation…

## 49. Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models

- 分数：17.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Keuntae Kim, Yong Suk Choi
- 链接：[arXiv](https://arxiv.org/abs/2612.07331) · [PDF](https://arxiv.org/pdf/2612.07331) · [HF](https://huggingface.co/papers/2612.07331)

That a refused attack colours later answers is expected of a model that reads the whole conversation; what carries it forward inside the model, and whether its cost can be removed without losing its protection, is unknown. Here we trace this carry-over to a compact neural circuit in eight open-weight models. After a harmful request or jailbreak attempt is refused, the same user's later harmless requests are refused…

## 50. Projective Steering of In Situ-Identified Attention Heads Improves Directional Relation Prediction in Vision-Language Models

- 分数：17.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Patricia Stöhr, Hannah Kniesel, Timo Ropinski
- 链接：[arXiv](https://arxiv.org/abs/2611.38708) · [PDF](https://arxiv.org/pdf/2611.38708) · [HF](https://huggingface.co/papers/2611.38708)

Despite their strong general capabilities, vision-language models (VLMs) struggle to accurately predict directional relations such as left of, right of, above, below, in front of, and behind. Steering offers a lightweight way to improve model behavior at inference time without expensive weight optimization by shifting internal activations of selected model components (e.g., attention heads). Its effectiveness…

## 51. What Transfers to Action: Linking VLM Capabilities to VLA Performance

- 分数：17.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Pengyu Yan, Yichen Zhu, Kaixuan Wang, Zecong Tang, Shaojia Xing, Yechi Liu, Haoran Li, Lingyi Meng, Songkai Cheng, Tianjian Gao, Bolin Zhang, Ping Luo, Yu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.05699) · [PDF](https://arxiv.org/pdf/2612.05699) · [HF](https://huggingface.co/papers/2612.05699)

Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM…

## 52. LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, spec, retrieval
- 作者：Yi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.04831) · [PDF](https://arxiv.org/pdf/2612.04831) · [HF](https://huggingface.co/papers/2612.04831)

Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss.   We present LongMemOS, a single-executable Rust deterministic memory…

## 53. Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, spec, retrieval
- 作者：Afshin Sadeghi, Sebastian Schmidt, Sujan Sai Gannamaneni, Michael Mock
- 链接：[arXiv](https://arxiv.org/abs/2612.06456) · [PDF](https://arxiv.org/pdf/2612.06456) · [HF](https://huggingface.co/papers/2612.06456)

In claim verification, retrieval-augmented generation (RAG) reduces hallucination by supplying external context, but the retrieved evidence is combined inside the model's generation, so each fact's influence on the verdict is not represented, and a verdict is returned even when the evidence is weak or conflicting. We study whether structuring that evidence as a knowledge graph (KG) of atomic facts and explicitly…

## 54. SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, benchmark, language model, planning
- 作者：Yuxin Wang, Zhenxing Mi, Tianyuan Qu, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.09018) · [PDF](https://arxiv.org/pdf/2612.09018) · [HF](https://huggingface.co/papers/2612.09018)

As vision-language models (VLMs) become increasingly capable of using tools, VLM-based agents can solve spatial reasoning problems by invoking 3D reconstruction systems, perception models, and other tools. Most existing agents, however, interleave planning and execution within one long chain of tool calls, leaving intermediate results undeclared and unchecked and allowing early errors to propagate to the answer. We…

## 55. CoRe: Jointly Learning Contextual Representations for Understanding and Generation

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Hangke Sui, Chang Li, Yuyan Li, Mohammad Haris Baig, Daniel Ulbricht
- 链接：[arXiv](https://arxiv.org/abs/2611.31397) · [PDF](https://arxiv.org/pdf/2611.31397) · [HF](https://huggingface.co/papers/2611.31397)

We introduce CoRe, in which understanding and generation jointly shape one contextual representation for images and one for text, trained from scratch. Each representation is read for understanding, conditions the other modality, and is the space in which that modality is generated by a continuous flow from Gaussian noise. With 383M parameters trained on CC12M and no pretrained language model, text encoder, or VAE…

## 56. The Balloon Effect: Subliminal Traits Always Slip Through the Channel Left Open

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Keuntae Kim, Yong Suk Choi
- 链接：[arXiv](https://arxiv.org/abs/2611.02509) · [PDF](https://arxiv.org/pdf/2611.02509) · [HF](https://huggingface.co/papers/2611.02509)

Language models trained on the outputs of other models can acquire traits that those outputs never mention, such as a preference for an animal carried by lists of numbers. Such subliminal learning can pass on unwanted traits. The intuitive defence is to find and forbid the tokens through which a trait shows, but how a trait's trace behaves under such bans, and what of it a student learns, has not been resolved. We…

## 57. PAT: A Local Physical Agent That Teaches Its Own VLA

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, spec
- 作者：Juyi Lin, Siyuan Ma, Yu Qi, Jingwu Luo, Xiaomeng Yang, Chence Yang, Sen Fang, Geng Yuan, Yanzhi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.04896) · [PDF](https://arxiv.org/pdf/2612.04896) · [HF](https://huggingface.co/papers/2612.04896)

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overall system success. We present PAT, a local physical agent…

## 58. InterPlay: Bridging Physical Simulation and Flexible Video Generation

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, spec
- 作者：León Begiristain, Adam Kortylewski
- 链接：[arXiv](https://arxiv.org/abs/2612.05419) · [PDF](https://arxiv.org/pdf/2612.05419) · [HF](https://huggingface.co/papers/2612.05419)

Image-to-video (I2V) models generate visually convincing videos, yet the physical interactions they produce often violate basic physics. Grounding generation in a physics simulator is a promising remedy, but existing simulation-grounded pipelines are rigid: they are tailored to specific scenarios, often require privileged inputs such as forces or material parameters, and can only depict phenomena that the simulator…

## 59. Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel
- 链接：[arXiv](https://arxiv.org/abs/2612.05610) · [PDF](https://arxiv.org/pdf/2612.05610) · [HF](https://huggingface.co/papers/2612.05610)

Dense correspondence between non-rigid 3D shapes remains challenging under large changes in pose and geometry, irregular sampling, and topological noise. In this work, we show that the spatiotemporal prior of a pretrained video model can be repurposed for this task. Our key insight is that a plausible visual transition must preserve the identity of parts as one shape morphs into the other, allowing correspondence to…

## 60. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen, Uksang Yoo, Yuke Zhu, Linxi Fan, Spencer Huang, Ken Goldberg
- 链接：[arXiv](https://arxiv.org/abs/2612.06252) · [PDF](https://arxiv.org/pdf/2612.06252) · [HF](https://huggingface.co/papers/2612.06252)

Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance…

## 61. Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, Xiuying Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.04093) · [PDF](https://arxiv.org/pdf/2612.04093) · [HF](https://huggingface.co/papers/2612.04093)

Domain-specific models often make repeated prediction errors on certain inputs -- mistakes that are hard to fix when data and technical support are limited. Can large language models (LLMs) repair these models by editing their weights directly? To test this, we introduce Bench-DoReMi, a benchmark of 65 faulty models across seven domains and three modalities. By varying tool access and information disclosure, we…

## 62. Evaluating Open-Ended Decision-Making with LLM-as-Environment

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：language model, large language, spec, planning
- 作者：Caroline Choi, Neil Band, Nick Rui, Sandra Yang, Zeyneb Kaya, Ludwig Schmidt, Tengyu Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.02437) · [PDF](https://arxiv.org/pdf/2612.02437) · [HF](https://huggingface.co/papers/2612.02437)

We study how well large language models (LLMs) make long-term, open-ended decisions, from career choices to business strategy. We call these fuzzy decision problems: sequential decisions whose outcomes depend on many aspects of the situation in complex ways that cannot be specified with hard-coded rules. Evaluating such decisions requires either having an LLM actually make real-world decisions and observing their…

## 63. PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Yushan Wei, Yimeng Chen, Jen-tse Huang, Jürgen Schmidhuber
- 链接：[arXiv](https://arxiv.org/abs/2612.10880) · [PDF](https://arxiv.org/pdf/2612.10880) · [HF](https://huggingface.co/papers/2612.10880)

As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. We introduce PATHOS, which evaluates emotional narrative in long-form LLM-generated news by combining a controlled, event-matched news…

## 64. Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Suyun Lee, Minsoo Choi, Jihwan Gong, Unghui Nam, Minji Bae, Byonghyo Shim
- 链接：[arXiv](https://arxiv.org/abs/2611.36923) · [PDF](https://arxiv.org/pdf/2611.36923) · [HF](https://huggingface.co/papers/2611.36923)

Active exploration in cluttered environments is essential for reconstructing occluded 3D scenes, requiring both observation and physical interaction. Existing methods rely on belief maps that indicate where the scene is unresolved but not how each region can be resolved, estimating the gains of viewing and pushing only through costly lookahead or hand-tuned heuristics. We propose DiVE (Decomposed Visibility…

## 65. AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Jasper Burns, Batu El, Mete Erdogan, Fan Nie, Mykel J. Kochenderfer, James Zou, Aneesh Pappu
- 链接：[arXiv](https://arxiv.org/abs/2612.06945) · [PDF](https://arxiv.org/pdf/2612.06945) · [HF](https://huggingface.co/papers/2612.06945)

AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the…

## 66. StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model
- 作者：Ahmed Elshabrawy, Masao Utiyama, Alham Fikri Aji
- 链接：[arXiv](https://arxiv.org/abs/2611.40377) · [PDF](https://arxiv.org/pdf/2611.40377) · [HF](https://huggingface.co/papers/2611.40377)

Chain-of-thought (CoT) reasons one token at a time, and latent methods that skip the tokens think in a fixed number of slots, so neither can simply think longer when a problem is deeper than anything seen in training. We introduce StepJEPA, which makes one logical step the unit of latent reasoning. A single causal transformer trained with a Joint-Embedding Predictive Architecture (JEPA) objective predicts the next…

## 67. Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection

- 分数：14.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：-
- 作者：Haojin He, Hao Tan, Zichang Tan, Ajian Liu, Sergio Escalera, Jun Wan
- 链接：[arXiv](https://arxiv.org/abs/2612.05684) · [PDF](https://arxiv.org/pdf/2612.05684) · [HF](https://huggingface.co/papers/2612.05684)

AI generated video detection aims to distinguish synthetic content from real videos. Dense readout aggregates features from pretrained visual encoders into video level representations. However, processing the full token grid mixes subtle temporal cues with redundant scene content, increasing downstream costs and diluting discriminative evidence. To address these challenges, we introduce Punctum, a framework that…

## 68. What Learned KV-Cache Compensation Actually Repairs

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：long context
- 作者：Satyam Rai
- 链接：[arXiv](https://arxiv.org/abs/2612.11620) · [PDF](https://arxiv.org/pdf/2612.11620) · [HF](https://huggingface.co/papers/2612.11620)

Methods that compress the key-value (KV) cache of a pretrained Transformer keep some past tokens and discard the rest, and many add a compact compensation for the discarded tokens, such as their mean key and value. Training-free compensations help little, and the learned ones we designed help only if all compressed layers are calibrated together against the full model's predictions; fitted layer by layer, they give…

## 69. Motion-Language Alignment Without Paired Motion-Text Supervision

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model, retrieval
- 作者：Kaname Yokoyama, Norimichi Ukita
- 链接：[arXiv](https://arxiv.org/abs/2612.06960) · [PDF](https://arxiv.org/pdf/2612.06960) · [HF](https://huggingface.co/papers/2612.06960)

Learning motion--language embeddings typically requires costly paired annotations that limit scalability and generalization. We propose a method that transfers knowledge from a frozen video--language model through automatically constructed motion--video pairs, without paired motion--text annotations. Our Kinematic-to-Language Grounding (KLG) complements this transfer with supervision derived from skeletal…

## 70. BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Zheng Sun, Ge Wang, Mingkai Jia, Ziyue Zhu, Rui Zhang, Qiang He, Zhiqi Xiao, Yi Zhong, Quanxing Pan, Ye Tian, Lin Shao
- 链接：[arXiv](https://arxiv.org/abs/2612.07080) · [PDF](https://arxiv.org/pdf/2612.07080) · [HF](https://huggingface.co/papers/2612.07080)

The strongest entries on robot manipulation benchmarks spend their compute at inference, calling a large model at every step. We spend it at development time instead: coding agents write the robot controllers, and we scale per-task effort by forking parallel agent sessions. Under our protocol, Sprout-and-Graft, each task is owned by a long-running trunk session; when it stalls, fresh agents (sprouts) are forked from…

## 71. O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Qi Long, Ziyi Rong, Mei Yuan, Yizhou Zhao, Lei Wang, Yang Liu, Min Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.06478) · [PDF](https://arxiv.org/pdf/2612.06478) · [HF](https://huggingface.co/papers/2612.06478)

Existing agentic video understanding solutions lack in-depth visual grounding capability or high-speed orchestration that limit their effectiveness and efficiency. We find that object-centric analysis is critical for strongest capability, and reasoning-action-observation joint agentic training leads to unprecedentedly good performance in complex domains. We introduce O-JAT, an agentic system of a light-weight…

## 72. JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Yanxu Meng, Yibin Yan, Ya Zhang, Weidi Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.10944) · [PDF](https://arxiv.org/pdf/2612.10944) · [HF](https://huggingface.co/papers/2612.10944)

World action models (WAMs) provide temporal supervision for robot control by predicting how observations evolve in demonstrations. Existing approaches, however, commonly predict targets in a fixed visual representation space, or rely on costly sampling-based planning over visual goals rather than direct language-guided control. We introduce JAM, a Joint-Embedding Predictive Action Model for multi-view,…

## 73. The Style of Thinking: Linguistic Fingerprints of Reasoning Traces

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Alessio Miaschi, Cristiano Ciaccio, Felice Dell'Orletta, Giulia Venturi
- 链接：[arXiv](https://arxiv.org/abs/2612.07718) · [PDF](https://arxiv.org/pdf/2612.07718) · [HF](https://huggingface.co/papers/2612.07718)

Reasoning models generate extended chains of thought before producing a final answer, yet little is known about how linguistic characteristics model the style of thinking. We introduce a framework to extract the linguistic fingerprints of reasoning traces produced by seven thinking LLMs across three model families and four reasoning benchmarks, using morpho-syntactic, syntactic, and lexical features. We find that…

## 74. Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.10365) · [PDF](https://arxiv.org/pdf/2612.10365) · [HF](https://huggingface.co/papers/2612.10365)

Unified audio-video restoration faces conflicting failure modes: modern multi-degradation footage suffers blurred typography and over-warmed whites, whereas century-old archival cinema suffers chunk-boundary color flashes and speech enhancers that erase musical accompaniment. Naive unification breaks because text classifier-free guidance drifts chromatically, long bidirectional attention exhausts accelerator memory,…

## 75. ProxyCam: Extreme-View Video Reshooting with Proxy Representation

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Seonggwan Ko, Cunjian Chen, Tien-Tsin Wong
- 链接：[arXiv](https://arxiv.org/abs/2612.00794) · [PDF](https://arxiv.org/pdf/2612.00794) · [HF](https://huggingface.co/papers/2612.00794)

We propose ProxyCam, a proxy-conditioned framework for video reshooting under extreme viewpoint changes. This requires accurately inferring how scene content appears from a new viewpoint and synthesizing previously unseen regions while preserving consistency with the source video. Existing camera-conditioned methods struggle to infer target-view structure from ambiguous geometric cues, while reconstruction-based…

## 76. Out of Book: Predicting Human Chess Moves When Opening Theory Disappears

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Maria Rigaki, Sebastian Garcia
- 链接：[arXiv](https://arxiv.org/abs/2612.07598) · [PDF](https://arxiv.org/pdf/2612.07598) · [HF](https://huggingface.co/papers/2612.07598)

Models trained on millions of online chess games can predict which move a human player of a given rating will choose. Standard chess, however, rewards memorization of opening theory, making it unclear how well these models generalize beyond familiar openings. We study this question in Chess960, a variant that randomizes the starting position of the pieces behind the pawns, reducing the usefulness of memorized…

## 77. VSurf: Feed-forward Visual Surface Learning with Structured Scene States

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, spec
- 作者：Zipeng Wang, Zehao Wu, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.10398) · [PDF](https://arxiv.org/pdf/2612.10398) · [HF](https://huggingface.co/papers/2612.10398)

Recovering coherent 3D surfaces from multi-view images is a fundamental task in computer vision. Existing visual geometry transformers produce redundant and potentially inconsistent per-view pointmaps, while methods based on spatially unstructured global states struggle to preserve fine-grained geometric details. In this work, we introduce VSurf, a feed-forward framework that reconstructs coherent 3D surfaces from…

## 78. StereoViT: Stereo Vision Transformer for Robust Robot Manipulation

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Dingxi Zhang, Alexey Gavryushin, Bernt Schiele, Marc Pollefeys, Haofei Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.07985) · [PDF](https://arxiv.org/pdf/2612.07985) · [HF](https://huggingface.co/papers/2612.07985)

Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate…

## 79. One2multi Learning

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Heng Tian, Dequan Gong, Tingyi Chen, Shaobo Ma, Su Liu, Fubo Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.35696) · [PDF](https://arxiv.org/pdf/2611.35696) · [HF](https://huggingface.co/papers/2611.35696)

Training models to perform visual tasks typically requires task-specific annotations, which become increasingly costly to collect as scene complexity grows. Inspired by humans' ability to acquire visual knowledge from a few single-object examples, we introduce one2multi learning: learning from single-object images with category labels to perform multiple visual tasks in multi-object scenes. To evaluate this…

## 80. Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, memory
- 作者：Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
- 链接：[arXiv](https://arxiv.org/abs/2612.07857) · [PDF](https://arxiv.org/pdf/2612.07857) · [HF](https://huggingface.co/papers/2612.07857)

Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that…

## 81. Structuring Robotic Harnesses Through Adversarial and Collaborative Play

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hanjun Yoo, Kelvin Li, Kian Hosseinkhani, Kaito Suzuki, Youngwoon Lee, Ke Li, Trevor Darrell, Roei Herzig
- 链接：[arXiv](https://arxiv.org/abs/2611.37676) · [PDF](https://arxiv.org/pdf/2611.37676) · [HF](https://huggingface.co/papers/2611.37676)

Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves failures in new scenes or tasks undetected until deployment.…

## 82. Synthetic Triangulation Matting for Translucent Color-Key Assets

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Muting Wang, Yicheng Xu, Jiayin Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.02063) · [PDF](https://arxiv.org/pdf/2612.02063) · [HF](https://huggingface.co/papers/2612.02063)

Translucent structures such as veils, glassware, and thin fabrics cannot be uniquely separated from a single uniform screen because three RGB channels must specify both foreground color and alpha. Classical triangulation resolves this ambiguity by photographing the subject against two known backgrounds, yet pre-generated illustration assets exist on one screen and cannot be reshot. We propose Synthetic Triangulation…

## 83. Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Xinghang Li, Jiahang Cao, Jun Guo, Jingen Qu, Jiaxi Song, Hang Lai, Qiwei Li, Long Qian, Yingbo Tang, Hongyu Yan, Xiaoshen Han, Xi Chen, Knagchen Lv, Yueze Wang, Zhengshen Zhang, Nan Sun, Jiayi Chen, Futeng Liu, Mengzhen Liu, Wanli Peng, Yunhong Wang, Caoyu Xia, Diyun Xiang, Hangjun Ye, Heng Qu, Huaping Liu, Tao Kong
- 链接：[arXiv](https://arxiv.org/abs/2612.01730) · [PDF](https://arxiv.org/pdf/2612.01730) · [HF](https://huggingface.co/papers/2612.01730)

Visual diversity is essential for learning robot policies from limited demonstrations, but language-controlled editing must preserve fine details and consistency across robot cameras. We present Xiaomi-Robotics-U1, a 34B-parameter autoregressive model for embodied multi-view editing. To our knowledge, U1 is the first general embodied editor to support shape-preserving transfer, replacement, addition, removal, and…

## 84. Omni-H3-Image: Constrained Foundation Priors Usher in a New Era of All-in-One Blind Image Restoration

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.28836) · [PDF](https://arxiv.org/pdf/2611.28836) · [HF](https://huggingface.co/papers/2611.28836)

Off-the-shelf unified image models such as 33B MiniMax-H3-Image, FLUX.1-Kontext, and Qwen-Image-Edit-2511 synthesize crisp textures yet collapse to 11.33-16.74 dB PSNR across 429 degraded public restoration scenes due to spatial drift, chromatic hallucination, and semantic fabrication. We present Omni-H3-Image (Omni-H3), an approximate three-stage constrained posterior projection framework over unmodified…

## 85. Probing Pretrained Image Generators for Universal Vision Tasks

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Tiange Xiang, Kristine Lu, Ehsan Adeli, Li Fei-Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.04585) · [PDF](https://arxiv.org/pdf/2612.04585) · [HF](https://huggingface.co/papers/2612.04585)

Modern image generators are trained to follow text instructions, yet text alone struggles on vision tasks that demand exact pixel layouts and output formats. We hypothesize that such large-scale pretraining already gives these models broad visual knowledge, and that all we need is a better method to bring it out. In this research, we find that a good probing method can be as simple as modulating layer feature…

## 86. EventWorld: Forecasting Future Geometry from Events Alone

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Junhao Yan, Dachun Kai, Xiaoyan Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.03691) · [PDF](https://arxiv.org/pdf/2612.03691) · [HF](https://huggingface.co/papers/2612.03691)

Recent geometry world models accurately forecast future geometry from RGB videos. However, forecasting depends on scene motion, which RGB frames capture poorly under fast motion and extreme illumination. Event cameras instead respond directly to motion with microsecond temporal resolution and high dynamic range. In this paper, we propose EventWorld, a novel framework that exploits this property to forecast future…

## 87. Rethinking Text-First Pretraining for Audio Language Models

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Joosung Lee, Shukjae Choi, Cheonbok Park, Shinyoung Joo, Hwiyeol Jo, Soyoon Kim, Joonsuk Park, Jeonghoon Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.06721) · [PDF](https://arxiv.org/pdf/2612.06721) · [HF](https://huggingface.co/papers/2612.06721)

How should a fixed pretraining budget be allocated when extending a language model from text to audio? Large Audio Language Models (LALMs) are often built by starting from a pretrained text-only language model and then adding audio tokens through continued pretraining. This text-first strategy reuses an already capable linguistic backbone, but it also commits part of the total training budget to a text-only…

## 88. Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Jiangyong Huang, Yubin Hu, Mengya Liu, Song-Chun Zhu, Baoxiong Jia, Siyuan Huang, Nan Xue
- 链接：[arXiv](https://arxiv.org/abs/2612.07087) · [PDF](https://arxiv.org/pdf/2612.07087) · [HF](https://huggingface.co/papers/2612.07087)

World-action models (WAMs) seek to improve robot policies by generating future observations, but visual generative modeling is computationally costly and targets flow velocities along denoising trajectories rather than environmental changes relevant to robot actions. We therefore argue for directly learning visual latent dynamics (VLD), defined as feature differences across video frames in visual latent space. In…

## 89. SetCon: Setup-Conditioned IMU-Language Learning from 3D Human Motion

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Lennart Schiweck, Alaa Saleh, Cristóbal Curio
- 链接：[arXiv](https://arxiv.org/abs/2611.32548) · [PDF](https://arxiv.org/pdf/2611.32548) · [HF](https://huggingface.co/papers/2611.32548)

Aligning inertial measurement unit (IMU) signals with text enables zero-shot activity recognition across wearable devices. A worn device's signal depends on its setup, the combination of body site and mounting. Leading IMU-language models make their encoders invariant to the mounting, which also discards the device's orientation relative to the body, such as the direction of gravity that separates sitting, standing…

## 90. BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Kanchana Ranasinghe, Artemis Panagopoulou, Wenting Zhao, Shelby Heinecke, Huan Wang, Silvio Savarese, Honglu Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.07612) · [PDF](https://arxiv.org/pdf/2612.07612) · [HF](https://huggingface.co/papers/2612.07612)

Proactive streaming video assistants must repeatedly decide when to speak, while avoiding premature, repetitive, or incorrect statements. Continuous monitoring is essential, but useful responses are sparse. We present BLIP-Live-Jev, a framework that separates a dedicated Jev-style response controller from a response generation model. Formulating response decisions as an LLM-based classification task combines the…

## 91. MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha
- 链接：[arXiv](https://arxiv.org/abs/2612.10066) · [PDF](https://arxiv.org/pdf/2612.10066) · [HF](https://huggingface.co/papers/2612.10066)

Controllable video generation methods typically specify motion through references aligned to the output video, coupling articulation to the placement, scale and viewpoint of the reference. This complicates reusing a performance for different characters or composing independently sourced motions in one scene. To address this, we present MoTIF, a multi-subject video generation framework that decouples identity,…

## 92. Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Ahmet Berke Gokmen, Atakan Topcu, Fiona Ryan, Yutong Bai, Sergey Levine, Trevor Darrell
- 链接：[arXiv](https://arxiv.org/abs/2611.39249) · [PDF](https://arxiv.org/pdf/2611.39249) · [HF](https://huggingface.co/papers/2611.39249)

Generalist robot policies learn manipulation skills across many scenes, but can repeatedly produce the wrong motion when a task requires reaching a different object or destination. Often the policy can produce the needed motion but does not choose it. Steering adjusts a policy toward a desired outcome at test time, interactively or autonomously, but earlier methods act on the initial noise of the policy's sampler…

## 93. MemCWM: Memory for Revisits in Code World Models

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Duy Le Dinh Anh, Tingting Liao, Dequan Yang, Xuezhi Liang, Guangyi Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.06486) · [PDF](https://arxiv.org/pdf/2612.06486) · [HF](https://huggingface.co/papers/2612.06486)

A code world model keeps its world as code and renders it with a video model through a proxy of depth and semantic classes. Structure persists in the code, but appearance exists only in the frames the renderer generated, and the renderer sees only a few seconds of them: when the camera returns to a facade, the proxy says where it is, but not what it looked like. A code world model needs no estimated geometry to…

## 94. AOPSI: Assisted On-Policy Self-Improvement for World Action Models

- 分数：9.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick
- 链接：[arXiv](https://arxiv.org/abs/2612.07980) · [PDF](https://arxiv.org/pdf/2612.07980) · [HF](https://huggingface.co/papers/2612.07980)

Robot learning relies heavily on expert demonstrations, which are costly to collect and often limited in diversity. Consequently, World Action Models (WAMs) trained on these demonstrations suffer from action-exposure bias: during closed-loop execution, deviations of predicted actions from expert actions shift the visited state distribution away from the training data, degrading subsequent predictions and compounding…

## 95. Beyond Pixels: Grounding Video World Models with State-Centric Information

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Alyx Liao, Vaclav Volhejn, Amelie Royer
- 链接：[arXiv](https://arxiv.org/abs/2612.07837) · [PDF](https://arxiv.org/pdf/2612.07837) · [HF](https://huggingface.co/papers/2612.07837)

Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environments from video data only. Many state-of-the-art world models rely on off-the-shelf VAE encoders of text-to-video generative models, thus inheriting from their ad-hoc latent space, which is also hard to interpret or control, and is not…

## 96. TAIL: Efficient Task-Specific Fine-Tuning Data Selection via Token-Level Attention-Guided In-Context Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, spec
- 作者：Kaiyuan Tian, Linbo Qiao, Gongqingjian Jiang, Baihui Liu, Yifu Gao, Shanshan Li
- 链接：[arXiv](https://arxiv.org/abs/2612.11042) · [PDF](https://arxiv.org/pdf/2612.11042) · [HF](https://huggingface.co/papers/2612.11042)

Task-specific fine-tuning improves the practical utility of large language models, but training on the full task dataset can be computationally expensive. Data selection aims to reduce this cost while preserving downstream performance by selecting a compact training subset. However, existing methods often rely on costly procedures, whose overhead can offset or even exceed the savings from reduced fine-tuning. To…

## 97. Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Sheng Guo, Sheng He, Shuo Li, Liming Yan, Liangchi Yang, Qiuyang Zhan, Lepeng Zhao, Zhuotao Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.11046) · [PDF](https://arxiv.org/pdf/2612.11046) · [HF](https://huggingface.co/papers/2612.11046)

In this paper, we provide the principled designs for scaling the red-teaming capabilities (e.g., long-horizon system penetration and exploitation) for frontier LLMs. Genuine cyber red-teaming requires an autonomous agent to operate strictly black-box against live production systems, chain vulnerabilities across segmented networks, disregard non-productive decoy surfaces, adapt exploits to deployment-specific logic,…

## 98. SatMind: A Benchmark and Baseline for Target-Centric Satellite Video Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Luxiao Xu, Enze Zhu, Zhan Chen, Kan Wei, Peirong Zhang, Jingwen Zhang, Lei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11058) · [PDF](https://arxiv.org/pdf/2612.11058) · [HF](https://huggingface.co/papers/2612.11058)

Vision language models and video large language models can generate descriptions and answer questions for natural videos, but their performance degrades substantially when reasoning about a specified target in satellite videos. This limitation arises from two major challenges. First, target confusion occurs because satellite targets are extremely small, occupying less than 0.2% of a frame on average, and are often…

## 99. DecompilAI: Training LLM Decompilers on Behaviour, Not Tests

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reinforcement learning, evaluation, language model, large language
- 作者：Shreyas Avadhoot Gosavi
- 链接：[arXiv](https://arxiv.org/abs/2612.11061) · [PDF](https://arxiv.org/pdf/2612.11061) · [HF](https://huggingface.co/papers/2612.11061)

Large language models (LLMs) now rewrite decompiler output into readable C, and they are trained and evaluated by whether that C compiles and passes a function's shipped tests. We show that this signal is weak: on HumanEval-Decompile, 8-33% of the outputs of five open models that pass every shipped test still behave differently from the original function on other inputs. We present DecompilAI, a test-free behaviour…

## 100. RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, large language, coding, spec
- 作者：Dongzhan Zhou, Xinchi Zhou, Ming Yang, Gang Wu, Wanli Ouyang, Weinan Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11103) · [PDF](https://arxiv.org/pdf/2612.11103) · [HF](https://huggingface.co/papers/2612.11103)

Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding. Optimizing the agent harness alone cannot deliver deployable speed without dedicated low-latency serving. We therefore co-design both the…

## 101. Agentic Demand Curves: When Large Language Models Become Consumers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Manon Reusens, Sofie Goethals, Nathalie Dens, David Martens
- 链接：[arXiv](https://arxiv.org/abs/2612.11150) · [PDF](https://arxiv.org/pdf/2612.11150) · [HF](https://huggingface.co/papers/2612.11150)

As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand patterns and market outcomes. Using a pricing study of 40 products from the Twin-2k-500 dataset, we replace 2,058 human respondents with…

## 102. Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, context window, reasoning, benchmark, planning
- 作者：Yuji Wang, Jilin Yu, Xiaoyu Wang, Tianrui Zhu, Jiajun Dong, Teng Hu, Yi Liu, Dianhai Yu, Yansong Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.11154) · [PDF](https://arxiv.org/pdf/2612.11154) · [HF](https://huggingface.co/papers/2612.11154)

Existing Tool-Integrated Visual Reasoning (TIVR) systems predominantly adopt a single-agent ReAct paradigm, where reasoning history, intermediate visual observations, and tool execution traces accumulate within a shared context window. As user queries become more complicated, this increasingly cluttered context degrades planning efficiency and limits scalability on complicated visual reasoning tasks. We present…

## 103. CCDiff: Inverse Canonical Correlation Analysis for Discovering Visual Differences in Natural Language

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Neelesh Bisht, Xingjian Li, Zihan Li, Bo Jiang, Runmin Jiang, Mostofa Rafid Uddin, Yang Liu, Min Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.11169) · [PDF](https://arxiv.org/pdf/2612.11169) · [HF](https://huggingface.co/papers/2612.11169)

Set-level visual difference discovery is increasingly important for dataset auditing and for understanding model behavior under distribution shift, yet manually inspecting thousands of images is impractical. This motivates the emerging task of set difference captioning, i.e., describing concepts that are more often true for one image set than another. Different from existing approaches which heavily rely on large…

## 104. PhyRef: Referring to Interactive Objects Following Specific Physics Laws in Videos

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Zhimo Li, Zongjian Wu, Lei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11192) · [PDF](https://arxiv.org/pdf/2612.11192) · [HF](https://huggingface.co/papers/2612.11192)

Referring video object segmentation (RVOS) aims to segment objects in videos based on a referring expression. Although recent benchmarks cover referring cues ranging from appearance and motion to state changes, interaction roles, and temporal order, they pay limited attention to identify or refer objects in videos complying with specific physical effects. To address this gap, we introduce PhyRef, an RVOS benchmark…

## 105. Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak
- 链接：[arXiv](https://arxiv.org/abs/2612.11211) · [PDF](https://arxiv.org/pdf/2612.11211) · [HF](https://huggingface.co/papers/2612.11211)

Moving an application to post-quantum cryptography requires changes to its code, key formats, protocols, and deployment. Large language models can help with this work, but a successful patch leaves important questions unanswered: were all relevant assets found, were their replacements used correctly, and will the changed system still satisfy its security requirements? We survey AI-assisted cryptographic asset…

## 106. Less Is More: Generating High-Impact Essay Feedback via Ranked LLM Revisions

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Maja Stahl, Leon Biermann, Henning Wachsmuth
- 链接：[arXiv](https://arxiv.org/abs/2612.11256) · [PDF](https://arxiv.org/pdf/2612.11256) · [HF](https://huggingface.co/papers/2612.11256)

Large language models can generate individualized feedback on essays, but simple prompting often yields overwhelming, unprioritized advice that students struggle to act on, thereby limiting the feedback's impact. Acknowledging that students have limited bandwidth for extensive revisions, we propose a multi-step generation approach that produces high-impact feedback by ``reverse-engineering'' targeted essay…

## 107. Post-training LLMs could have parameter updates with power-law decayed spectra under Hadamard division

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, large language, spec
- 作者：Qiushi Huang, Yu Zhang, Yang Chen, Shuhao Chen, Haonan Hu, Yunhao Gou, Bo Wu, Tom Ko, Yuhua Qian, Lilian Tang, Qiang Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.11315) · [PDF](https://arxiv.org/pdf/2612.11315) · [HF](https://huggingface.co/papers/2612.11315)

Large language models (LLMs) have demonstrated strong performance across diverse tasks. A typical training process of LLMs includes pre-training and post-training, where full fine-tuning parameters in pre-trained LLMs during post-training incurs substantial computational costs. To reduce the costs, parameter-efficient fine-tuning methods such as low-rank adaptation represents parameter updates with low-rank…

## 108. StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Hongbo Liu, Peixian Chen, Kai Zou, Dian Zheng, Xiaozhe Li, Zican Hu, Peiyuan Zhang, Mengdan Zhang, Sihan Liu, Wei Liu, Weibo Gu, Shengjie Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.11333) · [PDF](https://arxiv.org/pdf/2612.11333) · [HF](https://huggingface.co/papers/2612.11333)

Video understanding has become a standard capability for mainstream Multimodal Large Language Models (MLLMs), improving rapidly with their iterative advancements. However, their performance in streaming video interaction has noticeably stagnated. We attribute this discrepancy to two major gaps. First, the temporal scope required by a streaming query frequently misaligns with the global context assumed in offline…

## 109. FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Beibei Zhang, Zongyi Li, Jun Lan, Zhiheng Li, Huijia Zhu, Weiqiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11339) · [PDF](https://arxiv.org/pdf/2612.11339) · [HF](https://huggingface.co/papers/2612.11339)

Fine-grained Text-rich Image Understanding (Fine-grained TIU) is challenging for multimodal large language models (MLLMs) to accurately perceive and understand textual details from their long visual contexts. However, existing benchmarks remain limited in scope and cannot comprehensively evaluate these capabilities. In this paper, we introduce FRBench, a holistic benchmark that systematically covers all 90…

## 110. cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, language model, coding, spec
- 作者：Qi He, Yiyang Fang, Minghao Liu, Guanyu Jiang, Zhennan Shen, James Kwok, Yi R. Fung
- 链接：[arXiv](https://arxiv.org/abs/2612.11346) · [PDF](https://arxiv.org/pdf/2612.11346) · [HF](https://huggingface.co/papers/2612.11346)

Causal diffusion language models (DLMs) combine the parallel decoding of diffusion with the tractability of autoregressive models. However, existing practice largely inherits its decoding order and reinforcement learning (RL) objective from bidirectional DLMs, leaving principles specific to the causal setting underexplored. We show that the confidence-based arbitrary order adopted from bidirectional DLMs is harmful,…

## 111. SWE-Fuzz: Coding Agents Are Autonomous Software Fuzzers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding, spec
- 作者：Doha Nam, Yihan Yang, Chenyuan Yang, Lingming Zhang, Yiling Lou
- 链接：[arXiv](https://arxiv.org/abs/2612.11350) · [PDF](https://arxiv.org/pdf/2612.11350) · [HF](https://huggingface.co/papers/2612.11350)

Software has become a cornerstone of modern society, making it critical to identify software bugs before they reach production systems. Fuzzing is one of the most widely adopted and powerful approaches for bug detection. While Large Language Models (LLMs) and agents have shown promising results in fuzzing, most LLM-based and agentic fuzzers still either require customized fuzzing workflows or rely on traditional…

## 112. Successful Trajectories Are Not Enough: Understanding Model-Dependent RL in Compositional Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model
- 作者：Han Song, Zhilin Wang, Xinshuai Guo, Zhiting Zhou, Zhiyang Liang, Yafu Li, Shunkai Zhang, Dolly Deng, Rongyuan Lin, Bo Li, Junjie Wu, Suncong Zheng, Songtao Lu, Yu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.11363) · [PDF](https://arxiv.org/pdf/2612.11363) · [HF](https://huggingface.co/papers/2612.11363)

Reinforcement learning with verifiable rewards (RLVR) has substantially advanced language model reasoning, yet identifying base models with greater RL potential remains challenging. Our controlled experiments on AlgeScope, an abstract-algebra benchmark with controllable compositional complexity, reveal that conventional pre-RL indicators do not consistently predict models' RL responsiveness. Despite lower initial…

## 113. Callboard: Agent-Assisted Venue Recommendation, Publication Planning and Deadline Tracking

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec, planning
- 作者：Fabian Lukassen, Christoph Weisser
- 链接：[arXiv](https://arxiv.org/abs/2612.11364) · [PDF](https://arxiv.org/pdf/2612.11364) · [HF](https://huggingface.co/papers/2612.11364)

Researchers choose publication venues, plan fallback options and track submission deadlines by hand, often before the dates of the next edition are announced. Callboard is an open-source web application that supports all three steps. Researchers describe their work, upload a draft or paste a paper link, and see the journals and conferences where similar recent papers appeared. For a specific manuscript, a project…

## 114. Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, context window, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Yuanyu Fu, Ruicheng Ma, Yuyuan Feng, Nanqing Wang, Chenyang Wang, Changrui Zhang, Haoyu Dou, Yilin Xiao, Juan Chen, Jiapu Wang, Cunquan Qu, Qi Wang, Xin Wang, Xiao Huang, Qinggang Zhang†, Yi Chang
- 链接：[arXiv](https://arxiv.org/abs/2612.11426) · [PDF](https://arxiv.org/pdf/2612.11426) · [HF](https://huggingface.co/papers/2612.11426)

Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-level capability to solve complex tasks via specialized roles, parallel exploration, and cross-verification. Effective collaboration requires…

## 115. Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, evaluation, language model, large language
- 作者：Sanghwan Kim, Kristiyan Sakalyan, Leo Schwinn, Quentin Bouniot, Zeynep Akata
- 链接：[arXiv](https://arxiv.org/abs/2612.11435) · [PDF](https://arxiv.org/pdf/2612.11435) · [HF](https://huggingface.co/papers/2612.11435)

Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. These evaluations target pretrained or instruction-tuned LLMs, whereas deployed models undergo a longer training pipeline…

## 116. CausalViT: A Native Causal Vision Encoder at Million-Token Scale

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, benchmark, coding, retrieval
- 作者：Muxi Diao, Lele Yang, Jiankang Chen, Bin Wen, Jiapeng Chen, Yulong Chen, Haonan Fan, Kaiyu Jiang, Yingxin Li, Changyi Liu, Xinwei Long, Na Nie, Yijie Nie, Jianxiong Wang, Qingliu Wu, Yu Xia, Qi Zhang, Tianke Zhang, Xuanyu Zheng, Lingzhi Zhou, Tingting Gao, Chengru Song
- 链接：[arXiv](https://arxiv.org/abs/2612.11463) · [PDF](https://arxiv.org/pdf/2612.11463) · [HF](https://huggingface.co/papers/2612.11463)

We introduce CausalViT, a native causal vision encoder that scales to millions of visual tokens under constant history memory while preserving fine-grained spatial semantics. At its core lies a 3:1 hybrid spatiotemporal backbone pairing intra-frame bidirectional interaction with strict cross-frame causality: Kimi Delta Attention (KDA) propagates long-range temporal context through a fixed-size recurrent state, while…

## 117. MiniMax-M4: Scaling Model Intelligence Under Compute Constraints

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, context window, reinforcement learning, evaluation, coding, spec
- 作者： MiniMax,  :, Alan Shen, An Chen, Aonian Li, Baichuan Zhou, Bangwei Gong, Ben Yu, Binyan Xu, Binyang Jiang, Bohan Zhang, Boji Shan, Canyu Cai, Changhao Li, Changqing Yu, Chao Han, Chenchu Zhou, Cheng Wang, Cheng Zhong, Cheng Zhu, Chenghao An, Chengjun Xiao, Chengyi Yang, Chenhao Zhang, Chenxi Wang, Chenyang Zhang, Chenyu Fang, Chi Zhang, Chi Zhou, Chuan Lin, Chunfu Zhou, Chunhao Zhang, Chunhui Du, Chunyu Zhao, Congchao Guo, Da Chen, Deming Ding, Dianjun Sun, Didi Zhu, Dingyan Zhang, Dong Chen, Dongxu Yang, Dongyu Zhang, Fanchen Meng, Fangqi Zhou, Feilong Tang, Fei Yu, Feng Ge, Gaofeng Liu, Gengcan Chen, Gengxin Li, Guancheng Li, Guangzhe Zhang, Guanle Wang, Guodong Zheng, Hai Cheng, Haichao Zhu, Haimo Zhang, Haitao Chen, Han Ding, Han Ke, Han Wu, Hanbo Song, Hang Shu, Hanglong Lv, Hao Jiang, Hao Zhang, Haohai Sun, Haojie Tang, Haonan Lu, Haotian Zhang, Haoyu Sun, Haoyu Tang, Haoyu Wang, Haoze Wu, Hezijian Xiao, Hongji Wu, Houle Yang, Huiyang Li, Jiachen Yu, Jiahao Zhao, Jiahao Zheng, Jialong Li, Jian Zhang, Jianhang Cao, Jianhui Li, Jianlong Yue, Jiaqi Huang, Jiaqi Wang, Jiarong Zhao, Jiarui Song, Jiawei Wang, Jiayao Li, Jiayi Liu, Jiayuan Song, Jiayuan Xin, Jichuan Zhang, Jie Wang, Jihao Gu, Jin Zhang, Jin Zhu, Jing Mai, Jingbo Chen, Jingkai Zhou, Jingtao Wu, Jingxian Chen, Jingxin Li, Jingxuan Hou, Jingyang Li, Jingze Zhuang, Jinkai Hu, Jinyao Guo, Jitao Liu, Jize Guo, Junjie Yan, Jun Tao, Jun Zhang, Jun Zhu, Junbin Ruan, Junhao Xu, Junjie Sheng, Junxi Qian, Kaicheng Shi, Kaixin Wang, Kang Xu, Ke Yang, Kecheng Xiao, Kewei Li, Keyu Duan, Kun Wang, Le Han, Lei Wang, Leyi Pan, Lianfei Yu, Liang Qing, Lidong Wang, Lili Tang, Lin Li, Lin Yang, Lingyu Yang, Lisheng Huang, Liyuan Zhang, Long Liao, Lu Chen, Lu Zhang, Lunbin Zeng, Mengxin Liu, Ming Li, Ming Xu, Mingliang Tao, Minlong Zhou, Mo Gu, Nan Hu, Ningxin Chen, Peilin Zhu, Peipei Sun, Peiyin Zhu, Peng Gao, Peng Lai, Peng Yu, Pengfei Jiang, Pengfei Li, Penglin Li, Pengyu Zhao, Qidi Xu, Qihua Han, Qijian Tian, Qin Wang, Qingchuan Li, Qingxin Ran, Qingyang Liu, Qingyao Li, Qingyuan Tian, Quan Chen, Quanliang Chen, Qunhong Zeng, Rong Tian, Rui Dong, Rui Gao, Ruichen Shao, Ruifeng Li, Ruilin Hu, Ruitao Leng, Ruiwen Zhou, Ruize Zhang, Rungeng Qiu, Runyu He, Runzhe Zhan, Shanqi Liu, Shaobo Wang, Shaopu Song, Shengdi Zhou, Shidong Yang, Shijie Xie, Shiqi Zhou, Shuai Liu, Shun Yao, Shuwen Li, Sichen Li, Sicheng Pan, Simin Xiong, Siqian Fu, Songlin Wu, Songquan Zhu, Taiyuan Yang, Tao He, Tao Li, Taozhu Zhou, Tian Xie, Tiancheng Qin, Tianrun Liang, Tianrun Zhang, Tianshuo Han, Tianyi Li, Tianyi Xu, Tianyu Wang, Tiehu Peng, Tong Chen, Vito Zhang, Wei Li, Wei Liu, Weiduan Sang, Weiqi Xu, Weitao Li, Weiwei Chen, Weixiang Chen, Weiyu Cheng, Weiyuan Xu, Wenhui Gu, Wenming Ding, Xi Su, Xiancai Chen, Xiang An, Xiangjun Song, Xiangxin Meng, Xiangyuan Wang, Xianzhen Luo, Xiao Deng, Xiaobo Li, Xiaodong Han, Xiaolong Li, Xiaoxu He, Xiaoyu He, Xiaoyu Tan, Xihao Song, Xincheng Wen, Xingjian Wu, Xingyi Han, Xinhao Song, Xinyu Guan, Xirui Nie, Xiule Lin, Xuan Lu, Xuan Ouyang, Xue Zhang, Xuesen Cai, Xuhang Chen, Xun Zou, Xunhao Lai, Xutong Li, Yan Gong, Yan Ying, Yan Zhang, Yang Wang, Yang Xiang, Yang Xu, Yang Zhang, Yansi Li, Yansong Feng, Yanxi Wu, Yao Yao, Ye Tang, Yichen Wang, Yicheng Chen, Yicun Yang, Yifang Qin, Yige Lou, Yiheng Cao, Yikuan Tuo, Yilun Jin, Yiwei Yin, Yiwen Huang, Yixuan Diao, Yizheng Zhu, Yonghong Duan, Yongshuo Huang, Yu Gao, Yu Wang, Yuan Li, Yuanxiang Ying, Yuanzhe Shen, Yudong Pan, Yufan Feng, Yufeng Yang, Yuhao Li, Yuhuan Liu, Yulin Hu, Yulong Ao, Yunan Huang, Yunji Li, Yuntao Wen, Yunyi Huang, Yunze Wu, Yusen Lin, Yusu Hong, Yutao Xie, Yuwen Liao, Yuxiang Tang, Yuxin Chen, Yuxin Zhang, Yuxuan Chen, Yuxuan Sun, Yuze Wenren, Zaiyuan Wu, Zehao Li, Zekun Li, Zeliang Chu, Zerui Chen, Zetao Liang, Zeyu Gu, Zezhou Wang, Zhaibin Cui, Zhaohui Wang, Zhaohui Zhong, Zhaowu Pan, Zhaoxuan Liu, Zhen Gao, Zheng Huang, Zheng Pan, Zhengbo Jiao, Zhengmao Zhu, Zhengting Wu, Zhengyuan Peng, Zhenhua Fan, Zhenjie Hong, Zhennan Shen, Zhenzhen Wang, Zhi Shi, Zhi Zhang, Zhichao Xu, Zhihang Lin, Zhihao Liang, Zhihao Luo, Zhikai Lei, Zhilin Wang, Zhishuai Zhang, Zhitao He, Zhiwang Shi, Zhiwei He, Zhixuan Li, Zhiyi Wan, Zhiyuan Liu, Zhongyuan Li, Zichen Wen, Zihang Ma, Zijia Wu, Zijian Zhou, Zijun Sun, Zishan Huang, Ziyao Ren, Zuhao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11484) · [PDF](https://arxiv.org/pdf/2612.11484) · [HF](https://huggingface.co/papers/2612.11484)

We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To continue scaling model intelligence, we maximize compute efficiency through deep model-system co-design while expanding our usable compute capacity across a broader range of accelerators. Through hardware-aware model design, we push…

## 118. AI Safety: How Would We Know? Optimization, Evidence, and Assurance

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Zachary Robertson
- 链接：[arXiv](https://arxiv.org/abs/2612.11547) · [PDF](https://arxiv.org/pdf/2612.11547) · [HF](https://huggingface.co/papers/2612.11547)

How do we know if an AI system is actually safe: not just in principle or a benchmark, but under deployment and optimization pressure? This book explores this question from the point of view of assurance: developing and assessing arguments for safety claims under explicit assumptions. This often involves composing empirical observations and analysis into valid claims. It begins with model behavior as the unit of…

## 119. LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, spec
- 作者：Frederick von Rönge
- 链接：[arXiv](https://arxiv.org/abs/2612.11563) · [PDF](https://arxiv.org/pdf/2612.11563) · [HF](https://huggingface.co/papers/2612.11563)

Standard autoregressive language models bind memory, reasoning, and speech inside a single residual stream terminated by final layer normalization. In this paper we show that hallucination is not a memory-storage defect: even with 100%-accurate associative memory, confabulation is manufactured by single-stream normalized geometry. Curbing it requires pre-readout resonance and surround gating, surgical division into…

## 120. PartBloom: Structure First, Detail Blooms

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, coding, planning
- 作者：Yuanbo Lyu, Zhiheng Li, Saining Zhang, Junhao Chen, Hao Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.11570) · [PDF](https://arxiv.org/pdf/2612.11570) · [HF](https://huggingface.co/papers/2612.11570)

Generating high-quality 3D assets with explicit part structure from a single image remains challenging. Existing part-aware generation and decomposition methods often require subsequent completion to recover hidden part geometry or exhibit limited generalization across diverse object structures. Recent advances in agentic 3D modeling enable flexible semantic decomposition and structural planning, but generating…
