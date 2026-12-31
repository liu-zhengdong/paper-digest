# 每日 AI 论文

生成时间：2026-12-31 06:22 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. When Agents Can Rewrite Model Weights

- 分数：36.0  ·  HF 赞：90  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding, spec
- 作者：Yutao Sun, Yue Xu, Mingshuai Chen, Tiancheng Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.44245) · [PDF](https://arxiv.org/pdf/2612.44245) · [HF](https://huggingface.co/papers/2612.44245)

Can an LLM agent improve a model's performance by directly editing its weights? Testing coding agents without gradients, we found improving reasoning difficult: fixing a repetition bug accounted for much of a previously reported gain on MATH-500. Agents had more success controlling reply format, repairing training faults and restructuring architectures. GPT-6.3 achieved 95.6% mean compliance across five output…

## 2. Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement

- 分数：34.0  ·  HF 赞：48  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Ziming Li, Jiatan Huang, Xiaoguang Guo, Xiao-ming Wu, Zehong Wang, Yanfang Ye, Chuxu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.43788) · [PDF](https://arxiv.org/pdf/2612.43788) · [HF](https://huggingface.co/papers/2612.43788)

Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluation noise varies widely across models and benchmarks. Even within the same setting, some candidates require far more evaluation tasks than…

## 3. HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World Services

- 分数：32.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：agent, tool-use, benchmark
- 作者：NAVER CLOUD HyperCLOVA X Team
- 链接：[arXiv](https://arxiv.org/abs/2612.43893) · [PDF](https://arxiv.org/pdf/2612.43893) · [HF](https://huggingface.co/papers/2612.43893)

We present HyperCLOVA X OMNI, a multimodal model built to work as an agent on real-world services. It takes text, images, video, and audio, replies with text and tool calls, and is built to be useful, affordable, and controllable. On K-OnlineWebArena, our internal web agent benchmark of 692 tasks on 24 live Korean sites, it completes 88.3% in a vision-based mode, within 3.9 points of the best commercial API model we…

## 4. YiMu: Direct Your Avatar in Real Time with Versatile Control

- 分数：30.0  ·  HF 赞：109  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.45409) · [PDF](https://arxiv.org/pdf/2612.45409) · [HF](https://huggingface.co/papers/2612.45409)

Interactive video generation requires models to respond to a sequence of control signals while maintaining temporal coherence. Recent advances in multimodal conditioning and real-time generation have enabled applications ranging from digital human assistants to interactive video editing and film production. We introduce YiMu, a family of models for interactive video generation. The first model in the series, YiMu…

## 5. DesignX: Coding and Generation for Recommendation-Based Visual Design

- 分数：30.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model, coding, spec, retrieval
- 作者：Bin Xia, Jian Wang, Jiehui Huang, Wenhu Zhang, Chengyao Wang, Sitong Wu, Mingkang Zhu, Meng Chu, Zhao Wang, Yitong Wang, Changsheng Lu, Wenbo Li, Bei Yu, Jiaya Jia
- 链接：[arXiv](https://arxiv.org/abs/2612.43775) · [PDF](https://arxiv.org/pdf/2612.43775) · [HF](https://huggingface.co/papers/2612.43775)

Despite recent advances in AI visual generation, professional design still faces two challenges: enabling non-experts to create professional-quality designs and converting raster images into unified, editable representations of raster images, vector graphics, and text. To address these challenges, we present DesignX, a recommendation-based visual design agent that enables both professional design creation and raster…

## 6. CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis

- 分数：27.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Yunqiao Yang, Yuhao Liu, Jiale Yuan, Rongjin Guo, Dong Liang, Yanghao Wang, Ka Chun Leung, Yiling Kuang, Hongrui Wang, Rui Liu, Hongsheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.45348) · [PDF](https://arxiv.org/pdf/2612.45348) · [HF](https://huggingface.co/papers/2612.45348)

In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introduce CodeWorld-Bench, which pairs recordings of the intended shots with editable reference programs across six task families. Each program…

## 7. HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video Diffusion Priors

- 分数：25.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zimu Zhang, Chenghong Li, Ziming Quan, Lingwei Dang, Wei Min, Yebin Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.45443) · [PDF](https://arxiv.org/pdf/2612.45443) · [HF](https://huggingface.co/papers/2612.45443)

Monocular 3D hand motion reconstruction remains challenging in hand-object interaction videos due to persistent occlusions and the resulting spatial ambiguity. We present HandCrafter, a generative multi-view framework that reconstructs 3D hand motion by synthesizing complementary viewpoints from a single monocular video. We first leverage an off-the-shelf geometry foundation model to warp the input video into novel…

## 8. Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

- 分数：24.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, large language, coding, spec
- 作者：Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng, Yeyun Gong, Jian Jiao, Yankai Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.37570) · [PDF](https://arxiv.org/pdf/2612.37570) · [HF](https://huggingface.co/papers/2612.37570)

Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts…

## 9. Omni Agents' Last Exam

- 分数：24.5  ·  HF 赞：13  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Jiahao Wang, Yize Zhang, Yukai Huang, Tong Wu, Qize Yang, Jiafu Tang, Zhongmou Ji, Jiaming Wang, An Ping, Junxian Zhang, Yinlong Zhou, Siyi Xie, Bofan Hua, Yiyan Ji, Jiangtao Wu, Yuxuan Wang, Jin Xu, Dayiheng Liu, Jiaheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.48994) · [PDF](https://arxiv.org/pdf/2612.48994) · [HF](https://huggingface.co/papers/2612.48994)

While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question answering, software tasks without joint audio-visual necessity, or isolated media edits, failing to capture the…

## 10. MemGist: Towards Autonomous Hybrid Memory for Large Language Models

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, benchmark, language model, large language, coding
- 作者：Kaining Liu, Wuqiang Zheng, Xiang Yu, Wenjie Wang, Sunhao Dai, Xinyu Lin, Siqi Wu, Yang Zhang, Fuli Feng, Xiangnan He
- 链接：[arXiv](https://arxiv.org/abs/2612.45943) · [PDF](https://arxiv.org/pdf/2612.45943) · [HF](https://huggingface.co/papers/2612.45943)

The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss…

## 11. Learning the dynamics of clinical trajectories during hospitalization

- 分数：22.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：retrieval
- 作者：The LYNIC Project Team
- 链接：[arXiv](https://arxiv.org/abs/2612.47620) · [PDF](https://arxiv.org/pdf/2612.47620) · [HF](https://huggingface.co/papers/2612.47620)

Modern healthcare generates vast amounts of heterogeneous clinical data, yet integrating these data into unified patient representations that generalize across clinical tasks remains a fundamental challenge. During hospitalization, this challenge is compounded by the high temporal density and irregular timing of diverse clinical observations and therapeutic interventions. Here we present LYNIC, a medical world model…

## 12. PixelWorld: Physically Consistent Video Generation with Pixel Programming

- 分数：21.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang, Feiyang Liu, Cheng Ye, Yixuan Ye, Yatian Pang, Siyuan Wang, Zhen Liu, Yandong Wen, Weiyang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.47147) · [PDF](https://arxiv.org/pdf/2612.47147) · [HF](https://huggingface.co/papers/2612.47147)

Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion. We observe that LLMs can write code not only to model a scene and its physical dynamics, but also…

## 13. VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout

- 分数：21.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Kuang Wang, Yunxin Li, Zhaokai Sun, Zhenyu Liu, Yitian Rong, Longteng Zhao, Taihua Chen, Xuanyu Zhang, Yunrong Ma, Shuhan Zhang, Zhengjun Yue, Baotian Hu, Min Zhang, Haizhou Li
- 链接：[arXiv](https://arxiv.org/abs/2612.46430) · [PDF](https://arxiv.org/pdf/2612.46430) · [HF](https://huggingface.co/papers/2612.46430)

Multimodal assistants are evolving toward full-duplex, omni interaction--seeing, listening, and speaking concurrently. Yet large-scale open datasets that capture the continuous alignment between ongoing speech and evolving visual scenes remain scarce. To bridge this gap, we introduce VisualFD, a scalable framework for synthesizing audio-visual full-duplex dialogue from real-world videos. We curate videos suitable…

## 14. Reelvolve: Recursively Self-Evolving Code-Video Agents

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.45391) · [PDF](https://arxiv.org/pdf/2612.45391) · [HF](https://huggingface.co/papers/2612.45391)

Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a…

## 15. Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Hao Hu, Xander Xu, Jin Hao, Jia Li
- 链接：[arXiv](https://arxiv.org/abs/2612.43785) · [PDF](https://arxiv.org/pdf/2612.43785) · [HF](https://huggingface.co/papers/2612.43785)

Evaluating large language models (LLMs) involves both response stochasticity and high repeated-sampling costs, making variance reduction under a fixed budget a practical challenge. A common approach is Neyman allocation and its variants, which assign more samples to high-variance items. However, these methods rely on initial exploratory sampling to estimate per-item variances, which is often inaccurate under tight…

## 16. Hidden in the Picture: Can Agents Secretly Communicate Through Images?

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, language model, coding, spec
- 作者：Rohit Saxena, Pasquale Minervini
- 链接：[arXiv](https://arxiv.org/abs/2612.46990) · [PDF](https://arxiv.org/pdf/2612.46990) · [HF](https://huggingface.co/papers/2612.46990)

Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural phrases or random strings of matching length in SVG drawings, either choosing their own encoding scheme (free choice) or using an encoding type we…

## 17. PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Yawen Luo, Nanxuan Zhao, Ziwen Chen, Difan Liu, Haitian Zheng, Krishna Kumar Singh, Yiran Xu, Tianfan Xue
- 链接：[arXiv](https://arxiv.org/abs/2612.47191) · [PDF](https://arxiv.org/pdf/2612.47191) · [HF](https://huggingface.co/papers/2612.47191)

Existing unified multimodal models (UMMs) struggle with fine-grained image generation and editing, such as multi-object composition and precise spatial manipulation. This limitation mainly stems from an internal capability disconnect: although the understanding tower exhibits strong visual grounding and planning, UMMs lack an effective mechanism to transfer these priors to the generation tower for precise synthesis.…

## 18. LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Zhiyi Hong, Shilin Li, Shoukun Han, Yuyang Ding, Mingqing Yuan, Juntao Li
- 链接：[arXiv](https://arxiv.org/abs/2612.46746) · [PDF](https://arxiv.org/pdf/2612.46746) · [HF](https://huggingface.co/papers/2612.46746)

In multi-turn agent training, short actions alternate with long tool outputs. Only 9--15% of positions contribute to the loss in two agent corpora, yet later predictions can depend on the entire preceding context. We show that retaining access to this context does not require updating every position at every layer. In Shared-KV Transformers, upper layers can read keys and values (KV) computed by lower layers. We…

## 19. VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model, large language, spec
- 作者：Hongcheng Gao, Zelin Zheng, Alex Zhou, Jay Zhu, Shijia Ge, Yazhe Wang, Xiping Li, Jianshu Zeng, Di Wu, Lingyu He, Sihang Wu, Xiao He
- 链接：[arXiv](https://arxiv.org/abs/2612.48731) · [PDF](https://arxiv.org/pdf/2612.48731) · [HF](https://huggingface.co/papers/2612.48731)

Current approaches to reinforcing physical understanding in multimodal large language models (MLLMs) follow two tracks: physical question answering (QA) training and agentic robot training. The former scales easily but lacks physical interaction; the latter enables physical interaction, yet couples supervision to specific embodiments, scenes, and tasks, limiting generalization and scalability. We bridge this gap…

## 20. InMem: Your VLM Already Knows What to Remember in Streaming Video

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Jingyang Chen, Chao Huang, Xianming Hu, Shaojie Zhang, Ruoceng Zhang, Jie Zhang, Kai Zhang, Pei Fu, Jian Luan
- 链接：[arXiv](https://arxiv.org/abs/2612.28931) · [PDF](https://arxiv.org/pdf/2612.28931) · [HF](https://huggingface.co/papers/2612.28931)

Streaming video understanding requires retaining visual history before future queries are known and identifying relevant evidence once they arrive. We present InMem, a framework that uses a frozen answering model's forward representations to organize history and backward prediction signals to guide evidence selection. During streaming, InMem detects event transitions in decoder hidden states and groups frames into…

## 21. Dory2.0 4B: A Looped Language Model That Teaches Itself

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：memory, benchmark, language model, coding, spec
- 作者：Faisal Ladhak, Shantanu Acharya, Adi Renduchintala, Brian Chmiel, Santiago Akle Serano, Simeng Sun, Krishna C Puvvada, Boris Ginsburg
- 链接：[arXiv](https://arxiv.org/abs/2612.47240) · [PDF](https://arxiv.org/pdf/2612.47240) · [HF](https://huggingface.co/papers/2612.47240)

We present Dory2.0, a 4B-parameter looped language model whose accuracy improves with the number of loops per token. Dory2.0 is a hybrid model that combines Gated DeltaProduct and attention layers and applies a shared recurrent block one to four times, allowing a single checkpoint to serve multiple inference compute budgets without adding parameters. Its looping mechanism includes an adaptive-delta update that…

## 22. Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model
- 作者：Peiran Wu, Yunze Liu, Jing Wang, Haonan Ge, Yuchao Gu, Jin Cao, Yunong Liu, Zhuoyang Zhang, Wenkun He, Yecheng Wu, Dantong Niu, Zhen Dong, Yuke Zhu, Linxi Fan, Song Han, Han Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.46308) · [PDF](https://arxiv.org/pdf/2612.46308) · [HF](https://huggingface.co/papers/2612.46308)

Robot-use agents place a vision-language model (VLM) inside the control loop, where long chains of thought slow each step and reinforcement learning (RL) is expensive. We introduce Robota-PD, a privileged distillation method that reduces both costs within pure RL. A student and a frozen teacher from the same VLM family start from the same state. The teacher holds a privilege, either higher reasoning effort or…

## 23. TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：context window, benchmark, spec, retrieval
- 作者：Maojun Sun, Yancheng Yuan, Binyan Jiang, Ruijian Han, Jian Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.46070) · [PDF](https://arxiv.org/pdf/2612.46070) · [HF](https://huggingface.co/papers/2612.46070)

Tabular foundation models (TFMs) enable in-context learning to rank, but their limited context windows hinder applications in large-scale search and recommendation. Per-query retrieval preserves local relevance but repeatedly encodes overlapping historical data, whereas a single shared context sacrifices query specificity. To address this trade-off, we propose TFM-Rank, which combines three components: (i) Adaptive…

## 24. One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering

- 分数：18.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yuzhuo Chen, Xinyu Wang, Huafeng Shi, Haoqin Hong, Jiahang Tu, Yucheng Wang, Shujuan Li, Zhiyuan Song, Teng Xi, Guoxin Zhang, Zehua Ma, Weiming Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.43752) · [PDF](https://arxiv.org/pdf/2612.43752) · [HF](https://huggingface.co/papers/2612.43752)

Can one recorded grasp teach a robot to pick up a bottle in many kitchens? A video generator can change the lighting yet show the bottle rising before the fingers close. ManyWorlds keeps the recorded actions as labels. We check that the edit took effect and compare visible robot and object tracks at corresponding times in the source and edited videos. In a human audit, screening reduced the estimated share of…

## 25. GeoExperts: Scaling Global Geocoding with Region-Aware LoRA Experts

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model, coding, spec, planning
- 作者：Modi Jin, Chenyu Ge, Boyuan Sun, Ming-Ming Cheng, Qibin Hou
- 链接：[arXiv](https://arxiv.org/abs/2612.41775) · [PDF](https://arxiv.org/pdf/2612.41775) · [HF](https://huggingface.co/papers/2612.41775)

Geocoding means converting addresses or natural-language location descriptions into geographic coordinates and supports applications, such as map search, route planning, and logistics. However, existing APIs are costly and impose substantial deployment overhead, while current models struggle to combine global coverage with robustness to complex inputs. To address these issues, we propose GeoExperts, an efficient…

## 26. ChangeJEPA: Learning and Planning in the Space of Changes

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：agent, planning
- 作者：Liang Yao, Fan Liu, Hongbo Lu, Xiang Gu, Yijun Shen, Chuanyi Zhang, Pai Peng
- 链接：[arXiv](https://arxiv.org/abs/2612.32781) · [PDF](https://arxiv.org/pdf/2612.32781) · [HF](https://huggingface.co/papers/2612.32781)

A world model for planning should focus its predictive capacity on the changes that determine whether an agent reaches its goal. Joint-embedding predictive architectures (JEPAs) abstract away pixel-level detail, yet predicting future embeddings can still reward a model for reproducing static scene features that do little to distinguish the outcomes of different actions. We theoretically show that, for a class of…

## 27. WorldBind: Surfel-Anchored Memory for Persistent World Generation

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory, benchmark, retrieval
- 作者：Zijie Wu, Wenbo Hu, Wangbo Yu, Kunhao Liu, Menghan Xia, Ying Shan, Xiang Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.47186) · [PDF](https://arxiv.org/pdf/2612.47186) · [HF](https://huggingface.co/papers/2612.47186)

Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations. Existing explicit 3D memories associate surfaces by noisy 3D proximity and suffer from false splits/merges and in-place overwriting, whereas retrieval-based memories lack consistent 3D surface alignment across novel views and accumulate drifted revisit observations that…

## 28. Human-Centered Reinforcement Learning

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Stephanie Milani
- 链接：[arXiv](https://arxiv.org/abs/2612.43363) · [PDF](https://arxiv.org/pdf/2612.43363) · [HF](https://huggingface.co/papers/2612.43363)

Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents through experience, but key barriers to deployment and adoption remain. First, a capable RL agent can behave in ways that violate human…

## 29. PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, coding, spec
- 作者：Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.45377) · [PDF](https://arxiv.org/pdf/2612.45377) · [HF](https://huggingface.co/papers/2612.45377)

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM)…

## 30. Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：memory, reasoning
- 作者：Xiaoyang Chen, Zefeng He, Xinyu Zhang, Yunkai Chai, Dehong Zheng, Jingyi Yang, Tong Zhu, Yafu Li, Yun Luo, Yu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.45939) · [PDF](https://arxiv.org/pdf/2612.45939) · [HF](https://huggingface.co/papers/2612.45939)

Looped Transformers repeatedly apply a shared block of layers per token, which inherently entails parameter reuse. Although recent looped LLMs report higher accuracy alongside shorter Chain-of-Thought (CoT) responses, prior studies do not isolate the effect of parameter reuse, leaving open whether parameter reuse itself yields these gains. Across six open-weight models under an identical long-CoT SFT setup, we test…

## 31. Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Seungjae Lim, Sukmin Cho, Sumin Lee, Youngjin Kwon
- 链接：[arXiv](https://arxiv.org/abs/2612.46239) · [PDF](https://arxiv.org/pdf/2612.46239) · [HF](https://huggingface.co/papers/2612.46239)

Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, and missed prefixes introduce prefill that delays co-located decoding. On Mixture-of-Experts models, the same grouping also determines…

## 32. FlashLVSM: A Constant-Time View-Synthesis Transformer

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：coding, retrieval
- 作者：Younggeun Lee, Byeonghyeon Lee, Seungtae Nam, Seungryong Lee, Jungwoo Kim, Woonho Ko, Solgil Oh, Jiaolong Yang, Eunbyung Park
- 链接：[arXiv](https://arxiv.org/abs/2612.46632) · [PDF](https://arxiv.org/pdf/2612.46632) · [HF](https://huggingface.co/papers/2612.46632)

Latent scene representations have emerged as a promising alternative for novel view synthesis, encoding multi-view observations into learned features without relying on predefined geometric primitives or rendering operations. Despite their promise, realizing them with modern neural architectures, such as transformers, often incurs substantial rendering cost. As the number and resolution of source views increase,…

## 33. Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, coding, spec
- 作者：Sneha Deshmukh
- 链接：[arXiv](https://arxiv.org/abs/2612.40754) · [PDF](https://arxiv.org/pdf/2612.40754) · [HF](https://huggingface.co/papers/2612.40754)

Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting. Advice on how to split this compute comes from cost models built for large-batch serving, where reading the model weights is shared across many requests. Kinetics, a recent scaling law of this kind, notes that its conclusions may not hold for local use, where…

## 34. TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：tool use, reasoning, evaluation, benchmark
- 作者：Chak-Wing Mak, Zewen Yang, Xiaojie Zhang, Guanyu Zhu, Yuhan Rui, Yu-Kai Wang, Yinyu Wu, Chuyao Fu, Kuangzhi Ge, Shengjie Gao, Kevin Zhang, Xiaowei Chi, Yike Guo, Sirui Han, Shanghang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.47800) · [PDF](https://arxiv.org/pdf/2612.47800) · [HF](https://huggingface.co/papers/2612.47800)

Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically grounded benchmark for contact-rich, long-horizon bimanual manipulation, in which actions alter object contacts, structural stability, and…

## 35. SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search

- 分数：17.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez
- 链接：[arXiv](https://arxiv.org/abs/2612.44936) · [PDF](https://arxiv.org/pdf/2612.44936) · [HF](https://huggingface.co/papers/2612.44936)

Test-time scaling is a promising way to improve LLM-based coding agents. However, giving a coding agent more steps or branches does not always improve its repairs. We present SWE-Xplorer, a tree-search framework that uses additional compute through repeated search iterations. Each iteration explores alternative paths, combines information from paths with the same code state, and selects the most promising paths to…

## 36. ForenEvolve: Hypothesis-Driven Program Evolution for AI-Generated Image Detection

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yifei Li, Jihang Wu, Yanran Zhang, Yu Zheng, Lei Chen, Jie Zhou, Jiwen Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.47029) · [PDF](https://arxiv.org/pdf/2612.47029) · [HF](https://huggingface.co/papers/2612.47029)

Developing an AI-generated image detector involves coupled choices: which forensic cues to extract, how to preserve them under image processing, and how to adapt pretrained features without overfitting to known generators. Because these choices interact, a revision's value becomes clear only after testing across image sources and processing conditions, so automation requires feedback that shows where a revision…

## 37. GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model, coding, spec
- 作者：Jianlei Chang, Weiyu Guo, Xiangyu Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.44628) · [PDF](https://arxiv.org/pdf/2612.44628) · [HF](https://huggingface.co/papers/2612.44628)

Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited generalization remain key challenges. Under binary terminal rewards, group relative policy optimization (GRPO) suffers from two sources of…

## 38. Instant-RUA: Less Reasoning through Skill and Program Reuse

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, coding, spec
- 作者：Kangjie Chen, Xiangyu Li, Boyi Sun, Wenxuan Zeng, Choo Sin Wai, Dake Zhong, Puyi Wang, Jinlong Wang, Dongbin Zhang, Yu Zhang, Xianming Liu, Boyang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.46283) · [PDF](https://arxiv.org/pdf/2612.46283) · [HF](https://huggingface.co/papers/2612.46283)

Robot-use agents (RUAs) reduce latency through speculative decoding or by overlapping inference with motion. Yet they may still plan the same task from scratch each time. Instant-RUA shifts the focus from faster reasoning to less reasoning. It reuses successful programs by aligning each contact independently and calls a language model when transfer or local repair fails. With a fixed library and geometric skills, it…

## 39. DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos

- 分数：16.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Shengrong Gu, Peiyan Guan, Yequan Bie, Duo Li, Quande Liu, Xi Chen, Zili Yi
- 链接：[arXiv](https://arxiv.org/abs/2612.41409) · [PDF](https://arxiv.org/pdf/2612.41409) · [HF](https://huggingface.co/papers/2612.41409)

Video character replacement swaps people in a source video for reference identities while preserving motion, lighting, bystanders, and lip sync. Existing methods typically operate on short clips of 5-10 s and struggle to scale due to costly bidirectional attention, scarce paired long-video training data, and exposure bias in autoregressive generation. To address these challenges, we present DaCapo, an end-to-end,…

## 40. PwP: Panoramas without Panoramas: Camera-Controlled 360^circ Video from Any View via Perspective-Only Adaptation

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Louison Lu, Qi Pan, Ting-Hsuan Chen, Xinyu Huang, Wenbin He, Hengyuan Zhang, Cho-Ying Wu, Yue Wang, Liu Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.46997) · [PDF](https://arxiv.org/pdf/2612.46997) · [HF](https://huggingface.co/papers/2612.46997)

Though diffusion models can generate 360^circ equirectangular projection (ERP) videos, adapting them to specific target domains, such as driving scenes, remains challenging due to the scarcity of 360^circ ERP videos in such domains, whereas calibrated perspective multi-view videos are abundant. We introduce PwP, a two-stage framework for 360^circ video generation that adapts to a target domain without complete…

## 41. MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, retrieval
- 作者：Aditya Jain, Anmol Pandey, Liang Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46914) · [PDF](https://arxiv.org/pdf/2612.46914) · [HF](https://huggingface.co/papers/2612.46914)

Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output…

## 42. OCR Without Neural Nets

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Xingsong Ye, Yanglin Huang, Pinxuan Chen, Yuanjie Chen, Zhixian Li, Jinzheng Li, Zhiheng Li, Chenyu Mu, Linnan Zhao, Haojie Zhang, Chenmin Yu, Weiyao Zhang, Yunyan Xiao, Conghan Yue, Shijie Li
- 链接：[arXiv](https://arxiv.org/abs/2612.47867) · [PDF](https://arxiv.org/pdf/2612.47867) · [HF](https://huggingface.co/papers/2612.47867)

Deep learning has transformed optical character recognition (OCR), yet much of the process by which a machine reads remains hidden inside a black box. OCR Without Neural Nets is an ambitious experiment in making the entire act of reading open to inspection. We return to classical image processing to explore how far we can take a simple visual intuition. The shapes of characters and the spaces between them provide…

## 43. GRAM: Geometric Relational Action Model for Robotic Manipulation

- 分数：15.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40603) · [PDF](https://arxiv.org/pdf/2612.40603) · [HF](https://huggingface.co/papers/2612.40603)

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we…

## 44. From Lexical Baselines to Agentic Retrieval-Augmented Generation: Structured Skill and Responsibility-Level Extraction with the SFIA Framework

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, planning, retrieval
- 作者：Ranuga Disansa, U. S. Samarasinghe, Lasith Gunawardena
- 链接：[arXiv](https://arxiv.org/abs/2609.35806) · [PDF](https://arxiv.org/pdf/2609.35806) · [HF](https://huggingface.co/papers/2609.35806)

Automated skill extraction underpins workforce planning, yet most systems represent skills as flat labels with no notion of the responsibility level at which a skill is practiced. The Skills Framework for the Information Age (SFIA) captures exactly this dimension, defining 147 professional skills across seven responsibility levels, but no automated LLM-based extraction targeting SFIA has been reported. We formalize…

## 45. MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model
- 作者：Muxin Zhou, Lechen Zhang, Dezhen Song
- 链接：[arXiv](https://arxiv.org/abs/2612.45578) · [PDF](https://arxiv.org/pdf/2612.45578) · [HF](https://huggingface.co/papers/2612.45578)

Can a robot navigate Disneyland with only a visitor map, or locate victims after an earthquake using a map from before? Maps made for people, such as visitor maps, floor plans and hand-drawn sketches, could let a robot reach a named destination without first scanning the place. A vision-language model (VLM) that calls tools can steer such a robot, but the map is never the world: it is simplified, out of scale, or…

## 46. Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, coding, retrieval
- 作者：Jiwei Fang, Zhirui Fang, Xiu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.46915) · [PDF](https://arxiv.org/pdf/2612.46915) · [HF](https://huggingface.co/papers/2612.46915)

Reasoning models spend substantial compute on long chains of thought yet freeze their input key-value cache after prefill, reading the prompt only once. Across four reasoning models, adding candidate facts cuts multi-hop accuracy by 10.4-24.0 percentage points. Controls matching length and target position recover 9.4-15.9 points of pooled accuracy, showing the drop comes from candidate count rather than length.…

## 47. Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：JiHyuk Byun, Jungmyung Wi, Geewook Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.39754) · [PDF](https://arxiv.org/pdf/2612.39754) · [HF](https://huggingface.co/papers/2612.39754)

Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks…

## 48. StreamingR2V: Towards Long and Interactive Reference-to-Video Generation

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.46912) · [PDF](https://arxiv.org/pdf/2612.46912) · [HF](https://huggingface.co/papers/2612.46912)

Reference-to-video (R2V) generation renders user-specified subjects faithfully, but only within a short clip whose reference set is fixed before generation begins. In practice, however, subjects often enter or leave partway through a shot, and users need interactive control over the cast as the video unfolds over a long horizon. We therefore extend R2V to Streaming Reference-to-Video (SR2V), which keeps the horizon…

## 49. Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Kishan Panaganti, Zixun Huang, Haitao Mi, Leowei Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.48151) · [PDF](https://arxiv.org/pdf/2612.48151) · [HF](https://huggingface.co/papers/2612.48151)

Multi-turn reasoning agents must coordinate information gathering and action execution to complete a task. Learning from their own interactions requires preserving episode-level feedback across long histories that mix policy actions with environment observations. We introduce Multi-Turn FlowBalance and Multi-Turn FlowRL for outcome-grounded self-improvement. Both methods score only policy actions against a frozen…

## 50. BlenderWorks: Can Multimodal Agents Do Real Work in Blender?

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Tianfei Ren, Minhao Jing, Haodong Li, Yiran Zhu, Zhen Fang, Bo Zhao, Xiuyang Wu, Chenxi Sun, Hai Huang, Yan Feng, Hengyi Wang, Xinge Peng, Yongxuan Lv, Ruibing Wang, Yuzhu Wang, Yao Zhang, Lin Chen, Zehui Chen, Jie Huang, Feng Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.43824) · [PDF](https://arxiv.org/pdf/2612.43824) · [HF](https://huggingface.co/papers/2612.43824)

Multimodal coding agents can already generate plausible 3D assets and scenes in Blender, but whether they can handle real production work remains unclear. A working 3D project is far more than a convincing render: favorable camera angles can hide geometric errors, non-rigid motion, or unintended edits to intact components. We introduce BlenderWorks, a benchmark grounded in real engineering practice for end-to-end 3D…

## 51. DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, planning
- 作者：Seongyun Lee, Gangwoo Kim, Çağatay Demiralp, Suvodeep Majumder, Konstantinos Kanellis, Song Feng
- 链接：[arXiv](https://arxiv.org/abs/2612.47551) · [PDF](https://arxiv.org/pdf/2612.47551) · [HF](https://huggingface.co/papers/2612.47551)

Searching for a cheaper plan can consume the budget needed to execute it. DECAF coordinates three decisions on a plan graph under one budget. It reserves funds for execution before expanding the graph, prices feasible paths, and requests repairs when progress falls sufficiently short of predictions. On five benchmarks, we compare DECAF with baselines selected under equal tuning budgets. Controllers see only public…

## 52. PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng, Jie Zhou, Yap-Peng Tan, Jiwen Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.47118) · [PDF](https://arxiv.org/pdf/2612.47118) · [HF](https://huggingface.co/papers/2612.47118)

Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the…

## 53. Omni-Flow: A Decoupled Inference Framework for Compound Multimodal Models

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, evaluation, spec
- 作者：Bin Xiao, Jingfu Dong, Changran Wang, Yitian Chen, Xiaoyu Zhao, Yuqi Peng, Jianping Lin, Yuchen Xie
- 链接：[arXiv](https://arxiv.org/abs/2606.31093) · [PDF](https://arxiv.org/pdf/2606.31093) · [HF](https://huggingface.co/papers/2606.31093)

Modern large multimodal models have evolved into rapidly iterating compound systems dynamically composing encoders, language backbones, diffusion/flow-matching modules, and codecs. Existing frameworks remain limited by fixed-stage pipelines and engine-private state-compute coupling, struggling with dynamic orchestration (e.g., inter-stage cycles) while coupling model code to orchestration glue, state movement, and…

## 54. WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, Ismini Lourentzou
- 链接：[arXiv](https://arxiv.org/abs/2612.31360) · [PDF](https://arxiv.org/pdf/2612.31360) · [HF](https://huggingface.co/papers/2612.31360)

Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera…

## 55. Discovering Efficient Formulas from Code World Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Kai Ruan, Hao Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.47064) · [PDF](https://arxiv.org/pdf/2612.47064) · [HF](https://huggingface.co/papers/2612.47064)

Frontier coding agents increasingly build interactive three-dimensional worlds, games, and procedural videos as standalone single-file HTML programs in Three.js, WebGL2, and OpenGL Shading Language (GLSL). Without external asset files or precomputed lookup textures, these world modeling codes simulate classical, quantum, and relativistic physical laws directly at runtime. Yet when closed-form expressions are unknown…

## 56. Astreon: Sensor-Agnostic Self-Supervised Learning for Multi-Band Astronomical Imaging

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Arnesh Batra, Karthik Gaur, Paras Balani, Ashutosh Ojha, Mywish Anand, Pranath Reddy, Hanna Parul, Sergei Gleyzer
- 链接：[arXiv](https://arxiv.org/abs/2612.45362) · [PDF](https://arxiv.org/pdf/2612.45362) · [HF](https://huggingface.co/papers/2612.45362)

Astronomical surveys observe the sky at different wavelengths, spatial resolutions, and depths. These differences complicate the transfer of learned representations across instruments, particularly for models that assume a fixed set of photometric bands. We introduce Astreon, a self-supervised learning framework for multi-band astronomical imaging. Astreon encodes each band independently through a shared tokenizer…

## 57. MoganOCR-TR and TurkishOCR-Bench: A Vision-Language OCR Model and a Page-Level Benchmark for Turkish Document Parsing

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Furkan Yilmaz, Habibe Aleyna Tasdemir, Muhammed Faruk Gozay
- 链接：[arXiv](https://arxiv.org/abs/2612.41708) · [PDF](https://arxiv.org/pdf/2612.41708) · [HF](https://huggingface.co/papers/2612.41708)

Open OCR models are trained mostly on English and Chinese documents, and the small ones make many errors on Turkish letters, handwriting and degraded scans. Metrics based on edit distance average these errors out. On a page of 2,000 characters, 32 wrong characters lower the score by only 1.6 points. In our data, about 41 percent of the errors on Turkish characters turn one valid word into another, which a spell…

## 58. PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Dongyoon Hwang, Dongjin Kim, Byungkun Lee, Kyungmin Lee, Dohyun Lee, Hojoon Lee, Minho Park, Jaegul Choo
- 链接：[arXiv](https://arxiv.org/abs/2612.43639) · [PDF](https://arxiv.org/pdf/2612.43639) · [HF](https://huggingface.co/papers/2612.43639)

Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment. We introduce PointmapVLA, the first VLA pretrained at scale with robot-centric pointmaps for joint 3D spatial understanding and robot control. Because pretrained VLM backbones lack a prior for interpreting pointmaps, we jointly pretrain…

## 59. WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Guanjie Chen, Runjia Qian, Zile Wang, Kai Zou, Jiaxing Li, Fan Wu, Yuhan Zhou, Boyi Jiang, Yunyi Li, Yuzhong Wu, Fan Xie, Yaokun Li, Xingyu Lai, Jihai Zhang, Zidong Wang, Ping Liu, Jingqi Tong, Yurong Mou, Zexiang Liu, Fei Kang, Mengyin An, Jiancheng He, Hua Xue, Bolun Wang, Yu Cheng, Yang Liu, Yaohui Wang, Yangguang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.48085) · [PDF](https://arxiv.org/pdf/2612.48085) · [HF](https://huggingface.co/papers/2612.48085)

Scaling generalist world action models (WAMs) has outgrown robot teleoperation alone, making public human, handheld, and robotic videos a compelling foundation. Yet weaving them faces moving head versus fixed robot cameras, unstructured narrations and articulated hands versus grippers and heterogeneous actions, and future-video latency before acting. We present WeaveWAM, a ~31B causal WAM pre-trained and mid-trained…

## 60. SLALOM: Streaming Localization And Long-term Object Mapping from Video

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Tom Fischer, Xiaojie Zhang, Lukas Rosenberger Schmid, Wolfram Burgard, Cordelia Schmid
- 链接：[arXiv](https://arxiv.org/abs/2612.42257) · [PDF](https://arxiv.org/pdf/2612.42257) · [HF](https://huggingface.co/papers/2612.42257)

Feed-forward 3D reconstruction models estimate camera motion and scene geometry from RGB video, but typically lack persistent representations of individual objects. We present SLALOM, a streaming RGB-only system for joint camera localization and persistent, metric-scale object mapping. At its core is a jointly trained multi-view transformer that predicts camera poses, amodal 3D cuboids, and semantic embeddings from…

## 61. Improving Audio Grounding in Referring Audio-Visual Segmentation via Counterfactual Audio-Text Intervention

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jun-Chuan Chiew, Ching-Chun Huang, Chien-Yi Wang, Yi-Hsuan Tsai, Wei-Chen Chiu
- 链接：[arXiv](https://arxiv.org/abs/2612.44220) · [PDF](https://arxiv.org/pdf/2612.44220) · [HF](https://huggingface.co/papers/2612.44220)

Referring Audio-Visual Segmentation (Ref-AVS) aims to segment object described by natural-language expressions in audio-visual scenes. A central challenge is audio grounding: even when expressions require acoustic evidence (e.g., the loudest sounding object), models may ignore audio by simply exploiting spurious visual-text correlations. To mitigate shortcut learning in Ref-AVS, we propose CATI, a data-centric…

## 62. TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, long context, benchmark, language model, large language
- 作者：Qiutong Chen, Tingjie Wu, Xinrui Yang, Jianing Geng, Zheli Liu, Carl Yang, Qingkai Zeng
- 链接：[arXiv](https://arxiv.org/abs/2612.48189) · [PDF](https://arxiv.org/pdf/2612.48189) · [HF](https://huggingface.co/papers/2612.48189)

Despite efforts to satisfy the information needs of large language model (LLM) agents, search itself can give rise to new needs that go unrecognized. Our analysis shows that dependencies across search steps can reveal these needs before agents actively pursue them. Many approaches rely on LLMs to infer these dependencies from interaction histories, but LLMs often struggle to integrate evidence scattered across long…

## 63. Uncertainty-Aware Risk Control for AI Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Michail Spitieris, Massimiliano Ruocco, Per Gunnar Auran
- 链接：[arXiv](https://arxiv.org/abs/2612.48205) · [PDF](https://arxiv.org/pdf/2612.48205) · [HF](https://huggingface.co/papers/2612.48205)

In multi-step AI agents, errors introduced at an early stage can propagate through subse- quent decisions and lead to an incorrect final answer, even when the remaining steps are locally correct. We introduce ucagent, a framework for controlling final-answer error in multi-step language-model agents. At each step, the controller weighs the expected reduction in final- answer error against the cost of resampling,…

## 64. VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language
- 作者：Yunfei Feng, Chunyi Li, Shengyu Guo, Rui Qing, Jianbo Zhang, Zicheng Zhang, Xiaohong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.48206) · [PDF](https://arxiv.org/pdf/2612.48206) · [HF](https://huggingface.co/papers/2612.48206)

Multimodal large language models (MLLMs) are evaluated mainly on external abilities such as perception, reasoning, and task success, while internal capacities such as sense of agency remain little examined. Yet they matter for multi-arm robots, where each arm must represent its own state and tell its own control from the others' motion. We present VisuoSelf, a controlled benchmark of embodied self-recognition…

## 65. vCRIS: Cross-Layer Residual Signals for Runtime Safety Control in Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, coding, spec
- 作者：Junfeng Zhao, Yifan Dou, Yuan Li, Lei Zheng, Jialai Wang, Chenglong Li, Charles Zhang, Wenyu Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.48215) · [PDF](https://arxiv.org/pdf/2612.48215) · [HF](https://huggingface.co/papers/2612.48215)

Runtime defenses for large language models (LLMs) typically inspect inputs before execution or outputs after decoding, leaving the prefill-to-decode boundary underused. We present vCRIS, a runtime safety control framework that uses existing target-model states at this boundary to make request-specific decisions. vCRIS derives a lightweight risk signal from model-specific cross-layer representation changes and maps…

## 66. The Broken-Window Effect: Post-Failure Safety Degradation in Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Xiaolin Li, Jianzhe Lin, Fei Wang, Anup Shakya, Linh Dinh, Kai Yu, Yu Liu, Fei Wang, Rajesh Golani
- 链接：[arXiv](https://arxiv.org/abs/2612.48235) · [PDF](https://arxiv.org/pdf/2612.48235) · [HF](https://huggingface.co/papers/2612.48235)

AI safety research on large language models (LLMs) has largely focused on eliciting, characterizing, and preventing initial safety failures. Safety after a completed unsafe response remains less studied. We profile post-failure safety degradation (PFSD), the increase in follow-up attack success after an unsafe response relative to matched safe histories. Across 166 goals on which all six models failed, PFSD is…

## 67. Automating Planning Research with AI Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec, planning
- 作者：Augusto B. Corrêa, André G. Pereira, Jendrik Seipp
- 链接：[arXiv](https://arxiv.org/abs/2612.48240) · [PDF](https://arxiv.org/pdf/2612.48240) · [HF](https://huggingface.co/papers/2612.48240)

Automated planners rely on decades of algorithmic research and engineering. So far, large language models (LLMs) have helped planning mostly by generating plans directly or writing single components inside existing planners. In this paper, we show that off-the-shelf AI agents can automate much of the research and engineering cycle, building and verifying complete planners from scratch. We present three case studies…

## 68. CodeDrive: An Agentic Code World Model for Autonomous Driving

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Zengmao Wang, Wei Gao, Shuhan Sheng, Kaicheng Zhang, Run Wang, Qian Zhang, Guoli Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.48247) · [PDF](https://arxiv.org/pdf/2612.48247) · [HF](https://huggingface.co/papers/2612.48247)

Autonomous driving simulation requires changing the camera viewpoint or scene layout within a recorded driving scenario and generating realistic videos consistent with those interventions. Existing generative world models often lack a directly editable 3D world state, making it difficult to preserve spatial relationships as the viewpoint changes. Conventional 3D simulators support precise editing, but building…

## 69. Segment-Level Reward Optimization for Temporally Grounded and Fine-Grained Video Descriptions

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, language model, large language, spec
- 作者：Awais Rauf, Ahmed Hasssan, Gabriel Weisz, Gregory Slabaugh
- 链接：[arXiv](https://arxiv.org/abs/2612.48287) · [PDF](https://arxiv.org/pdf/2612.48287) · [HF](https://huggingface.co/papers/2612.48287)

As large language models (LLMs) based agents increasingly serve as interfaces for retrieving and reasoning over multimodal information, structured video descriptions offer an efficient textual representation of video content. Existing approaches to dense video captioning primarily rely on supervised fine-tuning (SFT) with curated instruction-response data, which is costly to scale and can limit generalization by…

## 70. Teaching Video Agents When and Where to Look with Counterfactual Information Gain

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, reasoning, reinforcement learning, benchmark, retrieval
- 作者：Yijie Ding, Yuxiao Qu, Gunjan Dhanuka, Yonatan Bisk, Leena Mathur
- 链接：[arXiv](https://arxiv.org/abs/2612.48290) · [PDF](https://arxiv.org/pdf/2612.48290) · [HF](https://huggingface.co/papers/2612.48290)

Video agents that actively retrieve fine-grained visual evidence during reasoning have shown strong potential for long video understanding. However, frame retrieval can incur high context token costs, and irrelevant retrieval can introduce noise that reduces model performance. An efficient agent must decide when to look (whether to retrieve more evidence or answer directly) and where to look (which video segment to…

## 71. Compiling Omni-Modality via Unified Programmatic Representation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Yanlin Li, Hongzhan Lin, Meng Luo, Mong-Li Lee, Wynne Hsu
- 链接：[arXiv](https://arxiv.org/abs/2612.48314) · [PDF](https://arxiv.org/pdf/2612.48314) · [HF](https://huggingface.co/papers/2612.48314)

Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over into every output. However, unified models leave the two semantically misaligned, while agentic systems connect them through prompts whose…

## 72. ProCal-Omni: Zero-Eviction Calibration for Duration-Driven Modality Starvation in Audio-Visual LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding
- 作者：Zhiruo Zhou, Zelin Li, Xiwen Chen, Yinghao Wang, Kangkang Dong, Xiaojun Zhu, Houde Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.48325) · [PDF](https://arxiv.org/pdf/2612.48325) · [HF](https://huggingface.co/papers/2612.48325)

Audio-visual Omnimodal Large Language Models (Omni-LLMs) pair linear acoustic streams with capped visual frame budgets. This tokenization asymmetry reverses modality dominance across clip duration. Dense visual patches dilute sparse speech cues in short clips, whereas linear audio streams overwhelm fixed visual frames in long videos. Existing training-free methods either evict key-value (KV) states permanently, run…

## 73. Momentum Visual Margin for Mitigating Hallucinations in Diffusion Multimodal Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding, spec
- 作者：Yanyu Qian, Yue Tan, Yiming Xu, Xin Zheng, Enguang Zuo, Yixin Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.48331) · [PDF](https://arxiv.org/pdf/2612.48331) · [HF](https://huggingface.co/papers/2612.48331)

Diffusion multimodal large language models (dMLLMs) offer a promising paradigm for multimodal text generation but remain vulnerable to hallucinations. During denoising, confidence-based position selection may commit visually unsupported predictions, introducing misleading context for subsequent steps. To address this issue, we propose Momentum Visual Margin, a training-free decoding method that guides position…

## 74. MICAR-bench: Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Xingqun Li, Can Gao, Yongqing Wang, Gang Wang, Li Liu, Ze Yan, Biqing Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.48363) · [PDF](https://arxiv.org/pdf/2612.48363) · [HF](https://huggingface.co/papers/2612.48363)

In-car agents use large language models (LLMs) to interpret user requests and call services such as vehicle control and navigation. They must choose among tools with similar functions, respect safety constraints as vehicle conditions change, and use dialogue and long-term memory to fill in missing details. We introduce MICAR-bench (Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark), a benchmark of 1,000…

## 75. InterChartQA: Benchmarking Multimodal Large Language Models for Interaction-Driven Chart Analysis

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Wenjia Hua, Shiqiang Hong, Jiaping Li, Qianxi Xu, Haozhe Feng, Danqing Huang, Biao Zhu, Fan Lei, Yuxin Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.48365) · [PDF](https://arxiv.org/pdf/2612.48365) · [HF](https://huggingface.co/papers/2612.48365)

Interaction enables analysts to acquire evidence from changing chart states. Evaluating whether multimodal large language models (MLLMs) can do the same requires executable charts, exact reference answers, and control over the initial view and the interaction pathway. We introduce InterChartQA, a benchmark framework for interaction-driven chart analysis that meets these requirements by generating data, executable…

## 76. PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Zixuan Zhang, Jinxin Zuo, Jinxiang Pang, Yueming Lu, Fenghua Li
- 链接：[arXiv](https://arxiv.org/abs/2612.48374) · [PDF](https://arxiv.org/pdf/2612.48374) · [HF](https://huggingface.co/papers/2612.48374)

As large language models (LLMs) advance in contextual reasoning, publicly released unstructured texts containing sensitive information, such as clinical notes, industrial logs, and social media posts, face growing inference-time privacy risks, demanding reliable measurement of text obfuscation efficacy and residual leakage. However, existing auditing methods, including surface matching, black-box LLM judges, and…

## 77. From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization, and Efficiency

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, coding, retrieval
- 作者：Zida Liang, Shuhang Chen, Wencai Ye, Chaoyi Wang, Wenbin Luo, Wenjin Wu, Peng Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.48404) · [PDF](https://arxiv.org/pdf/2612.48404) · [HF](https://huggingface.co/papers/2612.48404)

Pretrained large language models (LLMs) offer new opportunities for industrial generative retrieval by generating semantic identifiers (SIDs) directly from user context. However, adapting them to production systems presents three challenges: acquiring domain knowledge and recommendation capabilities while preserving general-purpose abilities, effectively leveraging long textual user profiles under limited input…

## 78. Can Deliberative Thinking Replace Ground-Truth Verifiers? Compiling Verification Compute into Weights for Zero-Label Self-Evolution

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, large language, coding
- 作者：Haoyue Liu, Yiming Xu, Tengyu Ma, Xiaoying Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.48423) · [PDF](https://arxiv.org/pdf/2612.48423) · [HF](https://huggingface.co/papers/2612.48423)

Reinforcement learning with verifiable rewards (RLVR) improves reasoning in large language models, yielding strong gains on mathematics and code. However, it relies on gold answers or unit-test sandboxes; when recent label-free methods replace them with fast-mode majority voting or token confidence, they reinforce wrong pluralities and shrink Pass@N by 1.3 to 2.7 points on Qwen3-4B and Qwen3-8B. Yet we find reliable…

## 79. SphereRoute-Nano: Deploying a 63.5 MiB CPU-Native Hypersphere Router for Edge Routing and Local Wiki Retrieval

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, coding, retrieval
- 作者：Wei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.48467) · [PDF](https://arxiv.org/pdf/2612.48467) · [HF](https://huggingface.co/papers/2612.48467)

Edge agent workbenches and local-first knowledge tools must route user requests across dynamic workflow menus, guard out-of-distribution (OOD) inputs, and support hybrid document recall under tight CPU latency and memory budgets. Single-pass causal-LM routers (e.g., an 800M Q5_K_M model, 568.3 MiB) incur 2.3 s median CPU latency due to O(K) cross-encoding, while loading an unpruned 250k-token multilingual tokenizer…

## 80. Supporting Tokens First: Dirichlet Prior-Guided Decoding for Diffusion Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, coding, spec, planning
- 作者：Ruowen Qu, Ziquan Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.48493) · [PDF](https://arxiv.org/pdf/2612.48493) · [HF](https://huggingface.co/papers/2612.48493)

Unlike auto-regressive language models, diffusion language models (DLMs) iteratively refine masked sequences and can reveal multiple positions in parallel, offering the potential for faster generation. However, unresolved positions can remain conditionally dependent, making parallel decoding potentially unreliable. Explicitly modelling these dependencies through latent-variable inference is computationally…

## 81. Binary Attention: Towards Computationally Efficient Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, language model, large language
- 作者：Vibhuti Kumari
- 链接：[arXiv](https://arxiv.org/abs/2612.48556) · [PDF](https://arxiv.org/pdf/2612.48556) · [HF](https://huggingface.co/papers/2612.48556)

Self-attention is the core mechanism of the Transformer architecture, upon which most modern Large Language Models (LLMs) are built. However, standard self-attention exhibits high time and memory complexity, particularly for long input sequences. Pairwise dot-product computations between Query and Key vectors primarily determine the time complexity of standard self-attention. These computations capture the…

## 82. Can LLMs Really Reason on Large Graphs? Capabilities, Bottlenecks, and Limits

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, spec
- 作者：Rongzheng Wang, Shihao He, Yunqiao Zhang, Jiakai Li, Muquan Li, Jielei Wang, Dingyuan Rao, Shuang Liang, Ke Qin
- 链接：[arXiv](https://arxiv.org/abs/2612.48564) · [PDF](https://arxiv.org/pdf/2612.48564) · [HF](https://huggingface.co/papers/2612.48564)

Large language models (LLMs) have been demonstrated to solve many graph problems on small-scale inputs, yet accuracy drops rapidly as graphs grow. Existing LLM-based systems sidestep this barrier with external tools or multi-agent workflows, leaving open where reasoning fails inside the model. Investigating LLMs across scales and architectures, we identify two bottlenecks: (1) information access in attention and…

## 83. GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.48566) · [PDF](https://arxiv.org/pdf/2612.48566) · [HF](https://huggingface.co/papers/2612.48566)

Recovering editable materials and illumination from 3D Gaussian scenes is challenging because photometric fitting can entangle these factors, while dense material supervision incurs substantial generation costs. We propose GaIR-Agent, the first agentic framework for Gaussian inverse rendering, which couples visual reasoning with physically based optimization to adapt supervision and fitting to scene evidence. A…

## 84. MambaMolt: Low-Rank Recurrent State Truncation with Iterative SVD Update for Memory-Efficient Hybrid Mamba Inference

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, coding, spec, retrieval
- 作者：Woojin Hyun, Yongwoo Lee, Sangjin Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.48579) · [PDF](https://arxiv.org/pdf/2612.48579) · [HF](https://huggingface.co/papers/2612.48579)

Hybrid language models reduce KV cache growth through recurrent layers, yet per-request recurrent states can dominate GPU memory in large-batch serving. State quantization reduces storage but can discard small updates through repeated rounding. We observe that recurrent state energy concentrates in a few singular directions that evolve during decoding, and that singular values alone do not fully capture their…

## 85. From Mind to Action: Reinforcement Fine-Tuning based E-commerce Customer Behavior Prediction with Theory of Mind

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, spec
- 作者：Chunkit Chan, Yifan Gao, Xin Liu, Xiaoman Pan, Jianshu Chen, Weizhi Zhang, Xinyang Zhang, Binxuan Huang, Jingguo Liu, Nasser Zalmout, Xian Li, Yangqiu Song
- 链接：[arXiv](https://arxiv.org/abs/2612.48600) · [PDF](https://arxiv.org/pdf/2612.48600) · [HF](https://huggingface.co/papers/2612.48600)

Theory of Mind (ToM), the ability to infer and attribute mental states of others, is a fundamental aspect of human cognition and decision-making. In e-commerce environments, understanding customer mental states is essential for supporting diverse tasks including recommendation and sentiment analysis. However, existing approaches largely rely on task-specific architectures and shallow behavioral patterns, overlooking…

## 86. Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, long context, reinforcement learning, evaluation, language model, large language
- 作者：Zhixiang Wei, Yongxiang Hua, Yunhang Shen, Zhangquan Chen, Mingkong Tang, Haodong Lin, Zewen Ding, Zhouyang Jiang, Kai Wang, Deqiang Jiang, Yinsong Liu, Xin Li, Haoyu Cao, Zhengye Zhang, Shizhuo Hou, Cankun Guo, Jinliang Zeng, Hongze Shen, Xinghua Jiang, Shuangyin Liu, Kun Yin, Ke Li, Di Yin, Qianyu Li, Zhongpeng Cai, Bing Liu, Yunfei Wu, Xiaotian Li, Yanqiu Qu, Peng Li, Yi Zhang, Zhaoxu Zhong, Shunxing Zhong, Kaijing Chen, Huijun Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.48633) · [PDF](https://arxiv.org/pdf/2612.48633) · [HF](https://huggingface.co/papers/2612.48633)

We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, and existing efforts follow two routes: CLI-oriented agents act through shells, scripts, and command-line tools, whereas GUI-oriented agents…

## 87. Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding, planning
- 作者：Jiachen Zeng, Xiaoxiao Long
- 链接：[arXiv](https://arxiv.org/abs/2612.48653) · [PDF](https://arxiv.org/pdf/2612.48653) · [HF](https://huggingface.co/papers/2612.48653)

A solver may need a different solution for every input even when the rules for finding one stay the same. In Heuristic Learning, proposed by Jiayi Weng, a coding agent studies execution traces and encodes what it learns from feedback in the solver itself. We study this approach in motion retargeting, robot arm planning, multi-object tracking, and camera motion estimation. We introduce two extensions. Joint…

## 88. "No Errors Found": Review Verdicts Shift the Threshold at Which Large Language Models Flag Medical Errors

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, coding, spec
- 作者：Nahid Hossain, Md Faisal Kabir
- 链接：[arXiv](https://arxiv.org/abs/2612.48673) · [PDF](https://arxiv.org/pdf/2612.48673) · [HF](https://huggingface.co/papers/2612.48673)

Large language models (LLMs) are proposed as a second check for errors in clinical notes, and health systems that keep patient data on site need open-weight models. Benchmarks omit the author, signature and review status that accompany a note in deployment. In a controlled experiment, only an uninformative metadata header varied; text, task and model were fixed. Signal detection theory separated discrimination…

## 89. UniCoMark: Unbiased and Robust Multi-bit LLM Watermarking via Co-design of Error-resilient Recovery and Sampling

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Yunkai Zhao, Yanxue Jia, Binghui Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.48677) · [PDF](https://arxiv.org/pdf/2612.48677) · [HF](https://huggingface.co/papers/2612.48677)

Multi-bit watermarking for large language models (LLMs) aims to embed decodable source identifiers into generated text, but exact and robust recovery remains difficult while preserving text quality in normal and adversarial settings. We propose UniCoMark, which co-designs two tightly coupled components: an embedding-extraction process for reliable watermark message recovery and a matched sampling process for text…

## 90. AIGENT: AI Governance Enforcement via Non-Invasive Classification of Machine Learning Workloads

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, language model, large language
- 作者：Ziji Chen, Ondrej Bajgar, Timothy Fist, Maike Osborne, Noa Zilberman
- 链接：[arXiv](https://arxiv.org/abs/2612.48724) · [PDF](https://arxiv.org/pdf/2612.48724) · [HF](https://huggingface.co/papers/2612.48724)

Recent artificial intelligence regulations increasingly set legal obligations on governance-relevant properties of machine learning workloads. Determining these properties is particularly challenging in cloud and high-performance computing infrastructures, where virtual machines and containers conceal workload semantics from the host. To address this challenge, we propose AIGENT, a non-invasive, operator-side…

## 91. Two Failure Modes, Two Judges: Breaking the Plausibility Catch-22 in Context-Aware Decoding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, coding, retrieval
- 作者：Shengxi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.48742) · [PDF](https://arxiv.org/pdf/2612.48742) · [HF](https://huggingface.co/papers/2612.48742)

Context-aware decoding (CAD) steers language models toward contradicting passages by subtracting context-free logits, yet breaks down under strong parametric priors. When a large model is prior-locked onto memorized knowledge, its own probability cannot separate true overrides from noise, while self-subtraction degrades clean retrieval-augmented generation (RAG) and reasoning. We uncover a within-task role reversal…

## 92. GGUFlash: An Inference Engine for Fast, Lossless Speculative Decoding of Quantized GGUF LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, language model, large language, coding, spec
- 作者：Chi Liu, Xin Chen, Yuchuan Weng, Srinivasan Manoharan
- 链接：[arXiv](https://arxiv.org/abs/2612.48743) · [PDF](https://arxiv.org/pdf/2612.48743) · [HF](https://huggingface.co/papers/2612.48743)

Quantized GGUF checkpoints are widely used to deploy open-weight large language models (LLMs), yet single-stream autoregressive decoding remains memory-bandwidth-bound by per-token weight reads. Speculative decoding amortizes this cost across candidate blocks, but on modern hybrid architectures, parallel multi-row verification can alter floating-point reductions and corrupt in-place recurrent states upon draft…

## 93. Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, retrieval
- 作者：Konstantinos Sarantinos, Gregory Sarantinos
- 链接：[arXiv](https://arxiv.org/abs/2612.48768) · [PDF](https://arxiv.org/pdf/2612.48768) · [HF](https://huggingface.co/papers/2612.48768)

Language models keep their weights fixed after pretraining and cannot absorb new documents on their own. Continued fine-tuning and weight editing risk overwriting earlier skills and leave traces after deletion, and standard retrieval systems store readable text beside large dense indexes and external rerankers. Here we separate query routing and native reranking from payload storage to test how much performance…

## 94. LoopEdit: Breaking Reasoning Loop Attractors via Single-Token Weight Editing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, coding
- 作者：Qihong Lin, Dong Xu, Huabing Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.48787) · [PDF](https://arxiv.org/pdf/2612.48787) · [HF](https://huggingface.co/papers/2612.48787)

Reasoning models post-trained with reinforcement learning rarely loop under $T=1.0$ sampling, yet frequently collapse into verbatim periodic repetition loops under greedy ($T=0$) or low-temperature decoding. Fixed-weight probes across three model scales show that these cycles are weight-locked attractors rather than single-token slips: even when we replace the copied token at the most uncertain fork without altering…

## 95. Listen Deep, Speak Fast: Folding Looped Language Models for Full-Duplex Spoken Dialogue

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, coding, spec
- 作者：Shuxin Zhuang, Wenpeng Zhang, Changyi Ma, Runsheng Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.48807) · [PDF](https://arxiv.org/pdf/2612.48807) · [HF](https://huggingface.co/papers/2612.48807)

Full-duplex spoken dialogue models enable natural, real-time interaction but still struggle with complex reasoning tasks. Looped language models offer a promising way to deepen latent reasoning through repeated computation over shared layers. However, applying them to real-time spoken dialogue introduces substantial latency. We observe that the latency cost of additional loops is asymmetric between listening and…

## 96. FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, context window, evaluation, benchmark, spec, retrieval
- 作者：Angqing Jiang, Jianlyu Chen, Changxiong Liu, Peisheng Jin, Mengyi Hu, Jingjing Yang, Rui Tang, Junwei Lan, Longzhang Liu, Yufei Ye, Zhihao Sun, Haoyi Zhao, Ziyu He, Enhong Chen, Defu Lian
- 链接：[arXiv](https://arxiv.org/abs/2612.48820) · [PDF](https://arxiv.org/pdf/2612.48820) · [HF](https://huggingface.co/papers/2612.48820)

Scientific discovery depends on high-quality ideation targeting open knowledge gaps. Yet as literature expands, conventional search over unstructured collections narrows exploration, especially for AI research agents that must repeatedly synthesize fragmented sources within finite context windows. Here we introduce FrontierScholar, a hierarchical literature wiki that shifts agents from paper-centric retrieval to…

## 97. SkyCUA: Towards Real-Time Computer-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model
- 作者：Yuhan Guo, Pengfei Wang, Qiankun Shi, Feng Ji, Wang Qi, Yidong He, Sicong Xie, Guannan Zhang, Xin Jin, Wenjun Zeng
- 链接：[arXiv](https://arxiv.org/abs/2612.48821) · [PDF](https://arxiv.org/pdf/2612.48821) · [HF](https://huggingface.co/papers/2612.48821)

Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First, learned thinking slots and structured heads let a fast policy predict clicks in one forward pass. Second, we distill a…

## 98. InvariKV: A Fast, Bit-Reproducible Inference System for Long Reasoning Chains

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, coding, spec
- 作者：Shankai Chen, Jun Ouyang, Zixiao Jin, Xin Dong, Siyu Zhu, Haisheng Fu, Jiachun Liao, Yang He, Jie Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.48839) · [PDF](https://arxiv.org/pdf/2612.48839) · [HF](https://huggingface.co/papers/2612.48839)

Serving engines now offer reproducible inference: a request and seed give the same output at any load. It matters most on long reasoning chains, where load alone moves a 4B model's AIME score in vLLM between 38 and 47 of 60, but it costs speed: there vLLM's and SGLang's reproducible modes hold only if concurrency is capped to avoid preemption, and are then 8-10x slower than vLLM's fastest mode. Compressed KV caches,…

## 99. A Collaborative Platform for AI-Based Tourism Intelligence

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者：Luca Pulina, Maria Veronica Camerada
- 链接：[arXiv](https://arxiv.org/abs/2612.48867) · [PDF](https://arxiv.org/pdf/2612.48867) · [HF](https://huggingface.co/papers/2612.48867)

In this paper we present Review-based Understanding & Mining of Online Reputation (RUMOR), a collaborative platform for tourism intelligence based on generative and symbolic artificial intelligence (AI). We use generative language models to extract from online reviews information about the aspects of tourism experiences, the polarity of visitors' evaluations, and the emotions they express. A common information model…

## 100. PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Tangtangfang Fang
- 链接：[arXiv](https://arxiv.org/abs/2612.48894) · [PDF](https://arxiv.org/pdf/2612.48894) · [HF](https://huggingface.co/papers/2612.48894)

Structured reconstruction of born-digital scientific documents requires semantic judgment over reading order, tables, equations, and citations, even though most target content already resides in the source. Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup. We study a model-agnostic…

## 101. Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk
- 链接：[arXiv](https://arxiv.org/abs/2612.48956) · [PDF](https://arxiv.org/pdf/2612.48956) · [HF](https://huggingface.co/papers/2612.48956)

Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent. The data originate from a synthetic crafting world, designed for this purpose, in which every move and every action is a single token and any episode can be…

## 102. Letting LLMs' Own Predictions Guide Context Compression through Attention Write Projections

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：context window, language model, large language, coding, spec
- 作者：Yong Zhang, Zhuochun Li, Kainan Liu, Zhigen Li, Ning Cheng, Yun Zhu, Yanmeng Wang, Shaojun Wang, Jing Xiao
- 链接：[arXiv](https://arxiv.org/abs/2612.48986) · [PDF](https://arxiv.org/pdf/2612.48986) · [HF](https://huggingface.co/papers/2612.48986)

Context compression shortens the inputs of large language models (LLMs) while preserving task-relevant information. Attention weights indicate where a model attends but reveal little about what it writes into the residual stream or how these writes relate to its prediction. Among sentences with similarly strong attention writes, we find that those more aligned with the model's prediction are more likely to contain…

## 103. LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Weijun Zeng, Jiani Li
- 链接：[arXiv](https://arxiv.org/abs/2612.48987) · [PDF](https://arxiv.org/pdf/2612.48987) · [HF](https://huggingface.co/papers/2612.48987)

Agents increasingly handle end-to-end engineering tasks across model development, from data preparation and environment setup to training and evaluation. What agents can learn from execution feedback depends on what we can verify. Existing verifiable data pipelines couple an environment, task generator, and grader to one capability or benchmark, limiting reuse, while mining only historical records narrows the tasks…

## 104. StreamSearch:What to Search and When to Answer in Streaming Video

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec, retrieval
- 作者：Fang Liu, Huankang Guan, Peiwen Sun, Ke Xu, Yang Bo, Dunyuan Xu, Xintong Guo, Shuhan LI, Zhenqi He, Yuhao LIU, Jinpeng Chen, Gerhard Hancke, Rui Liu, Rynson Lau
- 链接：[arXiv](https://arxiv.org/abs/2612.49018) · [PDF](https://arxiv.org/pdf/2612.49018) · [HF](https://huggingface.co/papers/2612.49018)

From mobile camera assistance to wearable companions, users interacting over live audiovisual streams often ask about in-stream entities while seeking open-world facts absent from the video itself. Because the visual or spoken cue identifying the target may lie in past history, appear at query time, or emerge only in future frames, an assistant must jointly decide what to search and when to answer. Yet existing…

## 105. Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, coding, spec
- 作者：Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.49042) · [PDF](https://arxiv.org/pdf/2612.49042) · [HF](https://huggingface.co/papers/2612.49042)

AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat…

## 106. Video-as-Code: Compressing Videos into Executable Scene Programs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding
- 作者：Yiyan Wang, Ziyue Zeng, Runwu Shi, Tetsuo Shibuya
- 链接：[arXiv](https://arxiv.org/abs/2612.49045) · [PDF](https://arxiv.org/pdf/2612.49045) · [HF](https://huggingface.co/papers/2612.49045)

Computer graphics can render an entire video from a compact description of a moving scene. Recent advances in large language models (LLMs) enable coding agents to interpret visual scenes and generate code to recreate them. What if we used code to compress video? We present Video-as-Code (VaC), in which a coding agent first writes a program to reconstruct the scene in 3D and then compresses the program and its data…

## 107. Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark, coding, spec
- 作者：Chuyu Ma, Shangzhe Ning, Weiyu Ma, Zikang Li, Xinyu Cui, Jian Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.49047) · [PDF](https://arxiv.org/pdf/2612.49047) · [HF](https://huggingface.co/papers/2612.49047)

Deep reinforcement learning produces strong game players that are hard to audit or repair, while hand-written rules are inspectable yet bounded by manual authoring complexity. We study Return to the Rules as an offline decision-optimization paradigm in program space: building on pretrained priors, a coding agent writes, tests, and evolves a standalone rule policy through local practice and log inspection, then…

## 108. Executable Financial Reasoning in the FinReason Cup: Program Induction and Rule-Based Audit Verification

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model
- 作者：Aditi Patodiya
- 链接：[arXiv](https://arxiv.org/abs/2612.49058) · [PDF](https://arxiv.org/pdf/2612.49058) · [HF](https://huggingface.co/papers/2612.49058)

Template-generated reasoning benchmarks can state in each question the calculation it expects. We present an executable-reasoning pipeline for such benchmarks that calls no language model at prediction time. It identifies each question's template from its number-masked text, induces an exact-arithmetic program from the released solved instances, ships only components that reproduce every released gold value, and…

## 109. CD-Spec: Lossless Cross-Block Self-Speculative Decoding for Continuous Diffusion Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, coding, spec
- 作者：Keyi Li, Ziao Xiao, Yufei Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.49068) · [PDF](https://arxiv.org/pdf/2612.49068) · [HF](https://huggingface.co/papers/2612.49068)

Continuous diffusion and flow language models (CDLMs) achieve strong reasoning, coding, and instruction-following performance through iterative bidirectional refinement. However, in blockwise generation, waiting for each block to finish all $T$ refinement steps before starting the next limits decoding speed, while shortcuts that skip steps or alter the sampler can compromise generation quality. We find that a…

## 110. Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, language model, large language, coding, spec
- 作者：Anikait Singh, Chelsea Finn, Aviral Kumar, Rémi Munos
- 链接：[arXiv](https://arxiv.org/abs/2612.49083) · [PDF](https://arxiv.org/pdf/2612.49083) · [HF](https://huggingface.co/papers/2612.49083)

Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such as math and coding, but these gains rely on a verification-generation (VG) gap: checking a solution is easier than producing one. In…

## 111. GraphSim: A Library for GNN-based Rigid-Body Physics Prediction

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Zongyao Yi, Joachim Hertzberg, Martin Atzmueller
- 链接：[arXiv](https://arxiv.org/abs/2612.49119) · [PDF](https://arxiv.org/pdf/2612.49119) · [HF](https://huggingface.co/papers/2612.49119)

Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as separate codebases, if publicly available at all, which makes them hard to compare and benchmark. We present GraphSim, a PyTorch library in…

## 112. Density of positive metric entropy in convex billiards

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Ren Asagiri, Bo Chen, Yixiong Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.45986) · [PDF](https://arxiv.org/pdf/2612.45986) · [HF](https://huggingface.co/papers/2612.45986)

We prove that every smooth convex planar billiard admits arbitrarily small C^infty perturbations with positive metric entropy for Liouville measure. A single perturbation produces disjoint invariant open sets of positive entropy accumulating at grazing and, for tables of positive curvature, may be confined to any prescribed open arc. Real analytic tables with positive metric entropy are also C^infty dense. We use…

## 113. Prune in Token Space, Recover in Logit Space: Residual Visual Compression for Efficient Diffusion VLMs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, coding
- 作者：Xiang Xia, Donglai Li, Cheng Yan, Wuyang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.48193) · [PDF](https://arxiv.org/pdf/2612.48193) · [HF](https://huggingface.co/papers/2612.48193)

Diffusion vision-language models (dVLMs) repeatedly process numerous visual tokens during denoising, incurring substantial inference cost. Visual token compression reduces this cost, but aggressive pruning can discard fine details and merging can blur spatial distinctions. In parallel masked diffusion, one full-resolution step predicts logits for all answer positions simultaneously. Exploiting this property, we keep…

## 114. What Heuristic Learning Leaves Behind

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, coding, planning
- 作者：Shuaizhi Cheng, Huawei Zhang, Jiayi Du, Siyuan Li
- 链接：[arXiv](https://arxiv.org/abs/2612.48218) · [PDF](https://arxiv.org/pdf/2612.48218) · [HF](https://huggingface.co/papers/2612.48218)

A rule can be cheap to execute and costly to discover. Coding agents can now run a program, investigate its failures and revise its rules in light of what they find. We study what this process of heuristic learning leaves behind. A long investigation can end in a simple reflex. It can also give a program a new way to tell situations apart, detect a mistake or learn from its next attempt. Across experiments in…

## 115. ChemScientistBench: can AI agents work as computational chemists?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Fangyuan Li, Hongyi Chen, Lingli Ge, Zhiyan Zhong, Dong Li, Jiaxin Li, Jianxing Liu, Biqing Qi, Yuqiang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.48285) · [PDF](https://arxiv.org/pdf/2612.48285) · [HF](https://huggingface.co/papers/2612.48285)

Artificial intelligence is moving from performing individual research tasks towards autonomous research. When scientists pose a question without specifying a research plan, to what extent can agents investigate it indepen?dently and draw reliable conclusions? Task success rates alone are insufficient to assess two key judgements in autonomous research, namely what evidence is needed to test a hypothesis and which…

## 116. Learning from Failures: Verified Edit Distillation for Diffusion Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Sungho Bae, Hyunwoo Park
- 链接：[arXiv](https://arxiv.org/abs/2612.48324) · [PDF](https://arxiv.org/pdf/2612.48324) · [HF](https://huggingface.co/papers/2612.48324)

Post-training of diffusion language models usually trains the model to reconstruct a complete correct response. Learning from a correction of the model's own failed output is harder, because the correction usually differs from the failure in length. Standard masked SFT supervises tokens at fixed positions, so it must treat the correction as a whole new response and cannot express which tokens to keep and which to…

## 117. FlowMentor: A Generative Critic for RL and On-Policy Distillation in Text-to-Image Generation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, spec
- 作者：Zeeshan Khan, Xin Yu, Shizhe Chen, Cordelia Schmid
- 链接：[arXiv](https://arxiv.org/abs/2612.48368) · [PDF](https://arxiv.org/pdf/2612.48368) · [HF](https://huggingface.co/papers/2612.48368)

Online reinforcement learning (RL) has proven effective for improving text-to-image (T2I) generation. However, most methods rely on external rewards that evaluate only the final image, providing no direct assessment of intermediate denoising states. Moreover, optimizing a single sparse reward can compromise other aspects of generation quality. Prior methods mitigate this through additional reward models or…

## 118. DS-TFCNet: style-invariant temporal reasoning under domain shift

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Jose E. Lorenzo, Juan F. Quintero, Pedro R. Felix, Enrique D. Gallardo
- 链接：[arXiv](https://arxiv.org/abs/2612.48380) · [PDF](https://arxiv.org/pdf/2612.48380) · [HF](https://huggingface.co/papers/2612.48380)

Video temporal reasoning models are commonly evaluated on static-unbiased benchmarks such as CATER and Diving48, where background and object cues are controlled within each dataset. However, controlling static bias inside a single visual domain does not guarantee robustness to appearance and style distribution shifts at test time. In this paper, we investigate the generalization and robustness of Temporal Fully…

## 119. Same Transcript, Different Feedback: How Audio Language Models Correct Learners' Spoken French

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model
- 作者：Yanzhang Wang, Junchi Yao, Yi Xu, Lijie Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.48413) · [PDF](https://arxiv.org/pdf/2612.48413) · [HF](https://huggingface.co/papers/2612.48413)

Audio language models (ALMs) increasingly support language tutoring, yet they can give conflicting feedback even when they faithfully transcribe the same learner error. We introduce ParleFix, a spoken French benchmark comprising 476 learner recordings and 1,100 synthetic recordings across six error categories. Evaluating seven ALMs across two interaction formats, we uncover a discrepancy between conventional…

## 120. Rescue, Don't Spoil: Expected Gain Ranking for Single-Check Routing to the Cloud

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Qian Zha, Jiaxing Zhao, Hanwen Wang, Yuzhen Lei, Shuangxue Liu, Shaoteng Liu, Hongbin Xie, Xuan Song
- 链接：[arXiv](https://arxiv.org/abs/2612.48412) · [PDF](https://arxiv.org/pdf/2612.48412) · [HF](https://huggingface.co/papers/2612.48412)

Under a limited cloud budget, language model cascades must decide which local answers are worth escalating. Repeated verification provides finer-grained confidence estimates at the cost of additional inference. Yet a single self-check leaves many queries indistinguishable, even when escalation would correct some answers and spoil others. In a preliminary study with a 50% cloud budget, 61.74% of queries tie at the…
