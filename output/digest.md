# 每日 AI 论文

生成时间：2027-01-01 06:55 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations

- 分数：36.0  ·  HF 赞：108  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model, spec
- 作者：Suhwan Choi, Jaeyoon Jung, Seonghu Jeon, Woojin Cheong, MinSeo Kim, Tongmin Kim, Jin Hyeon Kim, Junsu Kim, Kyochul Jang, Junhyeok Choi, Hyunkoo Lee, Seungryong Kim, Youngjae Yu, Sunghwan Hong, Yunsung Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.47164) · [PDF](https://arxiv.org/pdf/2612.47164) · [HF](https://huggingface.co/papers/2612.47164)

Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0, a compact 9B VLM trained in simulation to remember, reason and act. It remembers evidence that is no longer visible,…

## 2. SkyCUA: Towards Real-Time Computer-Use Agents

- 分数：36.0  ·  HF 赞：49  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, language model
- 作者：Yuhan Guo, Pengfei Wang, Qiankun Shi, Feng Ji, Wang Qi, Yidong He, Sicong Xie, Guannan Zhang, Xin Jin, Wenjun Zeng
- 链接：[arXiv](https://arxiv.org/abs/2612.48821) · [PDF](https://arxiv.org/pdf/2612.48821) · [HF](https://huggingface.co/papers/2612.48821)

Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared frozen backbone. First, learned thinking slots and structured heads let a fast policy predict clicks in one forward pass. Second, we distill a…

## 3. Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use

- 分数：36.0  ·  HF 赞：45  ·  来源：huggingface
- 兴趣命中：agent, long context, reinforcement learning, evaluation, language model, large language
- 作者：Zhixiang Wei, Yongxiang Hua, Yunhang Shen, Zhangquan Chen, Mingkong Tang, Haodong Lin, Zewen Ding, Zhouyang Jiang, Kai Wang, Deqiang Jiang, Yinsong Liu, Xin Li, Haoyu Cao, Zhengye Zhang, Shizhuo Hou, Cankun Guo, Jinliang Zeng, Hongze Shen, Xinghua Jiang, Shuangyin Liu, Kun Yin, Ke Li, Di Yin, Qianyu Li, Zhongpeng Cai, Bing Liu, Yunfei Wu, Xiaotian Li, Yanqiu Qu, Peng Li, Yi Zhang, Zhaoxu Zhong, Shunxing Zhong, Kaijing Chen, Huijun Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.48633) · [PDF](https://arxiv.org/pdf/2612.48633) · [HF](https://huggingface.co/papers/2612.48633)

We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, and existing efforts follow two routes: CLI-oriented agents act through shells, scripts, and command-line tools, whereas GUI-oriented agents…

## 4. Omni Agents' Last Exam

- 分数：34.0  ·  HF 赞：94  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Jiahao Wang, Yize Zhang, Yukai Huang, Tong Wu, Qize Yang, Jiafu Tang, Zhongmou Ji, Jiaming Wang, An Ping, Junxian Zhang, Yinlong Zhou, Siyi Xie, Bofan Hua, Yiyan Ji, Jiangtao Wu, Yuxuan Wang, Jin Xu, Dayiheng Liu, Jiaheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.48994) · [PDF](https://arxiv.org/pdf/2612.48994) · [HF](https://huggingface.co/papers/2612.48994)

While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question answering, software tasks without joint audio-visual necessity, or isolated media edits, failing to capture the…

## 5. Reelvolve: Recursively Self-Evolving Code-Video Agents

- 分数：34.0  ·  HF 赞：76  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.45391) · [PDF](https://arxiv.org/pdf/2612.45391) · [HF](https://huggingface.co/papers/2612.45391)

Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a…

## 6. Learning the dynamics of clinical trajectories during hospitalization

- 分数：30.0  ·  HF 赞：66  ·  来源：huggingface
- 兴趣命中：retrieval
- 作者：The LYNIC Project Team
- 链接：[arXiv](https://arxiv.org/abs/2612.47620) · [PDF](https://arxiv.org/pdf/2612.47620) · [HF](https://huggingface.co/papers/2612.47620)

Modern healthcare generates vast amounts of heterogeneous clinical data, yet integrating these data into unified patient representations that generalize across clinical tasks remains a fundamental challenge. During hospitalization, this challenge is compounded by the high temporal density and irregular timing of diverse clinical observations and therapeutic interventions. Here we present LYNIC, a medical world model…

## 7. PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

- 分数：28.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Yawen Luo, Nanxuan Zhao, Ziwen Chen, Difan Liu, Haitian Zheng, Krishna Kumar Singh, Yiran Xu, Tianfan Xue
- 链接：[arXiv](https://arxiv.org/abs/2612.47191) · [PDF](https://arxiv.org/pdf/2612.47191) · [HF](https://huggingface.co/papers/2612.47191)

Existing unified multimodal models (UMMs) struggle with fine-grained image generation and editing, such as multi-object composition and precise spatial manipulation. This limitation mainly stems from an internal capability disconnect: although the understanding tower exhibits strong visual grounding and planning, UMMs lack an effective mechanism to transfer these priors to the generation tower for precise synthesis.…

## 8. VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout

- 分数：25.0  ·  HF 赞：26  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Kuang Wang, Yunxin Li, Zhaokai Sun, Zhenyu Liu, Yitian Rong, Longteng Zhao, Taihua Chen, Xuanyu Zhang, Yunrong Ma, Shuhan Zhang, Zhengjun Yue, Baotian Hu, Min Zhang, Haizhou Li
- 链接：[arXiv](https://arxiv.org/abs/2612.46430) · [PDF](https://arxiv.org/pdf/2612.46430) · [HF](https://huggingface.co/papers/2612.46430)

Multimodal assistants are evolving toward full-duplex, omni interaction--seeing, listening, and speaking concurrently. Yet large-scale open datasets that capture the continuous alignment between ongoing speech and evolving visual scenes remain scarce. To bridge this gap, we introduce VisualFD, a scalable framework for synthesizing audio-visual full-duplex dialogue from real-world videos. We curate videos suitable…

## 9. R-DiT: Recursive Diffusion Transformers

- 分数：24.5  ·  HF 赞：25  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Hojung Jung, Youngrok Park, Sihyun Yu, Jaehyeong Jo, Sangwon Jang, Juhyeong Kim, Sangmin Bae, Se-Young Yun
- 链接：[arXiv](https://arxiv.org/abs/2612.48479) · [PDF](https://arxiv.org/pdf/2612.48479) · [HF](https://huggingface.co/papers/2612.48479)

Diffusion models have primarily scaled along two axes: increasing the number of model estimations and increasing the capacity of the denoiser. The former exhibits diminishing returns as sampling depth grows, while the latter improves generation at the cost of increasingly large parameter and memory footprints. We introduce Recursive Diffusion Transformer (R-DiT), which introduces recursion depth as an additional…

## 10. VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code

- 分数：23.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model, large language, spec
- 作者：Hongcheng Gao, Zelin Zheng, Alex Zhou, Jay Zhu, Shijia Ge, Yazhe Wang, Xiping Li, Jianshu Zeng, Di Wu, Lingyu He, Sihang Wu, Xiao He
- 链接：[arXiv](https://arxiv.org/abs/2612.48731) · [PDF](https://arxiv.org/pdf/2612.48731) · [HF](https://huggingface.co/papers/2612.48731)

Current approaches to reinforcing physical understanding in multimodal large language models (MLLMs) follow two tracks: physical question answering (QA) training and agentic robot training. The former scales easily but lacks physical interaction; the latter enables physical interaction, yet couples supervision to specific embodiments, scenes, and tasks, limiting generalization and scalability. We bridge this gap…

## 11. Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?

- 分数：22.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：memory, reasoning
- 作者：Xiaoyang Chen, Zefeng He, Xinyu Zhang, Yunkai Chai, Dehong Zheng, Jingyi Yang, Tong Zhu, Yafu Li, Yun Luo, Yu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.45939) · [PDF](https://arxiv.org/pdf/2612.45939) · [HF](https://huggingface.co/papers/2612.45939)

Looped Transformers repeatedly apply a shared block of layers per token, which inherently entails parameter reuse. Although recent looped LLMs report higher accuracy alongside shorter Chain-of-Thought (CoT) responses, prior studies do not isolate the effect of parameter reuse, leaving open whether parameter reuse itself yields these gains. Across six open-weight models under an identical long-CoT SFT setup, we test…

## 12. Dory2.0 4B: A Looped Language Model That Teaches Itself

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：memory, benchmark, language model, coding, spec
- 作者：Faisal Ladhak, Shantanu Acharya, Adi Renduchintala, Brian Chmiel, Santiago Akle Serano, Simeng Sun, Krishna C Puvvada, Boris Ginsburg
- 链接：[arXiv](https://arxiv.org/abs/2612.47240) · [PDF](https://arxiv.org/pdf/2612.47240) · [HF](https://huggingface.co/papers/2612.47240)

We present Dory2.0, a 4B-parameter looped language model whose accuracy improves with the number of loops per token. Dory2.0 is a hybrid model that combines Gated DeltaProduct and attention layers and applies a shared recurrent block one to four times, allowing a single checkpoint to serve multiple inference compute budgets without adding parameters. Its looping mechanism includes an adaptive-delta update that…

## 13. WorldBind: Surfel-Anchored Memory for Persistent World Generation

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：memory, benchmark, retrieval
- 作者：Zijie Wu, Wenbo Hu, Wangbo Yu, Kunhao Liu, Menghan Xia, Ying Shan, Xiang Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.47186) · [PDF](https://arxiv.org/pdf/2612.47186) · [HF](https://huggingface.co/papers/2612.47186)

Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations. Existing explicit 3D memories associate surfaces by noisy 3D proximity and suffer from false splits/merges and in-place overwriting, whereas retrieval-based memories lack consistent 3D surface alignment across novel views and accumulate drifted revisit observations that…

## 14. GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model, coding, spec
- 作者：Jianlei Chang, Weiyu Guo, Xiangyu Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.44628) · [PDF](https://arxiv.org/pdf/2612.44628) · [HF](https://huggingface.co/papers/2612.44628)

Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited generalization remain key challenges. Under binary terminal rewards, group relative policy optimization (GRPO) suffers from two sources of…

## 15. webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Xuanwang Zhang, Yuteng Han, Xinyu Liu, Junze Zhu, Kaiyuan Peng, Yumeng Zhang, Kunze Meng, Yanquan Chen, Mingyu Pei, Zheng Ma, Lewei Lu, Zhen Wu, Xinyu Dai
- 链接：[arXiv](https://arxiv.org/abs/2612.44359) · [PDF](https://arxiv.org/pdf/2612.44359) · [HF](https://huggingface.co/papers/2612.44359)

Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repositories, yet building complete real-world applications from scratch remains an open challenge. Existing software-development benchmarks assess only partial aspects of this capability through requirement-driven generation and screenshot-based interface cloning. Their evaluations emphasize visual…

## 16. DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models

- 分数：20.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Junyu Zhang, Mingtong Zhang, Runpei Dong, Xialin He, Edison Zhu, Yuchen Zhou, Saurabh Gupta, C. Karen Liu, Dhruv Shah, Huan Zhang, Jiayuan Mao
- 链接：[arXiv](https://arxiv.org/abs/2612.51192) · [PDF](https://arxiv.org/pdf/2612.51192) · [HF](https://huggingface.co/papers/2612.51192)

We aim to unlock the full potential of world-action models (WAMs) in transferring their rich video knowledge of physical interactions and language grounding to robotic actions, particularly for generalization to unseen tasks. Our approach builds on two insights: (1) adapting WAMs to imagine successful video futures can also improve their action predictions, and (2) the correctness of imagined videos is easier to…

## 17. Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, tool use, language model, planning
- 作者：Weifeng Lin, Xuecheng Wu, Ruiqi Yan, Chaojun Ni, Haotian Hou, Ganlong Zhao, Yuning Zhang, Yufei Liu, Hao Li, Huangxuan Lin, Xuanyao Tian, Yitao Huang, Siyuan Huang, Jianbo Liu, Xiaogang Wang, Hongsheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.47935) · [PDF](https://arxiv.org/pdf/2612.47935) · [HF](https://huggingface.co/papers/2612.47935)

Robot Use Agents (RUAs) enable vision-language models (VLMs) to control robots through closed-loop planning, tool use, and verification, but calling a large VLM at every control step is slow and costly. Pairing a frontier VLM (System 2) with a fast action policy (System 1) promises lower runtime and cost, yet existing hierarchical RUAs still face instruction mismatch, frequent and costly VLM verification, and poor…

## 18. Learning Motion Correspondence for Generative Line-Art Inbetweening

- 分数：19.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Yinhan Zhang, Xuyi Yang, Haoran Mo, Yue Ma, Zeyu Wang, Anyi Rao
- 链接：[arXiv](https://arxiv.org/abs/2612.47616) · [PDF](https://arxiv.org/pdf/2612.47616) · [HF](https://huggingface.co/papers/2612.47616)

Generating intermediate frames from keyframes can reduce the manual workload of hand-drawn animation, but it requires preserving clean lines during the transition to support downstream applications. Sparse line structures make reliable endpoint correspondence challenging, and even correctly matched endpoints leave the motion trajectories. We present SketchInbetween, a generative line-art inbetweening framework that…

## 19. InMem: Your VLM Already Knows What to Remember in Streaming Video

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Jingyang Chen, Chao Huang, Xianming Hu, Shaojie Zhang, Ruoceng Zhang, Jie Zhang, Kai Zhang, Pei Fu, Jian Luan
- 链接：[arXiv](https://arxiv.org/abs/2612.28931) · [PDF](https://arxiv.org/pdf/2612.28931) · [HF](https://huggingface.co/papers/2612.28931)

Streaming video understanding requires retaining visual history before future queries are known and identifying relevant evidence once they arrive. We present InMem, a framework that uses a frozen answering model's forward representations to organize history and backward prediction signals to guide evidence selection. During streaming, InMem detects event transitions in decoder hidden states and groups frames into…

## 20. Harvesting SWE Benchmarks from Wild Vibe Coding Sessions

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Ao Lu, Yuanhao Zeng, Shaocheng Lan, Sijie Xu, Jiacheng Bao, Kuang Yan, Heng Lin, Kan Ren
- 链接：[arXiv](https://arxiv.org/abs/2611.02440) · [PDF](https://arxiv.org/pdf/2611.02440) · [HF](https://huggingface.co/papers/2611.02440)

Development teams need reproducible tasks from their own repositories and workflows to evaluate coding agents. While conversational developer-agent collaboration ("vibe coding") leaves behind abundant interaction logs, these raw records are noisy and fragmented across turns and sessions, obscuring true task boundaries. We present SessionFarmer, an automated framework that harvests wild coding sessions into…

## 21. TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：tool use, reasoning, evaluation, benchmark
- 作者：Chak-Wing Mak, Zewen Yang, Xiaojie Zhang, Guanyu Zhu, Yuhan Rui, Yu-Kai Wang, Yinyu Wu, Chuyao Fu, Kuangzhi Ge, Shengjie Gao, Kevin Zhang, Xiaowei Chi, Yike Guo, Sirui Han, Shanghang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.47800) · [PDF](https://arxiv.org/pdf/2612.47800) · [HF](https://huggingface.co/papers/2612.47800)

Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically grounded benchmark for contact-rich, long-horizon bimanual manipulation, in which actions alter object contacts, structural stability, and…

## 22. From Pixels to Sounds -- Towards Native Omni-Modal Understanding

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Ningning Wang, Zhiyuan Han, Wenwen Tong, Hewei Guo, Haiwen Diao, Jiahao Wang, Lewei Lu, Ziwei Liu, Beier Zhu, Xun Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.46057) · [PDF](https://arxiv.org/pdf/2612.46057) · [HF](https://huggingface.co/papers/2612.46057)

Omni-modal understanding requires jointly modeling modality-specific information and cross-modal relationships. While existing models typically rely on separate modality encoders, how to capture fine-grained temporal and semantic relationships within a native architecture remains underexplored. We introduce NEO-Omni, a native omni-modal model that enables cross-modal interactions to emerge directly from audio,…

## 23. CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, language model, large language
- 作者：Alexander Weers, Daniel Rueckert, Martin J. Menten
- 链接：[arXiv](https://arxiv.org/abs/2612.36549) · [PDF](https://arxiv.org/pdf/2612.36549) · [HF](https://huggingface.co/papers/2612.36549)

Reinforcement learning with verifiable rewards (RLVR) is a simple and effective recipe for improving the reasoning capabilities of large language models, but its sequence-level rewards provide only a coarse signal for credit assignment. Cheaper alternatives to process reward models and Monte Carlo sampling use the likelihood of the correct answer as a prefix-level signal, but this likelihood also reflects spurious…

## 24. Compiling Omni-Modality via Unified Programmatic Representation

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, language model, large language, spec
- 作者：Yanlin Li, Hongzhan Lin, Meng Luo, Mong-Li Lee, Wynne Hsu
- 链接：[arXiv](https://arxiv.org/abs/2612.48314) · [PDF](https://arxiv.org/pdf/2612.48314) · [HF](https://huggingface.co/papers/2612.48314)

Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over into every output. However, unified models leave the two semantically misaligned, while agentic systems connect them through prompts whose…

## 25. StreamingR2V: Towards Long and Interactive Reference-to-Video Generation

- 分数：17.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Yiyang Cai, Nan Chen, Rongchang Xie, Dengsheng Chen, Junwen Pan, Chunyang Jiang, Xinyu Liu, Zihao Wang, Chang Liu, Wenhan Luo, Yike Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.46912) · [PDF](https://arxiv.org/pdf/2612.46912) · [HF](https://huggingface.co/papers/2612.46912)

Reference-to-video (R2V) generation renders user-specified subjects faithfully, but only within a short clip whose reference set is fixed before generation begins. In practice, however, subjects often enter or leave partway through a shot, and users need interactive control over the cast as the video unfolds over a long horizon. We therefore extend R2V to Streaming Reference-to-Video (SR2V), which keeps the horizon…

## 26. OCR Without Neural Nets

- 分数：17.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Xingsong Ye, Yanglin Huang, Pinxuan Chen, Yuanjie Chen, Zhixian Li, Jinzheng Li, Zhiheng Li, Chenyu Mu, Linnan Zhao, Haojie Zhang, Chenmin Yu, Weiyao Zhang, Yunyan Xiao, Conghan Yue, Shijie Li
- 链接：[arXiv](https://arxiv.org/abs/2612.47867) · [PDF](https://arxiv.org/pdf/2612.47867) · [HF](https://huggingface.co/papers/2612.47867)

Deep learning has transformed optical character recognition (OCR), yet much of the process by which a machine reads remains hidden inside a black box. OCR Without Neural Nets is an ambitious experiment in making the entire act of reading open to inspection. We return to classical image processing to explore how far we can take a simple visual intuition. The shapes of characters and the spaces between them provide…

## 27. Instant-RUA: Less Reasoning through Skill and Program Reuse

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, coding, spec
- 作者：Kangjie Chen, Xiangyu Li, Boyi Sun, Wenxuan Zeng, Choo Sin Wai, Dake Zhong, Puyi Wang, Jinlong Wang, Dongbin Zhang, Yu Zhang, Xianming Liu, Boyang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.46283) · [PDF](https://arxiv.org/pdf/2612.46283) · [HF](https://huggingface.co/papers/2612.46283)

Robot-use agents (RUAs) reduce latency through speculative decoding or by overlapping inference with motion. Yet they may still plan the same task from scratch each time. Instant-RUA shifts the focus from faster reasoning to less reasoning. It reuses successful programs by aligning each contact independently and calls a language model when transfer or local repair fails. With a fixed library and geometric skills, it…

## 28. Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Kishan Panaganti, Zixun Huang, Haitao Mi, Leowei Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.48151) · [PDF](https://arxiv.org/pdf/2612.48151) · [HF](https://huggingface.co/papers/2612.48151)

Multi-turn reasoning agents must coordinate information gathering and action execution to complete a task. Learning from their own interactions requires preserving episode-level feedback across long histories that mix policy actions with environment observations. We introduce Multi-Turn FlowBalance and Multi-Turn FlowRL for outcome-grounded self-improvement. Both methods score only policy actions against a frozen…

## 29. BlenderWorks: Can Multimodal Agents Do Real Work in Blender?

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Tianfei Ren, Minhao Jing, Haodong Li, Yiran Zhu, Zhen Fang, Bo Zhao, Xiuyang Wu, Chenxi Sun, Hai Huang, Yan Feng, Hengyi Wang, Xinge Peng, Yongxuan Lv, Ruibing Wang, Yuzhu Wang, Yao Zhang, Lin Chen, Zehui Chen, Jie Huang, Feng Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.43824) · [PDF](https://arxiv.org/pdf/2612.43824) · [HF](https://huggingface.co/papers/2612.43824)

Multimodal coding agents can already generate plausible 3D assets and scenes in Blender, but whether they can handle real production work remains unclear. A working 3D project is far more than a convincing render: favorable camera angles can hide geometric errors, non-rigid motion, or unintended edits to intact components. We introduce BlenderWorks, a benchmark grounded in real engineering practice for end-to-end 3D…

## 30. RoboVIF: Do Robots Follow What They Are Shown?

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Yuyang Liu, Xueguang Lyu, Yang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.35352) · [PDF](https://arxiv.org/pdf/2612.35352) · [HF](https://huggingface.co/papers/2612.35352)

A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words. We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfilling them in the agent's own environment. A robot can complete a familiar task without following the demonstration at all. The real test is…

## 31. WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, Ismini Lourentzou
- 链接：[arXiv](https://arxiv.org/abs/2612.31360) · [PDF](https://arxiv.org/pdf/2612.31360) · [HF](https://huggingface.co/papers/2612.31360)

Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera…

## 32. The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, evaluation, spec
- 作者：Di Yin, Junru Lu, Xinyi Dai, Lingfeng Qiao, Yunjia Xi, Qinglong Zhang, Yun Liu, Zhijun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39124) · [PDF](https://arxiv.org/pdf/2612.39124) · [HF](https://huggingface.co/papers/2612.39124)

Training corpora drawn from the same sources can supply different supervision. Extracting a table as prose may retain its values but lose their units. Keeping a search result in an agent's context does not require training the model to predict that result. We survey how such decisions shape text and visual data for pretraining and mid-training, including continued pretraining and annealing. For text, we examine web…

## 33. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, evaluation, retrieval
- 作者：Shengqiong Wu, Michael Ying Yang, Long Chen, Angela Dai, Ranjay Krishna, Hao Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.41457) · [PDF](https://arxiv.org/pdf/2612.41457) · [HF](https://huggingface.co/papers/2612.41457)

Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it…

## 34. Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, large language, coding, spec
- 作者：Zihan Chen, Di Zhu, Zixuan Li, Lei Nico Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.49042) · [PDF](https://arxiv.org/pdf/2612.49042) · [HF](https://huggingface.co/papers/2612.49042)

AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent asking or confirming? We study the answers to 21,289 such questions that agents put to more than 3,000 people in two public logs, SWE-chat…

## 35. WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Guanjie Chen, Runjia Qian, Zile Wang, Kai Zou, Jiaxing Li, Fan Wu, Yuhan Zhou, Boyi Jiang, Yunyi Li, Yuzhong Wu, Fan Xie, Yaokun Li, Xingyu Lai, Jihai Zhang, Zidong Wang, Ping Liu, Jingqi Tong, Yurong Mou, Zexiang Liu, Fei Kang, Mengyin An, Jiancheng He, Hua Xue, Bolun Wang, Yu Cheng, Yang Liu, Yaohui Wang, Yangguang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.48085) · [PDF](https://arxiv.org/pdf/2612.48085) · [HF](https://huggingface.co/papers/2612.48085)

Scaling generalist world action models (WAMs) has outgrown robot teleoperation alone, making public human, handheld, and robotic videos a compelling foundation. Yet weaving them faces moving head versus fixed robot cameras, unstructured narrations and articulated hands versus grippers and heterogeneous actions, and future-video latency before acting. We present WeaveWAM, a ~31B causal WAM pre-trained and mid-trained…

## 36. PAMPA: Photos And Multilingual Polygon Annotations

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Noé Y. Flandre, Ananthu Aniraj, Roberto Interdonato, Hugo Riffaud de Turckheim, Sara Beery, Sylvain Lobry, Diego Marcos
- 链接：[arXiv](https://arxiv.org/abs/2612.48898) · [PDF](https://arxiv.org/pdf/2612.48898) · [HF](https://huggingface.co/papers/2612.48898)

Vision-language models (VLMs) are gaining traction across many computer vision applications, including remote sensing (RS). However, most existing geocoded text datasets used for RS-VLMs stem from either captions of very high resolution imagery or land cover maps, limiting their vocabulary and geographic coverage. We introduce PAMPA, an open, multilingual release of 118M geolocated texts describing the Earth's…

## 37. CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, memory
- 作者：Minghong Cai, Zhenhao Yang, Kaixin Ding, Xiao Fu, Peiwen Sun, Yilei Jiang, Yuang Ai, Jiadi You, Xuyuan Xiong, Kaiqi Liu, Chuang Yu, Xiangyu Yue
- 链接：[arXiv](https://arxiv.org/abs/2612.48799) · [PDF](https://arxiv.org/pdf/2612.48799) · [HF](https://huggingface.co/papers/2612.48799)

Generating coherent long-form audio-visual narratives requires preserving character and scene identities while maintaining the continuity of motion and sound across shots. This calls for training data annotations that connect local events across a narrative and a memory mechanism that retrieves useful context from an expanding, imperfect generation history. To this end, we construct CineLong-709K, a long-video…

## 38. DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark, planning
- 作者：Seongyun Lee, Gangwoo Kim, Çağatay Demiralp, Suvodeep Majumder, Konstantinos Kanellis, Song Feng
- 链接：[arXiv](https://arxiv.org/abs/2612.47551) · [PDF](https://arxiv.org/pdf/2612.47551) · [HF](https://huggingface.co/papers/2612.47551)

Searching for a cheaper plan can consume the budget needed to execute it. DECAF coordinates three decisions on a plan graph under one budget. It reserves funds for execution before expanding the graph, prices feasible paths, and requests repairs when progress falls sufficiently short of predictions. On five benchmarks, we compare DECAF with baselines selected under equal tuning budgets. Controllers see only public…

## 39. PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State

- 分数：15.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng, Jie Zhou, Yap-Peng Tan, Jiwen Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.47118) · [PDF](https://arxiv.org/pdf/2612.47118) · [HF](https://huggingface.co/papers/2612.47118)

Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the…

## 40. Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, evaluation, spec
- 作者：Lalit Yadav, Swaitlana Agnihotri
- 链接：[arXiv](https://arxiv.org/abs/2612.45789) · [PDF](https://arxiv.org/pdf/2612.45789) · [HF](https://huggingface.co/papers/2612.45789)

Robustness evaluations of tool-using agents usually score one objective, unauthorized side effects or task completion; for agents acting on handed-off state that may be stale, either alone misleads. Paired hidden worlds score each decision of a receiver agent on wrong commits (safety) and completion (utility). Receivers fail at opposite ends: three Qwen models follow the stale record (33% to 100% wrong commits),…

## 41. When Offline Evaluation Picks the Wrong In-Context Agent

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, evaluation
- 作者：Bahiskara Ananda Arryanto
- 链接：[arXiv](https://arxiv.org/abs/2612.45616) · [PDF](https://arxiv.org/pdf/2612.45616) · [HF](https://huggingface.co/papers/2612.45616)

Agents that learn in context, including AI scientists, are often evaluated offline, where each candidate reads a fixed history collected by someone else and is scored on its next decision. Once deployed, however, it must act in closed loop and read its own trajectories. We ask when such fixed-history evaluation still picks the best deployed agent, and show that it can fail even when its rankings look highly…

## 42. VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Zhengyuan Lin, Xiaojie Xu, Zhen Li, Yufei Zheng, Runyi Li, Yonghao Yu, Gongxuan Wang, Zian Meng, Yuanyang Yin, Chuanhao Li, Kaipeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.46643) · [PDF](https://arxiv.org/pdf/2612.46643) · [HF](https://huggingface.co/papers/2612.46643)

Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D representations naturally support consistency across viewpoints and time through persistent geometry and motion, while remaining editable and…

## 43. Weight-Space Programming as Compilation

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Ahmed Bahloul
- 链接：[arXiv](https://arxiv.org/abs/2612.46094) · [PDF](https://arxiv.org/pdf/2612.46094) · [HF](https://huggingface.co/papers/2612.46094)

Recent work on Weight-Space Programming (WSP) asks frontier LLMs to read, edit, or write neural network weights directly as if they were code. Because this relies on closed-source models iterating over repeated rollouts, the process is opaque, expensive, and carries no formal guarantees. We introduce wsp-compiler, an open-source framework for deterministic weight-space programming that separates writing readable…

## 44. Image Generation Is Not Pixel Reconstruction

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：coding, spec
- 作者：Kam Woh Ng, Zhong Ken Hew, Chee Seng Chan
- 链接：[arXiv](https://arxiv.org/abs/2612.49053) · [PDF](https://arxiv.org/pdf/2612.49053) · [HF](https://huggingface.co/papers/2612.49053)

Most latent image generators model representations learned for pixel reconstruction, preserving image-specific fine details. Yet image generation is not pixel reconstruction, as many realizations of these details remain plausible once global scene structure is established. Leaving fine details unspecified allows a generative prior to operate on a coarser representation, reducing the number of tokens processed at…

## 45. Kinvas: Grounding World Action Models with Kinematic Canvases

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Weirong Chen, Duncan Frost, Henry Howard-Jenkins, Stefan Popov, Oscar Mañas, Hauke Strasdat, Hanzhi Chen, Lingni Ma, Daniel Cremers, Jakob Julian Engel, Yawar Siddiqui
- 链接：[arXiv](https://arxiv.org/abs/2612.44926) · [PDF](https://arxiv.org/pdf/2612.44926) · [HF](https://huggingface.co/papers/2612.44926)

World action models (WAMs) predict future observations alongside the actions that induce them, yet they typically learn joint-to-pixel mappings purely from appearance without explicit 3D spatial grounding. A robot, however, already knows its own kinematics, and its camera parameters can be readily calibrated. We introduce Kinvas-WAM, which exploits this self-knowledge by rendering the robot's geometry and camera…

## 46. DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Xulu Zhang, Yuanhang Li, Taiheng Zhang, Shujie Luo, Huaxin Zhang, Yizhen Shao, Min Chen, Longtao Wang, Junze Yu, Han Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.47762) · [PDF](https://arxiv.org/pdf/2612.47762) · [HF](https://huggingface.co/papers/2612.47762)

Recent advances in avatar generation have improved visual quality and motion control, but real-time deployment remains computationally expensive. To solve this problem, we present DofiAvatar, a multimodal framework that combines strong generation quality with low deployment cost. It supports audio-driven animation and text-guided motion across real humans, virtual characters, and animals, with a 4-step 14B model for…

## 47. ENCORE: Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Jinwoo Jung, DongHoon Lim, Joon-Hyuk Chang, Defang Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.47778) · [PDF](https://arxiv.org/pdf/2612.47778) · [HF](https://huggingface.co/papers/2612.47778)

Diffusion models achieve state-of-the-art quality in visual and audio generation, but sampling requires many evaluations of an expensive denoising network, and fewer steps severely degrade sample quality. Existing approaches either design fast ODE solvers or rely on auxiliary trained networks for post-hoc refinement. We show that even with optimized ODE solvers, few-step generation deviates systematically from…

## 48. DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, memory
- 作者：Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.29415) · [PDF](https://arxiv.org/pdf/2612.29415) · [HF](https://huggingface.co/papers/2612.29415)

Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its…

## 49. Force-guided flow matching unlocks transition-state kinetics for heterogeneous catalyst discovery

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Wentao Li, Honghao Chen, Jiangjie Qiu, Zemeng Wang, Yijun Li, Leyi Zhao, Xiaonan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.48191) · [PDF](https://arxiv.org/pdf/2612.48191) · [HF](https://huggingface.co/papers/2612.48191)

Heterogeneous catalyst discovery depends on activation barriers across thermodynamically exposed facets and competing active sites, yet computational kinetics remains split between slow trajectory searches and fast, structure-free barrier regressors. Here we introduce CatPass, a physics-in-the-loop generative framework trained on CatPass-239k, comprising 239,000 periodic climbing-image nudged elastic band (CI-NEB)…

## 50. The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech, Audio-Visual, and Embodied Data for Pretraining and Mid-training

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Di Yin, Junru Lu, Xinyi Dai, Lingfeng Qiao, Yunjia Xi, Qinglong Zhang, Yun Liu, Haoyu Cao, Zhijun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.47699) · [PDF](https://arxiv.org/pdf/2612.47699) · [HF](https://huggingface.co/papers/2612.47699)

A transcript records what was said but may not identify the speaker. A robot action can be ambiguous without its coordinate frame. This survey compares speech, audio-visual and embodied data for pretraining and mid-training by asking what each sample retains, what the model predicts and how the target can be checked. Fifteen overview tables list 287 resource entries, counting a resource once in each category where…

## 51. Dropout Forcing: Unbiased Historical Regularization for Minute-Scale Video Generation

- 分数：11.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zanwei Zhou, Yizhen Zhang, Xijun Wang, Xiaobo Shu, Ziheng Chen, Yuchi Xu, Wenbo Su, Wei Shen, Bo Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.49296) · [PDF](https://arxiv.org/pdf/2612.49296) · [HF](https://huggingface.co/papers/2612.49296)

Autoregressive video generators rely on previously generated frames to maintain temporal continuity, yet this cached history also propagates generation errors into future predictions. To prevent models from over-relying on imperfect history, we introduce \ours{}, a simple historical regularization method for long-horizon video generation. Directly dropping a fixed subset of historical key-value (KV) tokens during…

## 52. In Search of Lost Consistency in Dataset Distillation

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Dingcheng Duan, Haoyang Liu, Weichen Zhou, Kaijie Zhu, Yilin Xia, Nuno Vasconcelos, Yijiang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.43762) · [PDF](https://arxiv.org/pdf/2612.43762) · [HF](https://huggingface.co/papers/2612.43762)

Dataset Distillation (DD) condenses large datasets into compact synthetic ones, promising comparable performance at a fraction of the training cost. This would make hyperparameter optimization and neural architecture search feasible even for increasingly large foundation models. Recent DD methods report impressive accuracy, but does dataset distillation truly deliver on its promises? We argue that accuracy alone is…

## 53. Paidex: Dense Interaction Caption is All You Need

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reinforcement learning
- 作者：Primotion Team, Shiyi Liang, Xinpan Meng, Tong Lin, Haisen He, Yifan Bai, Zihao Liu, Siyi Lang, Yiming Mao, Zhijie Kang, Chi Zhang, Chunsen Huang, Hanqi Zhang, Gangcheng Zhang, Xinyuan Chang, Zhiheng Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.44304) · [PDF](https://arxiv.org/pdf/2612.44304) · [HF](https://huggingface.co/papers/2612.44304)

What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations? A single task description can span many hand movements, allowing a policy to predict actions from visual cues alone. More videos may reinforce these shortcuts and limit generalization. We introduce Paidex, a vision-language-action model pretrained on approximately 200,000 hours of egocentric human demonstrations.…

## 54. pyKMC: A modular framework for adaptive kinetic Monte Carlo

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Hugo Moison, Liam Smyth, Stephen Kerr, Jake Boudreau, Eugène Sanscartier, Rohit Goswami, Marie-Ève Dussault, Yihang Liu, Md. Mijanur Rahman, T. J. Robotham, Miha Gunde, Kevin P. Boyle, Normand Mousseau, Laurent Karim Béland
- 链接：[arXiv](https://arxiv.org/abs/2612.36047) · [PDF](https://arxiv.org/pdf/2612.36047) · [HF](https://huggingface.co/papers/2612.36047)

Atomistic simulations of thermally activated processes, such as the annealing of radiation damage, must reach time scales far beyond those accessible to molecular dynamics (MD). We present pyKMC, an open-source Python framework for adaptive off-lattice kinetic Monte Carlo (KMC) that builds its event catalog on the fly, without assuming a lattice or a predefined set of mechanisms. Local atomic environments are…

## 55. Analysing foreign information manipulation and interference (FIMI) and disinformation with MISP

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Alexandre Dulaunoy, Cédric Bonhomme
- 链接：[arXiv](https://arxiv.org/abs/2612.44631) · [PDF](https://arxiv.org/pdf/2612.44631) · [HF](https://huggingface.co/papers/2612.44631)

This paper shows how analysts can use MISP, an open-source threat intelligence platform, to investigate foreign information manipulation and interference (FIMI) and disinformation. Evidence that a message circulated may tell us little about who coordinated its spread or what effect it had. The MISP standard lets analysts record these as separate questions and link each assessment to the evidence that supports or…

## 56. Improving Audio Grounding in Referring Audio-Visual Segmentation via Counterfactual Audio-Text Intervention

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jun-Chuan Chiew, Ching-Chun Huang, Chien-Yi Wang, Yi-Hsuan Tsai, Wei-Chen Chiu
- 链接：[arXiv](https://arxiv.org/abs/2612.44220) · [PDF](https://arxiv.org/pdf/2612.44220) · [HF](https://huggingface.co/papers/2612.44220)

Referring Audio-Visual Segmentation (Ref-AVS) aims to segment object described by natural-language expressions in audio-visual scenes. A central challenge is audio grounding: even when expressions require acoustic evidence (e.g., the loudest sounding object), models may ignore audio by simply exploiting spurious visual-text correlations. To mitigate shortcut learning in Ref-AVS, we propose CATI, a data-centric…

## 57. Teaching LLMs to Know What They Don't Know Before They Try

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, large language
- 作者：Chuang Zhang, Yihao Wei, Zhiming Ma, Henan Wang, Junyi Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.50123) · [PDF](https://arxiv.org/pdf/2612.50123) · [HF](https://huggingface.co/papers/2612.50123)

Large language models (LLMs) frequently produce confident yet incorrect answers, particularly after reinforcement learning (RL) post-training. Existing confidence calibration methods either require costly repeated sampling or couple confidence estimation with answer generation, limiting their practical applicability. In this paper, we propose Reinforcement Learning with Confidence Calibration (RLCC), a training…

## 58. Localizing Numerical Failure Modes in Large Language Model-Based Fault Diagnosis for Predictive Maintenance: A Step-Level Evaluation Across Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec
- 作者：A. F. M. Farhad, Sukanta Nath, Dipta Dhar, Md Sadman Hafiz
- 链接：[arXiv](https://arxiv.org/abs/2612.50131) · [PDF](https://arxiv.org/pdf/2612.50131) · [HF](https://huggingface.co/papers/2612.50131)

Large language models (LLMs) are increasingly proposed as diagnostic assistants in industrial automation, yet their ability to execute deterministic physical rules remains insufficiently evaluated at the reasoning-step level. This study addresses fine-grained fault diagnosis using the AI4I 2020 benchmark dataset, covering five machine failure modes with differing arithmetic complexity. We propose a five-stage…

## 59. When Memory Misleads: Learning Task-Conditioned Applicability for Reliable Conversational Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Beichen Huang, Zongxi Li, Haoran Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.50226) · [PDF](https://arxiv.org/pdf/2612.50226) · [HF](https://huggingface.co/papers/2612.50226)

Long-term dialogue assistants retrieve past turns across sessions, but semantic relevance does not determine whether or how a memory applies when ownership, participation, or revisions shift. Overlap-based pruners pass inapplicable turns, whereas LLM filters over-prune history or add high latency. Probing ten models across four architectures uncovers Late-Layer Applicability Collapse: although late reranker layers…

## 60. Safety $\times$ Security: AgentS$^2$Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Wenjie Xiao, Xinhong Duan, Sicheng He, Qingren Zhang, Biyu Zhou, Dongqin Liu, Wei Mi, Hongbin Shi, Xuehai Tang, Songlin Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.50228) · [PDF](https://arxiv.org/pdf/2612.50228) · [HF](https://huggingface.co/papers/2612.50228)

The integration of AI agents into information systems introduces attack surfaces where agent safety failures and software vulnerabilities can interact across system components. Existing benchmarks largely evaluate these risks in isolation, leaving their interactions in end-to-end business workflows underexplored. We introduce AgentS$^2$Range, a benchmark for evaluating long-horizon autonomous cyberattacks on…

## 61. Cross-modal drifting

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec, retrieval
- 作者：Felipe Colombelli, Jen-Hung Wang, Kevin Smith, Gisele Miranda
- 链接：[arXiv](https://arxiv.org/abs/2612.50266) · [PDF](https://arxiv.org/pdf/2612.50266) · [HF](https://huggingface.co/papers/2612.50266)

Learning a conditional distribution from paired modalities can be challenging when each source observation has only one observed target. For conditional drifting, using that single paired target as the empirical target specifies a point mass rather than the population-conditional. We introduce cross-modal drifting (CMD), a framework that constructs a conditional target proxy from the paired targets of nearby source…

## 62. Ontology World Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, reasoning, evaluation, language model, large language, spec, retrieval
- 作者：Jingyuan Wang, Dayan Pan, Lin William Cong, Xiaojian Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50332) · [PDF](https://arxiv.org/pdf/2612.50332) · [HF](https://huggingface.co/papers/2612.50332)

Large language model (LLM) agents are increasingly capable of reasoning, tool use, and multi-step task execution, yet their reliability in external environments remains limited by the lack of an explicit, unified representation of the world in which they operate. Existing approaches expose environmental information through prompts, tool descriptions, retrieval, protocols, and experience, leaving the global…

## 63. Benchmarking vision-language models for coding iRAP road attributes from street imagery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, coding
- 作者：Zhi Hern Tom, Seyed Sina Mohri, Neema Nassir, Shanika Karunaseker
- 链接：[arXiv](https://arxiv.org/abs/2612.50339) · [PDF](https://arxiv.org/pdf/2612.50339) · [HF](https://huggingface.co/papers/2612.50339)

Proactive road safety assessments under the International Road Assessment Programme (iRAP) code infrastructure on every 100-m segment, but manual coding from street imagery is slow, costly and hard to scale. Severe class imbalance also lets automated coders score well on average while missing rare, hazardous configurations. We test whether locally fine-tuned open vision-language models (VLMs) automate prescribed…

## 64. LLM Reasoning within Hierarchical Task Planning for UAV Teams under Unreliable Communication

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, planning
- 作者：Jonah McFadden, Lianqi Yuan, Stanislav Ponomarev, Bishal Thapa, Christopher Brinton
- 链接：[arXiv](https://arxiv.org/abs/2612.50345) · [PDF](https://arxiv.org/pdf/2612.50345) · [HF](https://huggingface.co/papers/2612.50345)

Teams of unmanned aerial vehicles (UAVs) often operate in conditions with unreliable communication and semantic information that is difficult to automatically incorporate into a conventional task planner. Existing task planners typically assume complete knowledge of the mission or reliable communication, whereas agents based on large language models (LLMs) plan unreliably and coordinate through verbose…

## 65. Preserving decisions when shortening rating scales in language evaluation benchmarks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Bin Wen, Xinyu Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50351) · [PDF](https://arxiv.org/pdf/2612.50351) · [HF](https://huggingface.co/papers/2612.50351)

A benchmark can retain a separate annotation from every judge and still lose the distinctions that users need. We examine this problem when a five-point rating scale is shortened to four categories for release. Using fixed language model judgments, we compare all four adjacent merges and evaluate the selected mapping on held-out sources. Seven models rated 277 research ideas in the Research Idea Novelty Judgment…

## 66. Share the Cache, Rewrite the State: Early-Exit Prefill for Hybrid Linear-Attention LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, coding
- 作者：Yunjia Xi, Di Yin, Qiang Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.50393) · [PDF](https://arxiv.org/pdf/2612.50393) · [HF](https://huggingface.co/papers/2612.50393)

Hybrid linear-attention models replace most full-attention layers with linear attention to cut decoding KV-cache memory, yet long-context prefill still propagates every prompt token through all layers. Cross-layer cache sharing enables early-exit prefill at an intermediate layer, but existing designs target only full-attention or sparse-attention models. On hybrid linear-attention backbones, directly sharing their…

## 67. Arena-OM: Agent Harness for Ontology Matching Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language
- 作者：Zhangcheng Qiang
- 链接：[arXiv](https://arxiv.org/abs/2612.50420) · [PDF](https://arxiv.org/pdf/2612.50420) · [HF](https://huggingface.co/papers/2612.50420)

Ontology matching (OM) is a key technique for achieving ontology interoperability. While many OM systems have been developed over the years, OM evaluation has become critical. The variety of OM systems, with different programming languages and customised settings, makes it difficult to conduct fair comparisons. In this paper, we propose Arena-OM, an agentic platform for OM evaluation. Arena-OM adopts harness…

## 68. The Materials Scientist Agent: Reinforcement Learning for Crystal Discovery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, language model
- 作者：Alfonso Amayuelas, Andy Xu, Shuyi Jia, Stephen D. Wilson, William Yang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50434) · [PDF](https://arxiv.org/pdf/2612.50434) · [HF](https://huggingface.co/papers/2612.50434)

Discovering new inorganic crystals can be seen as a search problem, where the evaluation reveals if a candidate is stable, but not how to improve it. For this purpose, we develop an LLM-based agent and train a 4B model to do targeted materials search. We give the model computational tools, have it propose candidates in a Wyckoff representation, check their novelty, and evaluate their stability and properties over…

## 69. What Aggregate Accuracy Hides in Multimodal Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, language model, spec, retrieval
- 作者：Congwen Liang, Quan Zhou, Yaoyu Jiang, Zijun Long
- 链接：[arXiv](https://arxiv.org/abs/2612.50504) · [PDF](https://arxiv.org/pdf/2612.50504) · [HF](https://huggingface.co/papers/2612.50504)

A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory. Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning. Direct inspection of stored textual claims neither generalizes across graphs, layered summaries, and visual pointers nor captures how retrieved images…

## 70. The Turandot Protocol for Self-Renewing Reasoning Benchmarks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, planning
- 作者：Jens Lehmann, Sahar Vahdati
- 链接：[arXiv](https://arxiv.org/abs/2612.50506) · [PDF](https://arxiv.org/pdf/2612.50506) · [HF](https://huggingface.co/papers/2612.50506)

Fixed reasoning benchmarks can quickly saturate as language models improve, and published problems may enter the pretraining data of later models. We investigate whether increasingly capable models can generate progressively more challenging reasoning problems for their peers. In Turandot, our self-renewing protocol for evaluating reasoning in language models, participants both write and solve problems, and…

## 71. A Codebook for Benchmark Lineage: Coding What Changes When a Benchmark Is Built from Another

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, coding
- 作者：Xinyi Liu, Ziqin Xu, Jiaguo Feng, David A. Smith
- 链接：[arXiv](https://arxiv.org/abs/2612.50530) · [PDF](https://arxiv.org/pdf/2612.50530) · [HF](https://huggingface.co/papers/2612.50530)

New benchmarks are often built from older ones. Their items are selected, translated, reformatted or relabelled, increasingly with the help of language models. Existing documentation frameworks mainly describe where a benchmark's data came from and under what licence. We present a codebook that records what each derivation step changed about the evaluation. Each step is an edge between two nodes. The two ends are…

## 72. EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, planning, retrieval
- 作者：Beichen Huang, Zongxi Li, Haoran Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.50633) · [PDF](https://arxiv.org/pdf/2612.50633) · [HF](https://huggingface.co/papers/2612.50633)

Existing conversational memory architectures rely heavily on strong LLMs for history rewriting, retrieval planning, and exact reasoning. This dependence creates a sharp mismatch when one smaller local model must handle both memory construction and question answering. Across ten settings spanning three open-weight families, five published memory systems underperform raw-turn retrieval in 39 of 50 comparisons,…

## 73. What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Hadi Al Khansa, Chaymaa Abbas, Mariette Awad
- 链接：[arXiv](https://arxiv.org/abs/2612.50644) · [PDF](https://arxiv.org/pdf/2612.50644) · [HF](https://huggingface.co/papers/2612.50644)

As Large Language Models (LLMs) become more capable and are increasingly used in practical applications, reliable evaluation becomes more important. Benchmarks are the main method used to compare models across commonsense reasoning, knowledge, mathematics, summarization, programming, and more recent reasoning tasks. However, the results presented by benchmarks are highly dependent on the benchmarks selected and on…

## 74. Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Satanu Ghosh, Collin Holgate, Neal R. Brodnik, Doug Downey, Samantha Daly, Tresa M. Pollock, Samuel Carton
- 链接：[arXiv](https://arxiv.org/abs/2612.50677) · [PDF](https://arxiv.org/pdf/2612.50677) · [HF](https://huggingface.co/papers/2612.50677)

Large language model (LLM)-based agentic workflows for autonomous scientific discovery hold enormous potential for accelerating science, but produce solutions that are difficult for scientists to verify or reason over. Multiobjective Pareto learning offers a potential solution: an agent that iteratively explores the Pareto frontier of a problem can reveal trends, trade-offs, and knowledge gaps in the solution space.…

## 75. Beyond First-Success Stopping: Unbiased Estimation of Pass@k Curves

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, coding
- 作者：Jinchen Guan, Kangcheng Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.50708) · [PDF](https://arxiv.org/pdf/2612.50708) · [HF](https://huggingface.co/papers/2612.50708)

Repeated sampling can substantially improve the performance of large language models on reasoning and coding tasks. Measuring these gains through the pass@k curve can require millions of generations. Extrapolating from a fitted distribution risks bias. Stopping at the first success preserves unbiasedness but exhausts the budget for every unsolved problem. Can we stop some of these runs early without biasing any…

## 76. PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token Weighting

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation, language model
- 作者：Ruslan Berdichevsky, Oded Ovadia, Elad Ben-Zaken, Roei Zigelman
- 链接：[arXiv](https://arxiv.org/abs/2612.50731) · [PDF](https://arxiv.org/pdf/2612.50731) · [HF](https://huggingface.co/papers/2612.50731)

Leading language models increasingly use sparse mixture-of-experts (MoE) architectures, which can shift the bottleneck from computation to memory, and expert pruning can relieve it at a potential cost to accuracy or generalization. We introduce PURGE, a reconstruction-driven method for joint expert selection that accounts for native rerouting and gate renormalization. For each layer, PURGE solves a convex relaxation…

## 77. The Universal Alphabet: LLMs' Solution to Multilinguality

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Aadi Palnitkar
- 链接：[arXiv](https://arxiv.org/abs/2612.50743) · [PDF](https://arxiv.org/pdf/2612.50743) · [HF](https://huggingface.co/papers/2612.50743)

Large Language Models (LLMs) have, as they have grown larger, come to perform well across many languages. The best current LLMs perform very well on a wide variety of multilingual benchmarks, but we do not know how they manage to cope with these varied languages, with all their varied structures and ways of writing. Some sharing of representations across languages has been found, even early in pretraining, along…

## 78. FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Loris Bergeron, Jérôme François, Radu State, Jean Hilger
- 链接：[arXiv](https://arxiv.org/abs/2612.50755) · [PDF](https://arxiv.org/pdf/2612.50755) · [HF](https://huggingface.co/papers/2612.50755)

Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, write quantamental stock reviews that combine quantitative models with fundamental analysis. Each claim is linked to retrieved evidence. Two…

## 79. CAPRE: Counterfactual-Augmented Path-Based Reasoning for Extrapolative Link Prediction on Temporal Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, evaluation, benchmark
- 作者：Dang Huynh, Minh Khau, Thanh Le, Bac Le
- 链接：[arXiv](https://arxiv.org/abs/2612.50890) · [PDF](https://arxiv.org/pdf/2612.50890) · [HF](https://huggingface.co/papers/2612.50890)

Temporal knowledge graphs have tremendous potential for applications, yet the approaches taken to perform link prediction on them continue to suffer from either degrading performance at distant timesteps for history-based interaction forecasting methods or ineffectiveness against over-squashed neighbors for reinforcement learning-based path reasoning algorithms, let alone the temporal embeddings, which are incapable…

## 80. More Than Meets the Eye: Measuring Logical Reasoning Beyond a Single Accuracy

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Xingyi Li, MarkX Qian, Yiran Wang, Junfeng Yan, Biao Wu, Yiheng Li, Jin Jiang, Wenhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.50908) · [PDF](https://arxiv.org/pdf/2612.50908) · [HF](https://huggingface.co/papers/2612.50908)

An increasing number of large language models (LLMs) have achieved high accuracy on existing logical reasoning benchmarks, demonstrating impressive performance. However, producing the correct answer does not necessarily imply that a model can reliably identify and respond to the logical relations underlying a problem. Recent studies have highlighted the limitations of using overall accuracy as the primary measure of…

## 81. LoFaR: Understanding RoPE and Extending Models Far Beyond Their Training Length Efficiently

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, context window, benchmark, coding, retrieval
- 作者：Yintao Tai, Weixian Waylon Li, Antonio Vergari, Frank Keller
- 链接：[arXiv](https://arxiv.org/abs/2612.50938) · [PDF](https://arxiv.org/pdf/2612.50938) · [HF](https://huggingface.co/papers/2612.50938)

Rotary position embedding (RoPE) rotates bands of query and key embeddings at frequencies spanning several orders of magnitude. In this work, we ask whether all bands in RoPE are always necessary. For each band and context distance, we analyze whether a model uses it to keep track of position or content, or does not use it at all. We find that for distant tokens, high- and mid-frequency bands can be omitted, and for…

## 82. Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Fan Yang, Junsong Wu, Yihui Cai, Chenyang Fu, Ruiyuan Zhang, Xianyang Liu, Ge Yan, Qian Feng, Xinyang Han, Jiankai Sun, Guanchu Wang, Boyi Li, Tianyu Shi, Zhenya Lin, Guang Chen, Weinan Zhang, Xia Hu, Jun Wang, Shangding Gu
- 链接：[arXiv](https://arxiv.org/abs/2612.50975) · [PDF](https://arxiv.org/pdf/2612.50975) · [HF](https://huggingface.co/papers/2612.50975)

Recent advances in physical recursive self-improvement (RSI) have demonstrated the potential of robot-use agent (RUA) to improve autonomously through physical interaction. However, systematic evaluation remains challenging because existing methods typically rely on their own frameworks. Moreover, prior evaluations primarily focus on task performance, overlooking how agents improve and whether prior experience…

## 83. Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Hongwei Zhang, Xixin Wu, Helen Meng
- 链接：[arXiv](https://arxiv.org/abs/2612.50984) · [PDF](https://arxiv.org/pdf/2612.50984) · [HF](https://huggingface.co/papers/2612.50984)

When two language models are evaluated on the same benchmark subset, their scores generally do not reveal how often exactly one model succeeds. We quantify how omitting this disagreement count limits the probability of identifying the full-benchmark winner. For a prespecified pair evaluated on a uniform sample drawn without replacement, we derive a finite-sample upper bound on the power of any test that uses only…

## 84. Neural Space Programming: Compiling Natural Language into Biological Neural System

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, language model, large language, spec
- 作者：Yuxiang Wei, Zundong Wu, Weiyu Sun, Qizhen Lan, Yanteng Zhang, Vince D. Calhoun
- 链接：[arXiv](https://arxiv.org/abs/2612.50985) · [PDF](https://arxiv.org/pdf/2612.50985) · [HF](https://huggingface.co/papers/2612.50985)

We introduce Neural Space Programming (NSP), in which frontier large language models (LLMs) translate written behavioral descriptions into standalone simulated biological neural systems. The LLM writes compact wiring code for neurons and synapses, compiled once into a static network that acts independently in simulation. Without gradient training, frontier GPT and Gemini models synthesize complete neural systems…

## 85. OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, context window, reinforcement learning, benchmark
- 作者：Haoran Luo, Shangyang Wu, Ziyue Zhu, Qika Lin, Jiapu Wang, Siqiang Luo, Luu Anh Tuan
- 链接：[arXiv](https://arxiv.org/abs/2612.50992) · [PDF](https://arxiv.org/pdf/2612.50992) · [HF](https://huggingface.co/papers/2612.50992)

Omni-modal agents answer questions from text corpora, knowledge bases, long documents and audio-video streams, reading their evidence natively as pixels, pages, frames and sound. Existing methods improve what such agents look at with active perception and reinforcement learning (RL) and what they keep with context compaction, but still face challenges in window saturation before the call budget, evidence lost to…

## 86. SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, context window, benchmark, language model, large language
- 作者：Haoran Luo, Yifan Zhu, Mohan Zhu, Kaiwen Xue, Fangyu Hao, Yu Feng, Luu Anh Tuan
- 链接：[arXiv](https://arxiv.org/abs/2612.51000) · [PDF](https://arxiv.org/pdf/2612.51000) · [HF](https://huggingface.co/papers/2612.51000)

Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergraph memories index only text, while all-modal ones stay flat or pairwise. This leaves three challenges: modality collapse in storage, the…

## 87. Peacodec: Automatic Compressor Discovery with AI

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Dongyin Hu, Mingmin Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.51042) · [PDF](https://arxiv.org/pdf/2612.51042) · [HF](https://huggingface.co/papers/2612.51042)

Scalable learning for AI and sensing poses new challenges for efficient storage and transfer that existing approaches fail to fully address. We present Peacodec, an open-source tool with which AI agents automatically discover compressors. Provided with representative data from a target modality, a rate-fidelity specification, and a time budget, Peacodec guides an agent to discover an expert-level compressor. The…

## 88. PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, benchmark
- 作者：Zheng Jiang, Fang Niu, Deyao Hong, Yong Yan, Houde Qian, Bo Peng, Huan-ang Gao, Lifeng Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.51073) · [PDF](https://arxiv.org/pdf/2612.51073) · [HF](https://huggingface.co/papers/2612.51073)

AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable benchmark for evaluating persistent personal agents in real computer environments. Built over 46 persistent personal worlds (each seeded…

## 89. Understanding the Principles and Techniques of Efficient LLM Inference

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, coding, spec
- 作者：Zhenyu Wang, Shahriar Nirjon
- 链接：[arXiv](https://arxiv.org/abs/2612.51084) · [PDF](https://arxiv.org/pdf/2612.51084) · [HF](https://huggingface.co/papers/2612.51084)

On the same phone, a language model can process a prompt faster on the GPU and generate subsequent tokens faster on the CPU. On a server, batch size offers a way to balance aggregate throughput and responsiveness for individual users. We analyze how computation and memory traffic shape large language model (LLM) inference on CPUs, GPUs, and heterogeneous systems. Our analysis establishes a handoff threshold below…

## 90. Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu, Ge Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.51095) · [PDF](https://arxiv.org/pdf/2612.51095) · [HF](https://huggingface.co/papers/2612.51095)

Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp points computed from depth measurements and camera calibration, making them vulnerable to sensor errors and degraded visual inputs in…

## 91. Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language
- 作者：Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.51117) · [PDF](https://arxiv.org/pdf/2612.51117) · [HF](https://huggingface.co/papers/2612.51117)

State tracking asks a model to answer questions about the state that a sequence of updates produces. A multimodal large language model can answer such a question correctly under two orders of the same updates even when the relative likelihood of the correct answer differs between them, which accuracy does not reveal. We introduce final-state sufficiency as a requirement on state tracking: once the final state is…

## 92. Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, context window, reasoning, benchmark, retrieval
- 作者：Oliver Zahn
- 链接：[arXiv](https://arxiv.org/abs/2612.51130) · [PDF](https://arxiv.org/pdf/2612.51130) · [HF](https://huggingface.co/papers/2612.51130)

Frontier models meet long inputs by widening the context window. Complementary learning systems theory predicts that a transformer alone is incomplete: like a neocortex without a hippocampus, one substrate cannot serve both fast episodic recall and slow generalization. In Sapience, a replaceable transformer reader works beside a persistent, versioned store that keeps what it has read, records which facts replaced…

## 93. Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain, Aman Chadha, Amitava Das
- 链接：[arXiv](https://arxiv.org/abs/2612.51184) · [PDF](https://arxiv.org/pdf/2612.51184) · [HF](https://huggingface.co/papers/2612.51184)

Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effects. We use evaluation as a controlled behavioral probe: responses generated by a 7B instruction-tuned model are held fixed and evaluated by…

## 94. Soft-Matte Sky Purification for Low-Frequency Mottling in AI-Generated Images

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yicheng Xu, Muting Wang, Jiayin Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.46857) · [PDF](https://arxiv.org/pdf/2612.46857) · [HF](https://huggingface.co/papers/2612.46857)

AI-generated images can exhibit faint, non-periodic luminance blotches across large flat skies. Replacing the sky through a hard mask can leave adjacent sky pixels under different processing rules, creating a gray-blue canopy halo that global edge metrics miss. We present soft-matte sky purification (SMSP), a training-free post-processing method that fits a robust quadratic sky field, composites it through a…

## 95. A Scale-Normalized Riemannian Descriptor Metric for Potential Energy Surface Exploration

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Rohit Goswami
- 链接：[arXiv](https://arxiv.org/abs/2612.33914) · [PDF](https://arxiv.org/pdf/2612.33914) · [HF](https://huggingface.co/papers/2612.33914)

Relaxation, path optimization and saddle search on a potential energy surface take steps whose length a metric sets. Cartesian coordinates weight stiff stretches, soft torsions and rigid rotations alike, and bonded internal coordinates may fail when bonds break. Here, we present a Riemannian metric obtained by pulling symmetry-invariant descriptors back through their analytic Jacobians, regularized in closed form by…

## 96. ByteHand: How Many Bytes Do We Need for 2D Hand Pose Estimation?

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Daniel Sungho Jung, Kyoung Mu Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.47693) · [PDF](https://arxiv.org/pdf/2612.47693) · [HF](https://huggingface.co/papers/2612.47693)

Hand pose estimation enables users to interact with wearable devices such as smart glasses through gestures. As more vision tasks run locally on these devices, the storage available to each task becomes limited. While compact networks reduce the number of learned parameters, the space required to decode the weights and compute a prediction can itself account for a substantial fraction of a small model. We propose…

## 97. Agentic Data Quality Control for Geospatial In-Situ Time Series

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, spec
- 作者：Patrick Ebel, Oleg Zlydenko, Amitay Sicherman, Justin Ginnetti, Frederik Kratzert, Grey Nearing, Gila Loike, Deborah Cohen, Shmulik Fronman, Reuven Sayag, Avinatan Hassidim, Yossi Matias, Martin Gauch
- 链接：[arXiv](https://arxiv.org/abs/2612.50152) · [PDF](https://arxiv.org/pdf/2612.50152) · [HF](https://huggingface.co/papers/2612.50152)

Global in-situ sensor networks provide essential observations for environmental modeling and forecasting, yet station records suffer from diverse quality defects requiring careful preprocessing. Here we introduce an unsupervised two-stage detect-and-classify pipeline for automated quality control in geospatial in-situ time series. First, modular and interpretable programmatic detectors flag candidate anomalies.…

## 98. E-CONAN Framework for Evaluating Textual Generative Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Khloud Al Jallad, Nada Ghneim, Ghaida Rebdawi
- 链接：[arXiv](https://arxiv.org/abs/2612.50213) · [PDF](https://arxiv.org/pdf/2612.50213) · [HF](https://huggingface.co/papers/2612.50213)

Evaluating large language models (LLMs) remains a significant challenge, as conventional lexical evaluation metrics often fail to capture semantic equivalence and linguistic variations in generated text, while human evaluation remains costly, subjective, and difficult to scale. Building on our previous work introducing E-CONAN, a semantic evaluation framework initially developed for text simplification, this study…

## 99. CHAT: Automated, constrained and hard-label attacks on tabular models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Roy Lahmy, Daniel Deutch, Mahmood Sharif
- 链接：[arXiv](https://arxiv.org/abs/2612.50258) · [PDF](https://arxiv.org/pdf/2612.50258) · [HF](https://huggingface.co/papers/2612.50258)

Evaluating tabular models' adversarial robustness is particularly challenging, as input perturbations must satisfy domain constraints (i.e., semantic relationships between features) to reflect realistic samples. Most existing attacks rely on manually created constraints which are inherently limited. Moreover, as they rely on model gradients or output scores, existing attacks are inadequate for practical settings…

## 100. Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Reshabh K Sharma, Gaurav Mittal, Yu Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.50281) · [PDF](https://arxiv.org/pdf/2612.50281) · [HF](https://huggingface.co/papers/2612.50281)

Computer-use and web agents act on the user interface of a desktop or a browser through clicks, scrolls, keystrokes, and other native input events. They are evaluated almost entirely by task success through a hand-written predicate over the final state of the environment or an LLM judge that reads the agent's trace. The resulting pass-or-fail bit hides how two passing agents or two failing agents differ in behavior.…

## 101. From Adjacency to Similarity: Mitigating Periodic Weak Spots in Compressed Sparse Attention Indexers

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Zecheng Tang, Peijie Diao, Jiaye Fu, Xinyao Rao, Liuxuan Sun, Minjun Yu, Qiu Shen, Wei Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50290) · [PDF](https://arxiv.org/pdf/2612.50290) · [HF](https://huggingface.co/papers/2612.50290)

Recent large language models (LLMs) use sparse attention for efficient long-context inference, with lightweight indexers selecting relevant keys for each query. Compressing adjacent keys into a single index key further reduces indexing cost, but it might introduce periodic weak spots: model performance can vary systematically as critical information shifts within a chunk and degrade substantially near chunk ends. We…

## 102. Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model
- 作者：Yuzhe Gu, Reva Agarwal, Andrew Tao, Benjamin Irving, Xiaoliang "David'' Wei, Yi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.50307) · [PDF](https://arxiv.org/pdf/2612.50307) · [HF](https://huggingface.co/papers/2612.50307)

Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. However, existing humanoid benchmarks focus mostly on motor skills, and their tasks are hand-crafted without a principled account of the abilities that a generalist should…

## 103. Gaia: Stress-Testing Programmatic Policies via Active Environment Shaping

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Jaymari Chua
- 链接：[arXiv](https://arxiv.org/abs/2612.50346) · [PDF](https://arxiv.org/pdf/2612.50346) · [HF](https://huggingface.co/papers/2612.50346)

Deterministic programmatic policies offer low latency and direct inspectability, but standard benchmarks often test them on fixed layouts, clean sensors, nominal physics, or non-adaptive attacks. We evaluate programmatic policies and interface wrappers across six executed benchmark suites covering procedural gridworlds, nonlinear CartPole control, adaptive L_inf digit perception, payment-invariant verification,…

## 104. A Structure-Aware Pre-trained Language Model Can Improve RNA Secondary Structure Prediction

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model
- 作者：Hao Wu, Hongtai Jing, Tao Shen, Sheng Xu, Yu Cheng, Siqi Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.50359) · [PDF](https://arxiv.org/pdf/2612.50359) · [HF](https://huggingface.co/papers/2612.50359)

Accurate prediction of RNA secondary structure is a fundamental yet challenging task in computational biology, crucial for deciphering RNA's functional capabilities. While recent deep learning methods show promise, they are often limited by their failure to explicitly integrate structural information during pre-training and by the scale of their models and datasets. Here, we introduce the Secondary Structure-Aware…

## 105. Many Heads, One Pass: When Are Calibrated LLM Probes Worth Their Cost?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Vivek Singh, Weijia Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50433) · [PDF](https://arxiv.org/pdf/2612.50433) · [HF](https://huggingface.co/papers/2612.50433)

Many applications need several classification decisions about the same input. One natural approach is to run a frozen large language model (LLM) once and train a small classifier on its hidden states for each decision. It is unclear when this is worth the cost of running the LLM. We study banks of calibrated linear probes, mainly on text, with small stress tests on images and video. We ask how accurate they are, how…

## 106. COVE: Concept Vocabulary Evolution for Streaming Continual Visual Instruction Tuning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Zixin Tong, Zhiqiang Gao, Yang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50699) · [PDF](https://arxiv.org/pdf/2612.50699) · [HF](https://huggingface.co/papers/2612.50699)

Continual Visual Instruction Tuning (CVIT) aims to enable multimodal large language models to continuously acquire new vision-language knowledge while retaining previously learned knowledge. Recent studies move toward more realistic streaming settings, where heterogeneous data arrive as interleaved and dynamically evolving distributions. In such streams, both the reuse of accumulated knowledge and the demand for…

## 107. Measuring and Improving Linguistic Competence in Minority Languages: A Case Study for Basque

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Jon F. Apaolaza, Izaskun Aldezabal, Inigo Lopez-Gazpio, Eneko Agirre, Mikel Artetxe
- 链接：[arXiv](https://arxiv.org/abs/2612.50701) · [PDF](https://arxiv.org/pdf/2612.50701) · [HF](https://huggingface.co/papers/2612.50701)

The linguistic competence of LLMs can significantly affect minority-language communities like Basque. Unlike with major languages, frequent non-standard usage can contaminate training data and compromise standard methods for building benchmarks of these capabilities. In this paper, we introduce the Basque Acceptability Test (BAT), a high-quality linguistic competence benchmark derived from official proficiency…

## 108. Can Semantic Variables Run Without the Original Network? Certificates and Complexity for Executable High-Level Programs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, spec
- 作者：Xin Zhang, Hanyao Zeng, Ruoyu Xu, Victor S. Sheng
- 链接：[arXiv](https://arxiv.org/abs/2612.50710) · [PDF](https://arxiv.org/pdf/2612.50710) · [HF](https://huggingface.co/papers/2612.50710)

Variables derived from a neural network are often used to explain, monitor, and steer it because they predict its behavior well. However, such variables may miss information needed for subsequent calculations, and conclusions from them may be wrong without warning. We use a stricter test. A high-level program using only given semantic variables must run without the original network and reproduce its transitions and…

## 109. Which Research Ideas Get Tested? Evidence from 98 NLP Proposals and 43 Project Reports

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding
- 作者：Zhenyu He, Yonghao Lu, Yiming Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.50722) · [PDF](https://arxiv.org/pdf/2612.50722) · [HF](https://huggingface.co/papers/2612.50722)

How many distinct research directions are tested when researchers carry out proposals written by humans or generated by large language models? We reanalyze 98 proposals and 43 follow-up reports from a public NLP study. Grouping proposals by intervention and target outcome yields 71 research routes. The reports represent 37 routes and directly test 31 (43.7%). Under a rule assigning one focal route to each report,…

## 110. LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, planning
- 作者：Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi
- 链接：[arXiv](https://arxiv.org/abs/2612.50728) · [PDF](https://arxiv.org/pdf/2612.50728) · [HF](https://huggingface.co/papers/2612.50728)

End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tree. Because earlier LLMs could not reliably compose long-horizon trees from fine-grained skills, Operation Builder required macro-skills…

## 111. Graph-in-the-loop inference decouples graph fidelity from language-model scale at two model sizes

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, retrieval
- 作者：Pedram Fard, Jiazi Tian, Cameron Cagan, Chirag J. Patel, Hossein Estiri
- 链接：[arXiv](https://arxiv.org/abs/2612.50801) · [PDF](https://arxiv.org/pdf/2612.50801) · [HF](https://huggingface.co/papers/2612.50801)

Language models that estimate clinical risk can name outcomes that evidence does not support. We evaluated graph-in-the-loop, in which knowledge-graph edges compatible with a patient's record define the candidate answers, an empty set triggers abstention, and code attaches the citations of the selected edge. On a synthetic benchmark of environmental exposure risk, graph-in-the-loop produced no graph-unsupported…

## 112. LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding, spec
- 作者：Muhan Xiao, Shijian Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50820) · [PDF](https://arxiv.org/pdf/2612.50820) · [HF](https://huggingface.co/papers/2612.50820)

Looped language models reuse the same layers across depth, allowing a speculative decoder to verify one block while drafting the next. Starting early requires anticipating how many proposals the verifier will accept and which token it will emit next. Guessing this boundary incorrectly wastes the draft, while waiting leaves less time to prepare it. We introduce LoopDive, a speculative decoder built on the observation…

## 113. Mentioned Is Not Requested: An Action Gate for the JARVIS Desktop Assistant

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Ch ASV Raghavendra Rao, Yashwanth Devavarapu, Rakshitha Ireddi
- 链接：[arXiv](https://arxiv.org/abs/2612.50885) · [PDF](https://arxiv.org/pdf/2612.50885) · [HF](https://huggingface.co/papers/2612.50885)

A user tells a computer, "Lock the screen, wait, no don't", and it locks anyway. Another asks, "How do I turn on Bluetooth?", and instead of explaining, the assistant switches Bluetooth on. In both cases the assistant understood which feature was being talked about. What it missed is that nobody was asking for it. As assistants move from answering questions to controlling computers, this small misunderstanding can…

## 114. RAGossip: Inferring Document Membership in RAG through Target Fact Recovery

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, retrieval
- 作者：Zixuan Zhang, Jinxin Zuo, Yueming Lu, Fenghua Li
- 链接：[arXiv](https://arxiv.org/abs/2612.50902) · [PDF](https://arxiv.org/pdf/2612.50902) · [HF](https://huggingface.co/papers/2612.50902)

A retrieval-augmented generation (RAG) service can reveal which documents an organization has indexed. Even when these documents are publicly available, their inclusion may expose undisclosed research interests or business plans. Inferring the membership of a particular document remains challenging when several sources support the same conclusion. We present RAGossip, a black-box membership inference attack that…

## 115. Back from the Future: Simulation-Grounded Foresight for Consequential Decisions with LLM Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, evaluation
- 作者：Gaole He, Yifan Zhang, Tianle Ren, Ying Huang, Brian Y. Lim
- 链接：[arXiv](https://arxiv.org/abs/2612.50913) · [PDF](https://arxiv.org/pdf/2612.50913) · [HF](https://huggingface.co/papers/2612.50913)

LLM agents are shifting AI from advising people to acting on their behalf through multi-step workflows. Agents with tool-use capabilities exemplify this shift, but consequential or irreversible actions warrant human approval. Approval alone does not ensure meaningful oversight: users often see agent proposals without information about downstream consequences. Assessing these proposals under epistemic uncertainty…

## 116. When Does Prediction Help Planning? A Survey of World Models for Language Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, planning
- 作者：Tusher Bhomik, Soumik Bhattacharjee
- 链接：[arXiv](https://arxiv.org/abs/2612.51004) · [PDF](https://arxiv.org/pdf/2612.51004) · [HF](https://huggingface.co/papers/2612.51004)

Language agents use world models to anticipate the consequences of actions, plan, and learn policies. It remains unclear how reliably predictive fidelity guides model selection. We classify 126 studies by world model construction, utilization, and application domain. We examine prediction metrics and conduct an exploratory synthesis of 1,431 pairwise comparisons from 41 studies. After excluding pairs in which…

## 117. DeepSeg Human-Curated PDAC (DHCP): A Human-Curated Benchmark Dataset for Image Segmentation Tasks

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Xin Xing, William Gasper, Zhikai Chi, Megan B. Wachsmann, Matteo Ligorio, Dario Ghersi
- 链接：[arXiv](https://arxiv.org/abs/2612.51005) · [PDF](https://arxiv.org/pdf/2612.51005) · [HF](https://huggingface.co/papers/2612.51005)

Digital pathology has the potential to transform clinical practice by enabling quantitative, reproducible characterization of tissue architecture from hematoxylin and eosin (H&E) stained whole-slide images (WSIs). However, progress in semantic segmentation -- a key step for many downstream analyses -- has been limited by the scarcity of large, densely annotated, and expertly curated datasets. This limitation is…

## 118. Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, retrieval
- 作者：Achira Lin, Chao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.51072) · [PDF](https://arxiv.org/pdf/2612.51072) · [HF](https://huggingface.co/papers/2612.51072)

Long-term memory systems have moved well beyond single-step retrieval, yet the retriever remains virtually the only reusable component, leaving strong mechanisms across systems unable to work together. We propose RED, a framework partitioning memory access by consumed inputs and output purpose into three independently designable, reusable units: Retrieve (R), Expand (E), and Decide (D). Changing the design unit…

## 119. LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, planning
- 作者：Ciem Cornelissen, Sam Leroux, Pieter Simoens
- 链接：[arXiv](https://arxiv.org/abs/2612.51122) · [PDF](https://arxiv.org/pdf/2612.51122) · [HF](https://huggingface.co/papers/2612.51122)

World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names the change between two frames with a discrete code, which takes the place of the action and teaches the encoder to keep track of the agent.…

## 120. LEGO SAM: Segment Any LEGO Model through Chain of Disassembly

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, retrieval
- 作者：Jiahao Ge, Hanyou Zheng, Runsong Zhu, Hao Xu, Chi-Wing Fu
- 链接：[arXiv](https://arxiv.org/abs/2612.51139) · [PDF](https://arxiv.org/pdf/2612.51139) · [HF](https://huggingface.co/papers/2612.51139)

This paper introduces LEGO SAM, the first 3D segmentation framework for partitioning LEGO models into semantic parts. To start, we formulate LEGO segmentation at atom level with our generalized LEGO-Atomizer to bypass ambiguities in brick-level semantics. We then design a training-free Chain-of-Disassembly (CoD) method to segment the atomized LEGO assemblies. Our method jointly leverages visual evidence from a 2D…
