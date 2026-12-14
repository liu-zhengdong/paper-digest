# 每日 AI 论文

生成时间：2026-12-14 14:06 UTC  ·  共 36 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence

- 分数：36.0  ·  HF 赞：108  ·  来源：huggingface
- 兴趣命中：agent, tool-use, reasoning, reinforcement learning, evaluation, spec
- 作者：LingSante Team
- 链接：[arXiv](https://arxiv.org/abs/2612.16318) · [PDF](https://arxiv.org/pdf/2612.16318) · [HF](https://huggingface.co/papers/2612.16318)

We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated parameters per token, designed to strengthen medical reasoning and professional judgment while retaining general capabilities. We target healthcare workflows in which models must interpret evolving evidence, decide what to query, and act in the environment to deliver results. To support this…

## 2. Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces

- 分数：36.0  ·  HF 赞：50  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, coding, spec
- 作者：Yixian Zhang, Yi Nie, Zuojun Li, Huanming Zhang, Jing Wei, Zhipeng Hu, Wenbo Li, Jiakai Zhou, Ke Cheng, Xu Fu, Zhijun Chen, Chunyang Zhu, Xin Xu, Jiaji Rao, Xi Luo, Lei Ke, Wenhao Tang, Qiuyi Gu, Xu Chen, Rui Ao, Kangyu Li, Minhang Huang, Chao Chen, Yuzhuo Miao, Jialin Zhang, Baodong Wu, Quanlu Zhang, Boxun Li, Wenbo Ding, Yu Wang, Feng Gao, Chao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.18627) · [PDF](https://arxiv.org/pdf/2612.18627) · [HF](https://huggingface.co/papers/2612.18627)

Robot-use agents (RUAs) built on large proprietary vision-language models (VLMs) generalize beyond specialist visuomotor policies, yet remain too slow for real-time control due to remote APIs, verbose chain-of-thought (CoT) code, and growing visual histories. Compact open-weight VLMs run far faster but lag sharply on manipulation, while direct training over unconstrained coding obscures what drives generalist…

## 3. From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

- 分数：32.0  ·  HF 赞：60  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu, Tianle Jin, Chengdong Xu, Zihan Wang, Zeding Li, Junjian Chi, Qisen Ma, Wenke Xia, Zhi Wang, Wen Ye, Yixiang Chen, Jiabing Yang, Yuan Xu, Yuze Zhu, Yide Guan, Wenxuan Song, Qiwei Li, Jun Guo, Pinxin Liu, Yingdong Hu, Dong An, Keji He, Chenyang Si, Shiyu Huang, Zhibo Pang, Sizhe An, Shanghang Zhang, Hanwu Liu, Yan Huang, Liang Wang, Tao Kong, Baoqiu Cui, Tieniu Tan
- 链接：[arXiv](https://arxiv.org/abs/2612.17072) · [PDF](https://arxiv.org/pdf/2612.17072) · [HF](https://huggingface.co/papers/2612.17072)

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or…

## 4. Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners

- 分数：29.0  ·  HF 赞：38  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Hyeongmin Lee, Seonghu Jeon, Sunghwan Hong, Jaeyoon Jung, Suhwan Choi, Jin Hyeon Kim, Seungryong Kim, Yunsung Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.17541) · [PDF](https://arxiv.org/pdf/2612.17541) · [HF](https://huggingface.co/papers/2612.17541)

A robot arm that works with an uncontrolled partner, such as another robot or a person, must keep pace with that partner. We ask whether a policy learned from demonstrations can keep pace with a partner whose timing differs from that of its demonstrations. To find out, we introduce CollaParte, a benchmark built from bimanual demonstrations in which the two arms no longer share one policy. The learned policy controls…

## 5. Action-Conditioned Video World Model as a Generalist Robotic Data Platform

- 分数：26.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Weiyang Jin, Haoyu Wu, Songchun Zhang, Jun-hao Zhuang, Yaowei Li, Zihan Su, Yuming Li, Haoran Li, Xinyu Lian, Xiaoxiao Ma, Sihan Xu, Shuai Liu, Haoyang Huang, Zeyue Xue, Nan Duan, Xihui Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.18985) · [PDF](https://arxiv.org/pdf/2612.18985) · [HF](https://huggingface.co/papers/2612.18985)

A realistic robot video does not tell a learner which actions were commanded or whether task success was verified. We build Echo-RoboWorld, a robotic data platform that adapts an action-conditioned video world model to head-camera views and projects synchronized end-effector targets into each view to guide both arms. Each audited H-pack pairs the complete generated clip with its original commanded actions and source…

## 6. CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information

- 分数：25.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, large language
- 作者：Qing Zong, Yue Guo, Zecong Tang, Yisen Gao, Jiayu Liu, Yuxuan Liu, Zhanqiu Zhang, Yiwen Guo, Yangqiu Song
- 链接：[arXiv](https://arxiv.org/abs/2612.18226) · [PDF](https://arxiv.org/pdf/2612.18226) · [HF](https://huggingface.co/papers/2612.18226)

World models help large language model agents anticipate action outcomes, but are mostly trained to reproduce the real next observation. When guiding agent decisions, however, such exact predictions waste world-model capacity on irrelevant details that can also bury what the agent needs. We propose CoWISE, which learns the content and form of world-model predictions from the agent's task outcome. A cold start…

## 7. RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Lucian Gu, Hugo Liu, Phoenix Yang, Qianjun Pan, Harold Liu, Daniel Zhao, Tong Li, Bob Ye, Cyrus Lin, Gilfoyle Xu, Yan Qiao, Orleans Ou, Kai Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.18769) · [PDF](https://arxiv.org/pdf/2612.18769) · [HF](https://huggingface.co/papers/2612.18769)

Whether an artificial intelligence (AI) system can learn from its own research experience to become a stronger researcher, and ultimately accelerate its own improvement, is one of the defining open problems of the field. As frontier agents begin executing long-horizon machine learning and scientific workflows, turning self-improvement (SI) and recursive self-improvement (RSI) from speculation into empirical science…

## 8. SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, coding, spec
- 作者：Hongcheng Gao, Yipeng Wei, Hongda Li, Xinyi Zhou, Jianwei Wen, Yi Li, Shuo Sun, Yu Lei, Weiheng Li, Yajiao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.09384) · [PDF](https://arxiv.org/pdf/2612.09384) · [HF](https://huggingface.co/papers/2612.09384)

Large language models (LLMs) are adept at generating general-purpose code but struggle in semiconductor engineering, where programs must follow the interfaces and conventions of specific industrial software, and such code is scarce in general training data. We present SiliconCoder, a 27B code LLM for semiconductor engineering that improves domain coding ability through a knowledge-tree-driven data flywheel and…

## 9. SuperArt: Articulated Object Decomposition with Consistent Superquadrics

- 分数：21.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Daeun Lee, Minkyun Seo, Tiago Novello, Elisabetta Fedele, Jaesik Park, Francis Engelmann
- 链接：[arXiv](https://arxiv.org/abs/2612.10413) · [PDF](https://arxiv.org/pdf/2612.10413) · [HF](https://huggingface.co/papers/2612.10413)

Superquadric decomposition provides compact and interpretable representations of 3D objects. Recent works have explored superquadrics for jointly modeling the geometry and motion of articulated objects through per-instance optimization. Meanwhile, current feed-forward methods process point clouds from each articulation state independently, making it difficult to obtain consistent decompositions and recover motion.…

## 10. StreamJIT: Duplex inference for Timely Proactive Video Interaction

- 分数：21.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Xuyi Yang, Xiaohan Wang, Wenhao Zhang, Chenlong Wang, Ziyu Xu, Hohin Kwan, Zheng Ji, Songlin Yang, Anyi Rao
- 链接：[arXiv](https://arxiv.org/abs/2612.15490) · [PDF](https://arxiv.org/pdf/2612.15490) · [HF](https://huggingface.co/papers/2612.15490)

Proactive streaming video interaction requires systems to continuously execute monitoring requests and respond promptly when target events occur. Existing methods leave answer generation on the post-trigger critical path, while event coverage alone does not establish whether notification timing and frequency satisfy the monitoring request. To address these limitations, we propose StreamJIT (Just-in-Time), which…

## 11. Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Shengming Yin, Zhening Liu, Ningyuan Tang, Zekai Zhang, Yanran Zhang, Chenyang Zhu, Kun Yan, Xiao Xu, Jiahao Li, Kaiyuan Gao, Yuxiang Chen, Jie Zhang, Xiaoyue Chen, Zikai Zhou, Lihan Jiang, Donghao Zhou, Shuo Cao, Zihao Liu, Binxuan Zhao, Jiahao Wang, Qihang Ai, Rui Song, Yitong Wang, Zhendong Wang, Yan Shu, Zhouyang Li, Niantong Li, Weixu Qiao, Guangzheng Hu, Hu Wei, Yanan Wang, Bing Zhao, Yunfei Mao, Siyu Wang, Hongqing Chen, Chang Si, Zhixiang Ruan, Xing Wang, Langshi Chen, Man Yuan, Deqing Li, Yujia Wu, Keyue Jiang, Xingrui Wang, Kuan Zhou, Yu Wu, Hao Meng, Xiaofei Sun, Na Ni, Zenan Liu, Tingkun Wen, Xiaoxiao Xu, Lin Qu, Dayiheng Liu, An Yang, Fei Zong, Hongzhu Shi, Hai Xu, Wei Wang, Yichang Zhang, Jiamang Wang, Lionel M. Ni, Heung-Yeung Shum, Bo Zheng, Chenfei Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.18943) · [PDF](https://arxiv.org/pdf/2612.18943) · [HF](https://huggingface.co/papers/2612.18943)

Existing open image generation models excel in specific verticals such as text rendering, portraits, and aesthetics. Although proprietary models demonstrate preliminary general-purpose generation capability, their pipelines are opaque, often agentic, and computationally heavy. This leaves the open-source community in need of a general, fast, and strong foundation model. To this end, we present Qwen-Image-2.1, a…

## 12. WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：reinforcement learning, language model, spec
- 作者：Tianle Liang, Chong Deng, Yifu Chen, Shengpeng Ji, Yijun Chen, Jingyu Lu, Qian Chen, Xiangang Li, Xiaoda Yang, Changhao Pan, Yangzhuo Li, Fan Zhuo, Zhou Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.18324) · [PDF](https://arxiv.org/pdf/2612.18324) · [HF](https://huggingface.co/papers/2612.18324)

Large Audio Language Models (LALMs) must not only generate semantically correct responses but also produce natural, appropriate, and expressive speech. However, compared with specialized text-to-speech (TTS) models, current LALMs still lag in acoustic expressiveness. Transferring specialized TTS capabilities to LALMs is therefore an important direction for improving speech expressiveness. On-policy distillation…

## 13. Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Yunze Liu, Jing Wang, Jin Cao, Haonan Ge, Wenkun He, Zhuoyang Zhang, Dantong Niu, Yunong Liu, Boyi Li, Zhen Dong, Yuke Zhu, Linxi "Jim" Fan, Song Han, Han Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.13193) · [PDF](https://arxiv.org/pdf/2612.13193) · [HF](https://huggingface.co/papers/2612.13193)

Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise harness instructions and executable tools using execution feedback while model weights remain fixed. Pre-training learns one shared strategy and executable library across source tasks. Consolidation packages tool compositions, checks, and recovery into skills exposed as native tools, producing Robota-Harness. Post-training…

## 14. LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.03355) · [PDF](https://arxiv.org/pdf/2612.03355) · [HF](https://huggingface.co/papers/2612.03355)

While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and speedups, these gains are difficult to interpret, primarily because the evaluations lack consistent reference baselines, unified cost…

## 15. AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, tool use, reinforcement learning, spec
- 作者：Haowen Gao, Shasha Guo, Liang Pang, Haoran Chen, Zhaoyang Liu, Huawei Shen, Xueqi Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.12533) · [PDF](https://arxiv.org/pdf/2612.12533) · [HF](https://huggingface.co/papers/2612.12533)

Adapting tool-using agents to new API ecosystems presents two challenges. First, the scarcity of demonstrations involving unfamiliar APIs limits the initial policy's ability to generate successful trajectories. Under binary outcome rewards, GRPO assigns zero advantages when all rollouts in a group fail. Second, vanilla GRPO assigns a uniform trajectory-level advantage across generated tokens, overlooking differences…

## 16. ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Jiatong Si, Zhengyang Liang, Zhihan Zhang, Lizi Liao
- 链接：[arXiv](https://arxiv.org/abs/2612.16368) · [PDF](https://arxiv.org/pdf/2612.16368) · [HF](https://huggingface.co/papers/2612.16368)

Visual-token compression speeds up vision-language models, but the discarded tokens can hold evidence the model needs. Adapting the decoder to the retained tokens helps, yet supervised fine-tuning learns only from reference responses, not from the errors a compressed model makes in its own generations. On-policy self-distillation (OPSD) supervises these generations with a teacher that sees all visual tokens, but its…

## 17. Vibrics: Evaluating, Diagnosing, and Refining Video Generation Pipelines

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, evaluation, spec
- 作者：Haowen Gao, Haoran Chen, Yuexiang Xie, Can Wang, Shasha Guo, Liang Pang, Xuanrui Lin, Zhaoyang Liu, Yaliang Li, Huawei Shen, Xueqi Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.12662) · [PDF](https://arxiv.org/pdf/2612.12662) · [HF](https://huggingface.co/papers/2612.12662)

Evaluating video generation pipelines requires assessing both the quality of generated videos and how user requirements are preserved and realized across pipeline stages. Existing evaluators focus largely on final outputs, often overlooking fine-grained requirements and offering limited insight into pipeline failures. We introduce Vibrics, a unified framework that constructs request-specific rubrics from original…

## 18. DecisionScore: Exploring Decision Models for Summarization Evaluation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Haohan Yuan, Xi Niu, Zhen Tan, Depeng Xu, Haopeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.15773) · [PDF](https://arxiv.org/pdf/2612.15773) · [HF](https://huggingface.co/papers/2612.15773)

Two widely used approaches to automatic summarization evaluation are pre-trained language model (PLM)-based evaluators and prompted large language model (LLM) judges. The former are efficient but often limited in flexibility, while the latter are flexible but costly. Recent decision models build on the language understanding and instruction-following capabilities of LLMs and are specifically post-trained for…

## 19. VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Hengjie Zhu, Bo Wang, Dayan Wu, Xinze Liu, Peng Xu, Peng Fu, Zheng Lin, Weiping Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.14598) · [PDF](https://arxiv.org/pdf/2612.14598) · [HF](https://huggingface.co/papers/2612.14598)

Recent works accelerate vision-language generation via speculative decoding with lightweight feature-level drafters. However, we find that directly applying existing drafters to long-horizon multimodal agents suffers from steady speedup erosion as interaction turns accumulate. We further analyze the causes of this degradation through controlled experiments, tracing it to unpruned drafter caches with rotary position…

## 20. Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Zhiling Chen, Jingzhan Ge, Guanxiang Jing, Ruimin Chen, Mohsen Imani, Farhad Imani
- 链接：[arXiv](https://arxiv.org/abs/2612.18043) · [PDF](https://arxiv.org/pdf/2612.18043) · [HF](https://huggingface.co/papers/2612.18043)

Precision assembly can leave parts tilted or partially seated even when visual observations suggest success. Learning to recover requires practice that captures these physical failures and adapts to the robot's changing capabilities. We present RePract, a real-to-sim-to-real framework that couples recovery skill learning with adaptive practice generation. Starting from a frozen nominal assembly program, RePract uses…

## 21. From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Cristian Gutierrez-Gomez, Arnau Ayguade, Bernat Homs, Emanuele Parisi, Razine Moundir Ghorab, Gokcen Kestor, Miquel Moreto, Dario Garcia-Gasulla
- 链接：[arXiv](https://arxiv.org/abs/2612.17179) · [PDF](https://arxiv.org/pdf/2612.17179) · [HF](https://huggingface.co/papers/2612.17179)

Design verification is central to hardware development, where creating sufficient tests and closing design coverage remain key challenges. Existing post-training methods for LLM-based design verification pose testbench generation primarily as a stimulus-generation task optimizing for coverage, leaving functional checking largely unexplored. While stimulus generation can be supervised using a golden design and…

## 22. Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, language model, spec
- 作者：Deheng Zhang, Letian Shi, Sayan Deb Sarkar, Runyi Yang, Yuqian Fu, Lei Sun, Kanzhi Wu, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel
- 链接：[arXiv](https://arxiv.org/abs/2612.17323) · [PDF](https://arxiv.org/pdf/2612.17323) · [HF](https://huggingface.co/papers/2612.17323)

Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the training distribution without learning to identify the visual evidence that supports their predictions. This motivates explicit supervision of both what spatial evidence a model should extract and how it should reason…

## 23. SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model
- 作者：William Watson, Nicole Cho, Chip Huyen, Brian Jabarian, Niloofar Mireshghallah
- 链接：[arXiv](https://arxiv.org/abs/2612.17741) · [PDF](https://arxiv.org/pdf/2612.17741) · [HF](https://huggingface.co/papers/2612.17741)

We introduce SwingState, a capability and safety benchmark for AI forecasting agents. First, it evaluates forecast accuracy against the collective judgment reflected in prediction market prices. Second, it enables human oversight and control by tracing and intervening in agents' forecasting decisions. Seven language models predict 506 races' outcomes in the 2026 U.S. midterm elections over the course of five weeks…

## 24. Harnessing Intact Semantic Representation for Discrete Visual Generation

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Yueming Pan, Xiaolong Sun, Tianci Bi, Yongjian Zhang, Jingwen Fu, Ruoyu Feng, Shuyuan Tu, He Zhang, Chang Liu, Nanning Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.03282) · [PDF](https://arxiv.org/pdf/2612.03282) · [HF](https://huggingface.co/papers/2612.03282)

Discrete diffusion for visual generation offers a promising path toward unified multimodal modeling through its compatibility with language models and efficient parallel sampling. However, its image generation quality still lags behind continuous diffusion models. Recent advances in continuous diffusion have leveraged semantic priors from pretrained visual encoders to improve generation quality, yet their potential…

## 25. Async Attention

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory, coding, retrieval
- 作者：Jonas Knupp, Sohir Maskey, Philipp Scholl, Kristian Kersting
- 链接：[arXiv](https://arxiv.org/abs/2612.13771) · [PDF](https://arxiv.org/pdf/2612.13771) · [HF](https://huggingface.co/papers/2612.13771)

Long-context LLM decoding is slow and memory-intensive since layers wait for attention to read a growing KV cache that fills scarce GPU memory. We introduce asynchronous attention (async attention), which delays the use of attention outputs to later steps, taking attention off the critical path. During decode, async attention can run in parallel with subsequent layers, be batched across adjacent tokens to share…

## 26. ProbTraj: Benchmarking and Post-Training for Probabilistic Forecasting

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：tool use, benchmark, spec
- 作者：Yichen Guo, Haowen Wang, Yixuan Zhang, Hengshen Chen, Lin William Cong, Vincent, Bob
- 链接：[arXiv](https://arxiv.org/abs/2612.12443) · [PDF](https://arxiv.org/pdf/2612.12443) · [HF](https://huggingface.co/papers/2612.12443)

We present ProbTraj for benchmarking and post-training probabilistic forecasters. ProbTraj-Bench pairs precisely defined events with forecast cutoffs, frozen evidence, and resolved outcomes, evaluating probability quality alongside valid-output coverage. A complementary trajectory-based method distills tool use and evidence analysis from a separate teacher corpus, then optimizes forecasts with an outcome-dominated…

## 27. Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Jusen Du, Yuyang Zhao, Yu Cheng, Song Han, Han Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.16349) · [PDF](https://arxiv.org/pdf/2612.16349) · [HF](https://huggingface.co/papers/2612.16349)

Sparse attention accelerates video diffusion transformers by computing softmax attention on a small subset of key blocks, but the attention on the remaining blocks is either discarded or approximated from the current queries and keys. We view attention as a mixture of regional outputs, which separates how much attention each region receives from how this attention is distributed within the region. In video models,…

## 28. X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Hengtao Wu, Zhanxun Liu, Ningkai Wu, Yifan Duan, Xie Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.14829) · [PDF](https://arxiv.org/pdf/2612.14829) · [HF](https://huggingface.co/papers/2612.14829)

Real-time voice agents are evolving from pure conversation to performing tasks for users during interaction, making it essential to sustain natural dialogue while long-running tasks execute. Recent frontend-backend dual-agent architectures separate real-time conversation from backend execution, yet the frontend model still handles speaking and acting within a single generation stream, causing mutual interference. We…

## 29. MAGE: Metric Agentic Geometry Estimation using Accidental Rulers

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Guangzhao He, Linyi Jin, Pratul P. Srinivasan, Hadar Averbuch-Elor, Wei-Chiu Ma, George Kopanas, Noah Snavely, Aleksander Holynski, Jonathan T. Barron, Philipp Henzler, Dor Verbin
- 链接：[arXiv](https://arxiv.org/abs/2612.17342) · [PDF](https://arxiv.org/pdf/2612.17342) · [HF](https://huggingface.co/papers/2612.17342)

Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately requires large amounts of real-world data, which are difficult to collect outside of controlled indoor environments or driving vehicles. As a result, current metric depth estimators rely heavily on synthetic datasets…

## 30. Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Hikari Otsuka, Daiki Chijiwa, Daichi Fujiki, Susumu Takeuchi, Masato Motomura
- 链接：[arXiv](https://arxiv.org/abs/2612.18631) · [PDF](https://arxiv.org/pdf/2612.18631) · [HF](https://huggingface.co/papers/2612.18631)

Linearizing causal softmax attention using random features (RFs) is a promising approach for reducing the computational and memory costs that grow with sequence length in autoregressive models. Since RF approximation replaces the exponential kernel with an inner product of random feature maps without modifying pretrained model parameters, it can in principle enable training-free attention linearization.…

## 31. PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window?

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Liav Eitan, Amit Berger, Lilach Saban, Roy Hajaj
- 链接：[arXiv](https://arxiv.org/abs/2612.13924) · [PDF](https://arxiv.org/pdf/2612.13924) · [HF](https://huggingface.co/papers/2612.13924)

When a vulnerability in open-source software is fixed, the fix is committed in public before anyone announces it. Until the advisory appears, the fix is visible to everyone and flagged to no one. This is the patchless window: attackers can read the commit and work out the vulnerability, while the scanners defenders rely on wait for the advisory and stay silent. For recent high-severity fixes the window is almost…

## 32. Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Dingcheng Zhen, Qian Qiao, Bo Hu, Tan Yu, Xinsheng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.12697) · [PDF](https://arxiv.org/pdf/2612.12697) · [HF](https://huggingface.co/papers/2612.12697)

We present Loxi-Edit, a 1.3B four-step autoregressive diffusion model that replaces a performer in live video with the character in a single reference image while preserving the motion and scene. A key challenge is to faithfully follow the motion of each incoming frame while maintaining consistent character appearance across time, achieving real-time throughput under strict latency constraints. With Dual-Stream…

## 33. TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Shiyun Lang, Haisu Guan, Yuliang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.18922) · [PDF](https://arxiv.org/pdf/2612.18922) · [HF](https://huggingface.co/papers/2612.18922)

Recent advances in image generation and editing have led to increasingly diverse and realistic image forgeries, making reliable detection more challenging. However, existing forensic methods are typically designed for specific forgery forms and rely on type-specific artifacts, such as boundary and noise inconsistencies in locally manipulated images or structural and frequency irregularities in AI-generated images,…

## 34. MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Xi Fang, Chaozheng Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.18167) · [PDF](https://arxiv.org/pdf/2612.18167) · [HF](https://huggingface.co/papers/2612.18167)

The growing use of AI agents in scientific literature analysis increases the need for optical chemical structure recognition (OCSR) that reliably converts molecular diagrams into machine-readable representations. MolParser has enabled large-scale, low-cost, and accurate end-to-end recognition of chemical structures in real-world literature, while E-SMILES has broadened the range of representable molecules and…

## 35. Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Sheng Yin, Rui Li, Jiabao Tang, Yingzhu Wang, Hanfang Liang, Qingyao Xu, Zibo Zhou, Jiayue Du, Weixin Li, Yue Hu, Yunhong Wang, Siheng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.18396) · [PDF](https://arxiv.org/pdf/2612.18396) · [HF](https://huggingface.co/papers/2612.18396)

Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper and wrist camera are replicated on the robot, while…

## 36. Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Chinmay Talegaonkar, Roman Shapovalov, Andrea Vedaldi, Tom Monnier
- 链接：[arXiv](https://arxiv.org/abs/2612.16782) · [PDF](https://arxiv.org/pdf/2612.16782) · [HF](https://huggingface.co/papers/2612.16782)

Reconstructing a complete 3D scene from images requires recovering what is visible and inferring what is not. Feed-forward reconstructors recover visible parts but leave holes, whereas image-to-3D generators can infer missing geometry but mostly target single objects in single images. We bridge the two with Grog3D, which grounds a 3D generator in the points predicted by a feed-forward reconstructor, turning one or…
