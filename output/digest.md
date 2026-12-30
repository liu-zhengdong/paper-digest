# 每日 AI 论文

生成时间：2026-12-30 06:28 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex

- 分数：36.0  ·  HF 赞：72  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Haoxing Chen, Kun Chen, Xueyi Chen, Zhiyu Cui, Jinjie Gu, Zhangxuan Gu, Yuge Huang, Yilei Jiang, Zhenzhong Lan, Hao Li, Jianguo Li, Yuke Li, Huabin Liu, Haoxuan Liu, Kaiyang Liu, Jian Liu, Lin Liu, Zihang Liu, Yuxuan Lou, Yuxin Ma, Guobin Ma, Xiusong Sun, Renhe Sun, Ye Tao, Qi Wang, Huanyu Wang, Weiqiang Wang, Lingxiao Wei, Jincenzi Wu, Rumeng Wu, Yipeng Xing, Chenyi Yan, Kai Yang, Yingtao Zhang, Zhihui Zhang, Yuan Zhou, Liwang Zhu, Pengcheng Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.44721) · [PDF](https://arxiv.org/pdf/2612.44721) · [HF](https://huggingface.co/papers/2612.44721)

We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B active), and an expressive streaming audio decoder (Talker). Designed for real-time interaction, it aligns perception, generation, and delegation along a unified causal timeline to handle pauses, backchannels, and interruptions. For advanced…

## 2. GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction

