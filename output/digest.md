# 每日 AI 论文

生成时间：2026-12-17 05:52 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. InnovatorVL-v2: A Multimodal Large Language Model for Scientific Discovery and Industry

- 分数：34.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark, language model, large language, spec
- 作者：Tianle Niu, Junjie Chen, Yuhang Han, Qinming Zhou, Delin Mao, Haocong He, Xi Fang, Qingyan Wei, Duo Xu, Kang An, Chenxu Du, Siheng Chen, Qibing Ren, Weinan E, Linfeng Zhang, Linfeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.21257) · [PDF](https://arxiv.org/pdf/2612.21257) · [HF](https://huggingface.co/papers/2612.21257)

We introduce InnovatorVL-v2, a dense 9B-parameter multimodal model built on Qwen3.5-9B-Base that strengthens both general and scientific understanding through a training pipeline centred on systematic curation of public multimodal corpora. The training pipeline combines data selection, instruction synthesis, mixture optimisation, and token-level credit assignment. Recursive self-improvement guides data scoring and…

## 2. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

- 分数：34.0  ·  HF 赞：72  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.22951) · [PDF](https://arxiv.org/pdf/2612.22951) · [HF](https://huggingface.co/papers/2612.22951)

We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state to preserve such changes, whereas coding agents can build and update explicit worlds but cannot practically model…

## 3. What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction

- 分数：34.0  ·  HF 赞：45  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark
- 作者：Yang Liu, Bo Wang, Enxi Wang, Luozhijie Jin, Yuqian Yao, Yikai Zhang, Xiaojie Li, Jianhan Liao, Yuchen Ni, Fengye Yuan, Xinchi Chen, Yining Zheng, Xipeng Qiu
- 链接：[arXiv](https://arxiv.org/abs/2612.11568) · [PDF](https://arxiv.org/pdf/2612.11568) · [HF](https://huggingface.co/papers/2612.11568)

AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the User Attention Prediction task and construct a 40,375-turn real-world benchmark, testing whether models can anticipate user focus against…

## 4. AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue

- 分数：34.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec
- 作者：Yijing Chen, Shaojie Zhang, Kaipeng Huang, Wenhui Tan, Ruoceng Zhang, Xin Cheng, Kaisi Guan, Pei Fu, Jian Luan, Ruihua Song
- 链接：[arXiv](https://arxiv.org/abs/2612.11004) · [PDF](https://arxiv.org/pdf/2612.11004) · [HF](https://huggingface.co/papers/2612.11004)

Natural human-AI interaction in real-world settings is inherently audio-visual and full-duplex: whether speaking or silent, an assistant must continuously integrate incoming audio and visual streams to determine when to change its behavior and when to preserve it. However, existing benchmarks capture only partial interaction dynamics and lack a unified evaluation of both behavioral change and preservation across…

## 5. Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation

- 分数：34.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Guangran Cheng, Youqing Fang, Xincong Hu, Lingkai Kong, Xintian Shen, Hanyu Sun, Yanan Sun, Yinhao Tang, Yue Wu, Yicheng Xu, Lin Yang, Zhuo Zhang, Qi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.24800) · [PDF](https://arxiv.org/pdf/2612.24800) · [HF](https://huggingface.co/papers/2612.24800)

Sustaining self-evolving post-training hinges less on training execution than on whether evaluation continuously surfaces genuine capability gaps, as static, exposed benchmarks saturate quickly and invite overfitting or rubric gaming. We present  1.0, an open-source framework built on a dual-loop architecture that pairs model optimization with dynamic capability observation. While observation continuously steers…

## 6. 360°-JEPA: Latent Prediction Is All You Need

- 分数：28.0  ·  HF 赞：242  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yao Zhang, Shijie Lian, Bin Yu, Haishan Liu, Changti Wu, Hang Phung, Zheng Hu, Kai Hu, Yichao Du, Zhirui Zhang, Zhaoyang Zeng, Yu Wu, Kai Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.22573) · [PDF](https://arxiv.org/pdf/2612.22573) · [HF](https://huggingface.co/papers/2612.22573)

Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equirectangular grid. Exploiting this exact ray correspondence, 360^circ-JEPA adapts unmodified visual encoders to unlabeled…

## 7. Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI

- 分数：25.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec
- 作者：Chaozhuo Li, Xin Yao, Yuhui Wang, Zihao Xiao, Zelong Yu, You Wu, Yuanbo Zhao, Chenxi Li, Litian Zhang, Yiming Hei, Lin Shi, Zhiwei Yu, Tian Tian, Huanran Wang, Zheng Liu, Qiwei Ye, Zhongyuan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.21936) · [PDF](https://arxiv.org/pdf/2612.21936) · [HF](https://huggingface.co/papers/2612.21936)

As Embodied AI advances in perception, prediction, and control, safety evaluation becomes increasingly critical before real-world deployment. Yet existing safety evaluations primarily emphasize machine-centric safety, which focuses on robotic motion and physical constraints while overlooking that physical compliance does not guarantee real-world harmlessness and that safety depends on both the task and the…

## 8. Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

- 分数：25.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：benchmark, language model, coding, spec
- 作者：Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh, Gianmarco Ottavi, Ennio Salemi, Cho-Jui Hsieh, Yuchen Cui, Chiao Liu, Barbara De Salvo, Stefano Ambrogio
- 链接：[arXiv](https://arxiv.org/abs/2612.15996) · [PDF](https://arxiv.org/pdf/2612.15996) · [HF](https://huggingface.co/papers/2612.15996)

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose Edge-Expert VLA (EE-VLA), an…

## 9. VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation

- 分数：24.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Seohyun Lee, Dohwan Ko, Jihwan Park, Jinyoung Park, Sihyeon Kim, Joonmyung Choi, Jaewon Chu, Heera Kim, Noo-ri Kim, Minho Kim, Hyunwoo J. Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.26190) · [PDF](https://arxiv.org/pdf/2612.26190) · [HF](https://huggingface.co/papers/2612.26190)

Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate video annotation using LLM-based agents, but typically rely on pre-collected video pools and fixed annotation policies for quality control…

## 10. Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

- 分数：24.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang, Qingda Hu, Yupeng Zheng, Yizhou Hong, Zhiwei Yang, Shuicheng Yan, Si Liu, Wenchao Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.13532) · [PDF](https://arxiv.org/pdf/2612.13532) · [HF](https://huggingface.co/papers/2612.13532)

We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behaviors, capturing diverse within-task strategies, shared contact behaviors under different task constraints, and outcomes spanning success, recovery, partial success, and failure. We further propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm…

## 11. Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

- 分数：22.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, spec
- 作者：Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi, Kaipeng Fang, Jinchuan Shi, Kaifeng Zhang, Yunzhe Pan, Guanqi He, Xinyu Chen, Letian Wang, Jianyu Chen, Lixin Xu, Hongyang Li, Dong Wang, Lue Fan, Lixin Yang, Hongzi Zhu, Minyi Guo, Cewu Lu, Junchi Yan, Yugang Jiang, Zhaoxiang Zhang, Bin Zhao, Weinan Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.24999) · [PDF](https://arxiv.org/pdf/2612.24999) · [HF](https://huggingface.co/papers/2612.24999)

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as…

## 12. Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, planning
- 作者：Tongxu Luo, Jiaxi Bi, Zilong Huang, Yuxuan Cheng, Chenglong Shi, Yuxin Chen, Yi Zhang, Minghao Wu, Ziang Ye, Tianjie Ju, Aiden Lin, Guo Zhu, Chenming Xu, Hejia Zhang, Shengnan Chen, Yibo Zhang, Shuyi Zhang, Hao Qin, Fan Bu, Longtai Xie, Xiaotong Zhang, Fei Xiong, Benyou Wang, Zhengyang Tang, Xierui Song
- 链接：[arXiv](https://arxiv.org/abs/2612.26079) · [PDF](https://arxiv.org/pdf/2612.26079) · [HF](https://huggingface.co/papers/2612.26079)

Frontier AI agents now excel in competition math, coding, and static visual reasoning. However, on the simplest physical interactions humans master in early childhood, they still struggle dramatically. Existing benchmarks either test passive perception without manipulation or entangle basic actions with domain knowledge, long-horizon planning, and robot embodiments, leaving basic action abilities largely…

## 13. Finding scientific opportunities for artificial intelligence

- 分数：21.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Zhongxiang Sun, Jiahao Zhao, Haolang Lu, Jiayuan Ding, Qi Li, Liang Pang, Kun Wang, Jun Xu, Ji-Rong Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.23625) · [PDF](https://arxiv.org/pdf/2612.23625) · [HF](https://huggingface.co/papers/2612.23625)

Artificial intelligence (AI) has advanced science largely by addressing predefined tasks, yet identifying where AI could further advance scientific knowledge remains challenging. We developed AI Science Navigator to identify research opportunities in the scientific literature. Across 24,349 question records in 24 fields, most research plans prioritized establishing conditions for learning and validation. Among 5,261…

## 14. AuraWorld: An Agent Harness for Self-Evolving Code to World

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Yaqi Zhao, Zeyue Tian, Lin Wang, Mingzhe Zheng, Mengtian Li, Weijia Chen, Ziyu Wan, Qifeng Chen, Hongyu Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.26709) · [PDF](https://arxiv.org/pdf/2612.26709) · [HF](https://huggingface.co/papers/2612.26709)

In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it increasingly realistic and faithful to its intended design. We introduce AuraWorld, an agent harness for self-evolving code world models in…

## 15. CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec
- 作者：Enhao Huang, Kaichun Hu, Yiming Li, Mengze Hong, Di Jiang, Wangze Ni, Zhan Qin, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.24625) · [PDF](https://arxiv.org/pdf/2612.24625) · [HF](https://huggingface.co/papers/2612.24625)

Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption…

## 16. Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling

- 分数：20.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：memory, reasoning, reinforcement learning
- 作者：Ping Guo, Tiantian Zhang, Rui Zhang, Xiaotian Song, Xi Lin, Mingxuan Yuan
- 链接：[arXiv](https://arxiv.org/abs/2612.20844) · [PDF](https://arxiv.org/pdf/2612.20844) · [HF](https://huggingface.co/papers/2612.20844)

Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present Delta-Softmax Attention, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free…

## 17. TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：benchmark, language model, coding
- 作者：Kaichen Zhang, Wei Liu, Wei Huang, Peixian Chen, Weibo Gu, Xing Sun, Xiaojuan Qi
- 链接：[arXiv](https://arxiv.org/abs/2612.24502) · [PDF](https://arxiv.org/pdf/2612.24502) · [HF](https://huggingface.co/papers/2612.24502)

Offline video understanding and streaming interaction require broad temporal coverage, but dense frame tokenization makes long videos costly to process. Codec-based methods exploit video predictability to reduce tokens, yet patch selection omits spatial regions and motion/residual interfaces introduce dedicated encoders and alignment stages. We present TileStream, a codec-based omni VLM for both offline video QA and…

## 18. Connecting the Dots: Turning Video Collections into Illustrated Learning Reports

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, memory, spec
- 作者：Zhengyang Liang, Ming Li, Kun Zhu, Lizi Liao
- 链接：[arXiv](https://arxiv.org/abs/2612.21700) · [PDF](https://arxiv.org/pdf/2612.21700) · [HF](https://huggingface.co/papers/2612.21700)

Video understanding systems answer questions about individual videos and retrieve evidence across large collections. Learning from educational collections requires coherent, illustrated resources that connect dispersed knowledge. Generating such reports presents two challenges: organizing this dispersed knowledge and recovering fine-grained visual evidence, such as boardwork and example explanations. To address…

## 19. AstroWM: Recursive World Modeling for Astronomical Transient Forecasting

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark
- 作者：Jingyi Liu, Ge-Peng Ji, Yulian Wu, Chong-Chong He, Salman Khan, Fahad Shahbaz Khan, Rao Muhammad Anwer
- 链接：[arXiv](https://arxiv.org/abs/2612.24370) · [PDF](https://arxiv.org/pdf/2612.24370) · [HF](https://huggingface.co/papers/2612.24370)

We present AstroWM, an astronomical world model for transient forecasting. We build a recursive update-predict loop conditioned on elapsed time (when to observe) and observing configuration (how to measure). To sustain this loop as the observation history grows, we continually reconfigure an updatable, bounded memory layer. This memory operates at two timescales: short-term buffering keeps recent contents, while…

## 20. AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, language model
- 作者：Zifei Shan, Yao Zhou, Haolin Yan, Dahai Peng, Lifan Zhao, Jizhan Fang, Qian Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.22634) · [PDF](https://arxiv.org/pdf/2612.22634) · [HF](https://huggingface.co/papers/2612.22634)

Agentic systems make numerous local decisions throughout execution, such as skill selection, memory relevance, rubric grading, response verification, and safety checks. The rise of System-One decision models opens new opportunities for agents in both efficiency and effectiveness, but an agent-native benchmark spanning this entire lifecycle is missing. We present AS1Bench, a benchmark organized around the agent…

## 21. Follow the BEEP: Belief over Entities for Embodied Spatial Perception

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, language model, spec
- 作者：Daniel Wang, Lan Wang, Yu-Jhe Li, Ayush Jain, Phillip Lee, Ruxiao Duan, Patrick Rim, Jui-Hsin Lai, Leonidas Guibas, Alex Wong, Ming-Hsuan Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.14252) · [PDF](https://arxiv.org/pdf/2612.14252) · [HF](https://huggingface.co/papers/2612.14252)

We introduce BEEP (Belief over Entities for Embodied Spatial Perception), a spatial model that predicts the state of a scene as a belief over its entities directly from RGB views. Given a query that specifies sets of objects, rooms or cameras, BEEP estimates metric 3D attribute distributions of every matching entity, such as the position, size and orientation of an object, including entities that the views show only…

## 22. Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, benchmark, spec
- 作者：Xu Lin, Zhifeng Shen, Weifu Fu, Jinlong Peng, Zixu Wang, Zehai Niu, Yanfei Zhang, Ming Ma, Ruilin Yao, Haoran Xu, Zixiang Wang, Chonghan Liu, Yunhang Shen, Xiawu Zheng, Yong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.20089) · [PDF](https://arxiv.org/pdf/2612.20089) · [HF](https://huggingface.co/papers/2612.20089)

When a model misreads a plot, should it inspect the legend at higher resolution or spend more time reasoning about the curves? The answer depends on which evidence the model has retained and how it uses that evidence. We survey visual reasoning as compute-constrained active perceptual inference, a sequence of decisions about what to observe, what to retain, and when to answer. This perspective connects five areas of…

## 23. Estimating LLM Serving Latency Near and Beyond the Training Data

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Yasmin Moslem, John D. Kelleher
- 链接：[arXiv](https://arxiv.org/abs/2612.25078) · [PDF](https://arxiv.org/pdf/2612.25078) · [HF](https://huggingface.co/papers/2612.25078)

Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured. In this work, we investigate how the error of such estimates changes when the GPU, the model, or the deployment's configuration differs from the training data, and how much one measured run on the target GPU improves them. We predict time per output token (TPOT) with a roofline bound…

## 24. Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model, coding, spec
- 作者：Siqi Zhu, Zhanyang Jin, Suozhi Huang, Jiaxuan You
- 链接：[arXiv](https://arxiv.org/abs/2612.25599) · [PDF](https://arxiv.org/pdf/2612.25599) · [HF](https://huggingface.co/papers/2612.25599)

Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. What does each loop compute in a pretrained language model? We examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. We find that loops do not generally correspond one-to-one to reasoning steps. A later loop refines an existing…

## 25. Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, memory, language model, large language, spec
- 作者：Junwei Chen, Jinrui Zhang, Zhiyuan Qi, Lei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.26075) · [PDF](https://arxiv.org/pdf/2612.26075) · [HF](https://huggingface.co/papers/2612.26075)

Streaming video understanding (SVU) requires multimodal large language models (MLLMs) to answer queries over an unbounded video stream under a fixed memory budget. While most methods rely on compressing and retrieving historical information, a simple baseline using only recent frames can match these complex memory systems, questioning the effectiveness of historical memory. We revisit this issue and uncover an…

## 26. JevAgent: Bringing Decision Models into Agent Systems

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Tao Zhang, Ziqi Zhang, Zongyang Ma, Kang Rong, Yuxin Yang, Nian Liu, Bing Li, Chunfeng Yuan, Dongnuan Cai, Yifan Sun, Fengyun Rao, Jing Lyu, Weiming Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.26255) · [PDF](https://arxiv.org/pdf/2612.26255) · [HF](https://huggingface.co/papers/2612.26255)

Existing agent systems typically make decisions in a System 2-like manner, relying on Large Language Models to generate a chain of thought before predicting the next action, and the latency of sequential token generation restricts their applicability to tasks that demand rapid responses. To investigate whether agents can respond quickly while performing long-horizon tasks effectively, we propose JevAgent, which for…

## 27. NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Chengzhi Liu, Zhuo Liu, Yichen Guo, Yanqing Liu, Yuxiang Lai, Zhen Zhang, Xin Yu, Yuzhe Yang, Xin Eric Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.25663) · [PDF](https://arxiv.org/pdf/2612.25663) · [HF](https://huggingface.co/papers/2612.25663)

Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two…

## 28. Poisson-Kernel Attention Initialization for Sparse MoE Pretraining

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Jiang Wu, Yutong Song, Hongbo Wang, Guanghe Cao, Jeff Lei Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.12933) · [PDF](https://arxiv.org/pdf/2612.12933) · [HF](https://huggingface.co/papers/2612.12933)

Sparse Mixture-of-Experts (MoE) architectures substantially improve language model scaling, but routed experts in shallow layers are observed to stop updating and shrink early in pretraining as expert sparsity grows under AdamW. We address this issue with a simple, hyperparameter-free multi-scale attention initialization based on the Poisson kernel. Given standard rotary attention, our method initializes rotary…

## 29. RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Jixin Yan, Simon Sinong Zhan, Yiyan Peng, Feishi Wang, Changhe Chen, Xiangyu Shi, Philip Wang, Ruohan Zhang, Manling Li, Qi Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.24939) · [PDF](https://arxiv.org/pdf/2612.24939) · [HF](https://huggingface.co/papers/2612.24939)

Coding agents iterate rapidly by testing programs in cheap, resettable sandboxes. On a robot, trial and error in the real scene can be costly and irreversible. We introduce RehearseBot, a multi-agent framework that reconstructs observed scenes into physical sandboxes, environments isolated from the real world in which a robot rehearses a program, predicts its outcome, and receives feedback before acting. A shared…

## 30. Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation
- 作者：Fanfan Liu, Youyang Yin, Mingxin Huang, Jinyue Chen, Xin Zhao, Kangheng Lin, Yichen Zhang, Zefeng Zhang, Shuaiyi Nie, Zhenyu Zhang, YY
- 链接：[arXiv](https://arxiv.org/abs/2612.24780) · [PDF](https://arxiv.org/pdf/2612.24780) · [HF](https://huggingface.co/papers/2612.24780)

We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-grained visual perception, Unlimited SVG accurately localizes visual elements even in crowded scenes, capturing shapes,…

## 31. No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：language model, large language, spec
- 作者：Ting Sun, Yixuan Qiu, Yanru Li, Quzhe Huang, Miaolei Zhang, Guangrong He, Xupeng Miao, ChonLam Lao
- 链接：[arXiv](https://arxiv.org/abs/2612.18018) · [PDF](https://arxiv.org/pdf/2612.18018) · [HF](https://huggingface.co/papers/2612.18018)

Efficient inference is essential to both developing and deploying large language models (LLMs). However, existing inference engines rely on model-specific implementations that struggle to keep pace with rapidly evolving model architectures, leaving many models without efficient inference support even when their definitions and trained weights are available. This calls for ad hoc inference: the ability to run…

## 32. What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model
- 作者：Shuai Liu, Jiawei Gu, Li Siyao, Lingdong Kong, Jingkang Yang, Ziwei Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.23105) · [PDF](https://arxiv.org/pdf/2612.23105) · [HF](https://huggingface.co/papers/2612.23105)

In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, phrasings, and training recipes together without isolating what actually matters. To uncover the properties of context…

## 33. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：coding
- 作者：Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat
- 链接：[arXiv](https://arxiv.org/abs/2612.27215) · [PDF](https://arxiv.org/pdf/2612.27215) · [HF](https://huggingface.co/papers/2612.27215)

Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher on self-rollouts,…

## 34. Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video

- 分数：14.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：-
- 作者：Pingxin Ku, Runze Lv, Siyuan Chen, Jiahong Zhang, Irvine Lu, Xinlei Yi
- 链接：[arXiv](https://arxiv.org/abs/2612.24835) · [PDF](https://arxiv.org/pdf/2612.24835) · [HF](https://huggingface.co/papers/2612.24835)

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal…

## 35. Grounding Dexterous World Action Models in Physical Representations

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Chaojian Shi, Xulan Qiu, Hangxu Liu, Kaipeng Fang, Xuekun Jiang, Jinghao Yan, Jiafei Cao, Zhaoyang Lyu, Jiarong Xu, Yunsong Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.24998) · [PDF](https://arxiv.org/pdf/2612.24998) · [HF](https://huggingface.co/papers/2612.24998)

World action models (WAMs) learn robot policies from the physical priors of video generators by jointly predicting future videos and actions, yet leave the correspondence between the two to be learned implicitly. This suffices for parallel grippers, whose actions translate almost directly into visible motion, but breaks down for dexterous hands, where pixels reflect an action only through hand-object interaction and…

## 36. PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui
- 链接：[arXiv](https://arxiv.org/abs/2612.22300) · [PDF](https://arxiv.org/pdf/2612.22300) · [HF](https://huggingface.co/papers/2612.22300)

Multimodal novel-view synthesis aims to reconstruct a unified scene representation from images acquired by sensors with distinct image-formation characteristics. However, modality-dependent appearance and inaccurate camera poses hinder learning a compact, reusable representation. We present PoseSpecGS, a pose-aligned Gaussian splatting method with spectrum-response rendering for multimodal novel-view synthesis.…

## 37. Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：memory, language model
- 作者：Hao Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.24932) · [PDF](https://arxiv.org/pdf/2612.24932) · [HF](https://huggingface.co/papers/2612.24932)

Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes…

## 38. Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Cheng Wan, Yongsen Mao, Zhiyang Dou, Haiping Wang, Yiheng Zhang, Guanghui Ma, Minhua Xu, Yuanzhi Gan, Yuan Liu, Wenping Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.10899) · [PDF](https://arxiv.org/pdf/2612.10899) · [HF](https://huggingface.co/papers/2612.10899)

Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages…

## 39. State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, planning
- 作者：Barry Menglong Yao, Zaishuo Xia, Dechen Gao, Gang Cheng, Lifu Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.12715) · [PDF](https://arxiv.org/pdf/2612.12715) · [HF](https://huggingface.co/papers/2612.12715)

Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and actions are represented as video, images or text. However, continuously improving such planners remains challenging: existing approaches rely on either costly simulation environments that suffer from sim-to-real gaps or fixed annotated video datasets that cannot adapt to a…

## 40. From States to Transitions: Revisiting Representation Alignment in World-Action Models

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Zhihao Xie, Yuanhao Wang, Jingxin Wang, Yuxin Cheng, Ziyang Ye, Haobo Li, Yanzhe Wu, Boyao Han, Evelyn Zhang, Junchao Huang, Junfeng Wu, Xinting Hu, Li Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.24271) · [PDF](https://arxiv.org/pdf/2612.24271) · [HF](https://huggingface.co/papers/2612.24271)

World-Action Models (WAMs) adapt pretrained video generators for robot manipulation, but pixel-level future prediction entangles action-induced visual changes with scene appearances unrelated to the action, making control brittle under visual distribution shifts. Aligning policies with future static representation, such as semantic or geometric features, offers an alternative source of supervision, but these…

## 41. Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, coding, spec
- 作者：Filip Wolf, Blaž Rolih, Luka Čehovin Zajc
- 链接：[arXiv](https://arxiv.org/abs/2612.24482) · [PDF](https://arxiv.org/pdf/2612.24482) · [HF](https://huggingface.co/papers/2612.24482)

Foundation models are increasingly used as pretrained backbones for dense prediction tasks in Earth observation, such as segmentation, where downstream adaptation is commonly performed by attaching large hierarchical decoders, such as UPerNet, to backbone features. While often effective, this design inherits assumptions from classical segmentation pipelines, namely that the extracted features are already well-suited…

## 42. More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.24280) · [PDF](https://arxiv.org/pdf/2612.24280) · [HF](https://huggingface.co/papers/2612.24280)

When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the…

## 43. IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：evaluation, language model
- 作者：Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh, Trung Bui, Branislav Kveton, Yong Jae Lee, Mohit Bansal
- 链接：[arXiv](https://arxiv.org/abs/2612.25016) · [PDF](https://arxiv.org/pdf/2612.25016) · [HF](https://huggingface.co/papers/2612.25016)

Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and reward signals struggle to distinguish intended edits from unintended changes. Vision-language models often overlook subtle spatial and temporal distortions, while pixel-based metrics penalize legitimate appearance…

## 44. SkillRefiner: Offline Skill Refinement from Historical Agent Traces

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Anirudh Khatry, Calvin Smith, Greg Durrett, Isil Dillig, Graham Neubig
- 链接：[arXiv](https://arxiv.org/abs/2612.22969) · [PDF](https://arxiv.org/pdf/2612.22969) · [HF](https://huggingface.co/papers/2612.22969)

Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment. We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces…

## 45. WildTrack3D: Metric 3D Tracking in the Wild

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, evaluation
- 作者：Weikai Huang, Jieyu Zhang, Sijun Li, Bowen Wen, Baicheng Wu, Gehao Zhang, Bharath Hariharan, Zhongzheng Ren, Ranjay Krishna
- 链接：[arXiv](https://arxiv.org/abs/2612.12963) · [PDF](https://arxiv.org/pdf/2612.12963) · [HF](https://huggingface.co/papers/2612.12963)

To understand the physical world, vision models must reason about objects not just as they appear in individual 2D frames, but as they persist and evolve through 3D space and time. Although it is possible today to track 3D objects by combining 2D tracking methods with single-frame 3D detection, independently estimating geometry in each frame fails to exploit information accumulated across observations. We introduce…

## 46. EgoShift: Bounding the Action-Only Shortcut in Egocentric Spatial Updating for Vision-Language Models

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Faisal Ahmed, John Quarles, Kevin Desai
- 链接：[arXiv](https://arxiv.org/abs/2612.20218) · [PDF](https://arxiv.org/pdf/2612.20218) · [HF](https://huggingface.co/papers/2612.20218)

Robots and augmented-reality systems must track objects as their cameras move. A model may name an object correctly yet place it in the wrong direction after the camera turns. Recent benchmarks test this ability. They report one pooled accuracy per model, and guard against guessing with balanced answers, human references and text-only controls. By that measure the strongest models look close to solving the task. We…

## 47. Residual Ordered Action Tokenization

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, coding
- 作者：Kai Zhao, Zhixing Yang, Qihua Wu, Yaying Lei, Pudu He, Haoran Jiang, Enquan Yang, Wubang Yuan, Deng-Ping Fan, Dan Zeng
- 链接：[arXiv](https://arxiv.org/abs/2612.00919) · [PDF](https://arxiv.org/pdf/2612.00919) · [HF](https://huggingface.co/papers/2612.00919)

Action tokenization is essential for autoregressive policies in vision-language-action (VLA) models, serving as the critical interface between continuous control and discrete token sequences in robotic learning. Existing action tokenizers typically require generating the full sequence before decoding, sacrificing decoding flexibility. Ordered approaches such as Ordered Action Tokenization (OAT) address this by…

## 48. Concession Aversion: Why Skeptical Language Model Personas Reject True Claims

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Petr Shipitsin
- 链接：[arXiv](https://arxiv.org/abs/2612.25095) · [PDF](https://arxiv.org/pdf/2612.25095) · [HF](https://huggingface.co/papers/2612.25095)

A skeptical persona can evade a true claim even when a linear readout predicts the truth label from its model's prompt state. We call the failure to acknowledge a correct viewer Concession Aversion. On Russian claims, both a persona-prompted Gemma-4-31B base model and its low-rank adaptation (LoRA) refuted 59/60 myths but affirmed only 34/60 truths. A tagless checking instruction gave correct spoken stance on…

## 49. Fish Audio Automatic Turn Detection Technical Report

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Yifan Cheng, Shijia Liao, Jiahua Liu, Qingzheng Wang, Chang Zeng, Haoyang Zhang, Xiangyu Zhang, Xin Chen, Zeyuan Cui, Tianyi Guan, Shidong Li, Tianyu Li, Songting Liu, Gangin Park, Xuehao Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.21921) · [PDF](https://arxiv.org/pdf/2612.21921) · [HF](https://huggingface.co/papers/2612.21921)

Natural spoken interaction with a voice agent requires knowing when to speak, wait, and yield the floor based on semantics, prosody, and conversational context. To enable this, we introduce Fish Audio Automatic Turn Detection (ATD), an open-weight multilingual streaming turn detector built to drop cleanly into modular voice-agent pipelines. Across multiple languages, ATD triggers revocable speculative reply drafting…

## 50. I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Wenzhen Li, Haojian Huang, Chenxu Zhang, Xiaofang Wu, Pingrui Zhang, Yanrui Liu, Li Zhang, Dongfu Yin
- 链接：[arXiv](https://arxiv.org/abs/2612.21000) · [PDF](https://arxiv.org/pdf/2612.21000) · [HF](https://huggingface.co/papers/2612.21000)

In-context robot imitation asks a policy to perform the manipulation task shown in a single human video within its own workspace, without updating weights at test time. Current world action models condition directly on raw human videos and infer the demonstrated interactions only indirectly through future-frame and action losses, which forces them to rely on large robot pretraining corpora and extensive human-robot…

## 51. Theta: A Foundation Model of Neural Networks

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Boris Knyazev, Urban Lutz, Damian Falk, David Jin, Aron Asefaw, Léo Meynent, Moritz Grävinghoff, Tobias Ettling, Konstantinos Tzevelekakis, Rico Städeli, Damian Borth
- 链接：[arXiv](https://arxiv.org/abs/2612.25075) · [PDF](https://arxiv.org/pdf/2612.25075) · [HF](https://huggingface.co/papers/2612.25075)

Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on…

## 52. AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots

- 分数：11.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：-
- 作者：Karam Daaboul, Viktor Wiberg, Erik Wallin, Daniel Lindmark, Anna Johansson, Nikolaos Iakovidis, Gerhard Neumann, Martin Servin
- 链接：[arXiv](https://arxiv.org/abs/2612.15111) · [PDF](https://arxiv.org/pdf/2612.15111) · [HF](https://huggingface.co/papers/2612.15111)

Robot learning for machines operating in complex physical environments requires simulation of coupled dynamics, contact, and material deformation. Integrating such models into learning environments, however, demands expertise in both computational physics and robotics. AGX Cave is a framework that connects physics-based simulation with configurable robot-learning environments. Built on AGX Dynamics and OpenPLX, it…

## 53. Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space

- 分数：11.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：-
- 作者：Ziyu Shan, Xiao Ma, Gaoyuan Wu, Dikai Liu, Yatian Pang, Lu Shi, Daquan Zhou, Ruihua Zhang, Duomin Wang, Ming-Yu Liu, Ziwei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.23913) · [PDF](https://arxiv.org/pdf/2612.23913) · [HF](https://huggingface.co/papers/2612.23913)

World-action models (WAMs) couple future forecasting with robotic control, but their reliance on large video generators makes training costly and slows inference with iterative future synthesis. Our key insight is that the latent states that condition the generator of a video world model carry the motion priors it needs from the prompt, so a policy can exploit these states without generating videos. We therefore…

## 54. Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Zerui Yang, Quan Xue, Weikang Guo, Haolin Ruan, Chaorui Zhang, Xiyuan Wang, Xueyan Niu, Guangcheng Song, Weixi Zhang, Wei Han, Bo Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.19947) · [PDF](https://arxiv.org/pdf/2612.19947) · [HF](https://huggingface.co/papers/2612.19947)

A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On…

## 55. UniBody: One Decoder Is Enough for Label-Free Acceleration of SAM 3D Body

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Dara Varam, Taraneh Aminosharieh Najafi, David Atienza
- 链接：[arXiv](https://arxiv.org/abs/2612.24195) · [PDF](https://arxiv.org/pdf/2612.24195) · [HF](https://huggingface.co/papers/2612.24195)

Whole-body 3D human mesh recovery pipelines such as SAM~3D~Body have set a strong standard for accurate 3D reconstruction from a single image. Their accelerated successors have aimed at speeding up this reconstruction without sacrificing accuracy. However, they remain architecturally bottlenecked: by decoupling body and hand estimation, these methods encode two high-resolution hand crops per person, decode them…

## 56. Joint Hiddenness in Risk-Weighted Compute Permit Enforcement

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Arjhun Swaminathan, Alex Kreischer, Justin Szczepaniak, Joel Naoki Christoph
- 链接：[arXiv](https://arxiv.org/abs/2612.25838) · [PDF](https://arxiv.org/pdf/2612.25838) · [HF](https://huggingface.co/papers/2612.25838)

Compute thresholds are central to emerging AI regulations, yet training compute is largely estimated by the developers themselves. Risk-weighted compute permits are a proposed regulatory instrument modelled after emissions permits, in which a developer has to retire permits for each training run, and the number is determined by both the compute used and the evaluated risk of the model trained. However, the…

## 57. FullDexArt: Full-Body Dexterous Manipulation of Articulated Objects

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Denys Iliash, Weikun Peng, Qirui Wu, Sicheng He, Unnat Jain, Rao Fu, Manolis Savva, Angel X. Chang
- 链接：[arXiv](https://arxiv.org/abs/2612.19799) · [PDF](https://arxiv.org/pdf/2612.19799) · [HF](https://huggingface.co/papers/2612.19799)

Synthesizing human-object interactions with articulated objects is a challenging task due to the need to coordinate whole-body motion with dexterous manipulation of moving object parts. We present FullDexArt, a pipeline for full-body dexterous manipulation of articulated objects in furnished scenes. Our approach combines an analytical grasp search, guided by an articulation-aware affordance field and a learned wrist…

## 58. CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights

- 分数：9.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：-
- 作者：Heyuan Li, Xiaoning Huang, Shujian Yu, Fan Yang, Xiao Cao, Haolin Liu, Chunchao Guo, Yuda Qiu, Xiaoguang Han
- 链接：[arXiv](https://arxiv.org/abs/2612.07945) · [PDF](https://arxiv.org/pdf/2612.07945) · [HF](https://huggingface.co/papers/2612.07945)

Heat Kernel Textures (HKTex) represents mesh appearance directly on the surface using learnable anisotropic heat kernels, avoiding UV seams and parameterization distortion. However, their approximately elliptical footprints and gradually decaying responses leak color across sharp boundaries, resulting in blur and artifacts. HKTex uses signed color residuals to compensate for this leakage, but doing so can trigger…

## 59. Anatomy in the Loop: Prior-Guided Multi-Agent Vision-Language Reasoning for Complex Pancreas and Incidental Cyst Assessment on MRI

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, planning
- 作者：Hanyi Zhang, Zsófia Somogyiné Nagy, Weilu Chai, Johannes Haubold, Christoph M. Friedrich, Börge Schmidt, Fabian Bamberg, Christopher L. Schlett, Marco Reisert, Anna Köttgen, Thoralf Niendorf, Tobias Pischon, Michael Leitzmann, Henry Völzke, Mark Oliver Wielpütz, Andreas Teufel, Thomas Keil, Lilian Krist, Rafael Mikolajczyk, Miriam Klauß, Hans-Ulrich Kauczor, Philipp Mayer, Bettina K. Budai
- 链接：[arXiv](https://arxiv.org/abs/2612.26279) · [PDF](https://arxiv.org/pdf/2612.26279) · [HF](https://huggingface.co/papers/2612.26279)

Pancreatic cancer is one of the most lethal malignancies and is usually diagnosed at an advanced stage. Pancreatic cystic lesions (PCLs), some of which can progress to pancreatic cancer, and changes of the ductal system are important imaging indicators for early diagnosis. Although MRI is free of ionizing radiation and offers superior soft-tissue contrast, most existing studies rely on CT. Moreover, a comprehensive…

## 60. Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, spec
- 作者：Ilias Tsingenopoulos, Shae McFadden, Abel Rodriguez Romero, Joppe Bos
- 链接：[arXiv](https://arxiv.org/abs/2612.26283) · [PDF](https://arxiv.org/pdf/2612.26283) · [HF](https://huggingface.co/papers/2612.26283)

The security of agentic AI systems is inseparable from our ability to discover their vulnerabilities. In the absence of general robustness guarantees for agentic AI systems, security must be assessed empirically against adversaries of specified capability. The credibility of such assessments depends on the adversary's ability to both optimize attacks and adapt to deployed defenses. However, the composition of…

## 61. Optimizing RAG Performance through Regime-Dependent Causal Modeling

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec, retrieval
- 作者：Wioletta Stobieniecka, Łukasz Wolański, Zmnako Awrahman, Bartosz Wieciech, Marcin Czelej, Victor Hugo Jaramillo Velasquez
- 链接：[arXiv](https://arxiv.org/abs/2612.26285) · [PDF](https://arxiv.org/pdf/2612.26285) · [HF](https://huggingface.co/papers/2612.26285)

Retrieval-Augmented Generation (RAG) systems combine information retrieval with large language models to improve grounding, factual consistency, and domain adaptation. In practice, RAG performance depends on a heterogeneous set of interacting design choices, including chunking strategy, embedding models, retrieval methods, reranking, and generator selection, making configuration optimization costly and difficult to…

## 62. LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, coding, spec
- 作者：Wenshuai Yao, Yuannuo Feng, Yizhe Chen, Wenyong Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.26350) · [PDF](https://arxiv.org/pdf/2612.26350) · [HF](https://huggingface.co/papers/2612.26350)

Looped Transformers increase effective depth by applying the same layers repeatedly to each token. A prediction from an early loop lets the model start processing the next token while later loops finish the current one. Predicting several tokens at once could hide more decoding latency, but an early error invalidates every subsequent prediction along the same path. We introduce LoopFlash, a self-speculative decoder…

## 63. Beyond Confidence: Consequences Shift Decision Thresholds in Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Sherry Dongqi Bao, Weida Wang, Todd A. Hare
- 链接：[arXiv](https://arxiv.org/abs/2612.26552) · [PDF](https://arxiv.org/pdf/2612.26552) · [HF](https://huggingface.co/papers/2612.26552)

Large language models (LLMs) increasingly inform consequential decisions, where erroneous outputs risk harm and withholding a response forfeits potential benefits. Yet prior studies report mixed findings on whether and how LLMs respond to prompted stakes (e.g., point incentives, monetary payoffs, or health and social consequences), leaving unresolved whether such cues alter factual accuracy, confidence monitoring,…

## 64. Implicit Neural Tokenizers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：long context, reinforcement learning, language model, coding
- 作者：Benjamin Minixhofer, Clara Meister, Omer Goldman, Anna Korhonen, Edoardo M. Ponti
- 链接：[arXiv](https://arxiv.org/abs/2612.26601) · [PDF](https://arxiv.org/pdf/2612.26601) · [HF](https://huggingface.co/papers/2612.26601)

We introduce Implicit Neural Tokenizers (INTs), neural surrogates for subword tokenizers. While training the tokenizer end-to-end alongside the language model has so far required a dedicated architecture (e.g., via latent tokenization as in DTP and H-Net), INTs are compatible with the architecture of existing subword LLMs and can act as a trainable drop-in replacement for their tokenizer. We find that end-to-end…

## 65. Multimodal Learning Analytics in Open-Ended Learning Environments

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Gautam Biswas, Joyce H. Fonteles, Clayton Cohn, T. S. Ashwin
- 链接：[arXiv](https://arxiv.org/abs/2612.26618) · [PDF](https://arxiv.org/pdf/2612.26618) · [HF](https://huggingface.co/papers/2612.26618)

This chapter provides an overview of Multimodal Learning Analytics (MMLA) and introduces a Human-AI framework for implementing MMLA in K-12 open-ended learning environments. In these contexts, learning encompasses conversation, gestures, emotional expressions, and rich interactions that extend beyond clickstream data collected from computer-based learning environments. We outline a comprehensive data collection and…

## 66. Beyond Meter: Benchmarking Formal Compliance, Lexical Diversity, and Aesthetic Quality in Persian Poetry Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Melika Nobakhtian, Erfan Ahmadi, Golboo Rashidi, Mohammad Taher Pilehvar, Yadollah Yaghoobzadeh
- 链接：[arXiv](https://arxiv.org/abs/2612.26638) · [PDF](https://arxiv.org/pdf/2612.26638) · [HF](https://huggingface.co/papers/2612.26638)

Large language models (LLMs) now write poetry in many forms, but it is unclear how close their poems come to human-written poetry and which evaluations can tell. Classical Persian poetry makes this testable: every form follows a quantitative meter (aruz) that can be recognized automatically, whereas qualities such as freshness can only be judged by readers. We build a controlled evaluation of 2,560 poems from four…

## 67. Do Text-Promptable Models Find the Lesion They Are Told To? Towards Segmenting the Lesion a Radiologist Names

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, spec
- 作者：Benjamin Hamm, Maximilian Rouven Rokuss, Yannick Kirchhoff, Peter Maximilian Full, Constantin Ulrich, Moritz Langenberg, Rami A. El Shafie, Thomas Welzel, Klaus Maier-Hein
- 链接：[arXiv](https://arxiv.org/abs/2612.26666) · [PDF](https://arxiv.org/pdf/2612.26666) · [HF](https://huggingface.co/papers/2612.26666)

As radiologists read a scan, they dictate their findings, such as the lesions they see. Text-promptable segmentation models could segment and measure each lesion straight from the dictated text, but do they reliably pick out the one lesion a finding describes? We test this on a new benchmark of brain MRI, breast MRI and abdominal CT from 4,389 patients, in which every prompt specifies exactly one lesion. Each mask…

## 68. An Email-Based Marine Data-Science Agent

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Willi Rath, Valentin Buck, Johannes F. Loser, Timm Schoening
- 链接：[arXiv](https://arxiv.org/abs/2612.26727) · [PDF](https://arxiv.org/pdf/2612.26727) · [HF](https://huggingface.co/papers/2612.26727)

Agents built on large language models (LLMs) can find data, write and run code, and produce figures and reports, but there are concerns about data security, intellectual property, and the correctness of the results. Open marine data avoid some of these concerns and hence may offer a low-risk testbed. Here we report on a seven-week pilot of a marine data-science agent that researchers used by plain email, with a…

## 69. DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Haowen Hu, Liuxin Zhang, Hui Li, Pengzhou Cheng, Zhuosheng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.26760) · [PDF](https://arxiv.org/pdf/2612.26760) · [HF](https://huggingface.co/papers/2612.26760)

Despite advances in visual grounding and multi-step task execution, GUI agents are commonly evaluated under pre-specified task requirements that remain fixed throughout execution. In practice, user intent and interface states continue to evolve during execution, requiring bidirectional interaction in which new user feedback guides subsequent actions and GUI observations inform clarification or intervention. We…

## 70. Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding, spec
- 作者：Yue Lin, Baoxiang Wang, Wenhao Li, Shaokui Wei, Shuhui Zhu, Ang Li, Hongyuan Zha
- 链接：[arXiv](https://arxiv.org/abs/2612.26840) · [PDF](https://arxiv.org/pdf/2612.26840) · [HF](https://huggingface.co/papers/2612.26840)

Action-level equilibria often trap self-interested agents in inefficient outcomes, and querying a large language model (LLM) at every step inherits these incentives at repeated inference cost. Committing to inspectable programs, as in Code as Policy and program equilibrium, sustains cooperation via pre-play inspection without per-step model calls, yet symbolic code grows unwieldy, generalizes poorly to unseen…

## 71. Malicious Thoughts: Compiling Malware into Language Models without Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model
- 作者：William Fleshman, Joseph Lucas
- 链接：[arXiv](https://arxiv.org/abs/2612.26854) · [PDF](https://arxiv.org/pdf/2612.26854) · [HF](https://huggingface.co/papers/2612.26854)

Public model hubs such as Hugging Face are a common source of open-weight checkpoints, both from the original developers and from third parties offering fine-tuned or quantized variants. We show that an attacker who publishes a checkpoint can turn the model into malware without any training. We compile a finite-state transducer into a few new layers and hidden dimensions of Qwen3.5-4B and Nemotron 3.5 Lightning; on…

## 72. Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, spec
- 作者：Titus Buckworth, Yulia Volkova, Raja Mehta Moreno, Ayush Panda, Tyler Tracy, James Lucassen, Francis Rhys Ward
- 链接：[arXiv](https://arxiv.org/abs/2612.26858) · [PDF](https://arxiv.org/pdf/2612.26858) · [HF](https://huggingface.co/papers/2612.26858)

Frontier AI agents are being internally deployed at AI companies to automate AI R&D. Malicious developers, or misaligned agents, could sabotage internal AI R&D to achieve their own ends. We study covert malicious fine-tuning (CMFT) attacks, such as inserting backdoors or instilling secret loyalties into models. We investigate whether frontier agents (Claude Opus 5, GPT-5.6 Sol, and Kimi K3) can autonomously carry…

## 73. ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language, spec
- 作者：Justin Chih-Yao Chen, Zaid Khan, Joykirat Singh, Runchu Tian, Hyunji Lee, Elias Stengel-Eskin, Mohit Bansal
- 链接：[arXiv](https://arxiv.org/abs/2612.26870) · [PDF](https://arxiv.org/pdf/2612.26870) · [HF](https://huggingface.co/papers/2612.26870)

Multi-agent reasoning often aggregates the answers from several large language model (LLM) agents by voting or by discussion. However, they both have specific limitations, especially on hard problems. Majority voting selects the most frequent answer, so it discards correct answers that are not in the majority. Discussion lets agents read each other's solutions to reach a consensus, but agents tend to conform to the…

## 74. Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park
- 链接：[arXiv](https://arxiv.org/abs/2612.26952) · [PDF](https://arxiv.org/pdf/2612.26952) · [HF](https://huggingface.co/papers/2612.26952)

The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs. Using cross-architecture emulation, we demonstrate that the matrix multiply-accumulate (MMA) accumulation microarchitecture alone (all left as implementation-defined in the Open Compute Project (OCP) MX specification) is the sole source of these…

## 75. Alambic: Open Medical Rerankers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, retrieval
- 作者：Guillaume Béguec, Antoine de Parthenay, Elsa Doyen, Mathys Rattiname-Delaffon, Sylvain Barthelemy
- 链接：[arXiv](https://arxiv.org/abs/2612.26959) · [PDF](https://arxiv.org/pdf/2612.26959) · [HF](https://huggingface.co/papers/2612.26959)

Retrieval-augmented generation for clinicians and biomedical researchers stands or falls on reranking, yet the best biomedical rerankers are language models of 4 to 8 billion parameters that need a GPU, out of reach for hospitals and small teams that must keep patient data on site. We present Alambic, three open biomedical rerankers of 68 M, 120 M and 310 M parameters that run on a CPU. Each one outperforms every…

## 76. VideoScale: Uncovering Decisive Moments by Tracking Evidence Balance in Long Video Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, retrieval
- 作者：Yuhao Qin, Junbo Wang, Yuke Li, Yining Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.26985) · [PDF](https://arxiv.org/pdf/2612.26985) · [HF](https://huggingface.co/papers/2612.26985)

Multimodal large language models (MLLMs) often need to locate brief visual cues among thousands of frames to answer questions about long videos. Uniform sampling and token compression reduce processing costs but can discard these cues. Even when retrieval or iterative search locates the right scene, several answers may remain plausible. We introduce VideoScale, a training-free framework that tracks how visual…

## 77. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reinforcement learning, benchmark
- 作者：Peter Sushko, Guang Yang, Mingqian Zheng, Shakti Senthil, Zixian Ma, Harsh Trivedi, Taylor Blanton, Taira Anderson, Ranjay Krishna, Noah A. Smith, Ashish Sabharwal, Pradeep Dasigi
- 链接：[arXiv](https://arxiv.org/abs/2612.27067) · [PDF](https://arxiv.org/pdf/2612.27067) · [HF](https://huggingface.co/papers/2612.27067)

Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners without a clear picture of what drives performance. To address this gap, we present MolmoWeb2, a family of fully open visual web agents at 2B,…

## 78. SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Avyav Kumar Singh, Alejo López-Ávila, Jose Luis Cantarero Delgado, Carlos Moral-Rubio, Rodrigo Agerri, Jezabel R. García, Antonio Tiene, Román Orús
- 链接：[arXiv](https://arxiv.org/abs/2612.27083) · [PDF](https://arxiv.org/pdf/2612.27083) · [HF](https://huggingface.co/papers/2612.27083)

Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs,…

## 79. BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, coding, spec
- 作者：Qizhen Lan, Hang Zhang, Xiangchen Guan, Jingwei Duan, Yao Zhao, Mengchen Fan, Ruiqi Chen, Shuheng Cao, Xi Xiao, Liang He, Yanshan Wang, Xiaoqian Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.27086) · [PDF](https://arxiv.org/pdf/2612.27086) · [HF](https://huggingface.co/papers/2612.27086)

Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark…

## 80. Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Qize Yu, Ziteng Cui, Yue Chen, Alex You, Haojun Zhang, Duyu Chen, Jiarui Lu, Yan Qin, Wenxuan Song, Minghua He, Zetian Song, Yuran Wang, Jade Yang, Bowen Ping, Zeyu Zhu, Xianming Liu, Haoang Li, Xiaofan Li, Ping Luo, Zijian Wang, Yi Zou, Shuchang Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.27098) · [PDF](https://arxiv.org/pdf/2612.27098) · [HF](https://huggingface.co/papers/2612.27098)

Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and…

## 81. Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：tool use, reasoning, reinforcement learning, benchmark
- 作者：Xinkun Wang, Linjie Li, Jiawei Gu, Ranjay Krishna
- 链接：[arXiv](https://arxiv.org/abs/2612.27115) · [PDF](https://arxiv.org/pdf/2612.27115) · [HF](https://huggingface.co/papers/2612.27115)

Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning models typically rely on a single route, which has two drawbacks. No route works best across all tasks, and a model cannot turn to an…

## 82. Object-side Representation Engineering: Social Representations and their Function in Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Jiaxing Wu, Wenqi Zhang, Yucheng Wang, Rui Lin, Guancheng Zhou, Junping Zhang, Min Zhang, Xipeng Qiu
- 链接：[arXiv](https://arxiv.org/abs/2612.27167) · [PDF](https://arxiv.org/pdf/2612.27167) · [HF](https://huggingface.co/papers/2612.27167)

Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representations: a model's internal social impressions of other entities. We introduce object-side representation engineering (ORepE), which extracts…

## 83. MOSAIC: Benchmarking Late-Bound Robotic Manipulation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, retrieval
- 作者：Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong, Maulik Bhatt, Thang Vu, Charles Ochoa, Rowan McAllister, Igor Vasiljevic, Vitor Guizilini, Junjie Ye, Yue Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.27226) · [PDF](https://arxiv.org/pdf/2612.27226) · [HF](https://huggingface.co/papers/2612.27226)

Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet more history…

## 84. Pull-Push Vector Quantization: Learning Every Code without Auxiliary Losses

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Joowon Kim, Jung Hyun Lee, Joonsuk Park, Eunho Yang, Jeonghoon Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.21769) · [PDF](https://arxiv.org/pdf/2612.21769) · [HF](https://huggingface.co/papers/2612.21769)

Autoregressive (AR) image generators represent images as sequences of discrete tokens produced by a vector-quantized (VQ) tokenizer. Its nearest-code assignment passes no gradient to the codebook, so training requires auxiliary codebook and commitment losses that pull codes and encoder features toward each other. However, these losses minimize a distance in the encoder space, not the reconstruction loss. We find…

## 85. NLC$^2$: A Lexical and Semantic Predicate Refinement Pipeline for Visual Genome

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, planning
- 作者：Giacomo Savazzi, Agnese Chiatti, Alberto Archetti, Eugenio Lomurno, Matteo Matteucci
- 链接：[arXiv](https://arxiv.org/abs/2612.26301) · [PDF](https://arxiv.org/pdf/2612.26301) · [HF](https://huggingface.co/papers/2612.26301)

Scene Graph Generation (SGG) has become an important task in computer vision, with applications spanning visual understanding, image generation, and robotic action planning. Yet training data remains scarce: dense, accurate scene-graph annotation is costly to produce. The de facto large-scale benchmark for SGG, Visual Genome (VG) and its VG150 split, has well-documented quality issues, including noisy, inconsistent,…

## 86. Structural Limits of Parallel Search in Continuous Chain-of-Thought

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation
- 作者：Dinh Minh Hai, Pham Tien Kha
- 链接：[arXiv](https://arxiv.org/abs/2612.26327) · [PDF](https://arxiv.org/pdf/2612.26327) · [HF](https://huggingface.co/papers/2612.26327)

We introduce a unified theory of single-vector continuous-thought recurrence in Transformers to resolve an apparent contradiction in the 2025--2026 latent-reasoning literature. Constructive analyses prove that continuous thoughts can execute parallel breadth-first search by superposition and learn it under gradient flow, whereas empirical audits report single-threaded collapse, mixture washout, or width-limited…

## 87. STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, coding
- 作者：Anxin Tian, Xing Li, Yiming Li, Jiannan Wu, Ruiyuan Gao, Lewei Yao, Lanqing Hong, Weizhe Lin, Mingxuan Yuan, Yaoyuan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.26329) · [PDF](https://arxiv.org/pdf/2612.26329) · [HF](https://huggingface.co/papers/2612.26329)

Training coding agents with Group Relative Policy Optimization (GRPO) requires costly tool-using rollouts, yet all-failure groups provide no binary reward contrast and sparse-success groups offer few positive examples. We introduce State-Guided Trajectory Intervention and Repair (STIR). Structured execution evidence supports teacher diagnosis, checked sandbox reentry, and student-generated correction. Its text…

## 88. PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Jinrang Jia, Yifeng Shi, Zhenjia Li, Mingwei Xing, Xinliang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.26339) · [PDF](https://arxiv.org/pdf/2612.26339) · [HF](https://huggingface.co/papers/2612.26339)

Generating diverse, renderable, and editable 3D assets from sparse observations of a single home remains challenging. Synthesized scenes often lack the explicit spatial structure needed for editing and reuse. We present PanoWorld 2.0, a framework that closes the loop between whole-house reconstruction and generation. At its core is PanoWorld-Inverse, a room-centric feed-forward network that jointly reconstructs a…

## 89. Can LLM Agents Design Real Machines? A Reference-Free Benchmark for Mechanical Assemblies

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark
- 作者：Maximilian Leutschafft, Angela Dai
- 链接：[arXiv](https://arxiv.org/abs/2612.26367) · [PDF](https://arxiv.org/pdf/2612.26367) · [HF](https://huggingface.co/papers/2612.26367)

LLMs have become increasingly capable of generating 3D geometry, with frontier models now creating large multi-body assemblies, making mechanical design a natural next application. However, mechanical engineering extends beyond 3D modeling: a machine must work in reality, not only in virtual models. A feasible assembly order must exist, and the machine must operate under real manufacturing tolerances. Current…

## 90. Measure, Don't Memorize: Scale-Equivariant Metric Grounding for 3D Large Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language
- 作者：Zimo Xu, Xiuxi Pan
- 链接：[arXiv](https://arxiv.org/abs/2612.26381) · [PDF](https://arxiv.org/pdf/2612.26381) · [HF](https://huggingface.co/papers/2612.26381)

3D large language models (3D-LLMs) answer metric questions such as "how long is the couch?" from point clouds. We test whether they measure or recall: rescaling a scene by $α$ multiplies every correct size by $α$, yet the answers of five open 3D-LLMs barely move, with mean scale slopes between -0.12 and 0.35 where a model that measures has slope 1. Part of the cause lies in the training data: masks lifted from 2D…

## 91. Quantum HiPPO State-Space Memory via Schrödingerization, LCHS, and QSVT: Exact Block-Encodings, Interaction-Picture Fast-Forwarding, and Honest Resource Limits

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, coding
- 作者：Amin Ebrahimi
- 链接：[arXiv](https://arxiv.org/abs/2612.26402) · [PDF](https://arxiv.org/pdf/2612.26402) · [HF](https://huggingface.co/papers/2612.26402)

Structured State Space Models (SSMs) built on High-order Polynomial Projection Operators (HiPPO) compress long sequential histories via linear ordinary differential equations (ODEs), yet existing quantum SSM proposals wrap variational circuits around classical layers without dynamics-level complexity guarantees. We formulate the HiPPO memory ODE directly as a quantum linear-dynamics problem combining…

## 92. Agent-written tapeless adjoints: a rule-constrained writer-reviewer procedure for hand-style reverse-mode automatic differentiation in C++ and CUDA

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Andrew Green, Carolyn Devereux, Raimund Kirner, Uwe Naumann
- 链接：[arXiv](https://arxiv.org/abs/2612.26419) · [PDF](https://arxiv.org/pdf/2612.26419) · [HF](https://huggingface.co/papers/2612.26419)

Reverse-mode automatic differentiation is central to optimisation, inverse problems and gradient-based inference. Handwritten adjoints offer control over execution time, memory use and parallel execution but require specialist effort to construct, verify and maintain. We present agent-written tapeless adjoints for automating source-level adjoint construction and maintenance. A header-only C++20/CUDA library shares…

## 93. Formally Verifying Signal's Security at the Machine-Code Level

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, spec
- 作者：Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov, Tej Chajed, Sam Schlesinger, Karn Seth, Jonathan Katz, Charles Sutton, Pushmeet Kohli
- 链接：[arXiv](https://arxiv.org/abs/2612.26424) · [PDF](https://arxiv.org/pdf/2612.26424) · [HF](https://huggingface.co/papers/2612.26424)

Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that advances in AI-based mathematical reasoning can help overcome this barrier. We introduce AlphaProof Code, a framework in which humans and AI…

## 94. CardioQuery: A query-driven cardiovascular foundation model unifying waveform prediction and representation transfer

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, coding, spec
- 作者：Bo Cui, Yaowen Zhang, Monique Tabak, Ying Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.26470) · [PDF](https://arxiv.org/pdf/2612.26470) · [HF](https://huggingface.co/papers/2612.26470)

Cardiovascular monitoring draws on electrical and haemodynamic signals acquired through diverse sensor configurations, yet missing channels and modalities constrain the information available for assessment. Electrical activation, arterial pressure and peripheral pulsation reflect successive events in the cardiac cycle, providing a physiological basis for predicting one waveform from another. Here we introduce…

## 95. Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, planning
- 作者：Tianchi Xu, Yuanxin Zhong, Wenbo Zhao, Zhecheng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.26477) · [PDF](https://arxiv.org/pdf/2612.26477) · [HF](https://huggingface.co/papers/2612.26477)

Object-centric world models learn object-state transitions, but most do not explicitly model how interactions alter them. Routine motion dilutes rare interactions, making learning inefficient. To overcome these challenges, we introduce Inertial-JEPA (In-JEPA), a physics-informed, interaction-aware joint-embedding predictive architecture (JEPA) with an inertial prior and a single future-state objective. Inspired by…

## 96. Hierarchical Encoders Outperform Large Language Models on Speaker and Role Attribution in Court Judgments

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Ashraya Singh
- 链接：[arXiv](https://arxiv.org/abs/2612.26491) · [PDF](https://arxiv.org/pdf/2612.26491) · [HF](https://huggingface.co/papers/2612.26491)

Standard chunk-based legal RAG indexes court judgments without separating who is speaking from what legal role each sentence performs. Scoring all 2,581,578 digitized Indian court and tribunal judgments (247.18M sentences across 12 forums) reveals that 55.89% of judicial sentences are not spoken in the deciding court's own voice, consisting instead of counsel submissions (18.63%), quoted precedents (12.87%), headers…

## 97. Q-MORBO-Mix: A Hybrid Quantum-Classical, GPU-Accelerated Framework for High-Dimensional, Low-Data, Mixed-Variable Multi-Objective Bayesian Optimization

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark
- 作者：Shang-Chih Lin, Ray-Bing Chen, Chih-Yung Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.26494) · [PDF](https://arxiv.org/pdf/2612.26494) · [HF](https://huggingface.co/papers/2612.26494)

Expensive engineering simulations in aerospace, turbomachinery, and computer experiments frequently combine heterogeneous mixed variables (continuous, ordinal integer, unordered categorical, and binary), non-convex multi-objective Pareto fronts, dimensionalities D = 2-200+, and tight budgets (N = 10-100). Existing Bayesian optimization (BO) and QUBO methods fail when all six demands coexist due to high-dimensional…

## 98. Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Vadim Liventsev, Arseny Kravchenko, Joey Orlando, Innokentii Konstantinov, Ildar Iskhakov, Matvey Kukuy
- 链接：[arXiv](https://arxiv.org/abs/2612.26529) · [PDF](https://arxiv.org/pdf/2612.26529) · [HF](https://huggingface.co/papers/2612.26529)

Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We argue that these symptoms share a single structural root: agentic security is fundamentally contextual and long-horizon, whereas the evaluation ecosystem…

## 99. ProSeek-Bench: Do Mobile Agents Know What to Seek and When to Proact?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Jie Yin, Mu Qiao, Sitong Gong, Zhiyi Gong, Chengyi Wang, Lu Zhang, Huchuan Lu, Yunzhi Zhuge
- 链接：[arXiv](https://arxiv.org/abs/2612.26541) · [PDF](https://arxiv.org/pdf/2612.26541) · [HF](https://huggingface.co/papers/2612.26541)

We propose ProSeek-Bench, a benchmark for online need commitment that jointly evaluates implicit-need recognition, evidence acquisition, and intervention timing in proactive mobile assistance. To examine whether plausible need predictions translate into timely, evidence-supported assistance, we construct 373 replayable episodes across GUI-Only, Active, and Long-Term settings, pairing GUI streams with evolving,…

## 100. MoEP+: Enhancing Modular Expert Paths for Data-Efficient Language Modeling

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Noor E. Mustafa, Valdemar Melkersson, Pierre Nugues
- 链接：[arXiv](https://arxiv.org/abs/2612.26566) · [PDF](https://arxiv.org/pdf/2612.26566) · [HF](https://huggingface.co/papers/2612.26566)

We present MoEP+, an enhanced version of the Modular Expert Paths (MoEP) decoder. MoEP+ retains MoEP's top-$k$ routing over parallel expert paths, simplifies its dimensional mapping layers, and modernizes the backbone with RoPE, RMS normalization, and SwiGLU. It also introduces a projection-specialized routing scheme in which different experts apply nonlinear residual transformations to distinct attention…

## 101. BlueprintAgent v2: Relation-Level Agent Control for Constructing Structural Digital Assets from Technical Drawings

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, spec
- 作者：Zhouyuan Xu, Chen Yang, Haoyang Zhao, Youquan He, Jiansheng Fan, Chen Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.26617) · [PDF](https://arxiv.org/pdf/2612.26617) · [HF](https://huggingface.co/papers/2612.26617)

Computable structural digital assets of existing buildings provide a physical substrate for embodied-agent environments, physics-grounded world modeling, and lifecycle digital twins. Constructing these assets from scanned drawings remains largely manual because structural relations are distributed across high-resolution, information-dense sheets and jointly encoded by graphics, text, tables, and cross-view…

## 102. Panova 1.0: A Foundation Model for Panoramic Image Generation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, coding
- 作者：Xinliang Wang, Yifeng Shi, Mingwei Xing, Weiwei Tan, Zhenjia Li, Jinrang Jia
- 链接：[arXiv](https://arxiv.org/abs/2612.26631) · [PDF](https://arxiv.org/pdf/2612.26631) · [HF](https://huggingface.co/papers/2612.26631)

A full-sphere panorama captures the complete 360° horizontal and 180° vertical field of view from a single viewpoint and is typically stored as an equirectangular projection (ERP). ERP images must keep the left and right boundaries periodic, absorb latitude-dependent scale distortion, and stay coherent across viewing directions. We present Panova 1.0, a foundation model for panoramic image generation, together with…

## 103. Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, coding, planning
- 作者：Jianfei Guo, Yufeng Jin, Weiran Liao, Qian Wang, Anrui Wang, Xiaogang Jia
- 链接：[arXiv](https://arxiv.org/abs/2612.26639) · [PDF](https://arxiv.org/pdf/2612.26639) · [HF](https://huggingface.co/papers/2612.26639)

Long-horizon manipulation faces a long tail of scenarios, objects, and exceptions. Learned policies keep capability in network weights and pay for each new scenario and task with demonstrations and retraining; LLM coding agents that reason at run time pay on every execution. We present explicit intelligence, which represents every robot task, from a single pick-and-place to a multi-hour workflow, as one nested…

## 104. SciProgramBench: Can Coding Agents Rebuild Scientific Software from Scratch?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding
- 作者：Yuyang Wu, Qiyao Xue, Zhaoyang Chu, Yueqi Song, Yue Huang, Xujian Wang, Weichen Liu, Guanxing Lu, Filipp Nikitin, Runtian Gao, Sihan Chen, Yuhsiang Wang, Shaoning Hsu, Jingping Nie, Xiangliang Zhang, Graham Neubig, Olexandr Isayev
- 链接：[arXiv](https://arxiv.org/abs/2612.26678) · [PDF](https://arxiv.org/pdf/2612.26678) · [HF](https://huggingface.co/papers/2612.26678)

Scientific research rests on software, and coding agents are beginning to write it. Existing benchmarks test isolated functions, scripts, or patches, or they ask for whole programs and check only that the code builds, runs, and matches its interface. For scientific software this is not enough, because a program can run and still return plausible but wrong scientific values. We introduce SciProgramBench, in which an…

## 105. Filtered Gumbel Sampling: Accelerating Reproducible Token Selection in Large Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Pengwei Xing
- 链接：[arXiv](https://arxiv.org/abs/2612.26706) · [PDF](https://arxiv.org/pdf/2612.26706) · [HF](https://huggingface.co/papers/2612.26706)

Replaying a language model can require the exact token it chose on each random draw. Standard Gumbel-Max sampling evaluates two nested logarithms for every token to select just one. We introduce Filtered Gumbel Sampling (FGS). One fast logarithm gives an upper bound on each candidate's score. Once a candidate's full score exceeds all remaining bounds, the winner is known. A graphics processing unit (GPU) searches…

## 106. Hierarchical Cross-Modal Distillation for Cancer Survival Prediction from Whole Slide Images

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, spec, retrieval
- 作者：Kaiwen Sun, Qing Xia, Hui Sun, Wenji Wang, Lixing Tan, Yuting Guo, Jiahao Cui, Shuai Li
- 链接：[arXiv](https://arxiv.org/abs/2612.26724) · [PDF](https://arxiv.org/pdf/2612.26724) · [HF](https://huggingface.co/papers/2612.26724)

Integrating whole slide images (WSIs) with genomic profiles improves cancer survival prediction, yet the high cost and limited availability of genomic sequencing hinder multimodal clinical deployment. Existing approaches for missing genomics either rely on memory-bank retrieval and generative completion, or confine training-time transfer to genomics reconstruction and aggregated representations, leaving…

## 107. EventReasoner: Event-based Visual Reasoning with Verifiable Rewards

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, language model
- 作者：Yijin Xu, Wenhui Li, Yuhao Chen, Hualiang Wei, Ying Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.26759) · [PDF](https://arxiv.org/pdf/2612.26759) · [HF](https://huggingface.co/papers/2612.26759)

Event cameras capture visual changes with high temporal resolution and dynamic range, but understanding event observations requires more than recognizing objects or describing scenes. Event-conditioned reasoning raises two challenges: questions must require evidence from the events, and models must learn from the correctness of their own inferences. We present EventReasoner, which addresses them through…

## 108. HSFL: Efficient and Privacy-Preserving Offloading for Split and Federated Learning in IoT Services

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Ruijun Deng, Xin Du, Zhihui Lu, Qiang Duan, Shih-Chia Huang, Jie Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.26761) · [PDF](https://arxiv.org/pdf/2612.26761) · [HF](https://huggingface.co/papers/2612.26761)

Distributed machine learning methods like Federated Learning (FL) and Split Learning (SL) meet the growing demands of processing large-scale datasets under privacy restrictions. Recently, FL and SL are combined in hybrid SL-FL (SFL) frameworks to exploit both methods' advantages to facilitate ubiquitous intelligence in the Internet of Things (IoT), for example, smart finance. Despite its significant impact on the…

## 109. SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Zhiqi Wang, Yichi Zhang, Xiaozhi Yang, Dongwon Lee, Yuchen Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.26774) · [PDF](https://arxiv.org/pdf/2612.26774) · [HF](https://huggingface.co/papers/2612.26774)

Seventy-three percent of U.S. adults report experiencing an online scam or attack. Yet automated detectors and human-facing interventions are typically developed separately, leaving unclear whether the same representation can support both cross-domain detection and users' scam recognition under deployment constraints. Our key insight is that, despite the changing content, Psychological Techniques (PTs), such as…

## 110. PhaseOT: Structural Phase-Hypothesis Optimal Transport for Multivariate Time Series Forecasting

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, benchmark
- 作者：Muhammad Bilal Akram Dastagir, Omer Tariq, Saif Al-Kuwari
- 链接：[arXiv](https://arxiv.org/abs/2612.26795) · [PDF](https://arxiv.org/pdf/2612.26795) · [HF](https://huggingface.co/papers/2612.26795)

Multivariate time-series forecasting remains fragile under phase shifts, recurring regimes, and non-stationary dynamics. Existing approaches commonly encode local history into a single latent state or retrieve one matching pattern, limiting their ability to represent several plausible temporal phases. We propose PhaseOT, a forecasting framework that formulates global temporal reasoning as structural phase-hypothesis…

## 111. General-to-Specific Knowledge Transfer: Modality-Aware On-Policy Distillation for Compact RGB-T Vision-Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Jiawen Xi, Tianyi Zhao, Xue Yang, Maoxun Yuan, Xingxing Wei
- 链接：[arXiv](https://arxiv.org/abs/2612.26839) · [PDF](https://arxiv.org/pdf/2612.26839) · [HF](https://huggingface.co/papers/2612.26839)

RGB and thermal infrared (TIR) images provide complementary visual evidence for vision-language understanding, yet deploying large RGB-T models on resource-constrained platforms remains challenging. On-policy distillation (OPD) offers a promising way to transfer their capabilities to compact students, but it faces two challenges: a teacher may perform worse with paired RGB-T inputs than with a single modality, while…

## 112. VLMark: Vision-Language Guided Geometry Grounding for Cross-Domain Facial Landmark Detection

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding, spec
- 作者：Zhoujun Ying, Qing Chang, Linzhou Li, Qiming Hou, Yao-Xiang Ding, Zhong Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.26847) · [PDF](https://arxiv.org/pdf/2612.26847) · [HF](https://huggingface.co/papers/2612.26847)

Facial landmark detectors achieve high accuracy within their training domains, but they often degrade under unseen changes in facial appearance and geometry. Existing cross-domain solutions typically address this issue through target-domain supervision, adaptation, or synthetic data generation, which limits their applicability in zero-shot scenarios. We explore an alternative direction: using the broad visual…

## 113. Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward Students

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation
- 作者：James O' Neill, Fergal Reid
- 链接：[arXiv](https://arxiv.org/abs/2612.26865) · [PDF](https://arxiv.org/pdf/2612.26865) · [HF](https://huggingface.co/papers/2612.26865)

Recurrent-depth transformers such as Ouro and Huginn apply a shared block of layers several times. This buys depth without adding parameters, and it charges a full pass through the block for every loop at inference. We study the opposite trade. We unroll $t$ loops of a pretrained looped model into $t$ untied copies of its block, an ordinary feed-forward transformer with the layer evaluations of the teacher at $t$…

## 114. Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation
- 作者：Arsyi Aziz, Jan Groot, Alex Zongo, Peng Wei
- 链接：[arXiv](https://arxiv.org/abs/2612.26895) · [PDF](https://arxiv.org/pdf/2612.26895) · [HF](https://huggingface.co/papers/2612.26895)

Free flight can support more flexible and efficient aircraft trajectories, but requires aircraft to maintain safe separation in dense and dynamic airborne traffic. This paper investigates whether multi-agent reinforcement learning (MARL) can learn such behavior across diverse multi-aircraft encounters. To this end, we develop an end-to-end constrained MARL framework for three-dimensional decentralized autonomous…

## 115. ACES: Specializing Query Engines with AI Agents under Assumption Contracts

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, coding, spec
- 作者：Chenyang Zhang, Baotong Lu, Ruize Tang, Tianzheng Wang, Chen Xu, Qi Chen, Jing Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.26905) · [PDF](https://arxiv.org/pdf/2612.26905) · [HF](https://huggingface.co/papers/2612.26905)

LLM coding agents have made it practical to generate fast workload-specialized query engines without high-cost manual engineering. Yet existing approaches leave assumptions implicit and blindly trust the agent to decide them, leading to over-specialization that risks correctness and under-specialization that misses optimizations. We introduce ACES, the first agent system to address this problem through an…

## 116. Autonomous Multi-Agent Collaboration for Healthcare IoT Service Loops

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language
- 作者：Zhonghao Liu, Kangjie Feng, Mohammad Shikh-Bahaei
- 链接：[arXiv](https://arxiv.org/abs/2612.26944) · [PDF](https://arxiv.org/pdf/2612.26944) · [HF](https://huggingface.co/papers/2612.26944)

Healthcare IoT systems need to integrate contextual understanding, autonomous decision-making, and multi-agent collaboration to support complex service tasks in dynamic environments. Coordinating heterogeneous agents and jointly managing sensing, communication, computing, and control under changing task requirements and resource constraints remain key challenges. To address these challenges, this article presents an…

## 117. Generative Artificial Intelligence

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model
- 作者：Raphaël Millière, Cameron Buckner
- 链接：[arXiv](https://arxiv.org/abs/2612.26960) · [PDF](https://arxiv.org/pdf/2612.26960) · [HF](https://huggingface.co/papers/2612.26960)

This Element offers a philosophical analysis of generative artificial intelligence, with a focus on language models and their variants. Rather than meeting these systems with uncritical enthusiasm or blanket dismissal, we evaluate them against explicit criteria, drawing on three sources of evidence: facts about how generative models are built and trained, behavioral evidence about what they can and cannot do across…

## 118. StatValidBench: Benchmarking Statistical Conclusion Support in Data Analysis Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Liang You, Jingzhuo Hu, Zhiyin Zhou, Chuchu Wu, Di Zhu, Ziwei Wang, Chen Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.26972) · [PDF](https://arxiv.org/pdf/2612.26972) · [HF](https://huggingface.co/papers/2612.26972)

Data-analysis agents are often evaluated by whether they execute code or complete a requested workflow. Operational success, however, does not guarantee that the final statistical conclusion follows from the data under the stated study conditions. We introduce StatValidBench to evaluate this context-to-conclusion chain directly. The benchmark pairs 72 controlled simulation tasks across six statistical settings -…

## 119. Semantics over structure - on the importance of Grounding Concept Embeddings

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Davide Cavicchini, Yesun-Erdene Jargalsaikhan, Fausto Giunchiglia, Jacopo Staiano
- 链接：[arXiv](https://arxiv.org/abs/2612.26993) · [PDF](https://arxiv.org/pdf/2612.26993) · [HF](https://huggingface.co/papers/2612.26993)

Large Language Models (LLMs) acquire world knowledge implicitly through textual patterns, resulting in latent representations that are opaque, difficult to inspect, and challenging to edit. This work investigates whether curated Knowledge Graphs (KGs) can serve as a controlled, editable semantic layer to ground these models. Using the Universal Knowledge Core (UKC), we generate Knowledge Graph Embeddings (KGEs) and…

## 120. Learner Insight Tracing: Natural Language Knowledge States that Predict Future Work

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Juliette Woodrow, Zikun Zhu, Chris Piech
- 链接：[arXiv](https://arxiv.org/abs/2612.27012) · [PDF](https://arxiv.org/pdf/2612.27012) · [HF](https://huggingface.co/papers/2612.27012)

Summarizing what a student understands is at the heart of nearly every task in education, yet reliably automating this process has remained a grand challenge. Large language models offer a new opportunity: they can ingest rich records of student work and produce concise natural-language summaries that are interpretable by teachers and transferable across systems. But using these summaries effectively requires a…
