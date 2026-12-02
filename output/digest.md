# 每日 AI 论文

生成时间：2026-12-02 21:33 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond

- 分数：38.0  ·  HF 赞：118  ·  来源：huggingface + arxiv
- 兴趣命中：memory, evaluation, spec
- 作者：Xinye Li, Liuzhou Zhang, Te Sun, Shipeng Luo, Lingshuai Lin, Yijie Jin, Zirui Lang, Guian Fang, Haoqin Hong, Xuyang Liu, Yuxuan Tian, Chaoran Feng, Yue Su, Enjun Du, Shihong Huang, Yuzhe Chen, Jiarui Chen, Jiaxin Fang, Kexu Cheng, Hanqing Wang, Xiangnan Wu, Jingwen Wu, Haojing Chen, Ye Huang, Zhenhao Zhang, Siyuan Li, Dengpeng Wu, Haodong Chen, Disen Lan, Yuanlei Wang, Tinghe Zhang, Wulin Xie, Shu Wu, Yan Huang, Yanbiao Ma, Shaofeng Zhang, Yuchao Gu, Kevin Qinghong Lin, Zhijie Deng, Fangqiang Ding, Linfeng Zhang, Wai Lam
- 链接：[arXiv](https://arxiv.org/abs/2612.02428) · [PDF](https://arxiv.org/pdf/2612.02428) · [HF](https://huggingface.co/papers/2612.02428)

Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one generator. Recent systems are separating them again: what a video contains and how it unfolds are increasingly specified upstream -- through detailed prompts, reference images and clips, or spatial proxies from artists, programs, game engines, and simulators -- leaving the video…

## 2. Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation

- 分数：38.0  ·  HF 赞：56  ·  来源：huggingface + arxiv
- 兴趣命中：agent, evaluation, planning
- 作者：Luxin Xu, Zhiqiu Zhang, Song Dai, Futing Wang, Yingpeng Ma, Yun Luo, Yansong Shi, Haodi Lei, Changlian Ma, Yuhan Zhu, Xuyang Hu, Yang Yang, Qi Zhang, Yafu Li, Tong Zhu, Limin Wang, Yu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.02084) · [PDF](https://arxiv.org/pdf/2612.02084) · [HF](https://huggingface.co/papers/2612.02084)

Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with agentic task delegation through asynchronous background execution. To train Sage-Interaction, we develop a role-playing multi-agent system…

## 3. Freehand: The Bitter Lesson Comes to Agent Harnesses

- 分数：36.0  ·  HF 赞：139  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory
- 作者：Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Bohan Zhuang, Jihua Zhu, Chong Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.02442) · [PDF](https://arxiv.org/pdf/2612.02442) · [HF](https://huggingface.co/papers/2612.02442)

The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to approach a task, tool suites and timeouts fix how to act, and threshold compaction decides what to remember -- and every such decision is fixed…

## 4. AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

- 分数：36.0  ·  HF 赞：117  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Pengfei Zhou, Yixing Ma, Weidong Tang, Hexin Wang, Shuo Liang, Yi Zhang, Ruizhi Qiu, Meng Luo, Yanlin Li, Hongzhan Lin, Bowen Li, Jiancheng Pan, Zhongjie Lao, Qinglong Cao, Zhengfeiyang Zhang, Haoyuan Chen, Bin Xu, Yingxuan Ren, Xiaoda Yang, Yuhui Xie, Jianye Pang, Siyao Wang, Chongbin Yu, Siyuan Ma, Jiachen Luo, Jiaqi Lang, Run Liu, Longtao Wu, Shusheng Li, Zeyu Yan, Da Peng, Xiao Cui, Zhaokai Wang, Mingyang Wang, Suhan Duan, Anqi Li, Jiangming Wang, Yixu Huang, Lekang Jiang, Yaxi Qu, Wentong Zhao, Chunlin Liu, Mo Zhang, Shengrui Han, Xinfeng Yang, Ruilin Tang, Zhenglin Wan, Yeying Jin, Kaipeng Zhang, Wangbo Zhao, Yang You
- 链接：[arXiv](https://arxiv.org/abs/2611.38800) · [PDF](https://arxiv.org/pdf/2611.38800) · [HF](https://huggingface.co/papers/2611.38800)

As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed for spatial reasoning capability. However, evaluating generated games beyond runnability remains difficult: existing benchmarks rely mainly on programmatic checks or LLM-as-judges, overlooking the open-ended, subjective nature of player experience. We introduce AAAWorld, a human-grounded benchmark of…

## 5. AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks

- 分数：36.0  ·  HF 赞：102  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Dongrui Liu, Qingyu Liu, Tianyi Zhou, Donghang Duan, Yilian Shi, Qinghua Mao, Yu Li, Xinhao Li, Haoyu Wang, Dadi Guo, Zhonghao Yang, Jiachen Ma, Peng Huang, Xingbang He, Ruiyang Qin, Peng Wang, Leitao Yuan, Yuejin Xie, Jinchen He, Ning Wu, Junfeng Fang, Yueming Lyu, Wen Shen, Wenjie Wang, Le Yang, Qiaosheng Zhang, Xiang Wang, Bo Zhang, Mingjie Li, Yinpeng Dong, Zhuosheng Zhang, Zhongjie Ba, Shangding Gu, Jie Zhang, Na Zou, Tianhang Zheng, Quanshi Zhang, Xingjun Ma, Hui Xue, Xiangnan He, Xia Hu
- 链接：[arXiv](https://arxiv.org/abs/2611.41434) · [PDF](https://arxiv.org/pdf/2611.41434) · [HF](https://huggingface.co/papers/2611.41434)

Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon agent tasks. Specifically, we update the agentic safety taxonomy to accommodate emergent risks from long-horizon execution scenarios with…

## 6. Skill-Venus: Towards Agent-Oriented Skill Search

- 分数：36.0  ·  HF 赞：91  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language, spec
- 作者：Venus Team, Sunhao Dai, Changle Qu, Minghao Tang, Xiaofeng Wu, Jingwen Chen, Shiyu Ni, Qiao Tong, Guoqing Wang, Changshuo Zhang, Keping Bi, Changhua Meng, Weiqiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.38132) · [PDF](https://arxiv.org/pdf/2611.38132) · [HF](https://huggingface.co/papers/2611.38132)

As large language model (LLM) agents increasingly rely on external skills to solve complex tasks, effectively retrieving useful skills from large repositories has become essential. However, existing skill search methods primarily rely on the initial user request, overlooking the evolving capability needs that arise as agents execute tasks. To address this limitation, we introduce Skill-Venus, an agent-oriented skill…

## 7. EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory

- 分数：36.0  ·  HF 赞：86  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, language model, large language, planning
- 作者：Yiyan Ji, Ziteng Feng, Jiayi Tian, Qianqian Xie, wang jingbo, Jiaming Wang, Hang Zhang, Fei Wang, Yuting Xu, Tianlin Zhang, Xu Hu, Xiuxian Li, Wei Zhang, Mingyang Yin, Jia Lu, Junran Peng, Zhaoxiang Zhang, Mu Xu, Jiaheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.36464) · [PDF](https://arxiv.org/pdf/2611.36464) · [HF](https://huggingface.co/papers/2611.36464)

Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions. Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface. We introduce EmbodiedExploreGym, a configurable 3D interactive environment built on UnrealZoo for constructing and…

## 8. EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback

- 分数：36.0  ·  HF 赞：62  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, spec
- 作者：Muzhao Tian, Anzhe Cheng, Zezi Zeng, Yifan Yang, Yan Li, Xin Gao, Zisu Huang, Jingwen Xu, Mingxi Cheng, Bei Liu, Kai Qiu, Qi Dai, Dong Chen, Yue Dong, Xiaoqing Zheng, Chong Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.02431) · [PDF](https://arxiv.org/pdf/2612.02431) · [HF](https://huggingface.co/papers/2612.02431)

Evaluating open-ended outputs requires task-dependent judgments across multiple aspects of quality that must be balanced in context. Existing proxy metrics and model-based evaluators do not consistently align with human preferences. Although humans can often identify the better of two outputs, converting those judgments into an effective evaluation procedure remains difficult. We present EvalOpt, a framework that…

## 9. DriveStreamBench: Evaluating User-Conditioned Watch-and-Notify in Streaming Driving Video

- 分数：36.0  ·  HF 赞：56  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, benchmark, language model, spec
- 作者：Yi Wang, Xin Zhao, Tian Meng, Rui Dai, Chi Zhang, Cui Tang, Bingzheng Liu, Fucheng Wang, Haopeng Zhang, Ruidong Ding, Yang Li, Kaikui Liu, Xiangxiang Chu
- 链接：[arXiv](https://arxiv.org/abs/2611.40972) · [PDF](https://arxiv.org/pdf/2611.40972) · [HF](https://huggingface.co/papers/2611.40972)

Vision-language models (VLMs) have made steady progress as in-vehicle driving assistants, yet existing evaluations largely remain offline, focusing on perception and short-term reasoning over pre-recorded driving scenes. A complementary capability is still underexplored: whether a model can continuously monitor a causal driving video stream and issue a calibrated alert when a user-specified condition is met.…

## 10. Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation

- 分数：36.0  ·  HF 赞：55  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model, planning, retrieval
- 作者：Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang, Songlin Tang, Changyuan Zheng, Yifan Xu, Minghong Cai, Liyang Chen, Yiran Qiao, Pengfei Wan, Zhiyong Wu
- 链接：[arXiv](https://arxiv.org/abs/2611.41909) · [PDF](https://arxiv.org/pdf/2611.41909) · [HF](https://huggingface.co/papers/2611.41909)

Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework that integrates…

## 11. LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant

- 分数：36.0  ·  HF 赞：43  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, spec
- 作者：Yuandong Yang, Xiangyu Zeng, Yuhan Zhu, Zhiqiu Zhang, Guowei Tang, Haoran Chen, Qingyi Si, Jiaqi Wang, Limin Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.40933) · [PDF](https://arxiv.org/pdf/2611.40933) · [HF](https://huggingface.co/papers/2611.40933)

Streaming video assistants must follow ongoing user tasks and decide whether, when, and what to report as events unfold. These requirements differ from the query-driven generation paradigm of conventional vision-language models (VLMs), and recent approaches increasingly develop this capability through specialized streaming training. We revisit this trend and ask how far general-purpose VLMs can go without any…

## 12. PAN 2: Joint Conceptual and Perceptual Modeling Enables World Simulation and Simulative Reasoning

- 分数：35.5  ·  HF 赞：39  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, large language
- 作者：PAN Team, Jiuhai Chen, Mingkai Deng, Zeyu Feng, Yi Gu, Matt Gwilliam, Guangyi Liu, Hongyi Xu, Zhiyang Xu, Ben Caffee, Xin Gao, Yingqing Guo, Ligong Han, Guowei He, Yiyan Hu, Mingjia Huo, Jeff Lai, Xuezhi Liang, Tingting Liao, William Lin, Zihan Liu, Kartik Patwari, Phu Pham, Mohammad Areeb Qazi, Junda Su, Prateksha Udhayanan, Dequan Yang, Tianle Yu, Yuheng Zha, Zhengzhong Liu, Eric P. Xing
- 链接：[arXiv](https://arxiv.org/abs/2611.38268) · [PDF](https://arxiv.org/pdf/2611.38268) · [HF](https://huggingface.co/papers/2611.38268)

Physical intelligence, the understanding of the physical world necessary for acting within it, requires a model grounded in an "Aristotelian" world of observable consequences, rather than only a "Platonic" world of abstract representations. Such a world model must simulate how actions change the world by reasoning about conceptual (e.g., what happens) and perceptual information (e.g., what it looks like) to produce…

## 13. When Does Temporal Grounding Help Video Reasoning?

- 分数：34.0  ·  HF 赞：75  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark
- 作者：Yan Shu, Thomas De Min, Moreno D'Incà, Massimiliano Mancini, Paolo Rota
- 链接：[arXiv](https://arxiv.org/abs/2611.37452) · [PDF](https://arxiv.org/pdf/2611.37452) · [HF](https://huggingface.co/papers/2611.37452)

Temporally Grounded Reasoning (TGR) models first predict the video spans that support their answer, and then answer the question. Whether the answer actually depends on these spans is still unclear, and existing benchmarks were not designed to measure this dependence, which we call grounding reliance. We study this by introducing ReliaNeedle, a controlled needle-in-a-haystack benchmark whose answers require the…

## 14. Eidetic Code World Model

- 分数：34.0  ·  HF 赞：61  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark
- 作者：Wenqing Tian, Zijian Zhang, Qiang Liu, Liang Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.28878) · [PDF](https://arxiv.org/pdf/2611.28878) · [HF](https://huggingface.co/papers/2611.28878)

Executable code can preserve a world's structural layout, yet video renderers frequently alter the appearance of previously visited places once they leave the camera view. We present Paintress, a code-conditioned world model that couples an executable geometric proxy with an independently parameterized 3D Gaussian appearance memory in a shared metric coordinate frame. While the proxy enforces structural and…

## 15. Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem

- 分数：34.0  ·  HF 赞：49  ·  来源：huggingface + arxiv
- 兴趣命中：agent
- 作者：Jiashi Lin, Jianghan Shen, Chenyu Wang, Jie Huang, Yiling Zhou, Junzhi Ning, Lu Lu, Mouxiao Bian, Yun Zhong, Shaocong Wei, Min Cen, Jiawei Chen, Ye Du, Sida Song, Huihui Xu, Tianbin Li, Diping Song, Jin Ye, Weiqian Zhao, Wei Li, Cheng Tang, Qiujuan Yan, Jinru Ding, Kangkun Mao, Zheng Yuan, Rongzhao Zhang, Fang Yan, Minghui Zhang, Ming Hu, Junjun He, Na Zou, Jie Xu, Yirong Chen, Ziyan Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.02356) · [PDF](https://arxiv.org/pdf/2612.02356) · [HF](https://huggingface.co/papers/2612.02356)

Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we introduce Sage-Med-Harness, an open framework that builds medical agents on demand by pairing a unified component ecosystem with a…

## 16. Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model

- 分数：33.0  ·  HF 赞：38  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model
- 作者：Khalil Hennara, Muhammad Hreden, Sara Chrouf, Safwan AlModhayan
- 链接：[arXiv](https://arxiv.org/abs/2611.39858) · [PDF](https://arxiv.org/pdf/2611.39858) · [HF](https://huggingface.co/papers/2611.39858)

Weight-space programming (WSP) asks a frontier language model to improve another network by editing its weights directly, with no gradients and no training loop. Its headline demonstration raised a small language model's math score several-fold, but the gain came mostly from removing reasoning loops. We test what the idea can and cannot do on a harder target: a vision-language model on six document and reasoning…

## 17. CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models

- 分数：33.0  ·  HF 赞：34  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning, evaluation
- 作者：Junyuan Xiao, Yawen Shao, Siyu Ren, Xin Zhou, Jingqi Tian, Cheng Chen, Kepan Nan, Chen Zhao, Zhennan Chen, Zhehan Kan, Yanlin Liu, FengJiao Chen, Xuezhi Cao, Wenming Yang, Dingkang Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.02452) · [PDF](https://arxiv.org/pdf/2612.02452) · [HF](https://huggingface.co/papers/2612.02452)

Interactive video world models often struggle to preserve scene identity and geometry across viewpoint changes and extended exploration. We present CohereWorld, a reinforcement learning post-training framework that introduces two complementary rewards for spatial and long-horizon consistency. The Cross-Action Branch Consistency Reward aligns jointly visible scene content across noise-matched action branches from a…

## 18. LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning

- 分数：32.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, spec
- 作者：Hangui Lin, Yan Shu, Zequn Yang, Xuanming Shang, Yuhang Han, Wenbin Duan, Teng Long
- 链接：[arXiv](https://arxiv.org/abs/2611.39353) · [PDF](https://arxiv.org/pdf/2611.39353) · [HF](https://huggingface.co/papers/2611.39353)

Visual latent reasoning uses continuous hidden states as intermediate representations and has shown promising gains on multimodal tasks. However, existing systems rely on untested assumptions about where latent states should be extracted, whether they need to change across steps, and what information the model can utilize from them. We systematically examine these assumptions across the three stages of a latent…

## 19. MarrBench: Can Multimodal Agents Solve Classic Vision Tasks?

- 分数：32.0  ·  HF 赞：61  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Jiaqi Tang, Xiaogang Xu, Youyang Zhai, Yaoyu Yang, Jianmin Chen, Botong Geng, Yingying Yan, Lihao Liu, Wei Wei, Kelu Yao, Xiaobin Hu, Aimin Pan, Jiafei Wu, Zhe Liu, Qifeng Chen, Shuicheng Yan
- 链接：[arXiv](https://arxiv.org/abs/2611.38006) · [PDF](https://arxiv.org/pdf/2611.38006) · [HF](https://huggingface.co/papers/2611.38006)

Multimodal agents increasingly do visual work, yet their vision is evaluated by answering questions about images or by computing results with operators and pretrained models, which credits a stated answer or the tools rather than the agent's own perception. We introduce MarrBench, which poses classic vision tasks to generalist agents under one rule: the image reaches only the model's vision encoder, and the result…

## 20. VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation

- 分数：32.0  ·  HF 赞：49  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Cheng Chen, Yi Tan, Tianrun Chen, Qi Guo, Xinyao Liao, Deyi Ji, Qi Zhu, Lanyun Zhu, Keyu Wen, Zhenshan Tan, Guosheng Lin, Fayao Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.38151) · [PDF](https://arxiv.org/pdf/2611.38151) · [HF](https://huggingface.co/papers/2611.38151)

Executable environments let coding agents improve themselves; the key is reliable program verification. In code-to-video generation, an LLM director writes a 3D scene program that a video model renders realistically. Coupling geometry, physics, motion and camera, this complex visual task is hard to verify. To make it verifiable for self-improvement, we ask what to verify and how. We observe that the generator treats…

## 21. Mundo: Towards Customizable World Models

- 分数：32.0  ·  HF 赞：46  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Yihang Luo, Zunnan Xu, Shangchen Zhou, Yushi Lan, Kang Liao, Zerui Gong, Xiao-Ming Wu, Qingyi Tao, Zhonghua Wu, Bixuan Jin, Fei Wang, Zhi Hou, Xiaogang Wang, Xingang Pan, Chen Change Loy
- 链接：[arXiv](https://arxiv.org/abs/2611.37932) · [PDF](https://arxiv.org/pdf/2611.37932) · [HF](https://huggingface.co/papers/2611.37932)

World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizable world model that represents objects and their physical properties in an editable, executable scene program. Given…

## 22. Native Scalable Memory Models with Transformers

- 分数：32.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Ziyang Xu, Lucia Cascone, Aniello Castiglione, Michele Nappi, Wenyu Liu, Xinggang Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.37432) · [PDF](https://arxiv.org/pdf/2611.37432) · [HF](https://huggingface.co/papers/2611.37432)

We introduce Memory Transformer (MeT), a novel method for native visual memory modeling that opens a new scaling dimension for vision Transformers. Its hierarchical memory maintains recurrent states updated from spatial features and returned through residual readouts, making persistent context an intrinsic part of the representation hierarchy. A separate hidden-state width controls memory capacity independently of…

## 23. ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, language model
- 作者：Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng, JingJing Gong, Yining Zheng, Yuxin Wang, Xipeng Qiu
- 链接：[arXiv](https://arxiv.org/abs/2611.36517) · [PDF](https://arxiv.org/pdf/2611.36517) · [HF](https://huggingface.co/papers/2611.36517)

Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives over extended temporal horizons. While recent game agents have demonstrated promising capabilities in small-scale games and isolated segments of AAA titles, sustained gameplay remains challenging due to…

## 24. Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, evaluation, coding, spec
- 作者：Hai-Long Sun, Chenglei Wang, Jingdong Chen, Han Peng
- 链接：[arXiv](https://arxiv.org/abs/2611.37943) · [PDF](https://arxiv.org/pdf/2611.37943) · [HF](https://huggingface.co/papers/2611.37943)

Multimodal agents can now develop websites from reference screenshots through long-horizon workflows of perception, coding, and verification. Existing methods typically train agents through supervised fine-tuning (SFT) on trajectories selected by final task outcomes, or reinforcement learning (RL) with trajectory-level rewards. However, even successful trajectories can contain redundant actions, regressions, or…

## 25. DominoPlanner: Making Physical Dynamics Programmable in Video Generation

- 分数：31.0  ·  HF 赞：22  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, spec
- 作者：Jinfa Huang, Yusheng Xie, Yipeng Gao, Junzhe Sun, Tianyi Xiong, Chenxi Liu, Tan Wang, Quanzeng You, Mubarak Shah, Ali Thabet, Jiebo Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.02403) · [PDF](https://arxiv.org/pdf/2612.02403) · [HF](https://huggingface.co/papers/2612.02403)

Physically grounded video generation aims to synthesize visually realistic videos that faithfully obey physical laws. While existing approaches offer effective control over appearance and coarse motion, they struggle to model complex physical interactions and their underlying causal dependencies. To address this deficiency, we propose DominoPlanner, a framework that learns to compose code tools into physically…

## 26. Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory

- 分数：30.5  ·  HF 赞：29  ·  来源：huggingface
- 兴趣命中：memory, context window, evaluation, benchmark, spec
- 作者：Qinglong Zhang, Yun Liu, Yunjia Xi, Junru Lu, Lingfeng Qiao, Xinyi Dai, Qianwen Zhang, Haoyu Cao, Di Yin, Qiang Lin, Xing Sun, Yinghui Li, Jiarui Qin, Yinsong Liu, Deqiang Jiang, Yunhang Shen, Ke Li, Xin Li, Yongheng Zhang, Biao Liu, Daixian Liu, Ao Shen, Xianjie Liu, Qian Cao, Xueyan Wu, Guotao Liang, Yucheng Zhou, Hang Zheng, Renting Rui, Qingyao Li, Yanshu Li, Zhuoshi Pan, Yingqi Shi, Jiayi Kuang, Tianxiang Jiang, Yilin Long
- 链接：[arXiv](https://arxiv.org/abs/2611.40926) · [PDF](https://arxiv.org/pdf/2611.40926) · [HF](https://huggingface.co/papers/2611.40926)

We introduce Youtu-VL 2.0, a native multimodal Mixture-of-Experts architecture, and pre-train Youtu-VL2.0-32B-A4B-Base on this design. Visual features from a Qwen3-VL vision transformer enter a shared autoregressive decoder that interleaves KDA and gated DSA layers at a 3:1 ratio. The backbone pairs fixed-size recurrent states with sparsely attended, latent-compressed key-value caches, and four-stream Gated Residual…

## 27. EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training

- 分数：30.0  ·  HF 赞：86  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Zisu Huang, Zicong Zhang, Jingwen Xu, Rui Wang, Yifan Yang, Muzhao Tian, Xuemei Gao, Qi Dai, Bei Liu, Kai Qiu, Dongdong Chen, Xiaoqing Zheng, Chong Luo
- 链接：[arXiv](https://arxiv.org/abs/2611.41901) · [PDF](https://arxiv.org/pdf/2611.41901) · [HF](https://huggingface.co/papers/2611.41901)

Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight connection from observed behavior to training intent, executable realization, and realized learning outcomes. Our analysis…

## 28. Vision in the Era of Agents: Toward Recursive Self-Improvement

- 分数：29.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, evaluation, benchmark, language model, large language, planning
- 作者：Dong Chen, Shuai Ge, Yu Fu, Xiangyu Ren, Zhihao Zhang, Hao Wang, Changshuo Wang, Jiayi Ji, Henghui Ding, Shuting He
- 链接：[arXiv](https://arxiv.org/abs/2611.41879) · [PDF](https://arxiv.org/pdf/2611.41879) · [HF](https://huggingface.co/papers/2611.41879)

Large language model (LLM) agents have emerged as a paradigm for goal-directed problem solving, leveraging reasoning, planning, and tool use to accomplish complex tasks. Beyond text-based applications, these capabilities are increasingly being extended to visual domains, where visual agents ground their decisions and actions in images, videos, and interactive feedback. This paper provides a systematic overview of…

## 29. LiT: Towards Efficient Training for Continual Learning Intelligence

- 分数：29.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model, large language, spec
- 作者：Jingdi Lei, Di Zhang, Zhanqiu Zhang, Yiwen Guo, Soujanya Poria
- 链接：[arXiv](https://arxiv.org/abs/2611.41224) · [PDF](https://arxiv.org/pdf/2611.41224) · [HF](https://huggingface.co/papers/2611.41224)

As large language models increasingly serve as personal agents, they must adapt to diverse user needs and evolving environments. Continual learning seeks to enable this adaptation by allowing models to progressively acquire new knowledge and capabilities while retaining what they have previously learned. The computational cost of continual adaptation has motivated the widespread adoption of parameter-efficient…

## 30. LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?

- 分数：28.0  ·  HF 赞：102  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zichen Tian, Yudong Lu, Xuansheng Wu, Na Zou, Xia Hu, Guanchu Wang, Qianru Sun
- 链接：[arXiv](https://arxiv.org/abs/2611.34821) · [PDF](https://arxiv.org/pdf/2611.34821) · [HF](https://huggingface.co/papers/2611.34821)

Looped Mixture-of-Experts (MoE) architectures revisit layer parameters across depths. This design increases effective depth without adding parameters. Recent looped MoE studies report substantial gains over the standard MoE at matched budgets (parameters, FLOPs and KV cache). However, the reported gains still confound parameter revisit with other design choices, e.g., network shape and residual scale. We ask, what…

## 31. EmbodiedBrain: 3D Visual Harness for Embodied Agents

- 分数：28.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：agent, memory, language model, spec, planning
- 作者：Xinze Du, Haokai Zhang, Chi Zhang, Yunze Zhang, Zichong Shi, Linhao Zhong, Kaijun Wang, Changtao Miao, Chenchen Jing, Yuhang Ding, Liyang Li, Muzhi Zhu, Zhiyue Zhao, Zongze Du, Hao Zhong, Yuling Xi, Hao Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2611.39655) · [PDF](https://arxiv.org/pdf/2611.39655) · [HF](https://huggingface.co/papers/2611.39655)

What do embodied agents call for in a 3D visual harness? To unleash the capabilities of existing vision--language models (VLMs) for embodied decision-making, we present EmbodiedBrain, a 3D visual harness that combines a model-managed memory bank, a flexible joint action space and pluggable task interfaces. The memory bank retains task-relevant information, including progress records, object locations, visual…

## 32. GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion

- 分数：27.0  ·  HF 赞：38  ·  来源：huggingface
- 兴趣命中：-
- 作者：Andrey Chugunov, Maksim Nakhodnov, Aibek Alanov
- 链接：[arXiv](https://arxiv.org/abs/2611.41506) · [PDF](https://arxiv.org/pdf/2611.41506) · [HF](https://huggingface.co/papers/2611.41506)

Recent studies have demonstrated that pretrained visual encoders such as DINO can help to improve latent spaces for diffusion modeling. However, these approaches depend on an external representation model. We investigate whether diffusion transformers (DiTs) themselves can provide supervision for learning better latent spaces through VAE tuning. Prior work has shown that classifier-free guidance (CFG) can enhance…

## 33. Beyond Task Success: A Tool-Use Agent Efficiency Benchmark

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：agent, tool-use, evaluation, benchmark, spec
- 作者：Yu Liu, Yuedong Tan, Zhilin Liu, Zhiwei Yang, Zheyuan Deng, Hanqi Feng, Wenxiao Zhang, Kunyu Peng, Radu Timofte, Youxing LI, Zixiang Peng, Di Wen, Junwei Zheng, Ruiping Liu, Yufan Chen, Guobin Zhao, Minheng Wu, Wenhao Guo, Zhiyuan Ma, Weitong Kong, Ruodi Zhang, Haiwen Sun, Jiazhen Meng, Qingshuo Lyu, Yanjing Li, Tingli Qian, Xuan Qi, Chenhao Zhang, Xiuwen Xi, Shaojie Zhang, Pei Fu, Jin B. Hong, Yanbing Liu, Jian Luan, Barnabas Poczos, Li Erran Li
- 链接：[arXiv](https://arxiv.org/abs/2611.38972) · [PDF](https://arxiv.org/pdf/2611.38972) · [HF](https://huggingface.co/papers/2611.38972)

An agent auditing an expense claim can inspect several receipts together or repeatedly alternate between reading evidence and performing calculations. Both approaches may reach the correct decision while revealing different ways of organizing external work. Understanding tool agents requires relating these behaviors to what their interactions accomplish. We introduce TAE-Bench, a multimodal benchmark with 191 tasks…

## 34. LeanWAM: Lean Imagination for Efficient World Action Model Training

- 分数：26.0  ·  HF 赞：28  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Ruonan Yu, Junyi Hu, Zigeng Chen, Zhenxiong Tan, Heshuai Li, Weihao Yu, Songhua Liu, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.02077) · [PDF](https://arxiv.org/pdf/2612.02077) · [HF](https://huggingface.co/papers/2612.02077)

World action models (WAMs) typically leverage pretrained video generation backbones to couple robot action prediction with future visual dynamics modeling, enabling policies to anticipate how the environment may evolve. Although WAMs differ in how predicted futures are used at inference, future visual prediction remains a common training objective that encourages the model to learn how the scene may evolve from the…

## 35. DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing

- 分数：26.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, spec, planning
- 作者：Jeahun Sung, Seungho Choi, Taekyung Kim, Jihyong Oh
- 链接：[arXiv](https://arxiv.org/abs/2611.39488) · [PDF](https://arxiv.org/pdf/2611.39488) · [HF](https://huggingface.co/papers/2611.39488)

Instruction-guided image editors can perform requested edits while overlooking their physical consequences. In multi-turn editing, these consequences depend on states established by earlier edits, requiring both physical updates and state preservation. To this end, we propose DOMINO, a training-free, cause-and-effect-aware graph-based agent for physically plausible multi-turn image editing. Our framework consists of…

## 36. FrontierVideo: Benchmarking Coding Agents for Professional Video Production

- 分数：26.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, coding, spec
- 作者：FrontierVideo Bench Team
- 链接：[arXiv](https://arxiv.org/abs/2611.39988) · [PDF](https://arxiv.org/pdf/2611.39988) · [HF](https://huggingface.co/papers/2611.39988)

Coding agents are extending digital artifact creation from documents and websites to video. Professional video production requires precise control over appearance, layout, timing and motion, yet existing benchmarks struggle to verify these fine-grained requirements reliably. We introduceFrontierVideo, a benchmark of 100 tasks across five production categories, with 20 in each. Each task requires an editable source…

## 37. ThinkerBell: Understanding Before Generation for Track-Conditioned Video Motion Editing

- 分数：25.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Minjung Shin, Sooyeon Go, Dongseok Shim, Takashi Shibuya, Shusuke Takahashi, Wei-Yao Wang, Youngjung Uh, Yuki Mitsufuji
- 链接：[arXiv](https://arxiv.org/abs/2611.40295) · [PDF](https://arxiv.org/pdf/2611.40295) · [HF](https://huggingface.co/papers/2611.40295)

Video motion editing aims to change object or camera motion in a source video while preserving its content. Sparse point trajectories are a convenient way to specify the target motion, yet existing methods treat them only as geometric constraints and leave the generator to infer what motion they imply, which fails under complex edits. We propose to understand the sparse tracks before generation. ThinkerBell couples…

## 38. Zero-Data On-Policy Self-Evolution of Large Language Models

- 分数：25.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Jiashuo Sun, Xueqiang Xu, Hao Zhang, Chengsong Huang, Shaokun Zhang, Yixuan Xie, Heng Wang, Pengcheng Jiang, Tao Feng, Jiaxuan You, Jiaxin Huang, Shaowen Wang, Jiawei Han
- 链接：[arXiv](https://arxiv.org/abs/2612.00577) · [PDF](https://arxiv.org/pdf/2612.00577) · [HF](https://huggingface.co/papers/2612.00577)

On-policy self-distillation (OPSD) pairs training problems with privileged information to supervise a model's own rollouts. The learning value of each pair depends on the current model, making effective pairs difficult to curate. We introduce On-Policy Self-Evolution (OPSE), a zero-data method in which the model acts as a synthesizer, writing problems around strategies it might overlook as a solver. It expresses…

## 39. NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature

- 分数：25.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Heli Qi, Minghao Liu, Jiarui Liu, Jingzhe Ding, Qingcheng Zeng, Weijia Zhang, Yunze Xiao, Yuchen Wu, Bing Zhao, Jen-Tse Huang, Stephen Huang, Zhijing Jin, Eli Cheung, Mona Diab, Weihao Xuan
- 链接：[arXiv](https://arxiv.org/abs/2611.38050) · [PDF](https://arxiv.org/pdf/2611.38050) · [HF](https://huggingface.co/papers/2611.38050)

Coding agents have progressed from writing single functions to resolving issues in real repositories and, most recently, to building entire repositories from natural-language requirements. As these repositories grow to the size of a production library, benchmarks face two challenges: specifying requirements that depend on one another, and measuring how much of a delivery works, which a whole-task verdict misses and…

## 40. Progress-Aware On-Policy Distillation for Multimodal Agents

- 分数：24.5  ·  HF 赞：25  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Meng Yang, Rongxue Li, Shurui Li, Hao Zhou, Yongliang Tao, Lulu Hu, Bin Yang, Zhao Xu, Weihua Luo, Bowen Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.40952) · [PDF](https://arxiv.org/pdf/2611.40952) · [HF](https://huggingface.co/papers/2611.40952)

Standard on-policy distillation (OPD) applies a uniform objective across student-visited states. In long-horizon multimodal tasks, however, local teacher alignment can become decoupled from realized student progress. We identify low-progress continuation, where compact agents continue searching or invoking tools without meaningfully updating their answer state. We present Δ-OPD, a progress-aware distillation method…

## 41. Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation

- 分数：24.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Jinzhong Gu, Jiakai Chen, Xinyi Cao, Yan Shen, Hangke Sui, Shutian Zheng, Xiang Xiao, Haoran Lu, Fan Xu, Lu Shi, Daochen Shi, Ruihua Zhang, Wei Zhan, Masayoshi Tomizuka, Ruihai Wu
- 链接：[arXiv](https://arxiv.org/abs/2611.31098) · [PDF](https://arxiv.org/pdf/2611.31098) · [HF](https://huggingface.co/papers/2611.31098)

Scaling robot manipulation learning remains challenging due to the high cost of collecting real-world interaction data. Real-to-Sim-to-Real (Real2Sim2Real) offers a promising route by enabling policy learning in simulation grounded in real-world observations, yet scaling this paradigm across diverse tasks and physical interactions remains difficult. We introduce Real2Worlds2Real, a self-improving agentic framework…

## 42. Native Position Reindexing for Sparse Attention

- 分数：24.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Lei Zhu, Zexuan Qiu, Zhiwei Li, Zhongwei Wan, Tong Che, Huayang Li, Tian Liang, Hao Gu, Zhijiang Guo, Irwin King, Leo Liang
- 链接：[arXiv](https://arxiv.org/abs/2611.37952) · [PDF](https://arxiv.org/pdf/2611.37952) · [HF](https://huggingface.co/papers/2611.37952)

Sparse attention typically inherits positional encodings designed for dense attention, despite changing each query's context. Although sparse attention bounds the number of attended keys, these encodings retain large original-sequence distances poorly covered or unseen during training. We argue that positional distances should instead be co-designed with sparse attention, letting long-range interactions share…

## 43. Omni-modal Compression can be Surprisingly Simple

- 分数：24.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Zhiyuan Liang, Pengcheng Wang, Jianyu Zhang, Jiashu Yang, Wangbo Zhao, Yang You
- 链接：[arXiv](https://arxiv.org/abs/2611.39519) · [PDF](https://arxiv.org/pdf/2611.39519) · [HF](https://huggingface.co/papers/2611.39519)

Omni-modal large language models (OLLMs) convert audio-visual clips into thousands of tokens, inducing substantial inference overhead. Existing compression methods rely on heuristics such as key-frame selection, cross-modal token pairing, and additional scoring passes within the model. However, these procedures also introduce non-negligible bottlenecks that can hinder or even erase acceleration. We revisit if these…

## 44. RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents

- 分数：23.5  ·  HF 赞：11  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning, planning
- 作者：Kaining Ying, Lihong Lin, Haonan Han, Zhiquan Wu, Junyan He, Chen Xin, Guanglu Wan, Jie Hu, Henghui Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.02012) · [PDF](https://arxiv.org/pdf/2612.02012) · [HF](https://huggingface.co/papers/2612.02012)

Evaluating robot-use agents on long-horizon tasks requires diverse physical environments with verifiable solutions and outcomes. We introduce RoboEscape, a framework for generating verifiable escape rooms for robot-use agents. To escape, an agent must explore rooms, discover and combine clues, operate physical mechanisms, and avoid irreversible mistakes. RoboEscape generates candidate levels by composing reusable…

## 45. SniffQA: Smelling and Reasoning about Hidden Sources in Odor Mixtures

- 分数：23.5  ·  HF 赞：7  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, evaluation, benchmark, retrieval
- 作者：Like Liu, Shriram Damodaran, Soumyaratna Debnath, Jiayi Sun, Lin Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.02438) · [PDF](https://arxiv.org/pdf/2612.02438) · [HF](https://huggingface.co/papers/2612.02438)

Smell often reveals what sight misses, such as fruit sealed in a bag, and electronic noses (e-noses) now let machines record odors. However, olfactory reasoning lacks benchmarks: existing olfaction datasets focus on odor classification or retrieval, and multimodal benchmarks omit olfaction. To this end, we introduce SniffQA, to our knowledge the first benchmark for vision-olfaction-language (VOL) question answering,…

## 46. Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, coding
- 作者：Zekai Li, Jiayi Yu, Jinlu Zhang, Leyao Wei, Xinze Liu, Zekun Qi, Yuxuan Wan, Luyang Niu, Sikai Liang, Ruixi Yu, Xuchuan Chen, Zhuo Cao, Dairu Liu, Yintianrun Zhang, YingSheng Zhang, He Wang, Yizhou Wang, Li Yi
- 链接：[arXiv](https://arxiv.org/abs/2611.41846) · [PDF](https://arxiv.org/pdf/2611.41846) · [HF](https://huggingface.co/papers/2611.41846)

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and…

## 47. Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors

- 分数：22.5  ·  HF 赞：9  ·  来源：huggingface + arxiv
- 兴趣命中：agent, language model, spec
- 作者：Guian Fang, Mengsha Liu, Mike Zheng Shou
- 链接：[arXiv](https://arxiv.org/abs/2612.02439) · [PDF](https://arxiv.org/pdf/2612.02439) · [HF](https://huggingface.co/papers/2612.02439)

Automatically generating scientific method figures requires both content faithfulness and geometric correctness. Existing approaches fall into two families: one directly produces non-editable raster images, while the other generates vector code but asks the model to predict absolute coordinates, which is where layout errors originate and where they are hardest to repair automatically. We propose Agent2Figure, which…

## 48. MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory

- 分数：22.0  ·  HF 赞：24  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Jangho Park, Beomsu Kim, Gihyun Kwon, Jong Chul Ye
- 链接：[arXiv](https://arxiv.org/abs/2611.35688) · [PDF](https://arxiv.org/pdf/2611.35688) · [HF](https://huggingface.co/papers/2611.35688)

History-dependent embodied tasks require robots to remember past observations when choosing the next subgoal and target object. Once such a decision is made, a pretrained action policy can execute it from the current observation without retraining. The remaining challenge is to maintain and efficiently query a compact representation of the growing visual history at bounded cost. We present MemJev, a high-level…

## 49. ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression

- 分数：22.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Daehyeon Choi, Sangwoo Youn, Chanho Park, Jaihoon Kim, Phillip Y. Lee, Byung-Kwan Lee, Minhyuk Sung
- 链接：[arXiv](https://arxiv.org/abs/2611.41446) · [PDF](https://arxiv.org/pdf/2611.41446) · [HF](https://huggingface.co/papers/2611.41446)

Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before future questions are known, risking the loss of relevant information. We introduce ReSQue (Representative Surrogate Query), which directly learns reusable queries to preserve information needed by future questions. We define oracle attention as the attention averaged over possible future questions,…

## 50. IdeaReward: Benchmarking and Training Reward Models for Research Idea Generation

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Amy Xin, Xinming Xu, Yunjia Qi, Bin Xu, Lei Hou, Juanzi Li
- 链接：[arXiv](https://arxiv.org/abs/2611.36487) · [PDF](https://arxiv.org/pdf/2611.36487) · [HF](https://huggingface.co/papers/2611.36487)

Research idea generation aims to produce research ideas that can be developed into publication-worthy research projects. However, as large language model (LLM)-based systems generate research ideas at scale, the central bottleneck shifts from producing candidate ideas to reliably evaluating, selecting, and improving them before costly research execution. Reward models offer a promising solution for this goal by…

## 51. Acting on Recorded Events: Agentic Viewpoint Authoring via Dynamic Target Grounding and Correction

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Longjun Luo, Weilong Yan, Hongbin Xu, Gang Xu, Liangqiong Qu, Yongyong Chen, Ming Li
- 链接：[arXiv](https://arxiv.org/abs/2611.40544) · [PDF](https://arxiv.org/pdf/2611.40544) · [HF](https://huggingface.co/papers/2611.40544)

4D world models can synthesize new views of the same event along a specified camera trajectory. Choosing that trajectory from a filming instruction requires understanding what the viewer should see and when it matters. We study intent-driven viewpoint authoring, in which users take a monocular recording and a filming instruction as input and produce a camera trajectory with a new video of the same event. In our…

## 52. Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Dehong Zheng, Tong Zhu, Yunkai Chai, Xiaoyang Chen, Zefeng He, Zhe Xu, Xuyang Hu, Xinyu Zhang, Zongliang Wu, Zhongzhi Zhang, Yafu Li, Yu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2611.39694) · [PDF](https://arxiv.org/pdf/2611.39694) · [HF](https://huggingface.co/papers/2611.39694)

Looped Transformers scale computational depth at a fixed parameter count, yet their key--value (KV) cache grows linearly with recursion depth under standard attention. Because recursions process the same sequence, their KV representations may encode shared and recursion-specific information. By learning memory-sharing policies during pretraining, we find that under simulated storage pressure, early KV…

## 53. InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, reasoning, spec
- 作者：Hanzuo Liu, Kaicheng Yang, Junfeng Tian, Defeng Zhou, Zhihan Shan, Xianglong Yan, Yibai Chen, Xin Yan, Wenyi Li, Chunyu Liu, Yizhe Chi, Yong Yan, Youjie Zheng, Zheng Jiang, Calvin Xiao, Kaisen Yang, Huan-ang Gao
- 链接：[arXiv](https://arxiv.org/abs/2611.40962) · [PDF](https://arxiv.org/pdf/2611.40962) · [HF](https://huggingface.co/papers/2611.40962)

Research ideation is a pivotal first step toward autonomous scientific discovery. Human researchers often identify important problems in accumulated literature knowledge and connect insights within or across fields to propose new explanations or mechanisms for solving problems. Inspired by this process, we combine reusable external knowledge organization with reasoning in an agent's limited working context. We…

## 54. Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Anbang Wang, Jiahao Lu, Yongsen Mao, Hongli Xu, Weilong Yan, Chunyu Zou, Siyu Hong, Zhiyuan Zhang, Jingwei Huang, Yuan Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.41277) · [PDF](https://arxiv.org/pdf/2611.41277) · [HF](https://huggingface.co/papers/2611.41277)

Code world models, where coding agents or 3D programs construct a scene and explore it along a camera path, require specifying both how a world evolves across views and what each instance looks like. Existing renderers guide layout and camera motion with geometric proxies (such as depth maps, 3D boxes, or coarse meshes), assuming that the opening frame and text suffice to define appearance. This assumption breaks…

## 55. RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, coding
- 作者：Jingxiang Guo, Jiaqi Bai, Weize Li, Yujie Zang, Haoyuan Deng, Haichao Liu, Puming Jiang, Huang Huang, Peiqi Yu, Zihan Ding, Quanyi Li, Zeyi Li, Jiayi Li, Yanzhe Chen, Yiyuan Pan, Shangtao Li, Siyuan Cen, Haoyi Duan, Chen Gao, Jindou Jia, Jiachen Li, Zhigen Zhao, Kaixin Li, Kevin Qinghong Lin, Kevin Yuchen Ma, Anxing Xiao, Cunjun Yu, Kaiyuan Chen, Yongxi Lai, Shuangyu Xie, Xiaopan Zhang, Haoyu Zhao, Uksang Yoo, Zehao Wang, Yuhang Zheng, Xinyue Zhu, Kaichen Zhou, Zhenyu Wei, Mike Zheng Shou, Ziwei Wang, Yan Wu, Mingyu Ding, Zhuo Xu, Jiachen Li, Yilun Du, Yuke Zhu, Jiajun Wu, David Hsu, Ken Goldberg, Jianfei Yang, Shuicheng Yan
- 链接：[arXiv](https://arxiv.org/abs/2611.39431) · [PDF](https://arxiv.org/pdf/2611.39431) · [HF](https://huggingface.co/papers/2611.39431)

Foundation models are extending the scope of robotic intelligence beyond task execution to the development and improvement of robot code and capabilities. This emerging paradigm, termed agentic robotics, where coding agents write and refine code for robots, calls for a unified account of what agents decide and how their decisions affect robot performance. We introduce a taxonomy organized around three complementary…

## 56. Granite Docling V2: Technical Report

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, benchmark, language model, coding
- 作者：Ahmed Nassar, Matteo Omenetti, Christoph Auer, Cesar Berrospi Ramis, Michele Dolfi, Said Gürbüz, Viktor Kuropiatnyk, Nikolaos Livathinos, Maksym Lysak, Ingmar Meijer, Tim Strohmeyer, Panos Vagenas, Valery Weber, Ahmetcan Yavuz, Daniel DeAlcala, Peter El Hachem, Vittorio Pippi, Emmanuele Vivoli, Peter Staar
- 链接：[arXiv](https://arxiv.org/abs/2611.37727) · [PDF](https://arxiv.org/pdf/2611.37727) · [HF](https://huggingface.co/papers/2611.37727)

We present Granite Docling V2, a family of two compact vision-language models, Granite Docling V2 500M and Granite Docling V2 2B, designed around one principle: a document's representation should preserve its structure as well as its text. Each model converts a page image directly into DocLang, a structured markup language in which every element carries its type, its position on the page and its place in the reading…

## 57. LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model, large language, spec
- 作者：Chengxing Xie, Deyao Hong, Erle Zhu, Mingyu Su, Tongkai Yang, Hongning Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.40397) · [PDF](https://arxiv.org/pdf/2611.40397) · [HF](https://huggingface.co/papers/2611.40397)

Large language model (LLM) agents often work in stable workspaces that remain unchanged while they think. However, many real-world tasks require real-time perception and interaction with dynamic environments. To evaluate this capability, we introduce LiveCraft, a benchmark for long-horizon visual agents in real-time open worlds. Built on the open-world game Minecraft, LiveCraft contains eight survival stages, a…

## 58. RoMA: VLM as Universal Robot Policy via Environment Scaling

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, language model, coding
- 作者：Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.41797) · [PDF](https://arxiv.org/pdf/2611.41797) · [HF](https://huggingface.co/papers/2611.41797)

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable…

## 59. Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models

- 分数：20.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Simone Caldarella, Matteo Farina, Rahaf Aljundi, Elisa Ricci, Massimiliano Mancini
- 链接：[arXiv](https://arxiv.org/abs/2612.01883) · [PDF](https://arxiv.org/pdf/2612.01883) · [HF](https://huggingface.co/papers/2612.01883)

We study the novel problem of preventing identity leakage of any individual in Multimodal Large Language Models (MLLMs). To enable standardized evaluation in this new setting, we introduce TUTUS, a multimodal benchmark that assesses anonymization along three complementary desiderata: identity suppression, utility preservation, and robustness to malicious inputs. Using TUTUS, we conduct a systematic evaluation of…

## 60. LegoReview: Scaling Code Review Data with Verification from Pull Request Histories

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Ruoyu Wang, Jierun Chen, Yuxin Jiang, Chaofan Tao, Shaowei Wang, Sidi Yang, Conghao Xiong, Yiming Du, Tiezheng Yu, Kim-Hui Yap, Lifeng Shang, Xiao-Hui Li, Haoli Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.00862) · [PDF](https://arxiv.org/pdf/2612.00862) · [HF](https://huggingface.co/papers/2612.00862)

As coding agents write a growing share of software, automated code review becomes increasingly necessary. Training capable reviewers calls for scaling verifiable tasks and verified trajectories. However, code review produces open-ended, natural-language findings whose correctness cannot be verified simply by running tests. We observe that pull request (PR) histories provide an implicit verification signal:…

## 61. Sampler Replay: Train The Sampler Not The Trainer in Reinforcement Learning with Verifiable Rewards

- 分数：19.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Milad Aghajohari, Kamran Chitsaz, Sarath Chandar, Alessandro Sordoni, Michael Noukhovitch, Aaron Courville
- 链接：[arXiv](https://arxiv.org/abs/2611.41862) · [PDF](https://arxiv.org/pdf/2611.41862) · [HF](https://huggingface.co/papers/2611.41862)

Train-inference mismatch is a well-known problem that degrades reinforcement learning with verifiable rewards (RLVR) performance. This problem is currently framed as training the trainer with samples coming from an imperfect version of itself: a sampler optimized to meet some efficiency criteria. Therefore, current RLVR algorithms are designed to account for the discrepancy in the trainer's gradient due to the…

## 62. Visual In-Context Reinforcement Learning with General-Purpose Pretrained Regressors

- 分数：19.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Heng-Zhuang Li, Zhen Xu, Hao-Run Cai, Si-Yang Liu, Jun-Peng Jiang, Han-Jia Ye
- 链接：[arXiv](https://arxiv.org/abs/2612.01153) · [PDF](https://arxiv.org/pdf/2612.01153) · [HF](https://huggingface.co/papers/2612.01153)

Interactive visual environments such as games and embodied control require decisions over high-dimensional visual observations and long decision horizons, making policies costly to train and tune for each new task. In-context reinforcement learning avoids per-task training by conditioning a pretrained model on past interactions. Several methods rely on domain-specific pretraining or label historical interactions…

## 63. WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation

- 分数：19.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Chengzhi Wang, Yuke Zhao, Zanyang Huang, Zeyu Zhang, Shiyuan Zhang, Weijie Wang, Akide Liu, Jiasheng Tang, Yinghao Yu, Bohan Zhuang
- 链接：[arXiv](https://arxiv.org/abs/2611.41757) · [PDF](https://arxiv.org/pdf/2611.41757) · [HF](https://huggingface.co/papers/2611.41757)

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes. Existing benchmarks rely on fixed task sets or passive-video judges, which cannot generate new physics-verified tasks or reliably adapt them across incompatible model interfaces--where subtle setup or conversion errors can bias evaluation…

## 64. VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, spec, retrieval
- 作者：Qiuchen Wang, Shunyu Liu, Junjie Zhang, Yilun Kong, Zheng Zhang, Dacheng Tao
- 链接：[arXiv](https://arxiv.org/abs/2611.37268) · [PDF](https://arxiv.org/pdf/2611.37268) · [HF](https://huggingface.co/papers/2611.37268)

Reasoning over long-horizon embodied experience requires models to understand how visual evidence relates to motion, location, and time. However, existing methods reconstruct scenes or build explicit scene graphs offline, providing limited flexibility for organizing task-relevant evidence across instances within the model's context. We introduce VimRobo for online, in-context reconstruction of task-relevant scene…

## 65. RAR^2: Reliability-Aware Rubrics as Rewards for Reinforcement Learning

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, evaluation, spec
- 作者：Zhangyue Yin, Yufei Huang, Xiong Kuang, Zongwei Li, Hao Ma, Jirui Yang, Boyang Liu, Qiushi Sun, Helena Shunhua Zhao, Ming Zhang, Shihan Dou, Tao Gui, Xuanjing Huang, Jianfeng Yan, Fengzong Lian
- 链接：[arXiv](https://arxiv.org/abs/2611.39795) · [PDF](https://arxiv.org/pdf/2611.39795) · [HF](https://huggingface.co/papers/2611.39795)

LLMs are increasingly deployed across open-ended tasks, where high-quality outputs must satisfy multiple, task-specific criteria. Rubric-based evaluation makes these criteria explicit and is used to assess complex outputs in specialized, high-stakes domains. The Rubrics as Rewards (RaR) framework extends this approach to reinforcement learning by aggregating rubric-level verdicts into structured reward signals. We…

## 66. ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Ruibing Wang, Congyue Zhou, Zhen Fang, Xinge Peng, Yongxuan Lv, Haodong Li, Guohui Zhang, Xiaoxiao Ma, Lin Chen, Jie Huang, Feng Zhao
- 链接：[arXiv](https://arxiv.org/abs/2611.36206) · [PDF](https://arxiv.org/pdf/2611.36206) · [HF](https://huggingface.co/papers/2611.36206)

Reliable 3D scenes provide a foundation for interactive experiences and embodied simulation. Coding agents offer a flexible way to build and edit these scenes through executable programs that describe geometry, appearance, and layout. These tasks, however, require not only executable code and convincing renderings, but also coherent layouts and physically plausible object relationships. Assessing these requirements…

## 67. Eureka: Lean Proofs as a Public Research Service

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Debargha Ganguly, Vikash Singh, Wei Zhang, Joe Stubbs, Sreehari Sankar, Mohsen Hariri, Weicong Chen, Yanyan Zhang, Shouren Wang, Wang Yang, Chaoda Song, Alexander Nemecek, Osama Zafar, Idan Davidovich, Yuting Shao, Kai Ye, Biyao Zhang, Xinpeng Li, Vipin Chaudhary
- 链接：[arXiv](https://arxiv.org/abs/2611.41292) · [PDF](https://arxiv.org/pdf/2611.41292) · [HF](https://huggingface.co/papers/2611.41292)

Eureka is a public service that completes proofs in Lean. It runs an open-weight model, DeepSeek-V4.1-Flash, with no task-specific training, on research computing at the Texas Advanced Computing Center (TACC). A proof is returned after an independent checker confirms that the user's statements are unchanged and replays the proof in Lean's kernel. Across eight benchmarks in competition mathematics, graduate…

## 68. Adversarial Procedural Modeling: Learning Programs for Building Interiors

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Fedor Rodionov, Christian Stippel, Michael Birsak, Florian Rist, Ivan Viola, John Femiani, Peter Wonka
- 链接：[arXiv](https://arxiv.org/abs/2611.40922) · [PDF](https://arxiv.org/pdf/2611.40922) · [HF](https://huggingface.co/papers/2611.40922)

We propose Adversarial Procedural Modeling (APM): a framework in which a Generator Agent uses a language-model backend to write and revise a reusable probabilistic program rather than construct each 3D scene through individual placement instructions. The generator runtime executes the probabilistic program via an interpreter and can generate a wide variety of scenes through random sampling. A separate Discriminator…

## 69. Clipstral: Image, Video, and Multilingual Text Embedder

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：benchmark, spec, retrieval
- 作者：Umberto Tomasini, Federico Baldassarre, Rupert Menneer, Matthieu Futeral, Josselin Somerville Roberts, Matthieu André, Hugo Thimonier, Sean Cha, Kilian Tep, Emmanuel Gottlob, Tomas Hodan, Sagar Vaze, Aaron Buhendwa, Abdelaziz Bounhar, Abhijeet Somani, Aditi Kabra, Adrian Valente, Adrien Petralia, Adrien Sadé, Agnes Valenti, Alan Jeffares, Albert Jiang, Alberto Bietti, Aleksandr Dremov, Aleksandr Timashov, Alexandre Cahill, Alexandre Gavaudan, Alexandre Laval, Alexandre Sablayrolles, Alexandros Sanchez Vassopoulos, Amélie Héliou, Amos You, André Jonasson, Andrea Tirinzoni, Andreas Fürst, Andrew Bai, Andrew Zhao, Andy Ehrenberg, Andy Lo, Angele Lenglemetz, Anmol Agarwal, Ansgar Pfeifer, Antonia Calvi, Antonio Tirone, Arata Suzuki, Arjun Majumdar, Arnaud Tournier, Arnav Arora, Artem Korkhov, Arthur Fournier, Arthur Wilcke, Artjom Joosen, Ash Kumar, Augustin Lombard, Avi Sooriyarachchi, Aylin Guliz Akkus, Aysenur Karaduman Utkur, Bachir Djermani, Baptiste Bout, Baptiste Rozière, Barna Pásztor, Baudouin De Monicault, Benjamin Holzschuh, Benjamin Tibi, Benno Stein, Bernhard Stadlbauer, Bhargavi Bhaskar, Binbing Hou, Błażej Osiński, Boris van Breugel, Brennan Sprinkle, Camille Le Scao, Chaoran Yu, Charlotte Cronjäger, Chen-Yo Sun, Chris Bamford, Christian Wallenwein, Christophe Renaudin, Claudio Teixeira Medeiros, Clémence Lanfranchi, Colin Bonatti, Corentin Barreau, Corentin Sautier, Cyprien Courtot, Daniel Lopes, Daniel Marczak, Darius Dabert, David Byrne, Diego Couto de las Casas, Dominik Nuss, Dylan Rubini, Dzmitry Soupel, Edouard Vilain, Elizaveta Demyanenko, Elliot Chane-Sane, Emilien Fugier, Emma Bou Hanna, Erik Aas, Etienne Duchesne, Etienne Goffinet, Fabian Paischer, Fabian Schlager, Faruk Ahmed, Félix Rosseeuw, Filip Szatkowski, Filippo Vicentini, Florian Sestak, Florian Wiesner, Gabrielle Berrada, Gaëtan Ecrepont, Gaspard Blanchet, Gaspard Donada Vidal, Gaurav Mahajan, Gauthier Guinet, Genevieve Hayes, George Christoglou, Georgii Novikov, Giada Pistilli, Gonzague de Carpentier, Graeme Nail, Guillaume Breton, Guillaume Kunsch, Guillaume Lample, Guillaume Martin, Guillaume Neau, Guillaume Raille, Guillaume Richard, Guillem Simeon Miquel, Gunjan Dhanuka, Gunshi Gupta, Hamza Senhaji Rhazi, Han Zhou, Hédi Hadiji, Himanshu Jaju, Hope McGovern, Hubert de Parseval, Hugo Cisneros, Hugo Germain, Hugo Venturini, Hyeonju Lee, Hyunwoo Oh, Iliass Lasri, Ilyas Oulkadda, Jacques Sun, Jade Hardouin, Jakub Krajewski, Jan Ludziejewski, Jason Rute, Jean de Becdelièvre, Jean Quentin, Jean-Malo Delignon, Jessica Chudnovsky, Jianchao Li, Jie Zhang, Joachim Studnia, Joep Barmentlo, Johannes Brandstetter, John Harvill, Jonas Amar, Jonas Schweizer, Jonathan Crabbe, Jonathan Roberts, Joran Lereec, Joséphine Delas, Jules Depersin, Julien Denize, Julien Tauran, Julien Verlaguet, Karmesh Yadav, Kartik Khandelwal, Kathleen Butler, Kelvin Ou, Khemi Chew Jia Jin, Khyathi Chandu, Konstantin Mishchenko, Kris Jankowski, Kriz Chan, Kush Jain, Larissa Laich, Laura Calem, Laurence Aitchison, Laurent Callot, Laurent Direr, Laurent Fainsin, Léo Cotteleer, Léonard Blier, Loic Chadoutaud, Loïck Chambon, Lorenzo Proietti, Louis Faucon, Louis Martin, Lu Li, Luc Boudier, Lucas Fernandes Martins, Lucas Gestin, Lucas Mebille, Lucien Doustaly, Lucile Saulnier, Ludovic Ho Fuh, Luis Montero, Łukasz Borchmann, Maarten Buyl, Malik Hassan Raza, Manon Chossegros, Marcin Możejko, Margaret Jennings, Markus Hennerbichler, Martin Alexandre, Mathieu Poirée, Mathieu Schmitt, Mathilde Guillaumin, Mathis Felardos Saint Jean, Matthieu Dinot, Maurits Bleeker, Mauro Comi, Max Mynter, Maxim Hugo Berman, Maxime Darrin, Maxime Louis, Maximilian Augustin, Maximilian Müller, Mehdi Bouaziz, Melina Jingting binti Laimon, Mert Unsal, Mia Chiquier, Michael Pilcer, Michał Pietruszka, Michał Zając, Mickaël Seznec, Mikhail Biriuchinskii, Minh-Quang Pham, Minwoo Kang, Mircea Lica, Morgane Rivière, Namit Katariya, Nathan Bout, Nathan Grinsztajn, Nathan Simpson, Neeraj Aggarwal, Neil Ashton, Neil Mallinar, Nick Bührer, Nicolas Moreau, Nicolò Lucchesi, Nohé Hinniger-Foray, Ola Mysiak, Oliver Leicht, Olivier Bousquet, Olivier Koch, Parag Jain, Patricia Wang, Patrick Blies, Patrick von Platen, Patryk Saffer, Paul Jacob, Paul Teiletche, Paul Wambergue, Paula Kurylowicz, Pavankumar Reddy Muddireddy, Pavel Kuksa, Philippe Formont, Philippe Pinel, Philomène Chagniot, Pierre Stock, Pierre-André Savalle, Piotr Miłoś, Poojan Shah, Prateek Gupta, Pravesh Agrawal, Quentin Desreumaux, Quentin Selle, Quentin Torroba, Quentin Wargnier, Quercus Hernandez, Ram Ramrakhya, Randall Isenhour, Ranjit Parva, Raphaël Balouka, Raphael Rialland, Raul Perez Pelaez, Reinhard Sonnleitner, Rémi Delacourt, Richard Kurle, Rishi Shah, Rob Romijnders, Rohan Shah, Rohin Arora, Romain Réocreux, Romain Sauvestre, Roman Soletskyi, Ronan Riochet, Rosalie Millner, Samuel Barry, Samuel Belkadi, Samuel Humeau, Samuele Papa, Sanchit Gandhi, Sandeep Subramanian, Sandeep Suresh Cranganore, Sarthak Mittal, Saskia Marie Adaime, Scott Matthews, Sebastian Kaltenbach, Seungjae Jung, Shashwat Verma, Sherif Waly, Shrimai Prabhumoye, Shubham Gupta, Siddhant Ramesh Waghjale, Siddharth Gandhi, Simon Lepage, Siva Reddy Goli, Soham Ghosh, Sophie Marbach, Srijan Mishra, Stanislas Lange, Steve Hong, Sumukh Aithal, Szymon Antoniak, Tarun Kumar Vangani, Teddy Turquet, Teven Le Scao, Théo Cachet, Theo Simon Sorg, Thibaut Lavril, Thomas Chabal, Thomas Coste, Thomas Defard, Thomas Foubert, Thomas Loux, Thomas Robert, Thomas Wang, Tiancheng Chen, Tim Lawson, Tim Wallis, Tobias Kronlachner, Tom Bewley, Tom Edwards, Triantafyllos Afouras, Tuhin Das, Tyler Wang, Udit Saxena, Ulrick Blé, Umar Jamil, Valentin Macé, Van Phung, Vibha Masti, Victor Jouault, Victor Letzelter, Victor Paltz, Victor Poucheret, Vincent Maladière, Vincent Pfister, Virgile Richard, Vladislav Bataev, Wassim Bouaziz, Wen Ding Li, Will Flanagan, William Havard, William Marshall, Witold Jędrzejewski, Xiaofei Luo, Xing Han Lu, Xinghui Li, Xingran Guo, Xinyu Yang, Xuanyu Zhang, Yann Dreze, Yann Viegas, Yannic Neuhaus, Yassine El Ouahidi, Yassine Turki, Yassir Bendou, Yessin Moakher, Yi He, Yi Xu, Yihan Wang, Yimu Pan, Yuying Zhu, Yves Martin, Zaccharie Ramzi, Zhenlin Xu, Zsófia Csákány
- 链接：[arXiv](https://arxiv.org/abs/2611.40240) · [PDF](https://arxiv.org/pdf/2611.40240) · [HF](https://huggingface.co/papers/2611.40240)

Embedding images, videos and text in a shared space enables retrieval, curation and zero-shot classification over large media collections. Real collections are heterogeneous, with images and videos across a wide range of resolutions and descriptions that can be long and multilingual. Yet, no compact open model excels at both retrieval and classification across this full range. We introduce Clipstral, a 1.2B…

## 70. Agentic Group Evolution For Frontier Scientific Discovery

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark
- 作者：Sixue Xing, Kerui Wu, Haoyu He, Yipin Guo, Yiyu Shi
- 链接：[arXiv](https://arxiv.org/abs/2612.00750) · [PDF](https://arxiv.org/pdf/2612.00750) · [HF](https://huggingface.co/papers/2612.00750)

We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind agent reviewers, who test what it claims against what it shows; an objection backed by checkable evidence blocks it, and accepted results enter a library that every agent builds on. With ten agents…

## 71. TransHarness: From Benchmark Overfitting to Transferable Harness Evolution

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Tianze Xia, Zimo Wang, Heng Tong, Zhaoxiang Liu, Shiguo Lian, Fan Huang, Wenyu Liu, Yunchao Wei, Xinggang Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.33757) · [PDF](https://arxiv.org/pdf/2611.33757) · [HF](https://huggingface.co/papers/2611.33757)

Harness evolution offers a path to improving coding agents without updating model weights. However, existing methods can overfit their evolution benchmarks, producing gains that fail to carry over to new tasks. To address this challenge, we introduce Transferable Harness Evolution (TransHarness), which evolves harness intervention policies from same-task success-failure contrasts. These policies couple…

## 72. RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, planning
- 作者：Abdullah Hamdi, Carlos Hinojosa
- 链接：[arXiv](https://arxiv.org/abs/2611.36109) · [PDF](https://arxiv.org/pdf/2611.36109) · [HF](https://huggingface.co/papers/2611.36109)

Segmenting anatomies and pathologies in 3D medical images underpins diagnosis, treatment planning, and disease monitoring. Yet dense 3D labels are among the scarcest data in medicine, and segmentation models trained on them generalize poorly beyond their training distribution. General-purpose Multimodal Large Language Models (MLLMs) are not trained to segment volumes, but they already know much of the anatomy and…

## 73. SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, context window, reinforcement learning, benchmark
- 作者：Xiangyuan Xue, Yifan Zhou, Shengji Tang, Zidong Wang, Zeyu Lu, Zhenfei Yin, Wanli Ouyang
- 链接：[arXiv](https://arxiv.org/abs/2611.41420) · [PDF](https://arxiv.org/pdf/2611.41420) · [HF](https://huggingface.co/papers/2611.41420)

Integrating context compaction techniques into agentic reinforcement learning (RL) allows large-language-model (LLM)-based agents to overcome the limit of the context window and to explore and learn more thoroughly on long-horizon tasks. However, current compaction-integrated agentic RL supervises trajectories only with sparse outcome rewards, which cannot tell whether a failed task results from errors or omissions…

## 74. RoboRecast: Intent-Preserving Demonstration Augmentation via Diagnosis-Driven Optimization

- 分数：18.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Yushi Long, Juzhan Xu, Haibin Huang, Chi Zhang, Yin Chen, Sida Peng, Ruizhen Hu, Xiaowei Zhou
- 链接：[arXiv](https://arxiv.org/abs/2611.32622) · [PDF](https://arxiv.org/pdf/2611.32622) · [HF](https://huggingface.co/papers/2611.32622)

Collecting diverse real-world manipulation demonstrations is costly, motivating the use of simulation to augment existing demonstrations for robot policy learning. When objects, layouts, or robots change, transferring motions from a source demonstration can produce behavior that is semantically implausible or physically infeasible in the new setting. We introduce RoboRecast, an agentic optimization framework that…

## 75. When to Respond, Where to Ground: Streaming 3D Affordance Grounding

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model
- 作者：Wenting Luan, Weilong Yan, Siqi Lu, Ming Li, Beibei Lin, Yongbin Zheng, Robby T. Tan
- 链接：[arXiv](https://arxiv.org/abs/2611.34067) · [PDF](https://arxiv.org/pdf/2611.34067) · [HF](https://huggingface.co/papers/2611.34067)

Given a continuous RGB-D stream and a language request, streaming 3D affordance grounding requires an agent to decide when to respond and where to locate the requested functional part using only observations available so far. Existing 3D affordance grounding methods typically assume complete scene observations, while streaming vision-language models lack fine-grained 3D functional grounding. Our goal is to jointly…

## 76. MLLM-as-an-Annotator: Online Video Annotation for On-Policy Self Distillation

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Jiwook Kim, Jinwoo Lee, Byunghyun Jeon, Hyunjung Shim
- 链接：[arXiv](https://arxiv.org/abs/2611.40814) · [PDF](https://arxiv.org/pdf/2611.40814) · [HF](https://huggingface.co/papers/2611.40814)

On-policy self-distillation (OPSD) post-trains a model with token-level supervision from the model itself. However, the model serves as the teacher only when given privileged information from human-annotations. These annotations are costly for video and are fixed before training, so the student continues to train on questions that are already answered correctly. We propose MLLM-as-an-Annotator, an online data…

## 77. PoolBot: A Humanoid Robot for Playing Complete Racks of Pool

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：tool use, reinforcement learning, spec
- 作者：Haotian Meng, Ting Huang, Mingju Gao, Hao Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.01696) · [PDF](https://arxiv.org/pdf/2612.01696) · [HF](https://huggingface.co/papers/2612.01696)

Humanoid robots have made rapid progress in locomotion and whole-body control, but still struggle with tasks that combine moving around a scene with precise tool use. Pool is one such task: a small error in the cue ball's launch direction makes the object ball miss the pocket, and before each shot the robot must walk to a spot from which it can strike without the cue touching the table or other balls. To address…

## 78. WorldCompiler: Learn What the View Shows, Execute How the World Changes

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：memory, language model, spec, retrieval
- 作者：Yihao Hu, Yitong Lin, Pan Wang, Deyuan Liu, Hang Wang, Xianglong Zeng, Mingda Wan, Yongqi Tong, Jiang-Ming Yang, Wei Wu, Zhihao Wen
- 链接：[arXiv](https://arxiv.org/abs/2611.41237) · [PDF](https://arxiv.org/pdf/2611.41237) · [HF](https://huggingface.co/papers/2611.41237)

Streaming video models answer questions while a scene unfolds, and many answers depend on what is no longer in view, such as a plant seen before the camera turned away. Answering therefore requires a world state that every observation updates, yet the same observation may increment a count, establish a lasting fact, or revise a transient attribute. Current systems keep more of the past accessible through memory,…

## 79. Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, coding
- 作者：Henry Yuan
- 链接：[arXiv](https://arxiv.org/abs/2612.00985) · [PDF](https://arxiv.org/pdf/2612.00985) · [HF](https://huggingface.co/papers/2612.00985)

Graphical user interface (GUI) agents operating on real mobile devices require accurate visual grounding under tight compute and resolution budgets. Standard vision-language models (VLMs) formulate click localization as autoregressive coordinate token generation, incurring multi-step decoding latency and exhibiting systematic errors on unlabeled mobile icons and wide interactive rows. We present Manina-4B-HD-1.0, a…

## 80. VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training

- 分数：17.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：reinforcement learning
- 作者：Hanzhong Guo, Jie Wu, Shen Nie, Zilyu Ye, Jiahang Cao, Zhe Zhang, Qinghao Ye, Jie Liu, Yu Gao, Xionghui Wang, Jean Ponce, Yizhou Yu
- 链接：[arXiv](https://arxiv.org/abs/2611.40610) · [PDF](https://arxiv.org/pdf/2611.40610) · [HF](https://huggingface.co/papers/2611.40610)

Group-wise post-training is widely used to align diffusion models, yet treating rewards purely as scalar weights without differentiating through the sampler makes optimization indirect and sample-inefficient. Direct reward-gradient methods such as ReFL, DRaFT-LV, DRTune, and LeapAlign improve efficiency by backpropagating differentiable rewards, but rely on truncated or partially detached surrogate paths that…

## 81. Diff4Diff: Differential Activation Quantization for Diffusion Transformers

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Philippe Bich, Chiara Boretti, Hyun-Min Chang, Lukas Cavigelli, Lorenz K Muller
- 链接：[arXiv](https://arxiv.org/abs/2611.36272) · [PDF](https://arxiv.org/pdf/2611.36272) · [HF](https://huggingface.co/papers/2611.36272)

Diffusion transformers require repeated, computationally intensive denoising evaluations, motivating low-bit weight and activation quantization. Yet low-bit activation quantization can degrade generation quality. We identify a source of this degradation in classifier-free guidance (CFG): existing quantizers process conditional and unconditional branches independently, while CFG amplifies their difference.…

## 82. SE-JEPA: Self-Evolving Latent World Models

- 分数：17.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Chen Lin, Tu Yiyang, Jiacheng Zhou, Haotian Pu, Bin Li, Longtai Zhang, Shuangkang Fang, Hongwei Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.39434) · [PDF](https://arxiv.org/pdf/2611.39434) · [HF](https://huggingface.co/papers/2611.39434)

We propose SE-JEPA, a framework that turns deployment experience into reusable predictive knowledge, enabling world models to learn continually under recurring environmental changes. The method decouples fast within-episode adaptation from cross-episode learning, building predictive capabilities by replaying observed interaction trajectories rather than directly inheriting episode-specific weight updates. SE-JEPA…

## 83. GROW: A Diagnostic Egocentric VideoQA Benchmark for Orchard Decision Reasoning

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Risa Shinoda, Wei Guo, Masashi Hatano, Kuniaki Saito, Siyao Chen, Nakamasa Inoue, Fumio Okura, Yoichi Sato
- 链接：[arXiv](https://arxiv.org/abs/2612.00853) · [PDF](https://arxiv.org/pdf/2612.00853) · [HF](https://huggingface.co/papers/2612.00853)

Agricultural decision making requires workers to combine fine-grained visual observations with specialized cultivation knowledge. Understanding the reasoning behind such decisions is essential for developing intelligent agricultural systems, yet remains largely unexplored in real-world agricultural operations. In this work, we introduce GROW (Grounded Reasoning in Orchard Work), a diagnostic egocentric VideoQA…

## 84. Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training

- 分数：17.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Mingzhe Ye, Xiao Xia, Congsheng Xu, Zhongxi Chen, Jianbo Zhou, Wenchao Yue, Xinjun Sheng, Zhijie Deng
- 链接：[arXiv](https://arxiv.org/abs/2611.35793) · [PDF](https://arxiv.org/pdf/2611.35793) · [HF](https://huggingface.co/papers/2611.35793)

Test-time training (TTT) equips vision-language-action (VLA) policies with episodic memory by adapting fast weights online. However, training one flat state end to end with the action loss can overwrite early cues, leaves retention unsupervised, and forces slow sequential optimization. We present Mem-TTT, a plug-in, self-supervised multimodal memory bank for pretrained VLAs. Parallel visual and action streams write…

## 85. Searching Ultra-Long Videos with Decision Models

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, reasoning, benchmark, language model, large language, retrieval
- 作者：Ce Zhang, Baiqi Li, Seongsu Ha, Gedas Bertasius
- 链接：[arXiv](https://arxiv.org/abs/2611.33368) · [PDF](https://arxiv.org/pdf/2611.33368) · [HF](https://huggingface.co/papers/2611.33368)

Understanding ultra-long videos requires retrieving sparse, query-relevant evidence from extensive video histories. Existing similarity-based retrieval methods are efficient, but they encode the question and the video content independently and thus often miss evidence whose relevance requires reasoning over both. Generative large language models (LLMs) can perform such reasoning, but they typically generate text…

## 86. A Simple Yet Effective Agent for Open-World Aerial Object Search

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, spec
- 作者：Jitai Hao, Liangxing Yang, Zhenyang Li, Fan Liu, Qiang Huang, Jun Yu
- 链接：[arXiv](https://arxiv.org/abs/2611.34115) · [PDF](https://arxiv.org/pdf/2611.34115) · [HF](https://huggingface.co/papers/2611.34115)

Open-world aerial object search methods often rely on persistent spatial maps, learned world models, or task-specific policy training. To examine how far a minimal, training-free design can go, we introduce SimpleUAV, an agent built around a frozen, off-the-shelf vision-language model (VLM). SimpleUAV separates current-view target assessment from history-conditioned action selection, combining fresh candidate…

## 87. PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model
- 作者：Binjie Zhang, Jiahao Tang, Alex Jinpeng Wang, Mike Zheng
- 链接：[arXiv](https://arxiv.org/abs/2611.37223) · [PDF](https://arxiv.org/pdf/2611.37223) · [HF](https://huggingface.co/papers/2611.37223)

In multimodal reasoning distillation, post-training methods such as supervised fine-tuning (SFT) enable a student vision-language model (VLM) to learn stronger reasoning capabilities from a teacher model. However, on complex figures, teacher trajectories decouple visual deduction from text termination: the teacher resolves key visual cues early in the reasoning prefix, whereas fine-grained visual ambiguities trigger…

## 88. RevGuard: Transactional, Version-Bound Contracts for LLM Document Editing

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, large language
- 作者：Jinkun Chen, Xuemin Yu, Sijia Han, Vlado Keselj
- 链接：[arXiv](https://arxiv.org/abs/2611.40161) · [PDF](https://arxiv.org/pdf/2611.40161) · [HF](https://huggingface.co/papers/2611.40161)

Large language model (LLM) agents increasingly modify persistent shared artifacts, but natural-language instructions do not define safe write authority when a workspace changes between read and commit. We present RevGuard, a transactional layer that compiles instructions into immutable, version-bound edit contracts and commits only the exact previewed state. Across 144 episodes on licensed, compilable LaTeX…

## 89. EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark
- 作者：Dolly Sah, Tanmay Sah, Harshul Jain, Tanya Sah, Saroj Pradhan
- 链接：[arXiv](https://arxiv.org/abs/2612.01881) · [PDF](https://arxiv.org/pdf/2612.01881) · [HF](https://huggingface.co/papers/2612.01881)

Most AI agent benchmarks test agents in single-actor settings. If an agent calls tools and closes a ticket, it passes. Production enterprise systems behave differently. An agent can satisfy a user's request while breaking the database, such as duplicating a refund after a network timeout, overwriting a concurrent security patch, or acting on a frozen account. To solve this problem, we introduce EnterpriseSim, an…

## 90. DuoEdit: A Unified Local Video Editing Model Learning Only Two Primitive Operators

- 分数：16.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jiayi Wu, Haoming Cai, Cornelia Fermuller, Yezhou Yang, Furong Huang, Christopher Metzler, Yiannis Aloimonos
- 链接：[arXiv](https://arxiv.org/abs/2611.35509) · [PDF](https://arxiv.org/pdf/2611.35509) · [HF](https://huggingface.co/papers/2611.35509)

Local video editing requires fine-grained subject control while harmonizing associated scene effects. These demands become more challenging when different edits involve multiple interacting subjects, yet high-quality paired training videos for such compositional edits are difficult to obtain. We show that compositional editing does not require compositional training data: it can emerge from learning only two…

## 91. DiffRAC: Repetitive Action Counting with Video Diffusion Motion Priors

- 分数：16.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：-
- 作者：Junyuan Xiao, Guangmo Yi, Jingqi Tian, Cheng Chen, Lionel Z. Wang, Wenming Yang, Xinjie Li
- 链接：[arXiv](https://arxiv.org/abs/2611.41907) · [PDF](https://arxiv.org/pdf/2611.41907) · [HF](https://huggingface.co/papers/2611.41907)

Repetitive action counting (RAC) requires identifying complete cycles in continuous motion, but visual similarity is an unreliable cue for this: a pose can recur within a single cycle, and pauses or static backgrounds produce high similarity without any repetition. We argue that video diffusion models, which must capture how content evolves across frames in order to generate coherent motion, provide a better source…

## 92. ANON: Asymmetric and Narrated Outward-expansion Network for Photo Composition Repair

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Kuan-Lin Chen, Yuan-Kang Lee, Chia-Che Chang, Chih-Heng Chang, Yu-Lun Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.37640) · [PDF](https://arxiv.org/pdf/2611.37640) · [HF](https://huggingface.co/papers/2611.37640)

Outpainting models decide what to paint, but the sides to extend and the amount on each side are still set by the user. We present ANON (Asymmetric and Narrated Outward-expansion Network), a fine-tuned vision-language model that predicts four outward expansion percentages and a short rationale from a badly framed photo. It decides the asymmetric expansion in one step, and an interchangeable outpainter fills the new…

## 93. Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Kaichun Qiao, Longwen Zhang, Qixuan Zhang, Taku Komura, Wenping Wang, Jingyi Yu, Christian Theobalt, Lan Xu, Rui Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.37349) · [PDF](https://arxiv.org/pdf/2611.37349) · [HF](https://huggingface.co/papers/2611.37349)

Recent advances in artist-style mesh generation have demonstrated the potential of diffusion models built on continuous mesh representations. Despite this progress, preserving topological integrity while enabling local editing and explicit complexity control remains challenging: existing methods frequently suffer from fragmented surfaces or holes, and offer limited support for localized revisions. In this paper, we…

## 94. Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Yuyang Hu, Yashu Liu, Tong Zhao, Xuanyu Zhou, Hongjin Qian, Jiajie Jin, Ling Huang, Zhicheng Dou
- 链接：[arXiv](https://arxiv.org/abs/2611.40408) · [PDF](https://arxiv.org/pdf/2611.40408) · [HF](https://huggingface.co/papers/2611.40408)

LLM-based agents can now handle longer tasks, such as web shopping and browser navigation. They often do well in the early steps but get stuck later. Outcome-based training such as group relative policy optimization (GRPO) offers little feedback about where these bottlenecks lie or how to overcome them. Another recent approach, on-policy distillation (OPD), provides dense feedback, but dense feedback alone does not…

## 95. PersonaFactory: Stylistic User Prompt Augmentation with Synthetic Persona Bank

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Bich Ngoc Doan, Hanna Yukhymenko, Imanol Schlag
- 链接：[arXiv](https://arxiv.org/abs/2611.34785) · [PDF](https://arxiv.org/pdf/2611.34785) · [HF](https://huggingface.co/papers/2611.34785)

Large language models increasingly replace real people in the AI development pipeline, as they are used to generate training dialogues at scale and to drive alignment and evaluation. However, out-of-the-box models produce monolingual and stylistically flat texts as synthetic user prompts, failing to replicate the real user-AI communication mechanics. We present PersonaFactory, an end-to-end pipeline that generates…

## 96. TeleMedBench: Evaluating Clinical Agents in Interactive Online Consultations

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, tool use, tool-use, benchmark, planning, retrieval
- 作者：Yalun Zhu, Xuanzhang Liu, Cheng Wei, Zhiling Ye, Jian Wang, Jinjie Gu, Zuyi Zhu
- 链接：[arXiv](https://arxiv.org/abs/2611.38796) · [PDF](https://arxiv.org/pdf/2611.38796) · [HF](https://huggingface.co/papers/2611.38796)

Online medical consultations require clinical agents to gather evidence, address patient concerns, and coordinate care across multiple turns. We introduce TeleMedBench, a multi-turn, tool-use benchmark evaluating these capabilities across 996 cases: a public split of 579 cases from NEJM and BMJ case reports and MedEdPORTAL teaching materials (to be publicly released), and a private split of 417 de-identified…

## 97. MobileLLM-R2: Advancing On-Device Language Models from Reasoning to Agents

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, language model
- 作者：Changsheng Zhao, Ernie Chang, Zechun Liu, Dylan R. Ashley, Matteo Paltenghi, Vikas Chandra, Yangyang Shi, Raghuraman Krishnamoorthi
- 链接：[arXiv](https://arxiv.org/abs/2611.39870) · [PDF](https://arxiv.org/pdf/2611.39870) · [HF](https://huggingface.co/papers/2611.39870)

Recent advances in agentic models are expanding the role of language models from reasoning and responding to interacting with applications and acting on behalf of users. Bringing this transition to on-device intelligence requires developing reliable agentic capabilities within stringent memory and computational budgets. Existing work, however, either develops proprietary construction recipes for large-scale models…

## 98. Spectral World Renderer: Unified 3D Hyperspectral Unmixing

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Chia-Ming Lee, Yu-Jou Hsiao, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu
- 链接：[arXiv](https://arxiv.org/abs/2610.19520) · [PDF](https://arxiv.org/pdf/2610.19520) · [HF](https://huggingface.co/papers/2610.19520)

Hyperspectral images (HSI) preserve material evidence lost in RGB, yet 3D material identification from multi-view HSI faces two obstacles. Spectral Gaussian splatting reconstructs spectra accurately but leaves unmixing to per-pixel post-processing, while multi-view hyperspectral capture is costly and real datasets lack pixel-level material labels and sub-pixel proportions. We propose Spectral World Renderer (SWR), a…

## 99. Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Aditi Patodiya
- 链接：[arXiv](https://arxiv.org/abs/2612.00485) · [PDF](https://arxiv.org/pdf/2612.00485) · [HF](https://huggingface.co/papers/2612.00485)

Repository-level instructions act as persistent configuration for coding agents, yet projects increasingly maintain parallel files for different tools. These files can appear reasonable in isolation while prescribing incompatible actions. We estimate how often such cross-tool conflicts occur and test whether lightweight screeners can distinguish them from legitimate tool-specific guidance. Two annotators…

## 100. HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Yuxin Chen, Zhengzhou Cai, Yi Zhang, Ziang Ye, Yaorui Shi, Mayongyi Jin, Yaqi Huo, Fan Wu, An Wang, Hansi Yang, Xi Su, Yueqing Sun, Xierui Song, Xiang Wang, An Zhang, Tat-Seng Chua
- 链接：[arXiv](https://arxiv.org/abs/2612.01122) · [PDF](https://arxiv.org/pdf/2612.01122) · [HF](https://huggingface.co/papers/2612.01122)

Large language models are increasingly deployed as general-purpose assistants to fulfill everyday user requests across applications and services. As their performance on individual tasks improves, a central question is whether agents can reliably complete entire everyday projects without further human intervention. We introduce HandsOffBench, a benchmark comprising 32 everyday projects in a dynamic simulated world…

## 101. SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：coding, spec
- 作者：Minsub Kim, Jaeeun Kil, Sungjae Lee, Jiwon Ryu, Jeongtae Lee, Hanbae Seo, Hoseung Kim, Sunghwan Shim, Jaegwang Lee, Hyunjoon Jeong, Junhee Yoo, Sunghyeon Woo
- 链接：[arXiv](https://arxiv.org/abs/2611.35534) · [PDF](https://arxiv.org/pdf/2611.35534) · [HF](https://huggingface.co/papers/2611.35534)

Recent speculative-decoding drafters such as EAGLE-3 and DFlash learn from the hidden states of the target model. Offline training computes and caches these hidden states once, and therefore needs 2-3x less GPU time than online training, which recomputes the hidden states at every step. For a standard training corpus, however, the BF16 cache takes 34-55 TB and does not fit on the local disk of an 8-GPU node. The…

## 102. Tracing LLM Bias across Training: an Empirical Study on Bias Emergence, Training Configurations, and Mechanisms

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Omar Yahia, Xuran Zhou, Aaryan Gupta, Julian McAuley, Xin Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.41054) · [PDF](https://arxiv.org/pdf/2611.41054) · [HF](https://huggingface.co/papers/2611.41054)

Large language models (LLMs) have been widely reported to exhibit social biases. While substantial work has studied how to evaluate or mitigate bias after training, how different biased behaviors arise, evolve, and are mechanistically shaped during LLM training remains underexplored. In this work, we present a systematic empirical study on LLM biases across pre-training, mid-training, and post-training, examining…

## 103. Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, context window
- 作者：Ziheng Wang, Chengyi Yang, Renxu Bao, Zhishang Xiang, Chengsong Huang, Wenhao Li, Junnan Zhu, Delai Qiu, Yining Wang, Shengping Liu, Jinsong Su
- 链接：[arXiv](https://arxiv.org/abs/2612.01681) · [PDF](https://arxiv.org/pdf/2612.01681) · [HF](https://huggingface.co/papers/2612.01681)

Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in the interaction history is sufficient for later decisions and struggle with accumulating context noise and irreversible context compaction.…

## 104. Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model
- 作者：Tanmay Sah, Dolly Sah, Harshul Jain, Tanya Sah, Saroj Pradhan
- 链接：[arXiv](https://arxiv.org/abs/2611.39968) · [PDF](https://arxiv.org/pdf/2611.39968) · [HF](https://huggingface.co/papers/2611.39968)

Automated harness self-improvement modifies the prompts and code surrounding a frozen language model. However, reported improvements often overlook generalization, inference costs, and evaluation noise. We investigate these limitations across 75 full-loop runs, 966 harnesses, and over 445,000 τ-bench conversations using unseen tasks and a 2times executor output-token budget. Prompt guidelines and execution guards…

## 105. MySAM: Inverting Any Object Identity into the Prompt Space of SAM3

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Tilemachos Aravanis, Bill Psomas, Giorgos Kordopatis-Zilos, Giorgos Tolias
- 链接：[arXiv](https://arxiv.org/abs/2612.01964) · [PDF](https://arxiv.org/pdf/2612.01964) · [HF](https://huggingface.co/papers/2612.01964)

We address personalized segmentation, where given a single reference image with a masked object, the goal is to segment all objects sharing its identity in a new image, and nothing when it is absent. SAM3, the most capable segmentation foundation model, does not support this task since language cannot always describe what sets an object apart from its look-alikes. We show that the prompt space of SAM3, though…

## 106. OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, memory, spec
- 作者：Jaeyoon Lee, Hojoon Jung, Woohyeon Kim, Jihyong Oh, Jongwon Choi
- 链接：[arXiv](https://arxiv.org/abs/2612.01380) · [PDF](https://arxiv.org/pdf/2612.01380) · [HF](https://huggingface.co/papers/2612.01380)

Open-vocabulary 3D visual grounding from streaming observations requires embodied agents to preserve visual and geometric evidence for queries about previously observed objects. Existing methods based on 3D Gaussian Splatting (3DGS) often precompute and store detailed semantic representations, increasing processing and storage costs as observations accumulate and risking a mismatch with the object granularity and…

## 107. Can VLMs Reason When to Stop for Human Safety?

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model
- 作者：Ryo Hachiuma, Arun George Zachariah, Barnaby Simkin, Jibin Rajan Varghese, Fu-En Yang, Chi-Pin Huang, Yu-Chiang Frank Wang, Yusuke Hirota
- 链接：[arXiv](https://arxiv.org/abs/2612.00917) · [PDF](https://arxiv.org/pdf/2612.00917) · [HF](https://huggingface.co/papers/2612.00917)

Since Vision-Language Models (VLMs) are the core of the perceptual and reasoning capabilities in Vision-Language-Action models, which are deployed in environments shared with humans, evaluating VLMs' safety reasoning from video is critical for preventing human harm. Current video-based benchmarks, however, evaluate only whether a model can recognize dangers that are already visible, and overlook two capabilities…

## 108. Tracking over a Thousand Objects with Frozen SAM

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Kaining Ying, Henghui Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.01656) · [PDF](https://arxiv.org/pdf/2612.01656) · [HF](https://huggingface.co/papers/2612.01656)

Segment Anything Models such as SAM 2.1 and SAM 3 perform full-frame tracking independently for each prompted object. This makes tracking hundreds or thousands of objects, such as cells and people in crowds, computationally expensive. To reduce this cost, we present SAM1K, a training-free method that preserves the original model weights, restricts object-specific computation to adaptive windows around each object,…

## 109. SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, coding, spec
- 作者：Guanxi Lu, Young D. Kwon, Miles Williams, Stylianos I. Venieris
- 链接：[arXiv](https://arxiv.org/abs/2611.36290) · [PDF](https://arxiv.org/pdf/2611.36290) · [HF](https://huggingface.co/papers/2611.36290)

Vision-Language Model (VLM)-based GUI agents operate in multi-turn cycles, observing the screen and determining the next action. This process is computationally expensive: accumulating screenshots incurs substantial prefill overhead, while generating reasoning and actions demands extensive decoding. We present SpecGUI, a training-free, plug-and-play framework that co-designs speculative decoding and visual token…

## 110. VeriScope: Measuring Verification-Ready Verilog Artifacts

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, coding
- 作者：Wei Zhang, Jian Yang, Jiajun Wu, Junhang Cheng, Chufan He, Yihang Lou, Xianglong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.01356) · [PDF](https://arxiv.org/pdf/2612.01356) · [HF](https://huggingface.co/papers/2612.01356)

Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational gates through module-level designs and a 95-task L4+ top-end slice (92 L4 system tasks plus 3 L5 stress tests). A developer agent receives a…

## 111. ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Kehong Gong, Guanli Hou, Xiaoxu Zheng, Seunghun Lee, Mingxi Xu, Zhengyu Li, Daisheng Jin, Yichen Zhou, Weijia Wu, Xiaoyu He, Mingyuan Zhang, Michael Bi Mi
- 链接：[arXiv](https://arxiv.org/abs/2611.36315) · [PDF](https://arxiv.org/pdf/2611.36315) · [HF](https://huggingface.co/papers/2611.36315)

We introduce ProxyVerse-15K, which pairs 14,923 real-video clips (112.0 hours) across driving, outdoor walking and indoor egocentric domains with frame-aligned proxies, compact 4D scenes of typed primitives, posed object and human templates, and a camera path, renderable from new views and editable object by object. To build them at scale, we propose harness distillation: on a gold subset, whose proxies are verified…

## 112. IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Chia-Ming Lee, Ming-Ching Chang, Xin Li, Hong-Han Shuai, Yu-Lun Liu, Chih-Chung Hsu
- 链接：[arXiv](https://arxiv.org/abs/2611.35956) · [PDF](https://arxiv.org/pdf/2611.35956) · [HF](https://huggingface.co/papers/2611.35956)

Makeup design involves combining references, refining individual parts, and revisiting earlier choices. Diffusion-based makeup transfer produces realistic results, but its flattened outputs keep no explicit makeup, so subsequent revisions may require another generation pass that can alter identity and accepted regions. We introduce IrisMix, which couples explicit makeup layers for editing with diffusion rendering…

## 113. Steering What VLMs Should See Beyond the Limits of Prompting

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Paul Gavrikov, Arnas Uselis, Jovita Lukasik, Simon Schrodi, Bernard Ghanem
- 链接：[arXiv](https://arxiv.org/abs/2611.39630) · [PDF](https://arxiv.org/pdf/2611.39630) · [HF](https://huggingface.co/papers/2611.39630)

Models inevitably pick up biases from their training, which may be misaligned with the task at hand at test time. Modern vision models are increasingly multi-modal and offer prompting potentially as a natural way to steer such biases. We investigate the opportunities and limits of this approach. We build a controlled behavioral test bed of seven cue conflicts across spatial, chromatic, spectral, and semantic…

## 114. Endogenous Forgetting in RL Post-Training

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning
- 作者：Jingyan Shen, Stephanie Milani, Akshay Krishnamurthy, Jordan T. Ash
- 链接：[arXiv](https://arxiv.org/abs/2611.35529) · [PDF](https://arxiv.org/pdf/2611.35529) · [HF](https://huggingface.co/papers/2611.35529)

A central challenge in scaling reinforcement learning (RL) for LLM post-training is how models continue to learn new behaviors while preserving previously acquired ones. We study endogenous forgetting---where a model loses previously accessible behaviors due to non-stationarity that arises because the evolving model determines the effective data distribution---as a potential barrier to scaling on-policy RL. We first…

## 115. Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Ahmadreza Jeddi, Enming Zhang, Jasper Gerigk, Shivam Chandhok, Mozhgan Nasr Azadani, Hakki Can Karaimer, Yize Liu, Leonid Sigal, Igor Gilitschenski, Konstantinos G. Derpanis, Marco Pavone, Babak Taati
- 链接：[arXiv](https://arxiv.org/abs/2611.35456) · [PDF](https://arxiv.org/pdf/2611.35456) · [HF](https://huggingface.co/papers/2611.35456)

Existing streaming VLM memory systems manage limited storage by selecting, merging, or discarding visual evidence, often retaining representations at fixed precision. We observe that visual tokens are highly compressible along their feature dimension with little loss in downstream accuracy. This reveals a key trade-off: under a fixed memory budget, preserving broader temporal coverage at lower fidelity may be…

## 116. Metacognitive Unison Self-Evolution

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Zongru Wu, Hongbo Qiu, Yi Ren, Bobo Li, Tianjie Ju, Kelvin J. L. Koa, Wynne Hsu, Mong Li Lee, Hao Fei, Zhuosheng Zhang, Gongshen Liu, Michael Wooldridge, Shengqiong Wu
- 链接：[arXiv](https://arxiv.org/abs/2611.38731) · [PDF](https://arxiv.org/pdf/2611.38731) · [HF](https://huggingface.co/papers/2611.38731)

While artificial agents can resolve complex, real-world tasks, they remain largely fixed after deployment, limiting their applicability in dynamic, open-ended environments. Achieving the continuous adaptability required by lifelong systems calls for a paradigm shift toward agent evolution. Although often viewed as recent, adapting artificial agents spans decades, tracing back to early chatbots relying on…

## 117. EZCAM: Data, Benchmark, and Policy for Embodied Photography

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Guanzhou Lan, Xukun Qin, Pingrui Zhang, Yuqi Yang, Zhigang Wang, Bin Zhao
- 链接：[arXiv](https://arxiv.org/abs/2611.40699) · [PDF](https://arxiv.org/pdf/2611.40699) · [HF](https://huggingface.co/papers/2611.40699)

Photography represents one of the largest consumer markets worldwide. However, capturing compelling photographs has long relied on human judgment to actively adjust 3D viewpoints and framing, giving rise to professional photographers. We introduce Embodied Photography, which delegates this decision-making processtoAI:anagentobservesego-centricRGBviewsandexecutescontinuous6-DoFactionsin3Dspacetoseek stronger…

## 118. RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model
- 作者：Binjie Zhang, Jiahao Tang, Ling Xing, Alex Jinpeng Wang, Mike Zheng Shou
- 链接：[arXiv](https://arxiv.org/abs/2611.37149) · [PDF](https://arxiv.org/pdf/2611.37149) · [HF](https://huggingface.co/papers/2611.37149)

Multi-agent collaboration has become an effective test-time paradigm for complex reasoning in vision-language models (VLMs), yet existing methods execute a fixed chain of agents on every input regardless of question difficulty. On easy multimodal questions, running additional agents causes overthinking and wastes tokens; on hard questions, passing unfinished flawed reasoning text across agents accumulates and…

## 119. What Compact MoE Models Reveal About Coding Harnesses

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, coding, planning
- 作者：Pawel Zarzycki
- 链接：[arXiv](https://arxiv.org/abs/2611.38385) · [PDF](https://arxiv.org/pdf/2611.38385) · [HF](https://huggingface.co/papers/2611.38385)

Why does the same compact model solve a repository issue in one coding harness but fail in another? Similar scores can conceal different solved issues for the same coding model. We study model-harness cooperation by evaluating four compact open-weight mixture-of-experts models (Qwen3-Coder-30B-A3B, Nemotron-Nano-3-30B, gpt-oss-20b and Gemma-4-26B-A4B) on 413 SWE-bench-Live MultiLang issues using Codex CLI, OpenCode,…

## 120. From Knowing to Judging Temporal Relations in Video LLM-as-a-Judge via Self-Generated Comparisons

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Jiho Choi, Inha Kang, Seojeong Park, Seungjun Yu, Hyunjung Shim
- 链接：[arXiv](https://arxiv.org/abs/2611.41711) · [PDF](https://arxiv.org/pdf/2611.41711) · [HF](https://huggingface.co/papers/2611.41711)

Video large language models (video LLMs) are increasingly used as automated judges for scalable assessment of video-grounded responses. Reliable judgment requires verifying both event content and temporal relations. However, even when video LLMs identify the correct event order in comparative question answering, they can still fail when judging standalone claims. We investigate this discrepancy through…