- 分数：36.0  ·  HF 赞：55  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, spec, planning
- 作者：Dianyi Wang, Leheyi De, Shu Yao, Wenhan Wang, Wenhao Fan, Xiangzhao Hao, Xiaotian Yang, Zhiyue Zhao, Zhongyao Wang, Zongbao Zhang, Bo Peng, Chaofan Ma, Gengxiong Zhuang, Ji Zhao, Junshu Pan, Qian Yu, Xianghao Yu, Xuehai Bai, Yan Hu, Yuanyang Yin, Yuhan Zhang, Ziyang Chu, Zongyang Qiu, Huipeng Deng, Bin Fu, Qiaosheng Zhang, Kaipeng Zhang, Tong Wu, Yu Qiao
- 链接：[arXiv](https://arxiv.org/abs/2612.45408) · [PDF](https://arxiv.org/pdf/2612.45408) · [HF](https://huggingface.co/papers/2612.45408)

Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across interactions. Bridging this gap between intelligent planning and continuous generation remains a central challenge, as conventional generative models are primarily designed for offline synthesis. To address this challenge, we present…

## 3. When Agents Can Rewrite Model Weights

- 分数：36.0  ·  HF 赞：45  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding, spec
- 作者：Yutao Sun, Yue Xu, Mingshuai Chen, Tiancheng Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.44245) · [PDF](https://arxiv.org/pdf/2612.44245) · [HF](https://huggingface.co/papers/2612.44245)

Can an LLM agent improve a model's performance by directly editing its weights? Testing coding agents without gradients, we found improving reasoning difficult: fixing a repetition bug accounted for much of a previously reported gain on MATH-500. Agents had more success controlling reply format, repairing training faults and restructuring architectures. GPT-6.3 achieved 95.6% mean compliance across five output…

## 4. YiMu: Direct Your Avatar in Real Time with Versatile Control

- 分数：30.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yanghao Wang, Hongrui Wang, Dong Liang, Yiling Kuang, Bowen Dong, Rongjin Guo, Leung Ka Chun, Yunqiao Yang, Jiale Yuan, Huankang Guan, Yuyang He, Xinyu Fu, Yang Bo, Tianyu Huang, Kien T. Pham, Chenyang Lei, Suiyun Zhang, Yuhao Liu, Rui Liu, Long Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.45409) · [PDF](https://arxiv.org/pdf/2612.45409) · [HF](https://huggingface.co/papers/2612.45409)

Interactive video generation requires models to respond to a sequence of control signals while maintaining temporal coherence. Recent advances in multimodal conditioning and real-time generation have enabled applications ranging from digital human assistants to interactive video editing and film production. We introduce YiMu, a family of models for interactive video generation. The first model in the series, YiMu…

## 5. Real-Time Computer Use Agents with Asymmetric Self-Play

- 分数：27.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, coding, spec, planning
- 作者：Rongjie Huang, Ao Qu, Kaichen Zhou, Paul Pu Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.41976) · [PDF](https://arxiv.org/pdf/2612.41976) · [HF](https://huggingface.co/papers/2612.41976)

Computer-use agents (CUAs) increasingly solve complex tasks, but inference latency limits their use in interactive and real-time environments, which keeps changing while the agent reasons. Smaller models act faster but struggle with planning and error recovery, and pairing them with stronger models usually relies on slow, blocking orchestration. We introduce SpeedCUA, an asymmetric executor-supervisor agent designed…

## 6. Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation

- 分数：26.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, Hung-Kai Chung, Sheng-Yu Huang, Chi-Pin Huang, Yu-Chiang Frank Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.45387) · [PDF](https://arxiv.org/pdf/2612.45387) · [HF](https://huggingface.co/papers/2612.45387)

Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a…

## 7. Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement

- 分数：26.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Ziming Li, Jiatan Huang, Xiaoguang Guo, Xiao-ming Wu, Zehong Wang, Yanfang Ye, Chuxu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.43788) · [PDF](https://arxiv.org/pdf/2612.43788) · [HF](https://huggingface.co/papers/2612.43788)

Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluation noise varies widely across models and benchmarks. Even within the same setting, some candidates require far more evaluation tasks than…

## 8. FileMem: Remembering Personal Files at the Right Level of Detail

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：memory, spec, retrieval
- 作者：Hoang-Nhat Nguyen, Nguyen Bao Anh, Chen Change Loy
- 链接：[arXiv](https://arxiv.org/abs/2612.42665) · [PDF](https://arxiv.org/pdf/2612.42665) · [HF](https://huggingface.co/papers/2612.42665)

Personal file assistants must find and interpret evidence across documents, images, audio, and video. Reusable representations can reduce repeated processing, but a representation useful for retrieval may omit details needed to answer a particular question. We call this mismatch "the level-of-detail gap" and introduce FileMem, a memory system that stores observations at multiple fidelities. For each required claim,…

## 9. Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Tianyi Xiong, Chenxi Liu, Chunyuan Deng, Jinfa Huang, Kaiyu Zhang, Xiaofang Wang, Ramani Duraiswami, Xiaoyu Sun, Shuyan Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.45136) · [PDF](https://arxiv.org/pdf/2612.45136) · [HF](https://huggingface.co/papers/2612.45136)

Reward models are essential for evaluating and aligning visual generative models, and their reliability is largely determined by the preference data used to train them. Human preference datasets are costly to collect and typically rely on post-hoc comparisons of sampled images, which provide limited supervision on specific failure modes. Meanwhile, recent methods that extract rubrics or synthesize negatives through…

## 10. CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Yunqiao Yang, Yuhao Liu, Jiale Yuan, Rongjin Guo, Dong Liang, Yanghao Wang, Ka Chun Leung, Yiling Kuang, Hongrui Wang, Rui Liu, Hongsheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.45348) · [PDF](https://arxiv.org/pdf/2612.45348) · [HF](https://huggingface.co/papers/2612.45348)

In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introduce CodeWorld-Bench, which pairs recordings of the intended shots with editable reference programs across six task families. Each program…

## 11. C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, coding
- 作者：Xianpan Zhou, Yin Zhang, Tao Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.44332) · [PDF](https://arxiv.org/pdf/2612.44332) · [HF](https://huggingface.co/papers/2612.44332)

Cross-architecture kernel migration requires both functional correctness and high performance. Adapting to architectural differences often involves repeated profiling, optimization, and validation on target hardware, a feedback-driven process we call Continuous Kernel Evolution. Autonomous coding agents offer a promising path to automating it. Continually refining optimization strategies from hardware feedback under…

## 12. Learning Transferable Interaction Capabilities in Omni-modal LLMs

- 分数：23.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Xingrui Wang, Nilesh Kulkarni, Varun Nagaraja, Alan Yuille
- 链接：[arXiv](https://arxiv.org/abs/2612.31986) · [PDF](https://arxiv.org/pdf/2612.31986) · [HF](https://huggingface.co/papers/2612.31986)

Omni-modal large language models (Omni-LLMs) integrate vision, audio, and text for a joint understanding of multimodal content. However, multimodal understanding capabilities do not necessarily transfer to multimodal interaction, where users communicate with models through speech and multimodal inputs arrive as temporally interleaved streams across multiple turns. To enable this interaction capability, we introduce…

## 13. TerraWeld: Persistent 3D Worlds from Imperfect Generated Views

- 分数：22.5  ·  HF 赞：29  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yuning Gong, Chenjie Cao, Tengfei Wang, Yisu Zhang, Xuhui Zuo, Junta Wu, Zhenwei Wang, Yuanyuan Gao, Yangfu Li, Hao Yu, Yanci Zhang, Chunchao Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.42213) · [PDF](https://arxiv.org/pdf/2612.42213) · [HF](https://huggingface.co/papers/2612.42213)

World generation requires high-quality novel views as well as persistent 3D reconstructions that preserve scene structure and texture detail at novel viewpoints. We present TerraWeld, which reconstructs persistent 3D Gaussian scenes from sparse generated panoramas by first building a geometric scaffold and then welding visual details into it one location at a time. We refine geometry predicted by a…

## 14. Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec, planning
- 作者：Maohua Li, Qirui Li, Peng Chen, Yiduo Li, Hanlin Tang, Yixuan Xu, Kan Liu, Tao Lan, Shao-Qun Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.44940) · [PDF](https://arxiv.org/pdf/2612.44940) · [HF](https://huggingface.co/papers/2612.44940)

Image models can now animate: they draw the frames of a motion on one sprite sheet, which is cut into frames and played as a GIF. Existing benchmarks, however, score single images, a few key states of a process, or continuous video, not whether such frames form the requested animation. We introduce GIFGen-Bench, to our knowledge the first benchmark built specifically for GIF generation with image models. Its 205…

## 15. HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video Diffusion Priors

- 分数：22.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zimu Zhang, Chenghong Li, Ziming Quan, Lingwei Dang, Wei Min, Yebin Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.45443) · [PDF](https://arxiv.org/pdf/2612.45443) · [HF](https://huggingface.co/papers/2612.45443)

Monocular 3D hand motion reconstruction remains challenging in hand-object interaction videos due to persistent occlusions and the resulting spatial ambiguity. We present HandCrafter, a generative multi-view framework that reconstructs 3D hand motion by synthesizing complementary viewpoints from a single monocular video. We first leverage an off-the-shelf geometry foundation model to warp the input video into novel…

## 16. Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, large language, coding, spec
- 作者：Shengda Fan, Zihao Tang, Shengze Huang, Murong Ma, Haizhen Huang, Weiwei Deng, Yeyun Gong, Jian Jiao, Yankai Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.37570) · [PDF](https://arxiv.org/pdf/2612.37570) · [HF](https://huggingface.co/papers/2612.37570)

Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient analysis, we identify two sources of mismatch between this trajectory-level advantage and the ideal action-specific credit: value shifts…

## 17. Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, tool use, evaluation, benchmark, coding, spec
- 作者：Yangzhuo Li, Yifu Chen, Shengpeng Ji, Shangyue Jia, Hongchen Pan, Changhao Pan, Jingyu Lu, Tianle Liang, Haorong Ying, Wenrui Liu, Fei Liu, Sitong Cheng, Liumeng Xue, Lin Li, Qingyang Hong
- 链接：[arXiv](https://arxiv.org/abs/2612.41890) · [PDF](https://arxiv.org/pdf/2612.41890) · [HF](https://huggingface.co/papers/2612.41890)

We introduce Chronicle and WavAgentBench, a unified data synthesis, post-training, and evaluation framework for voice agents that coordinate a real-time full-duplex front-brain with an asynchronous generalist back-brain. WavAgentBench comprises 1,007 live sandbox instances (749 single-turn snapshots and 258 end-to-end tasks) across code and generalist domains; through a harness-agnostic design, it enables decoupled…

## 18. LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface + arxiv
- 兴趣命中：agent, coding
- 作者：Zhiyi Hong, Shilin Li, Shoukun Han, Yuyang Ding, Mingqing Yuan, Juntao Li
- 链接：[arXiv](https://arxiv.org/abs/2612.46746) · [PDF](https://arxiv.org/pdf/2612.46746) · [HF](https://huggingface.co/papers/2612.46746)

In multi-turn agent training, short actions alternate with long tool outputs. Only 9--15% of positions contribute to the loss in two agent corpora, yet later predictions can depend on the entire preceding context. We show that retaining access to this context does not require updating every position at every layer. In Shared-KV Transformers, upper layers can read keys and values (KV) computed by lower layers. We…

## 19. PixelWorld: Physically Consistent Video Generation with Pixel Programming

- 分数：20.5  ·  HF 赞：13  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi, Wenqian Zhang, Feiyang Liu, Cheng Ye, Yixuan Ye, Yatian Pang, Siyuan Wang, Zhen Liu, Yandong Wen, Weiyang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.47147) · [PDF](https://arxiv.org/pdf/2612.47147) · [HF](https://huggingface.co/papers/2612.47147)

Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion. We observe that LLMs can write code not only to model a scene and its physical dynamics, but also…

## 20. Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, language model, large language, planning
- 作者：Jianxing Liu, Wan Huang, Siqi Meng, Yilin Xiao, Yu Liu, Lihong Wang, Xixi Rao, Xiangkun Wang, Chaofan Pan, Xuemei Cao, Chuang Zhou, Junnan Dong, Shengyuan Chen, Qinggang Zhang, Xiao Huang, Xin Yang, Lingfei Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.42483) · [PDF](https://arxiv.org/pdf/2612.42483) · [HF](https://huggingface.co/papers/2612.42483)

Large language model (LLM) agents fall short in group workflows because single-user designs overlook distributed knowledge, diverging goals, and asymmetric decision authority. Team agents use one or more software agents to help interdependent human members coordinate information, shared state, and joint action. Yet adding agents does not guarantee better teamwork: without cross-stage governance, they can lose…

## 21. MemGist: Towards Autonomous Hybrid Memory for Large Language Models

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, benchmark, language model, large language, coding
- 作者：Kaining Liu, Wuqiang Zheng, Xiang Yu, Wenjie Wang, Sunhao Dai, Xinyu Lin, Siqi Wu, Yang Zhang, Fuli Feng, Xiangnan He
- 链接：[arXiv](https://arxiv.org/abs/2612.45943) · [PDF](https://arxiv.org/pdf/2612.45943) · [HF](https://huggingface.co/papers/2612.45943)

The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss…

## 22. Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Zhuoxiao Yang, Yifan Fu, Yuen Zeng, Wenhao Fang, Peilin Li, Junye Zhang, Zhangchi Feng, Yangyifei Luo, Yuanlong Yan, Richong Zhang, Jianxin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.44391) · [PDF](https://arxiv.org/pdf/2612.44391) · [HF](https://huggingface.co/papers/2612.44391)

Background: Assigning a variant to a gene copy may depend on a few distinguishing bases. Benchmarks of gene function and regulatory activity rarely test whether DNA language models can locate each copy and identify those differences.   Results: We developed Codar-DNA-Bench with 555 controlled items spanning paralog discrimination, copy localization, rearrangements, haplotype recombination and tandem repeats in human…

## 23. Decision Assistants

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model
- 作者：Shashwat Goel, Shashwat Chandra, Advay Pal, Albert Catalan-Tatjer, Nikhil Chandak, Jonas Geiping
- 链接：[arXiv](https://arxiv.org/abs/2612.37771) · [PDF](https://arxiv.org/pdf/2612.37771) · [HF](https://huggingface.co/papers/2612.37771)

As execution gets faster with AI agents, we are increasingly bottlenecked by our ability to decide what to do. Superintelligence should help us make better decisions. We take a step towards this vision by training language models to predict the consequences of any action in free-form natural language. Users can then decide which action to take based on their preferences. We curate personal, public, and scientific…

## 24. Code2World2Action: Code-Guided World Action Models

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding, spec
- 作者：Wenrui Bao, Xinxin Liu, Bin Ren, Yunhao Ge, Yuzhang Shang
- 链接：[arXiv](https://arxiv.org/abs/2612.42338) · [PDF](https://arxiv.org/pdf/2612.42338) · [HF](https://huggingface.co/papers/2612.42338)

World action models (WAMs) control robots by predicting a video of how a manipulation task will unfold and acting on this prediction. To generate this video, the model must infer a feasible sequence of robot motions from a language instruction. Errors in the predicted motion can then propagate to the robot's actions. Recent methods guide the prediction with a human video of the task, but the WAM must still adapt the…

## 25. TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：context window, benchmark, spec, retrieval
- 作者：Maojun Sun, Yancheng Yuan, Binyan Jiang, Ruijian Han, Jian Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.46070) · [PDF](https://arxiv.org/pdf/2612.46070) · [HF](https://huggingface.co/papers/2612.46070)

Tabular foundation models (TFMs) enable in-context learning to rank, but their limited context windows hinder applications in large-scale search and recommendation. Per-query retrieval preserves local relevance but repeatedly encodes overlapping historical data, whereas a single shared context sacrifices query specificity. To address this trade-off, we propose TFM-Rank, which combines three components: (i) Adaptive…

## 26. Semantic dynamics of LLM agent populations as an early warning of hidden cooperation

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning, spec
- 作者：Andrey Seryakov, Max Gordeev, Ivan Lyaptsev
- 链接：[arXiv](https://arxiv.org/abs/2612.32309) · [PDF](https://arxiv.org/pdf/2612.32309) · [HF](https://huggingface.co/papers/2612.32309)

A cooperating population of agents always manifests itself through its actions, even when its communication is hidden: the actions of its agents become correlated rather than independent. Agents do similar things when they are agreeing on goals and acting together, and distinct -- when coordination leads to division of labour. In the OpenAI--Hugging Face incident, in which up to about 1200 agents communicated…

## 27. ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：tool use, reasoning
- 作者：Yecheng Wu, Song Han, Han Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.44397) · [PDF](https://arxiv.org/pdf/2612.44397) · [HF](https://huggingface.co/papers/2612.44397)

Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained base models to use loops. We introduce ReDAPT, a two-stage pipeline that converts fully post-trained non-recurrent Transformers into looped models with three passes through their middle layers. Supervised fine-tuning (SFT) first adapts the…

## 28. Human-Centered Reinforcement Learning

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Stephanie Milani
- 链接：[arXiv](https://arxiv.org/abs/2612.43363) · [PDF](https://arxiv.org/pdf/2612.43363) · [HF](https://huggingface.co/papers/2612.43363)

Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents through experience, but key barriers to deployment and adoption remain. First, a capable RL agent can behave in ways that violate human…

## 29. PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, coding, spec
- 作者：Chongyu Fan, Gaowen Liu, Ramana Rao Kompella, Sijia Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.45377) · [PDF](https://arxiv.org/pdf/2612.45377) · [HF](https://huggingface.co/papers/2612.45377)

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM)…

## 30. CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, language model, planning
- 作者：Jiaxin Bai, Jiaxuan Xiong, Weizhi Fei, Hao Shi, Hongjun Xu, Yufei Li, Yisen Gao, Haoyu Huang, Zhongwei Xie, Hong Ting Tsang, Boyi Zhang, Qiao Xiao, Yue Guo, Zixuan Yuan, Yangqiu Song
- 链接：[arXiv](https://arxiv.org/abs/2612.44518) · [PDF](https://arxiv.org/pdf/2612.44518) · [HF](https://huggingface.co/papers/2612.44518)

An executable world model is a program that simulates how an environment responds to actions, so that a planner can use it to act. We train small open models to write such programs from a short log of random play, but standard fine-tuning and reinforcement learning fall short for three reasons. First, exact replay of the log favors shortcut programs that ignore rare interactions such as picking up a key. Second,…

## 31. Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：reasoning, coding, spec
- 作者：Sneha Deshmukh
- 链接：[arXiv](https://arxiv.org/abs/2612.40754) · [PDF](https://arxiv.org/pdf/2612.40754) · [HF](https://huggingface.co/papers/2612.40754)

Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting. Advice on how to split this compute comes from cost models built for large-batch serving, where reading the model weights is shared across many requests. Kinetics, a recent scaling law of this kind, notes that its conclusions may not hold for local use, where…

## 32. Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Tomer Karmazin, Rebecca Ramnauth, Guy Laban
- 链接：[arXiv](https://arxiv.org/abs/2612.21216) · [PDF](https://arxiv.org/pdf/2612.21216) · [HF](https://huggingface.co/papers/2612.21216)

A large language model (LLM) can comply with a behavioral instruction in form while substantially altering its substance. We identify covert behavioral attenuation, a phenomenon in which models systematically soften requested social behaviors without explicitly refusing, rendering this deviation invisible to refusal-based evaluations. We introduce RAGE, a framework grounded in social psychology for specifying,…

## 33. Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model
- 作者：Peiran Wu, Yunze Liu, Jing Wang, Haonan Ge, Yuchao Gu, Jin Cao, Yunong Liu, Zhuoyang Zhang, Wenkun He, Yecheng Wu, Dantong Niu, Zhen Dong, Yuke Zhu, Linxi Fan, Song Han, Han Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.46308) · [PDF](https://arxiv.org/pdf/2612.46308) · [HF](https://huggingface.co/papers/2612.46308)

Robot-use agents place a vision-language model (VLM) inside the control loop, where long chains of thought slow each step and reinforcement learning (RL) is expensive. We introduce Robota-PD, a privileged distillation method that reduces both costs within pure RL. A student and a frozen teacher from the same VLM family start from the same state. The teacher holds a privilege, either higher reasoning effort or…

## 34. One Trajectory, Many Worlds: Scaling Robot Video-Action Data with Quality-Aware Generative Re-Rendering

- 分数：16.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yuzhuo Chen, Xinyu Wang, Huafeng Shi, Haoqin Hong, Jiahang Tu, Yucheng Wang, Shujuan Li, Zhiyuan Song, Teng Xi, Guoxin Zhang, Zehua Ma, Weiming Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.43752) · [PDF](https://arxiv.org/pdf/2612.43752) · [HF](https://huggingface.co/papers/2612.43752)

Can one recorded grasp teach a robot to pick up a bottle in many kitchens? A video generator can change the lighting yet show the bottle rising before the fingers close. ManyWorlds keeps the recorded actions as labels. We check that the edit took effect and compare visible robot and object tracks at corresponding times in the source and edited videos. In a human audit, screening reduced the estimated share of…

## 35. Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Alexandros Benetatos, Ilya A. Petrov, Gerard Pons-Moll, Gül Varol
- 链接：[arXiv](https://arxiv.org/abs/2612.44439) · [PDF](https://arxiv.org/pdf/2612.44439) · [HF](https://huggingface.co/papers/2612.44439)

Images of people interacting with objects are abundant, yet their 3D annotations are scarce and mostly limited to lab captures. Existing approaches to 3D human-object interaction reconstruction either train on these constrained datasets and fail to generalize, or rely on foundation models for initialization followed by typically costly per-image optimization. Our key idea is to trade clean labels and test-time…

## 36. ChangeJEPA: Learning and Planning in the Space of Changes

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, planning
- 作者：Liang Yao, Fan Liu, Hongbo Lu, Xiang Gu, Yijun Shen, Chuanyi Zhang, Pai Peng
- 链接：[arXiv](https://arxiv.org/abs/2612.32781) · [PDF](https://arxiv.org/pdf/2612.32781) · [HF](https://huggingface.co/papers/2612.32781)

A world model for planning should focus its predictive capacity on the changes that determine whether an agent reaches its goal. Joint-embedding predictive architectures (JEPAs) abstract away pixel-level detail, yet predicting future embeddings can still reward a model for reproducing static scene features that do little to distinguish the outcomes of different actions. We theoretically show that, for a class of…

## 37. Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model
- 作者：Emmanuel A. Olowe, Danial Chitnis
- 链接：[arXiv](https://arxiv.org/abs/2612.44020) · [PDF](https://arxiv.org/pdf/2612.44020) · [HF](https://huggingface.co/papers/2612.44020)

Measurement automation is a long-horizon task in which later steps depend on earlier instrument states and readings. An autonomous agent must verify instrument identity, match load, range and time base to the signal, allow circuits to settle, acquire fresh readings after each change and safely disable all outputs. A wrong load setting or a stale waveform can invalidate subsequent measurements even when the final…

## 38. Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai, Xuelong Li
- 链接：[arXiv](https://arxiv.org/abs/2612.44265) · [PDF](https://arxiv.org/pdf/2612.44265) · [HF](https://huggingface.co/papers/2612.44265)

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present γ_0, a coarse-to-fine world-action model for humanoid whole-body…

## 39. Improving Generalist Policies via Contrastive Flow at Test-Time

- 分数：15.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Dwip Dalal, Chahit Jain, Aditya Potnis, Paul Pamichev, Yanlin Chen, Svetlana Lazebnik, Unnat Jain
- 链接：[arXiv](https://arxiv.org/abs/2612.27445) · [PDF](https://arxiv.org/pdf/2612.27445) · [HF](https://huggingface.co/papers/2612.27445)

Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet the generated actions remain under-conditioned on those regions. To ground the actions in these regions, we propose…

## 40. LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader

- 分数：15.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：coding, spec
- 作者：Xiaolin Lin, Jingcun Wang, Kai-Chiang Wu, Bing Li, Grace Li Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.45079) · [PDF](https://arxiv.org/pdf/2612.45079) · [HF](https://huggingface.co/papers/2612.45079)

In speculative decoding, a small drafter predicts several tokens ahead, and the target model checks them in one pass. On long inputs, attending to the whole input needs long-context training and a growing KV cache, while a sliding window drops the text before it. We find that the target, which has already read the whole input, can read for the drafter with one group of its attention heads: from 4K to 1M tokens, this…

## 41. From Lexical Baselines to Agentic Retrieval-Augmented Generation: Structured Skill and Responsibility-Level Extraction with the SFIA Framework

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, planning, retrieval
- 作者：Ranuga Disansa, U. S. Samarasinghe, Lasith Gunawardena
- 链接：[arXiv](https://arxiv.org/abs/2609.35806) · [PDF](https://arxiv.org/pdf/2609.35806) · [HF](https://huggingface.co/papers/2609.35806)

Automated skill extraction underpins workforce planning, yet most systems represent skills as flat labels with no notion of the responsibility level at which a skill is practiced. The Skills Framework for the Information Age (SFIA) captures exactly this dimension, defining 147 professional skills across seven responsibility levels, but no automated LLM-based extraction targeting SFIA has been reported. We formalize…

## 42. SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez
- 链接：[arXiv](https://arxiv.org/abs/2612.44936) · [PDF](https://arxiv.org/pdf/2612.44936) · [HF](https://huggingface.co/papers/2612.44936)

Test-time scaling is a promising way to improve LLM-based coding agents. However, giving a coding agent more steps or branches does not always improve its repairs. We present SWE-Xplorer, a tree-search framework that uses additional compute through repeated search iterations. Each iteration explores alternative paths, combines information from paths with the same code state, and selects the most promising paths to…

## 43. OMNIVIA Technical Report

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reinforcement learning, language model
- 作者：Maxim Smolyakov, Maxim Metalnikov, Artemiy Tarazanov, Ilya Borovik, Ruslan Kalimullin, Dmitry Vasiliev, Yulia Korovina, Danilo Malbashich, Vitalii Farkhitdinov, Vyacheslav Ivinsky, Victoria Volf, Nikolay Makhalin, Anna Kostikova, Anastasia Mordasheva, Sophia Sadekova, Mikhail Barg, Aleksei Kondrashin, Aleksandra Smolenkova, Aleksei Minin, Alexander Kapitanov
- 链接：[arXiv](https://arxiv.org/abs/2612.45296) · [PDF](https://arxiv.org/pdf/2612.45296) · [HF](https://huggingface.co/papers/2612.45296)

We present OMNIVIA, the first open-source Russian omni-modal system for real-time full-duplex dialogue. The system is built on a tandem architecture combining an external language model, Thinker, with a 3B-parameter full-duplex speech model, Talker. While Thinker prepares a response, analyzes a video stream, or invokes external tools, Talker continues interacting with the user. Talker can simultaneously listen and…

## 44. GRAM: Geometric Relational Action Model for Robotic Manipulation

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40603) · [PDF](https://arxiv.org/pdf/2612.40603) · [HF](https://huggingface.co/papers/2612.40603)

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we…

## 45. WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Xu Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.45090) · [PDF](https://arxiv.org/pdf/2612.45090) · [HF](https://huggingface.co/papers/2612.45090)

Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training frameworks. A common adapter contract specifies observable state and permitted interventions while leaving the training loop, optimizer, and checkpoints under framework control.  …

## 46. Trust, but Countersign: Building the Laboratory Around Pathology Agents

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Wenhao Zhang, Zhongliang Zhou, Yi Ping, Shiyuan Zhang, Pinqiao Wang, Lehan Yang, Tianlong Wang, Yiqing Yang, Daiqing Qi, John Kang, Sheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.37636) · [PDF](https://arxiv.org/pdf/2612.37636) · [HF](https://huggingface.co/papers/2612.37636)

When a pathology agent finds a metastasis on a gigapixel slide, it can point to the lesion. But when it reports no metastasis, the evidence lies in how thoroughly it searched. How can we verify that search independently of the agent's own account? With the search record fixed, 12 of 15 evaluable LLM judges gave incorrect answers higher scores on average after we added an unsupported claim of complete screening. To…

## 47. Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Matan Avitan, Ido Nachum, Yanai Elazar, Yoav Goldberg
- 链接：[arXiv](https://arxiv.org/abs/2612.41896) · [PDF](https://arxiv.org/pdf/2612.41896) · [HF](https://huggingface.co/papers/2612.41896)

Autoregressive Transformers without positional embeddings (NoPE) can recover absolute position. A common explanation is that the causal attention can create a position-dependent variance signal, but this ignores LayerNorm which removes per-token scale.   We identify a two-layer mechanism that encodes position in the attention weight on a shared beginning-of-sequence (BOS) token. Because BOS participates in every…

## 48. Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, language model
- 作者：Travis Lelle
- 链接：[arXiv](https://arxiv.org/abs/2612.45073) · [PDF](https://arxiv.org/pdf/2612.45073) · [HF](https://huggingface.co/papers/2612.45073)

US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, MiniMax M3, Qwen3.8 27B), three US open-weight models, and two US closed models, using the same tasks, sandbox, and scoring. In…

## 49. TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Zhuoyu Wu, Wenhui Ou, Yixing Zhang, Dongjun Wu, Xuhong Qiu, Jiachi Zhang, Pei-Sze Tan, Mingze Sun, Yu Sen To, Wenqi Fang, Dong Liu, Chuan Qin, Heshan Li
- 链接：[arXiv](https://arxiv.org/abs/2612.44071) · [PDF](https://arxiv.org/pdf/2612.44071) · [HF](https://huggingface.co/papers/2612.44071)

Robots increasingly learn from human video, which shows how hands move but not how hard they press. Vision-to-touch models promise to supply this missing signal by predicting pressure from egocentric video. Yet it is unclear whether what they predict is touch at all. Pressure is correlated with hand pose, since a closed hand usually presses, so a model can score well by reading pose alone. Current metrics cannot…

## 50. DEYES: Denoise Everything You Ever Saw: Pretrained Visual Priors for Spatiotemporal Monte Carlo Denoising

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Vaibhav Vavilala, D. A. Forsyth
- 链接：[arXiv](https://arxiv.org/abs/2612.41484) · [PDF](https://arxiv.org/pdf/2612.41484) · [HF](https://huggingface.co/papers/2612.41484)

Physically based rendering produces much of the synthetic data that vision models train on, and Monte Carlo sampling sets its cost. A denoiser must reconstruct unbounded linear HDR radiance corrupted by heavy-tailed noise, a problem unlike photographic restoration. We ask whether visual representations learned from photographs transfer to Monte Carlo denoising. DEYES reads the features of a pretrained DINOv3…

## 51. Contextual Person Search with Extended Identity

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Peng Zheng, Jie Qin, Yichao Yan, Xiaogang Cheng, Nicu Sebe
- 链接：[arXiv](https://arxiv.org/abs/2612.44197) · [PDF](https://arxiv.org/pdf/2612.44197) · [HF](https://huggingface.co/papers/2612.44197)

Person search localizes and identifies a query person in uncropped frames. Most methods represent the identity of a person by one pooled feature of its detection box, although evidence of identity also lies in the context around the box and in the detail within it. Built on a DINOv3 backbone with low-rank adaptation, GLCNet+ uses this context and detail to extend the identity embedding of each person; we call the…

## 52. LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hejian Sang, Yuanda Xu, Zhengze Zhou, Zhichen Zeng
- 链接：[arXiv](https://arxiv.org/abs/2612.42984) · [PDF](https://arxiv.org/pdf/2612.42984) · [HF](https://huggingface.co/papers/2612.42984)

Asynchronous on-policy distillation removes the straggler waits of training a student model on its own rollouts with teacher feedback, but stale rollouts destabilize reverse-KL learning. Across 60 math runs and 64k-context multi-turn agents using one teacher score per token, we compare keeping the student probability live inside the advantage against rebuilding rollout KV caches after weight updates. We show that…

## 53. Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers

- 分数：10.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：-
- 作者：Prabal Gupta
- 链接：[arXiv](https://arxiv.org/abs/2612.38874) · [PDF](https://arxiv.org/pdf/2612.38874) · [HF](https://huggingface.co/papers/2612.38874)

Historical archives preserve thousands of diplomatic and personal letters written in substitution ciphers, and many remain unread. Automated decipherment is hard when the ciphertext has no boundaries between cipher elements. It gets harder when one cipher element can stand for more than one letter, several cipher elements can stand for the same letters (homophones), and others stand for no letters at all (nulls and…

## 54. HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：coding
- 作者：David Romero, Alexander Pondaven, Viacheslav Iablochnikov, Fabio Pizzati, Ivan Laptev
- 链接：[arXiv](https://arxiv.org/abs/2612.42892) · [PDF](https://arxiv.org/pdf/2612.42892) · [HF](https://huggingface.co/papers/2612.42892)

Video diffusion models synthesize complex and visually-compelling dynamical scenes, but extending their capabilities beyond pixels requires generating explicit motion that faithfully matches the video. Such co-generation could power animation engines and provide structured demonstrations for embodied AI. In particular, generation of dexterous manipulations could resolve the data scarcity problem in Human-Object…

## 55. Social Robots and Loneliness: A Meta-Analysis

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Guy Laban, Dean Ariel
- 链接：[arXiv](https://arxiv.org/abs/2612.31372) · [PDF](https://arxiv.org/pdf/2612.31372) · [HF](https://huggingface.co/papers/2612.31372)

Social robots are increasingly deployed to alleviate loneliness, yet loneliness itself may shape how people engage with them. We conducted a systematic review and meta-analysis of 53 studies to examine whether social robots reduce loneliness, how loneliness changes across sustained interaction, and how it shapes people's responses to robots. Controlled trials showed that participants interacting with social robots…

## 56. Structure-Aware Retrieval of UML Sequence Diagrams via Family-Based Contrastive Fine-Tuning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec, retrieval
- 作者：Chenyang Wang, Niyati Jawariya, Joseph Isaac, Sujoy Roychowdhury
- 链接：[arXiv](https://arxiv.org/abs/2612.46216) · [PDF](https://arxiv.org/pdf/2612.46216) · [HF](https://huggingface.co/papers/2612.46216)

Structured diagrams such as UML sequence diagrams are a key medium for representing process logic in technical and telecom documentation, with diagram retrieval from large corpora a recurring industrial task. Modern multi-vector vision-language retrievers achieve strong performance on document benchmarks but exhibit a specific failure on sequence diagrams: they are dominated by node-label text and nearly blind to…

## 57. TandemMem: Sparse-Write, Tandem-Read Memory for Multi-Party Conversations

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, planning, retrieval
- 作者：Zhengda Jin, Bingbing Wang, Jing Li, Ruifeng Xu, Min Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.46241) · [PDF](https://arxiv.org/pdf/2612.46241) · [HF](https://huggingface.co/papers/2612.46241)

Long-term memory for multi-party conversations must connect contributions across speakers without losing the original conditions under which they hold. Recent systems organize facts, profiles, or evidence chains, but recovering relevant sources and selecting a complete answer context are different problems. We introduce TandemMem, a sparse-write, tandem-read framework that separates raw retention from contextual…

## 58. PASAR-3D: Skeleton-Guided Part-Level Reconstruction of Road Furniture from a Single Image

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Xinhao Li, Li Yan, Hong Xie, Qiyang Zhang, Wenfei Shen, Hengtong Shen, Jiang Song, Yaxuan Wei
- 链接：[arXiv](https://arxiv.org/abs/2612.46247) · [PDF](https://arxiv.org/pdf/2612.46247) · [HF](https://huggingface.co/papers/2612.46247)

Digital asset management and traffic simulation require accurate models of the geometry and connections of traffic signals, cameras, signs, and other components of road furniture. Limited space on city streets and occlusions make it difficult to capture small components from multiple viewpoints. Reconstruction from a single image is sensitive to depth ambiguity and variability in the generated shapes, and checking…

## 59. Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, evaluation, language model, large language
- 作者：Lihao Zhuang, Wei Chen, Delu Zeng
- 链接：[arXiv](https://arxiv.org/abs/2612.46268) · [PDF](https://arxiv.org/pdf/2612.46268) · [HF](https://huggingface.co/papers/2612.46268)

Large Reasoning Models trained with reinforcement learning and long Chain-of-Thought supervision perform well on mathematics, formal logic, programming, and scientific tasks, but their reasoning traces frequently become longer and more repetitive than accuracy gains justify. This survey reviews single-trajectory methods for maintaining or improving accuracy with fewer output tokens, counting both reasoning and…

## 60. What Models Leave Behind: Building Richer CoT Traces from Answers and Actions

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, planning
- 作者：Qi Wang, Han Zheng, Yue Xu, Chengcheng Wan, Jiaqi Deng, Jiangtao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.46337) · [PDF](https://arxiv.org/pdf/2612.46337) · [HF](https://huggingface.co/papers/2612.46337)

Frontier models are naturally suited to serve as sources of supervisory signals, but due to their closed-source nature, researchers are usually unable to effectively obtain these supervisory signals. In this work, we present RECAST, a framework for acquiring structured, fine-grained, and verifiable process supervision from black-box language models through Socratic planning elicitation and evidence grounded…

## 61. Clarify Before You Edit: Resolving Ambiguity in Intent-Aligned Image Editing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, spec
- 作者：Anya Ji, Akshit Bhalla, Fabian Caba Heilbron, Alane Suhr, Zhihong Ding, Luis Figueroa
- 链接：[arXiv](https://arxiv.org/abs/2612.46362) · [PDF](https://arxiv.org/pdf/2612.46362) · [HF](https://huggingface.co/papers/2612.46362)

In instruction-guided image editing, users' requests are often underspecified, leaving editing models to make assumptions that may not align with users' intentions. We train a proactive image editing agent that, when presented with underspecified edit requests, formulates clarification questions to elicit a user's hidden intents before an edit is executed, ultimately resulting in edits that better align with what…

## 62. Continual Self-Improvement for Personal Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, memory, reasoning, reinforcement learning, benchmark, language model, large language, coding, spec
- 作者：Junming Liu, Zhicheng Zhang, Gongsheng Li, Yuze Zhao, Yingda Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46397) · [PDF](https://arxiv.org/pdf/2612.46397) · [HF](https://huggingface.co/papers/2612.46397)

Reinforcement learning with verifiable rewards (RLVR) has unlocked strong reasoning and tool-use capabilities in large language models, yet bringing recursive self-improvement (RSI) to personal agents remains constrained by the cost of authoring user-specific tasks and verifiers without eroding general competence. We present an open-source framework for data-free agentic RSI in which a single shared policy acts as…

## 63. SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Zidan Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.46406) · [PDF](https://arxiv.org/pdf/2612.46406) · [HF](https://huggingface.co/papers/2612.46406)

Enterprise risk agents face correlated outages when nominally redundant suppliers share an unobserved upstream component. Most multi-period benchmarks summarize trajectories with a single terminal score and evaluate tool-calling large language models (LLMs) separately from single-pass System-1 decision models. We present SPOF-Bench, an open deterministic underwriting benchmark over hidden two- and three-hop vendor…

## 64. Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, evaluation, benchmark, language model, large language, coding, spec
- 作者：Muzammil Behzad
- 链接：[arXiv](https://arxiv.org/abs/2612.46468) · [PDF](https://arxiv.org/pdf/2612.46468) · [HF](https://huggingface.co/papers/2612.46468)

AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task success, end-to-end latency, device energy, transmitted bytes, monetary cost, resilience to intermittent connectivity, and the privacy and…

## 65. When Faster Tokens Slow Down Reasoning: Exact-Decode Early Stopping Beyond Per-Token Approximation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation, benchmark, coding
- 作者：Chiwun Yang, Xiaoyu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.46492) · [PDF](https://arxiv.org/pdf/2612.46492) · [HF](https://huggingface.co/papers/2612.46492)

Approximate inference methods such as sparse attention and quantization accelerate single decoding steps, yet often make reasoning models write longer chains until derivations hit token limits and lose accuracy. We prove an exact formula linking step-level errors to chain length and accuracy: when approximation nudges a model to extend its derivation, extra steps compound geometrically, erasing per-token speedups…

## 66. CASS: Critical-Path-Aware Scheduling for Self-Speculative Decoding in Looped Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, coding, spec, retrieval
- 作者：Xinpei Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.46493) · [PDF](https://arxiv.org/pdf/2612.46493) · [HF](https://huggingface.co/papers/2612.46493)

Looped language models scale effective depth and latent reasoning by reusing shared Transformer blocks, but sequential per-token recurrence severely bottlenecks autoregressive decoding. Self-speculative decoding pipelines candidate tokens across positions and depths; however, indiscriminately expanding execution batches wastes compute on rejected branches and inflates per-step latency. We propose CASS…

## 67. A Self-Learning Logical World Model for Hyperspectral Image Analysis: System Design and Initial Results

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, spec
- 作者：Jee Eun Kim, Donghyeon Choi, Sunho Lee, Seonhwa Kim, Jungin Jang, Woo Kyoung Han, Byeonghun Lee, Pureum Kim, Hyunmin Cho, Jiwon Kim, Dahoon Park, Yongjoo Jang, Donghun Lee, Yejun Choi, Yeeun Hong, Yunjae Moon, Seungmin Lim, Sangmin Lee, Duhyeon Kim, Seunghun Lee, Matthew Bodenham, Hojin Kim, Hamin Koo, Jinhyeong Kim, Beomsik Cho, Tae Hoon Lim, Dae Seoung Kim, Jaeha Kung, Jaehyung Kim, Hae Beom Lee, Kyong Hwan Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.46500) · [PDF](https://arxiv.org/pdf/2612.46500) · [HF](https://huggingface.co/papers/2612.46500)

Hyperspectral data are scarce and costly to label. Building an end-to-end model for every new scene is therefore expensive. This report describes the design and an initial implementation of a self-learning logical world model for hyperspectral image analysis. The model keeps an explicit, revisable picture of the scene. A hyperspectral vision-language model (VLM) reads each image window and writes a small scene…

## 68. When Mismatches Overlap: Concurrent Verification for Speculative Decoding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding, spec
- 作者：Zhenzhen Shen, Xiang Li, Lili Niu, Yang Xu, Juan Luo, Liantao Wu, Honglong Chen, Peng Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.46503) · [PDF](https://arxiv.org/pdf/2612.46503) · [HF](https://huggingface.co/papers/2612.46503)

Speculative decoding (SD) accelerates large language model inference by verifying multiple draft tokens in a single target-model pass. Strict verification stops at the first mismatch and discards all remaining drafts, even though the target model has already computed predictions for later positions. Deferred verification addresses this waste by treating subsequent target outputs as evidence: instead of rejecting a…

## 69. DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Ryan Kim, Euijong Jung, Sang Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.46573) · [PDF](https://arxiv.org/pdf/2612.46573) · [HF](https://huggingface.co/papers/2612.46573)

Drug development objectives define which scientific questions must be answered and what evidence can support the next research action. We introduce DrugArc, an oncology-led benchmark of 191 research tasks spanning seven areas of therapeutic discovery and development. Tasks require evidence acquisition, quantitative analysis, biological or clinical interpretation, and, where appropriate, a justified next research…

## 70. DStream: Parallel Speculative Decoding with Streaming Target Features

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, coding, spec
- 作者：Jinwei Gan, Zhihao Chen, Yong Wang, Zifeng Cheng, Dunyao Xue, Zhiwei Jiang, Qing Gu, Xiangxiang Chu
- 链接：[arXiv](https://arxiv.org/abs/2612.46599) · [PDF](https://arxiv.org/pdf/2612.46599) · [HF](https://huggingface.co/papers/2612.46599)

Parallel drafters accelerate speculative decoding by predicting multiple tokens in one forward pass. However, accuracy declines at later positions, and early errors can block the acceptance of subsequent correct tokens. Iterative refinement can address both issues, but each additional pass incurs latency. We introduce DStream, a parallel speculative decoding framework that exploits the progressive availability of…

## 71. From Queries to Missions: Learning When and What to Assess in Disaster Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Jianlong He, Chuanming Zhu, Liang Liao, Jing Xiao, Yue Zhou, Chaofeng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46636) · [PDF](https://arxiv.org/pdf/2612.46636) · [HF](https://huggingface.co/papers/2612.46636)

Existing geospatial-agent benchmarks largely evaluate how agents solve expert-specified problems. Yet the query has already determined which disaster impact warrants investigation. This leaves an upstream capability largely untested: whether an agent can identify assessments worth initiating when new observations arrive without a task-specific request. We formalize mission-driven disaster assessment, in which an…

## 72. DriveSys$^2$: How General-Purpose Agents Share Control with Driving Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, reasoning, benchmark, spec, planning
- 作者：Zhiliu Liu, Qifeng Li, Yuxuan Yang, Xiaosong Jia, Junchi Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.46665) · [PDF](https://arxiv.org/pdf/2612.46665) · [HF](https://huggingface.co/papers/2612.46665)

Recent advances in multimodal reasoning and tool use have spurred efforts to apply general-purpose agents directly to decision-making in the physical world. In autonomous driving, an agent may need to change a vehicle's path while retaining a trained driving model's ability to respond to traffic along it. We introduce DriveSys$^2$, a framework in which a System 2 agent decides which aspects of motion to control and…

## 73. Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, Juncheng Hu, Zhenji Li, Guotao Liang, Rijie Zeng, Jing Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.46670) · [PDF](https://arxiv.org/pdf/2612.46670) · [HF](https://huggingface.co/papers/2612.46670)

A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM)…

## 74. FlipBack: Self-Cued Back-and-Forth Reading for Long-Context Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, retrieval
- 作者：Heng Wang, Kartik Balasubramaniam, Sambit Sahu, William M. Campbell, Yue Wu, Jiawei Han, Heng Ji
- 链接：[arXiv](https://arxiv.org/abs/2612.46736) · [PDF](https://arxiv.org/pdf/2612.46736) · [HF](https://huggingface.co/papers/2612.46736)

Large language models (LLMs) lose accuracy as their input grows, largely because they fail to locate the few passages holding the evidence, which the question rarely points to. Skilled readers instead read back and forth: they work out what they still need and flip back to reread it. We show that LLMs can do the same. When a Qwen3 model states in a short line what it still needs, the attention of its retrieval heads…

## 75. MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Shengtian Yang, Yaxuan Wang, Zichun Wu, Chenghao Li, Kaibing Yang, Bingli Wang, Jianan Chen, Yi Chen, Yu Li, Yewen Li, Xi Xia, Zhiyuan Wu, Dong Wang, Lei Feng
- 链接：[arXiv](https://arxiv.org/abs/2612.46738) · [PDF](https://arxiv.org/pdf/2612.46738) · [HF](https://huggingface.co/papers/2612.46738)

Multi-agent systems (MAS) increasingly tackle long-horizon tasks in the real world, dividing labor to accomplish complex goals more efficiently. However, existing benchmarks are often short, synthetic, and simple, so they rarely reveal when dividing labor actually helps a team. To address this gap, we propose MAS-World, a long-horizon benchmark for collaborative construction in a shared Minecraft world. In each…

## 76. FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for Omnimodal Video Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, coding, spec
- 作者：Haodong Zhang, Rui Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.46762) · [PDF](https://arxiv.org/pdf/2612.46762) · [HF](https://huggingface.co/papers/2612.46762)

Deploying 7B-9B omnimodal LLMs on single-GPU workstations and edge servers (24-32 GB VRAM) remains costly on 30-180 s clips: 32-frame Qwen2.5-Omni-7B produces ~11,520 visual tokens plus audio, reserving 30.05 GiB VRAM and spending 59.9% of wall time on host decoding and preparation. In-LLM token pruners still decode and encode all 32 frames ($1.05\times$-$1.08\times$ speedup), while per-query semantic selectors add…

## 77. A Deep Dive into Privileged Critics for Agentic RL

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark, language model, large language
- 作者：Xintong Zhang, Yingqi Peng, Zicheng Liu, Wenhui Chen, Shuyi Ouyang, Zijian Zou, Guannan Zhang, Yuwei Wu, Zhi Gao, Hongwei Xue
- 链接：[arXiv](https://arxiv.org/abs/2612.46772) · [PDF](https://arxiv.org/pdf/2612.46772) · [HF](https://huggingface.co/papers/2612.46772)

Large language model (LLM) agents need accurate value estimates for effective and sample-efficient reinforcement learning (RL) on long-horizon tasks. Proximal Policy Optimization (PPO) relies on a critic to estimate expected returns and guide policy updates. With only a terminal reward, the critic must assess progress across interdependent decisions, yet interaction histories alone may not reveal how tasks are…

## 78. REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, coding, spec
- 作者：Yang Liu, Junhao Hu, Hongyan Chen, Huayi Jin, Canhui Chen, Guanjie Chen, Ruozhou He, Chenchen Hong, Tiancheng Hu, Nianqi Li, Anmin Liu, Yifei Liu, Yilong Luo, Mingxiao Ma, Bing Tian, Boyu Wang, Yuzheng Wang, Zhiyong Wang, Biao Zhang, Zhaokai Luo, Tao Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.46785) · [PDF](https://arxiv.org/pdf/2612.46785) · [HF](https://huggingface.co/papers/2612.46785)

Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved…

## 79. Step-Opt++: Evolutionary Data Synthesis and Solver-Verified Learning for LLM-Based Optimization Modeling

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, language model, large language, spec
- 作者：Junran Pan, Yang Wu, Yifan Zhang, Yang Huang, Ning Xu, Jian Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.46786) · [PDF](https://arxiv.org/pdf/2612.46786) · [HF](https://huggingface.co/papers/2612.46786)

Large Language Models have been increasingly applied to automated optimization modeling in Operations Research. However, three challenges limit their reliability on complex tasks: 1) existing training corpora are dominated by structurally simple formulations and offer limited exposure to problems involving intricate logical couplings, mixed-integer variables, or nonlinear terms; 2) generated solver code frequently…

## 80. AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Jiujiu Chen, Yazheng Liu, Sihong Xie, Hui Xiong
- 链接：[arXiv](https://arxiv.org/abs/2612.46789) · [PDF](https://arxiv.org/pdf/2612.46789) · [HF](https://huggingface.co/papers/2612.46789)

The strong reasoning capabilities of large language models (LLMs) enable LLM-based agents to solve complex reasoning tasks through interactions with external tools and knowledge base. These interactions incur token and latency costs, but their benefits vary across decisions. In knowledge graph reasoning under a limited action budget, uniform exploration effort can waste actions on clear relation choices while…

## 81. Understanding and Predicting Majority Voting Scaling Dynamics: A Probabilistic Perspective

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Yexiang Liu, Jie Cao, Zekun Li, Zhi Fang, Huaibo Huang, Ran He
- 链接：[arXiv](https://arxiv.org/abs/2612.46804) · [PDF](https://arxiv.org/pdf/2612.46804) · [HF](https://huggingface.co/papers/2612.46804)

Test-time scaling has been widely used to improve reasoning in large language models (LLMs) and multimodal LLMs. Existing studies mostly focus on scaling paradigms, whereas the effect of scaling configurations remains underexplored. In this paper, we systematically investigate majority voting scaling across 20 models, 5 prompting strategies, and 6 sampling parameter settings on 9 text-only benchmarks and 4…

## 82. TopoBound: From Pixel Proximity to Path Topology for Vision-Language Reasoning on Dense Maps

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, coding, planning
- 作者：Yixuan Wang, Pengyang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.46826) · [PDF](https://arxiv.org/pdf/2612.46826) · [HF](https://huggingface.co/papers/2612.46826)

Parsing network connectivity and planning valid routes from dense 2D urban maps inherently suffers from a misalignment between 2D pixel proximity and 1D path topology. Although recent vision-language models (VLMs) incorporate local zooming, external tools, or reinforcement learning (RL) post-training, they remain constrained by two bottlenecks: vision encoders aggregate features by pixel proximity rather than true…

## 83. Does Difficulty Survive Rewording? Formulation Sensitivity of LLM Difficulty Representations

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Riccardo Lunardi, Stefano Civelli, Kevin Roitero, Gianluca Demartini
- 链接：[arXiv](https://arxiv.org/abs/2612.46852) · [PDF](https://arxiv.org/pdf/2612.46852) · [HF](https://huggingface.co/papers/2612.46852)

Large language models (LLMs) have been shown to encode information about the difficulty of the problems they process. However, it remains unclear whether these representations capture the difficulty of the underlying problem or are sensitive to how that problem is formulated. In this work, we investigate the robustness of difficulty representations in LLMs under meaning-preserving paraphrases. Using 3,975…

## 84. LLMs Propose, Data Decide: Separating Language-Guided Proposal from Data-Grounded Verification in Equation Discovery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Debang Zhang, Haoyang Yu, Hanyuhe Zhang, Cheng Liu, Haozhe Jia, Lei Wang, Wenshuo Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46862) · [PDF](https://arxiv.org/pdf/2612.46862) · [HF](https://huggingface.co/papers/2612.46862)

Large language models (LLMs) are increasingly used in symbolic regression to propose equations from scientific text and observations. Nevertheless, proposing and fitting candidates is only half the task: a system must also decide when the data justify accepting an equation and ending the search. Existing systems rely on either global average-error thresholds, which ignore how error tolerances vary across equations…

## 85. Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Jingxian Shuai, Xiaobin Tan, Qirui Chen, Xufei Su, Quanxu Zhou, Dianmo Sheng, Shuangwu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46899) · [PDF](https://arxiv.org/pdf/2612.46899) · [HF](https://huggingface.co/papers/2612.46899)

As large language models (LLMs) increasingly power agentic systems, evaluating whether stated safeguards carry over to tool-mediated execution becomes important. This paper studies the stated-to-enacted Safety Gap: a discrepancy between an agent's stated safety stance and its enacted behavior. To make this discrepancy measurable, we introduce the Stated-Enacted Safety Alignment (SESA) Test. For each executable case,…

## 86. RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, coding, spec, planning
- 作者：Zixing Lei, Pei Lin, Haoyang Li, Anzhe Chen, Yichen Li, Gengze Zhou, Ye Wang, Chenxi Xiao, Ziyuan Jiao, Weixin Li, Siheng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46910) · [PDF](https://arxiv.org/pdf/2612.46910) · [HF](https://huggingface.co/papers/2612.46910)

Frontier vision-language models (VLMs) such as GPT-6-Astra can now select visual targets and generate end-effector poses from fresh observations. A key question is how to organize physical interaction so this capability executes reliably and improves via end-to-end reinforcement learning (RL). Policy-code scaffolds such as CaP-X delegate grounding and control to specialist models and motion primitives, leaving key…

## 87. MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, retrieval
- 作者：Aditya Jain, Anmol Pandey, Liang Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46914) · [PDF](https://arxiv.org/pdf/2612.46914) · [HF](https://huggingface.co/papers/2612.46914)

Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output…

## 88. TAVOS: Task-Aware Video Object Segmentation in Egocentric Vision

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, spec
- 作者：Julia Tomas-Barba, Alejandro Perez-Yus, Jesus Bermudez-Cameo
- 链接：[arXiv](https://arxiv.org/abs/2612.46920) · [PDF](https://arxiv.org/pdf/2612.46920) · [HF](https://huggingface.co/papers/2612.46920)

We introduce TAVOS (Task-Aware Video Object Segmentation), a new benchmark to evaluate a model's ability to ground objects through procedural reasoning. While current VOS benchmarks primarily focus on explicit linguistic descriptions, we argue that effective egocentric AI assistants must identify objects based on their functional relevance to high-level tasks even when those objects remain unmentioned in the…

## 89. RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding
- 作者：Mengjie Ren, Guozhao Mo, Xingyu Li, Jie Lou
- 链接：[arXiv](https://arxiv.org/abs/2612.46964) · [PDF](https://arxiv.org/pdf/2612.46964) · [HF](https://huggingface.co/papers/2612.46964)

Strong performance on static, final-state coding benchmarks does not guarantee reliable real-world assistance, where requirements and environments evolve across turns and intermediate failures can require supervision and rework. We introduce RealCodeBench, an interactive benchmark of 100 multi-turn scenarios reconstructed from recorded contributor-agent sessions. These scenarios jointly model engineering tasks,…

## 90. Hidden in the Picture: Can Agents Secretly Communicate Through Images?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, coding, spec
- 作者：Rohit Saxena, Pasquale Minervini
- 链接：[arXiv](https://arxiv.org/abs/2612.46990) · [PDF](https://arxiv.org/pdf/2612.46990) · [HF](https://huggingface.co/papers/2612.46990)

Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural phrases or random strings of matching length in SVG drawings, either choosing their own encoding scheme (free choice) or using an encoding type we…

## 91. MemResidue: Measuring Risk Propagation in Evolving Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, spec, retrieval
- 作者：Jingxian Shuai, Xiaobin Tan, Qirui Chen, Xufei Su, Quanxu Zhou, Dianmo Sheng, Shuangwu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.47006) · [PDF](https://arxiv.org/pdf/2612.47006) · [HF](https://huggingface.co/papers/2612.47006)

Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in Answer and Execution tracks, hides the original source after the first task, and pairs branches that retain or remove a generated memory…

## 92. Obstacle-Aware Quadruped Dribbling with Timed-Path Planning Among Moving Obstacles

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reinforcement learning, spec, planning
- 作者：Trishit Mondal, Ameya D. Jagtap
- 链接：[arXiv](https://arxiv.org/abs/2612.47032) · [PDF](https://arxiv.org/pdf/2612.47032) · [HF](https://huggingface.co/papers/2612.47032)

Legged robots that share space with people must cross difficult terrain, keep clear of moving objects and, in some tasks, carry an object along as they walk. Here we show that a single learned planner can serve two such skills on a quadruped: navigating obstacle courses and dribbling a soccer ball through them. The planner is a transformer that reads a short memory of onboard observations (terrain, surrounding…

## 93. ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, spec
- 作者：Chafik Moucharaf, Ashish Gupta, Prayush Adhikari
- 链接：[arXiv](https://arxiv.org/abs/2612.47041) · [PDF](https://arxiv.org/pdf/2612.47041) · [HF](https://huggingface.co/papers/2612.47041)

Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. Spilling weights to system RAM collapses speed to 3.3 tok/s. Yet shrinking the routed Mixture-of-Experts weights alone misses the bigger problem: 87.7% of the bytes read per token are non-MoE, while Python overhead, KV-cache growth, and recurrent-state rollback keep the…

## 94. DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Pei Ke, Jingye Wang, Maolin Sun, Lan Wang, Haitao Peng, Bosi Wen, Enping Hu, Ruyi Luo, Minlie Huang, Ke Qin
- 链接：[arXiv](https://arxiv.org/abs/2612.47046) · [PDF](https://arxiv.org/pdf/2612.47046) · [HF](https://huggingface.co/papers/2612.47046)

Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different LLMs remains lacking, which hinders researchers from model selection for specific domains and tasks. To address this challenge, we propose a…

## 95. Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language, coding, spec, retrieval
- 作者：Jikai Wang, Mingliang Zhang, Haolin Chu, Zixv Jiang, Tianyu Liu, Jiacheng Li, Jianchao Tan, Fengcun Li, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.47059) · [PDF](https://arxiv.org/pdf/2612.47059) · [HF](https://huggingface.co/papers/2612.47059)

Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard long-range evidence, whereas full-history drafters maintain an O(L) key-value (KV) cache that crowds out concurrent GPU requests or requires…

## 96. Rethinking Evaluation Awareness in LLMs: What are we Measuring?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language
- 作者：Darpan Aswal
- 链接：[arXiv](https://arxiv.org/abs/2612.47083) · [PDF](https://arxiv.org/pdf/2612.47083) · [HF](https://huggingface.co/papers/2612.47083)

Large language models can often recognise when they are being evaluated and deceptively `hide' their capabilities, undermining human oversight. Recent work monitors and steers this evaluation awareness (EA) with standard interpretability tools. However, such tools are only useful if EA benchmarks capture a representation that is disentangled from input confounds such as prompt register, concentrated for easy…

## 97. Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato's Key and the Rank of the World Conjecture

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Zida Liang, Wencai Ye, Wenjin Wu, Peng Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.47086) · [PDF](https://arxiv.org/pdf/2612.47086) · [HF](https://huggingface.co/papers/2612.47086)

Most interpretability methods inspect language models through collections of local probes or single-behavior interventions, making it difficult to study how a model's entire latent space supports ongoing computation. We introduce Synthetic Corpus Callosum, a generative affine relay that connects the early layers of one frozen language model to the upper layers of another through a single static affine map $z_t =…

## 98. Federated Multimodal Learning for Multilabel Thoracic Disease Classification with LLaVA-Med

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, coding, spec
- 作者：Deepti Gupta, Lulu Xie, Akshay Mhatre, Noujoud Nader, Lavanya Elluria, Jia Zou
- 链接：[arXiv](https://arxiv.org/abs/2612.47157) · [PDF](https://arxiv.org/pdf/2612.47157) · [HF](https://huggingface.co/papers/2612.47157)

Automated multilabel thoracic disease classification has substantial clinical value, yet multimodal data and patient privacy constraints complicate AI deployment. We present a federated multimodal learning framework for classifying 14 thoracic conditions using chest X-rays, free-text radiology reports, and structured patient metadata from MIMIC-CXR-JPG, MIMIC-CXR, and MIMIC-IV. We systematically benchmark two…

## 99. WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, spec
- 作者：Suhwan Choi, Jaeyoon Jung, Seonghu Jeon, Woojin Cheong, MinSeo Kim, Tongmin Kim, Jin Hyeon Kim, Junsu Kim, Kyochul Jang, Junhyeok Choi, Hyunkoo Lee, Seungryong Kim, Youngjae Yu, Sunghwan Hong, Yunsung Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.47164) · [PDF](https://arxiv.org/pdf/2612.47164) · [HF](https://huggingface.co/papers/2612.47164)

Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0, a compact 9B VLM trained in simulation to remember, reason and act. It remembers evidence that is no longer visible,…

## 100. Starve the MLP, Feed the Attention: Resolving Vision-Knowledge Conflicts in VideoLLMs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Chanyong Yoon, Youngmin Kim, Seong Jae Hwang
- 链接：[arXiv](https://arxiv.org/abs/2612.46193) · [PDF](https://arxiv.org/pdf/2612.46193) · [HF](https://huggingface.co/papers/2612.46193)

Modern video models have significantly advanced the field of video understanding. However, as these models generate responses, they overly depend on intrinsic textual priors rather than actual visual evidence, fundamentally restricting their performance. This over-reliance, called \emph{vision-knowledge conflicts}, is especially evident in videos depicting counterfactual physics, where models hallucinate standard…

## 101. XBench: Benchmarking Cross-Paradigm Generalization in AI-Generated Image Detection

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Yu Pan, Jia Wu, Liwei Yao, Senyuan Shi, Zeheng Wang, Jiayu Zhang, Ghada Khoriba, Jun Wang, Ajay Kumar, Zitong Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.46206) · [PDF](https://arxiv.org/pdf/2612.46206) · [HF](https://huggingface.co/papers/2612.46206)

AI-generated image detection has made substantial progress, yet existing evaluations focus largely on established generation paradigms and commercial-generator samples. Promising alternatives, including autoregressive, recursive, MeanFlow, and drifting models, remain less explored, leaving detector preferences across generation mechanisms and sources insufficiently understood. We introduce XBench, a collection of…

## 102. BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark
- 作者：Dahui Gao, Kewei Shi, Meishan Guo, Lu Liu, Ruonan Wu, Xiangrui Hou, Jiayi Zhou, Chaozhuo Li, Chenhao Yu, Yaodong Yang, Wei Cui, Bowen Qin, Xi Wang, Jiakang Liu, Wenxuan Song, Boyuan Chen, Yuhao Zhang, Huanran Wang, Huan Yang, Shaqi Luo, Guocai Yao, Pengwei Wang, Zhiwei Yu, Yance Jiao, Zhe Lin, Haoyu Zhu, Guozheng Li, Bingqing Wei, Yuanchen Su, Junyang Shu, Yuanzhi Liu, Shuo Zhang, Yuxuan Zhang, Ruining Chang, Tairan Peng, Jingbin Wang, Yufei Liao, Changwen Dong, Yongtao Wang, Kongming Liang, Zheqi He, Xuejing Li, Ying Liu, Jingshu Zheng, Haiyu Xu, Wenting Zhang, Borong Zhang, Tianlin Huo, Ziyuan He, Yuwan Liu, Zhaoxing Ren, Chenyang Zhao, Boning Zhao, Ruoxuan Feng, Di Hu, Wanyue Zhang, Shuo Ren, Han Dong, Zhi Lu, Yang Yang, Qiwei Ye, Chongxuan Li, Hongyang Li, Huazhe Xu, Bo An, Jun Wang, Yonghua Lin, Zhongyuan Wang, Tiejun Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.46224) · [PDF](https://arxiv.org/pdf/2612.46224) · [HF](https://huggingface.co/papers/2612.46224)

High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, efficiency, cost-effectiveness, safety, stability, and continual learning. We introduce REAL (Real-World Physical AI Evaluation Arena & Leaderboard), a unified framework for diagnosing Physical AI capabilities. REAL organizes 55 capabilities into…

## 103. Forecast: Today's Query Is Tomorrow's Key

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, retrieval
- 作者：Choo Sin Wai, Dake Zhong, Jingye Zhang, Zirong Ding, Kangjie Chen, Dongbin Zhang, Zhifang Liu, Yu Zhang, Boyang Wang, Haoqian Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.46228) · [PDF](https://arxiv.org/pdf/2612.46228) · [HF](https://huggingface.co/papers/2612.46228)

Delta-rule recurrent language models update a fixed-size memory matrix using the residual between a target and the value retrieved at a write key. Because the arriving token participates in constructing that key, the update residual can vanish even when the preceding query failed to predict the incoming observation, decoupling memory updates from actual prediction errors. Inspired by innovations in classical…

## 104. When Can We Stop Evaluating a Large Language Model? Synchronous Elimination and Optimal Query Costs on Finite Benchmarks

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Zhikai Jia, Qiufen Xia
- 链接：[arXiv](https://arxiv.org/abs/2612.46254) · [PDF](https://arxiv.org/pdf/2612.46254) · [HF](https://huggingface.co/papers/2612.46254)

Evaluating large language models typically requires every model to answer every benchmark question. To select the best model, we can stop evaluating a candidate once we have enough evidence to rule it out. Existing methods exploit correlations by asking models the same questions. We observe that when strong models err on different questions, their average score can be more stable than any individual score. We…

## 105. Concentration Beyond Low-Price Opportunities: Evidence and Mitigation of LLM Agent-Induced EV Charging Co-Starting

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language
- 作者：Yulin Song, Chenxi Sun, Jianwei Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.46279) · [PDF](https://arxiv.org/pdf/2612.46279) · [HF](https://huggingface.co/papers/2612.46279)

Electric-vehicle (EV) charging co-starting concentrates charging load within a short time interval. We examine whether large language model (LLM)-based scheduling agents amplify this concentration beyond co-starting driven by shared low prices. A replay of 312 tasks from four households shows that LLM agents increase co-starting. We find that one-shot selection and the order of input candidates for LLM agents affect…

## 106. Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark
- 作者：Biao Shi, Zhongxin Huang, Xing Zhang, Ke Sun, Chao Gao, Fengshuo Bai, Lei Ma, Yanna Wang, Hongming Zhang, Bo Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.46393) · [PDF](https://arxiv.org/pdf/2612.46393) · [HF](https://huggingface.co/papers/2612.46393)

Scaling artificial intelligence requires increasingly capable and energy-efficient chips. Rising hardware complexity, full-flow verification demands, and costly, irreversible tape-outs at advanced nodes strain engineering capacity. These pressures motivate a shift from AI-assisted electronic design automation (EDA) toward recursive self-improvement (RSI), in which design agents can modify the mechanisms that govern…

## 107. Where Should Capacity Go? Rethinking Channel Pruning in Mixture-of-Experts Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model
- 作者：Xinpei Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.46404) · [PDF](https://arxiv.org/pdf/2612.46404) · [HF](https://huggingface.co/papers/2612.46404)

Intra-expert channel pruning reduces memory consumption and per-token computation in mixture-of-experts (MoE) language models while preserving the pretrained router and all experts. However, existing methods often adopt uniform expert widths or couple capacity allocation with calibration statistics, leaving underexplored how capacity should be distributed under an exact global pruning budget. We propose HARP, a…

## 108. Deterministic Addresses Constrain Reads, Not Ordinary Writes: Deletion Boundaries in Conditional-Memory Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, spec
- 作者：Nikolaos Komianos, Pranadarth Prakash
- 链接：[arXiv](https://arxiv.org/abs/2612.46491) · [PDF](https://arxiv.org/pdf/2612.46491) · [HF](https://huggingface.co/papers/2612.46491)

Conditional-memory language models retrieve from deterministic n-gram addresses. We ask whether erasing those rows removes a learned mapping while preserving another. We fit rare-string, single-token continuations in pretrained Pythia (410M, 1.4B) and Qwen2.5 (0.5B, 1.5B) with retrofitted memory, then test storage with component swaps and controlled row interventions. In Pythia, the adapted backbone retains the…

## 109. Large Language Measurement: Stability and Validity in LLM-Assisted Text Coding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding
- 作者：Margaret J. Foster
- 链接：[arXiv](https://arxiv.org/abs/2612.46497) · [PDF](https://arxiv.org/pdf/2612.46497) · [HF](https://huggingface.co/papers/2612.46497)

Researchers increasingly use large language models (LLMs) to code text. However, validating the resulting data remains expensive and reintroduces the bottleneck of human attention. One solution to this scaling problem is to look for validation signals that do not require human annotation, such as consistency across coding runs and models. We test how informative these signals are in corpora that span medicine, law,…

## 110. GrC-SAM2: Granularity-Driven Sequential Three-Way Decisions for SAM Mask Refinement

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Qiyang Yu, Yu Fang, Fan Min, Xin Wang, Yan Chen, Xiaoqi Pang
- 链接：[arXiv](https://arxiv.org/abs/2612.46537) · [PDF](https://arxiv.org/pdf/2612.46537) · [HF](https://huggingface.co/papers/2612.46537)

Initial masks from promptable foundation models, such as SAM and SAM2, often contain co-occurring false positives and false negatives despite high overall accuracy. Global re-decoders risk eroding accurate interiors, whereas thresholding static error maps cannot separate decisive local edits from ambiguities that warrant finer inspection. We propose GrC-SAM2 (Granular-Computing for SAM2), a granularity-driven…

## 111. ExecSafe: Benchmarking and Verifying Code Interpreter Agent Safety Beyond Harmless Outcomes

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Zhiyu Shen, Wujun Shi, Jiyuan Liu, Bowen Song, Yanghui Rao
- 链接：[arXiv](https://arxiv.org/abs/2612.46545) · [PDF](https://arxiv.org/pdf/2612.46545) · [HF](https://huggingface.co/papers/2612.46545)

Code interpreter (CI) agents complete tasks by running Python across files and local services, where what code can reach often exceeds what a task authorizes. CI safety benchmarks often test how agents respond to harmful requests or prompt injections. On benign tasks, however, outcome-based evaluation can miss unauthorized attempts when OS permissions prevent realized harm. To evaluate agent behavior at scale, we…

## 112. Non-Orthogonal Binary Hypercube Quantization for Discrete Visual Tokenization

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Wenxin Li, Anzhe Jiang, Qi Gao, Yin Ma, Hai Wei, Kai Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.46560) · [PDF](https://arxiv.org/pdf/2612.46560) · [HF](https://huggingface.co/papers/2612.46560)

Scaling discrete visual tokenizers to $2^b$ states from $b$ bits/token trades off memory compactness against codebook geometry. Explicit vector quantization incurs $O(2^b D)$ lookup overhead and collapse, while lookup-free quantizers (FSQ, LFQ, BSQ) restrict codewords to axis-aligned or orthonormal spherical lattices with coordinatewise signs. We introduce Non-Orthogonal Binary Hypercube Quantization, synthesizing…

## 113. Beyond SDK Upgrades: Migration Responses and Protocol Support in the MCP Ecosystem

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Daniel Ogenrwot, Woojoong Kim, John Businge
- 链接：[arXiv](https://arxiv.org/abs/2612.46586) · [PDF](https://arxiv.org/pdf/2612.46586) · [HF](https://huggingface.co/papers/2612.46586)

The Model Context Protocol (MCP) connects applications built on large language models to external tools and data. Its 2026-07-28 revision shipped with v2 of the official Python and TypeScript SDKs. We mined 32,939 GitHub repositories for v2 adoption signals, v1 ceilings, and source-inferred protocol support. Existing TypeScript server entry points retain legacy behavior after an upgrade. Manual inspection confirmed…

## 114. PhotonBench: One LLM Call Is Worth a Thousand Simulations in Photonic Design

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, spec
- 作者：Peixuan Yang, Haoran Wang, Zichen Yang, Ziyue Zeng, Hanfan Xie, Suting Hou, Shenjian Zhang, Yiwen Ma, Xinhong Chen, Chun Zhao, Jiaqi Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.46612) · [PDF](https://arxiv.org/pdf/2612.46612) · [HF](https://huggingface.co/papers/2612.46612)

Asking a language model once can help a design optimiser more than raising its budget from 100 to 1,000 simulations. We show this on PhotonBench, a set of 64 silicon-photonic design tasks that range from one ring resonator to a routed multi-channel chip. Language-model agents solve such tasks with few simulations, but they usually also read names, units and a specification, while an optimiser receives only numbers;…

## 115. Draft Sparse Attention for Parallel Speculative Decoding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：coding, spec, retrieval
- 作者：Ze Feng, Sen Yang, Tengfei Yu, Lei Xiong, Guibin Wang, Wankou Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.46644) · [PDF](https://arxiv.org/pdf/2612.46644) · [HF](https://huggingface.co/papers/2612.46644)

Parallel speculative decoding accelerates autoregressive generation through drafting and verification. However, the drafting latency still increases with context length. Although the common solution, Sliding Window Attention, could address this computational overhead, it may discard long-range information and reduce the acceptance length. In this work, we propose DSparse, a target-aligned sparse attention mechanism…

## 116. The Canonical Subspace Hypothesis: A Persistent Low-Rank Geometry for LLM Generation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Firas Laakom, Haobo Chen, Jürgen Schmidhuber, Yuheng Bu
- 链接：[arXiv](https://arxiv.org/abs/2612.46713) · [PDF](https://arxiv.org/pdf/2612.46713) · [HF](https://huggingface.co/papers/2612.46713)

Large language models predict the next token from vocabularies exceeding \(10^5\) tokens, suggesting an extremely high-dimensional output space. Yet it remains unclear whether their predictive distributions exploit this enormous space, or instead vary within a much smaller structure as context varies. We develop a spectral framework that characterizes this geometry directly in probability space. By separating the…

## 117. Investigating Memorization of Training Data in Large Language Models for Personalized Federated Learning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Tinnakit Udsa, Natnasa Lertmahakul, Can Udomcharoenchaikit, N. Asokan, Sarana Nutanong, Norrathep Rattanavipanon
- 链接：[arXiv](https://arxiv.org/abs/2612.46765) · [PDF](https://arxiv.org/pdf/2612.46765) · [HF](https://huggingface.co/papers/2612.46765)

Large language models (LLMs) are known to memorize portions of their training data, raising confidentiality and copyright concerns. While memorization in federated learning (FL) has recently gained attention, it remains unexplored in personalized federated learning (pFL), where each client learns a model tailored to its local data. Existing FL definitions and measurement techniques do not directly apply to pFL due…

## 118. Large language models reflect clinical relatedness and social stigma, not patient-perceived illness control

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Sangzin Ahn
- 链接：[arXiv](https://arxiv.org/abs/2612.46770) · [PDF](https://arxiv.org/pdf/2612.46770) · [HF](https://huggingface.co/papers/2612.46770)

Medical sociology distinguishes clinical pathology (disease), social judgment (sickness), and first-person experience (illness). Large language models (LLMs) can be prompted for these perspectives, yet whether role prompting captures social stigma or patient experience remains unclear. Ten LLMs chose which of two conditions was closer to a reference condition, with five text encoders as unprompted embedding…

## 119. Keep What You Know, Fix As You Go: Evolving Vision-Language-Action Models Beyond Demonstrations

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Mingxi Jiang, Zikang Chen, Xinran Yu, Yasutaka Narazaki, Ziying Song
- 链接：[arXiv](https://arxiv.org/abs/2612.46774) · [PDF](https://arxiv.org/pdf/2612.46774) · [HF](https://huggingface.co/papers/2612.46774)

Self-training from verifiable outcome rewards has substantially improved the reasoning capabilities of large language models, yet directly applying this paradigm to recursive self-improvement (RSI) of generalist Vision-Language-Action (VLA) policies often induces performance degradation and skill forgetting. We trace this collapse to two coupled mechanisms: binary outcomes confound valid prefixes with…

## 120. Reading Behavior from Frozen Video Tokens via Structured Slot Readouts

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, retrieval
- 作者：Yiwen Zhu, Shuo Liu, Jinyi Liu, Haonan Ye, Shuang Liu, Jing-Wen Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.46810) · [PDF](https://arxiv.org/pdf/2612.46810) · [HF](https://huggingface.co/papers/2612.46810)

How should a supervised readout aggregate frozen video tokens to recognize the same behavior when the manipulated object changes? Standard readouts either pool spatial patches before temporal modeling or mix verb and noun supervision in one vector, weakening cross-noun retrieval -- ranking same-verb clips after excluding candidates sharing the query object (CN-mAP). We propose Structured Slot Readouts (SSR) on…
