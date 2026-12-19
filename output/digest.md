# 每日 AI 论文

生成时间：2026-12-19 05:13 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments

- 分数：40.0  ·  HF 赞：72  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, evaluation, benchmark, planning
- 作者：Haoyuan Chen, Shuo Liang, Hexin Wang, Yixing Ma, Zhongjie Lao, Hongzhan Lin, Enqiao Lu, Guangyang Wu, Zeyu Liang, Meng Luo, Jinchang Zhang, Yanlin Li, Jixian Liu, Run Liu, Bolong Feng, Yi Zhang, Chongbin Yu, Wangbo Zhao, Lei Wang, Jun Cheng, Pengfei Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.28817) · [PDF](https://arxiv.org/pdf/2612.28817) · [HF](https://huggingface.co/papers/2612.28817)

How well can agents execute tasks from abstract goals through visual interaction in 3D environments? We introduce ARC-AGI-3D, a physics-based benchmark spanning 12 scenes, five domains, and 48 tasks (L1-L4) along two complementary axes: two levels of instruction abstraction and two levels of robot control. Each task pairs a standard and an abstract prompt under matched starts and predicates (96 variants), probing…

## 2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices

- 分数：40.0  ·  HF 赞：63  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, coding, spec, retrieval
- 作者：Zhixuan Liu, Ziyue Xu, Yixing Zhang, Zhuoyu Wu, Yufan Deng, Ruiyang Si, Kewei Zhang, Zhen Dong, Yuqi Su, Daquan Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.29160) · [PDF](https://arxiv.org/pdf/2612.29160) · [HF](https://huggingface.co/papers/2612.29160)

Personal AI assistants boost productivity, but cloud inference raises privacy concerns. Running frontier models locally on consumer laptops and phones remains challenging. Our key insight is that the effective inference capacity of local devices can be substantially enhanced by chunking input tokens and distributing model weights across the entire memory hierarchy, rather than relying solely on memory resources…

## 3. AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?

- 分数：39.5  ·  HF 赞：39  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Hanoona Rasheed, Mohammed Irfan Kurpath, Mohamed Atef Abouelhadid, Ankan Deria, Diaa Addeen Abuhani, Mazen Hany, Jaseel Muhammad, Fadillah Adamsyah Maani, Md Haider Zama, Bin Ren, Mubarak Shah, Ming-Hsuan Yang, Hisham Cholakkal, Fahad Shahbaz Khan, Salman Khan
- 链接：[arXiv](https://arxiv.org/abs/2612.29408) · [PDF](https://arxiv.org/pdf/2612.29408) · [HF](https://huggingface.co/papers/2612.29408)

Frontier models show strong semantic understanding, yet direct visual inference remains unreliable on precision-demanding tasks and costly at scale. Instead of using them as predictors, we study autonomous computer vision engineering, where frontier models build deployable vision systems. We introduce AutoCV-Bench , 46 application-level computer vision problems across six domains, diverse visual inputs, and…

## 4. WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence

- 分数：38.0  ·  HF 赞：56  ·  来源：huggingface + arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Juanxi Tian, Jiadong Hou, Xin Lin, Baiang Li, Boxue Yang, Hanqing Wang, Zhenhao Zhang, Haitian Zheng, Zhifei Zhang, Truong Nguyen, Jianfei Yang, Yeying Jin, Ming-Hsuan Yang, Felix Heide, Wei Xiong, Enze Xie, Wanhua Li
- 链接：[arXiv](https://arxiv.org/abs/2612.29238) · [PDF](https://arxiv.org/pdf/2612.29238) · [HF](https://huggingface.co/papers/2612.29238)

World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera and action control. Yet video synthesis, camera-conditioned video generation, explicit 3D and 4D generation, and interactive world models are evaluated with different tasks, interfaces, and metrics, obscuring whether visual quality reflects…

## 5. COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks

- 分数：36.0  ·  HF 赞：48  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, planning
- 作者：Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim, MinSeo Kim, Jiwon Kang, Junhyeok Choi, Suhwan Choi, Jaeyoon Jung, Woojin Cheong, Jaeeun Lee, Kyochul Jang, Jisang Han, Hyeongmin Lee, Yuke Zhu, Danfei Xu, Jiajun Wu, Marc Pollefeys, Sunghwan Hong, Youngjae Yu, Seungryong Kim, Yunsung Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.27404) · [PDF](https://arxiv.org/pdf/2612.27404) · [HF](https://huggingface.co/papers/2612.27404)

Are current embodied policies ready to collaborate with real humans? While reliable human-robot collaboration (HRC) requires the joint evaluation of robot manipulation, planning, communication, and latency, existing benchmarks typically evaluate these capabilities in human-free environments, with scripted partners, or in simplified setups, and they neglect inference latency. Consequently, the ability of current…

## 6. PEAR-Go: Learning to Use Robots Efficiently

- 分数：36.0  ·  HF 赞：40  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, spec
- 作者：Zigeng Chen, Zhenxiong Tan, Ruonan Yu, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.29072) · [PDF](https://arxiv.org/pdf/2612.29072) · [HF](https://huggingface.co/papers/2612.29072)

Robot-use agents (RUAs) control robots with general-purpose reasoning models. Reinforcement learning with a binary success reward trains them well but at a high cost. We trace this cost to two limitations of the binary reward. It cannot separate failures that nearly succeed from those that make no progress. Nor can it separate successes with brief reasoning from those with long reasoning. To address both…

## 7. Recurva: Explicit Recursive Self-Improvement via Nested Loops

- 分数：34.0  ·  HF 赞：47  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation
- 作者：Yilong Xu, Zilin Wang, Hangyu Ran, Shuangjie Fan, Zhuang Yu, Minrui Xu, Jiaqi Yuan, Haochen Tan, Zhong-Zhi Li, Chang Shu, Zihao Zhou, Xiao Liang, Shiyu Ni, Jingzhe Zhu, Shijie Zhang, Qingqing Sun, Yinhong Liu, Zhijiang Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.29132) · [PDF](https://arxiv.org/pdf/2612.29132) · [HF](https://huggingface.co/papers/2612.29132)

Recursive self-improvement (RSI) promises AI systems that strengthen not only their task performance, but also the mechanism that produces subsequent improvements. In practice, however, this recursive effect is rarely explicit: task gains alone cannot distinguish a better system from a better improver, gains are hard to attribute when system states, tasks, and budgets vary, and feedback consumed during optimization…

## 8. Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction

- 分数：34.0  ·  HF 赞：41  ·  来源：huggingface + arxiv
- 兴趣命中：agent
- 作者：Junjie Chen, Yanbin Hao, Pengyu Liu, Meng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.29005) · [PDF](https://arxiv.org/pdf/2612.29005) · [HF](https://huggingface.co/papers/2612.29005)

In face-to-face conversation, unspoken meaning often surfaces through fleeting nonverbal shifts: brief visual or vocal departures from personal baselines in dyadic context. Prior paradigms treat behavior as fixed-label clip classification or generic video QA, missing dyadic interaction. We introduce Agentic Behavioral Perception, framing behavioral observation as active, context-grounded investigation over full…

## 9. FEAL: The First Exam for Agentic Laboratories

- 分数：32.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Renxiong Wang, Jingxuan Fan, Xueying Ding, Harish Adsule, Summer Eunhyung Ann, Yiran Cheng, Emma Covey, Xiangfeng "William" Deng, Yusong "Sebastian" Deng, Kelsey Fu, Ya Gao, Austin Granmoe, Yuxin Guo, Tianyu Jia, Jessica Karaguesian, Jeehyun Kim, Binxu Li, Jianhui Li, Pei Li, Shun Li, Xinhui Li, Jikai Liu, Sheng Liu, Shufeng Liu, Yilin Lu, Zheqi Lyv, Shihan Ma, Georgie Nahass, Jun Ni, Yang Ouyang, Tong Shen, Deying Song, Xiaoyu Song, Fang Sun, Mo Sun, Jing Tang, Andy Poyi Tsai, Yuxuan Wang, Nathan Webb, Yuanyuan Wei, Yuyang Zhang, Zixuan Zhang, Yilin Zhao, Wenhan Zheng, Zeru Zhu, Xingang Guo, Weijun Luo, Jimmy Feng, Feyza Akyurek, Minglai Yang, Kaiwen Zhou, Chen Yang, Jianhong Tu, David Lee, Nathan S. Babcock, Vincent Clark, Ning Ding, Alexander Droster, Ben M. J. Lancaster, Jun Park, Grace Perry, Atul Pradhan, Jongmin Sung, Abril Herrlein, Oscar Kavanagh, Lisiman Hua, Charles Blanluet, Milo Chamberlin, Hyeongrak Choi, Le Cong, Dario Farina, Peng Gao, Quanquan Gu, Zihuai He, Liangbing Hu, Na Li, Xi Ling, Ji Liu, Mengxia Liu, Shilong Liu, Chuck Ng, Chenxi Qiu, Homa Rashidisabet, Dan Roth, Yinming Shao, Cong Su, Shuo Sun, Yizhou Sun, Chunsheng Wang, Fei Wang, Haozhe "Harry" Wang, Mengdi Wang, Wei Wang, Ying Wang, Di Wu, Shize Yang, Chengxi Zang, Xiuquan Zhou, Christy Li, Chenguang Wang, Darvin Yi, Tong Zhao, Yuan "Emily" Xue
- 链接：[arXiv](https://arxiv.org/abs/2612.25628) · [PDF](https://arxiv.org/pdf/2612.25628) · [HF](https://huggingface.co/papers/2612.25628)

AI agents are reshaping scientific discovery by helping scientists generate hypotheses, design experiments, and interpret data. In some laboratories, agents now operate equipment and decide what to measure next. That autonomy requires agents to recognize when a measurement has failed. An agent counting cells, for example, might report zero from a blank microscope image without checking whether the stain worked. To…

## 10. AASIST4: A Large-Scale Study of Speech Deepfake Detection across Foundation Models, Data and Benchmarks

- 分数：30.0  ·  HF 赞：340  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Kirill Borodin, Maxim Maslov, Vasilii Kudryavtsev, German Berezin, Ksenia Lysikova, Nikita Vasiliev, Ivan Viakhirev, Grach Mkrtchian
- 链接：[arXiv](https://arxiv.org/abs/2612.23279) · [PDF](https://arxiv.org/pdf/2612.23279) · [HF](https://huggingface.co/papers/2612.23279)

Speech deepfake detectors that look solved on their own benchmark break down on audio from new generators, languages and channels, which is exactly where they are needed. We present AASIST4, a speech deepfake detector that generalises: a W2V-BERT 2.0 front-end with a scaled, deeper AASIST graph back-end, trained on 26,000 hours from 42 corpora in more than 40 languages. We evaluate it on 15 public test benchmarks,…

## 11. RoboForcing: Streaming Action-Conditioned World Models across Embodiments

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec, planning
- 作者：Runjia Qian, Yunhan Zhou, Fan Wu, Jiaxing Li, Fan Xie, Zile Wang, Guanjie Chen, Kai Zou, Yaokun Li, Zidong Wang, Jihai Zhang, Yunyi Li, Xingyu Lai, Bolun Wang, Zexiang Liu, Yuzhong Wu, Fei Kang, Mengyin An, Hua Xue, Boyi Jiang, Yaohui Wang, Yang Liu, Yangguang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28590) · [PDF](https://arxiv.org/pdf/2612.28590) · [HF](https://huggingface.co/papers/2612.28590)

Action-conditioned video world models offer a promising approach to simulating physical interactions for embodied AI. To support applications such as policy learning, evaluation, and planning, these models need to learn from diverse sources of physical interactions, faithfully follow commanded actions, and efficiently generate future observations. However, learning from diverse sources is challenging due to…

## 12. Can Text-LLMs Directly Read and Write Audio? A Cross-Domain Auditory Check-up for Frontier Models

- 分数：25.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Changhao Pan, Xueyi Pu, Yifu Chen, Ruiqi Li, Yu Zhang, Tianxiang Li, Chun Wang, Shengpeng Ji, Zhuan Zhou, Ke Lei, Zhou Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.22854) · [PDF](https://arxiv.org/pdf/2612.22854) · [HF](https://huggingface.co/papers/2612.22854)

Frontier large language models (LLMs) possess rich acoustic knowledge, yet can they truly read and write sound? We introduce AudioGram, a benchmark with 618 cases across 12 tasks in speech, general audio, and music. Through a unified text-only interface, LLMs read spectrograms and write executable programs to synthesize sound without additional training or specialized audio models at inference time. Our automated…

## 13. Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

- 分数：24.5  ·  HF 赞：13  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, spec
- 作者：Shilong Zou, Qinghua Xing, Guoze Sun, Shilin Zhang, Zeyuan Ding, Yi Zhang, Yuhang Huang, Lingfeng Tan, Junwei Liao, Zebin Huang, Wei Li, Ke Cheng, Han Dong, Yijie Tang, Yong Dai, Jian Tang, Xiaozhu Ju
- 链接：[arXiv](https://arxiv.org/abs/2612.28983) · [PDF](https://arxiv.org/pdf/2612.28983) · [HF](https://huggingface.co/papers/2612.28983)

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision,…

## 14. EMCoP: Efficient Multi-Task Cooperative Perception

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface + arxiv
- 兴趣命中：agent, planning
- 作者：Advait Gupta, Hasin Us Sami, Basak Guler, Hang Qiu, Srikanth Krishnamurthy, Amit Roy-Chowdhury
- 链接：[arXiv](https://arxiv.org/abs/2612.29142) · [PDF](https://arxiv.org/pdf/2612.29142) · [HF](https://huggingface.co/papers/2612.29142)

Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's…

## 15. ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, language model, spec, planning
- 作者：Mu Huang, Yubin Hu, Liangjun Xing, Kerui Ren, Tao Lu, Bo Dai, Yinghao Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.24235) · [PDF](https://arxiv.org/pdf/2612.24235) · [HF](https://huggingface.co/papers/2612.24235)

Recent agentic manipulation systems pair pretrained robot policies with vision-language models (VLMs) for high-level planning and failure recovery. However, even with accurate planning, execution remains bottlenecked by imprecise action proposals causing irreversible failures beyond post-hoc intervention. In this work, we propose ARISE (Action Rehearsal with Iterative Stage-wise Evolution), in which a VLM inspects…

## 16. REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, language model, coding
- 作者：Jian Hu, Yifan Zhang, Binfeng Xu, Hao Zhang, Linglin Jing, Shaokun Zhang, Yunheng Zou, Huiying Li, Jan Kautz, Yi Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.27713) · [PDF](https://arxiv.org/pdf/2612.27713) · [HF](https://huggingface.co/papers/2612.27713)

Asynchronous reinforcement learning (RL) lets a language model keep learning while its rollouts are still being generated, at the price of a mismatch: the rollout engine and the learner assign different probabilities to the same token, because the engine's weights are older (weight lag) and its numerical kernels differ (kernel mismatch). Common corrections such as masks and clipping buy stability by giving up…

## 17. SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos

- 分数：21.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：reasoning, language model
- 作者：Yiming Zhang, Yixiang Hu, Peijun Dong, Shaofeng Zhang, Yuan Liu, Hongjie Zhang, Xue Yang, Zhihang Zhong
- 链接：[arXiv](https://arxiv.org/abs/2612.26210) · [PDF](https://arxiv.org/pdf/2612.26210) · [HF](https://huggingface.co/papers/2612.26210)

Answering spatial questions from monocular video requires inferring 3D relationships from a sequence of partial 2D views. The evidence for a question is scattered across time and viewpoints, so a model must identify the relevant observations and relate them in a common reference frame. Processing the entire video to gather this evidence consumes a large token budget, even though many frames add little new spatial…

## 18. StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching

- 分数：21.5  ·  HF 赞：19  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Israel Ben David, Noam Issachar, Matan Levy, Dani Lischinski
- 链接：[arXiv](https://arxiv.org/abs/2612.29130) · [PDF](https://arxiv.org/pdf/2612.29130) · [HF](https://huggingface.co/papers/2612.29130)

Stereoscopic video generation requires two views that agree on shared surfaces while coherently synthesizing regions visible to only one eye. We present StereoGraft, a training-free method that turns frozen text-to-video models into controllable stereo video generators. Our key observation is that depth estimated from intermediate video predictions stabilizes early in sampling, before fine appearance details emerge.…

## 19. Benchmarking Embodied Fluid Intelligence

- 分数：21.5  ·  HF 赞：7  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen, Gordon Wetzstein, Philipp Krähenbühl, Vladlen Koltun
- 链接：[arXiv](https://arxiv.org/abs/2612.29393) · [PDF](https://arxiv.org/pdf/2612.29393) · [HF](https://huggingface.co/papers/2612.29393)

We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The…

## 20. Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation

- 分数：21.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Sambal Shikhar, Lee Ming Xiang, Zhaksylyk Kabashev, Jean Lahoud, Sandesh Bharadwaj, Sunil Kumar Sahu, Onkar Pandit, Martin Takáč, Rao Muhammad Anwer, Federico Castanedo, Hisham Cholakkal
- 链接：[arXiv](https://arxiv.org/abs/2612.29327) · [PDF](https://arxiv.org/pdf/2612.29327) · [HF](https://huggingface.co/papers/2612.29327)

Well-log interpretation requires reasoning over long, multivariate, depth-indexed measurements. The oil and gas industry relies on it to identify hydrocarbon-bearing zones, estimate reserves, and plan well completions. Although large language models (LLMs) could accelerate this process, how well they handle it is largely unknown. We introduce WellLogBench, the first expert-reviewed benchmark for this task, built…

## 21. DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

- 分数：21.0  ·  HF 赞：18  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Yuanhao Guo, Junhao Tan, Hejun Zhang, Boxuan Dong, Bin Xiao, Junyi Hu, Zhenxiong Tan, Weihao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.29037) · [PDF](https://arxiv.org/pdf/2612.29037) · [HF](https://huggingface.co/papers/2612.29037)

Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and the action expert. We set the projected action content…

## 22. ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models

- 分数：20.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Yiyuan Yang, Guodong Long, Xiangpeng Yang, Dikai Liu, Qinghua Lu, Jing Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.21677) · [PDF](https://arxiv.org/pdf/2612.21677) · [HF](https://huggingface.co/papers/2612.21677)

Inspired by the success of vision-language models (VLMs), vision-language-action models (VLAs) have been proposed to extend pretrained VLMs to embodied decision-making with action prediction heads by training on robot data. However, generalization remains a key challenge for VLAs, particularly under out-of-domain distribution shifts. Existing methods mainly exploit the inherited visual-language understanding ability…

## 23. Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring

- 分数：20.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang, Yuen Zeng, Wenhao Fang, Peilin Li, Junye Zhang, Tao Zhou, Chenyang Wang, Chenhui Zhu, Yilin Zhang, Tianyang Gao, Diandian Xin, Yuanyuan Wang, Shenghao Wan, Fanhao Mu, Xingyu Shi, Harry Jiang, Zhixin Cai, Stella Lin, Shichao Wang, Jie Cao, Ray Zhang, Gaowei Fan, Shiqi Gao, Yanling Liao, Yaowei Zheng, Yifan Fu, Yuanlong Yan, Bingmiao Gao, Richong Zhang, Jianxin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.25928) · [PDF](https://arxiv.org/pdf/2612.25928) · [HF](https://huggingface.co/papers/2612.25928)

In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studies on public datasets (0.39 MB-16.4 GB). Agents choose and execute an analysis in a sandbox, then submit a report, figures, and source…

## 24. In-Context Learning as a Rehearsal of Recovery for Depth Pruning

- 分数：20.0  ·  HF 赞：12  ·  来源：huggingface + arxiv
- 兴趣命中：language model
- 作者：Geewook Kim, Sangdoo Yun
- 链接：[arXiv](https://arxiv.org/abs/2612.29360) · [PDF](https://arxiv.org/pdf/2612.29360) · [HF](https://huggingface.co/papers/2612.29360)

Depth pruning removes whole transformer blocks and then repairs the model. Existing criteria choose the blocks by the damage a removal does before repair. But they cannot tell which of two equally damaging removals repair will undo, because that depends on whether the remaining layers can still learn. Repairing and testing every candidate is out of reach (removing 9 of 36 layers alone leaves 94 million sets), so…

## 25. Joint Discrete Diffusion

- 分数：20.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, language model, coding
- 作者：Andreas Bjerregaard, Ole Winther
- 链接：[arXiv](https://arxiv.org/abs/2612.29437) · [PDF](https://arxiv.org/pdf/2612.29437) · [HF](https://huggingface.co/papers/2612.29437)

Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint…

## 26. Ageval: Composable and Durable Framework for Evaluating Long-Running Agents

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Junhao Zhuo, Yuchen Yan, Luhao Zhu, Xinyin Ma, Kaitao Song, Xudong Cai, Xinyu Dong, Weiming Lu, Jun Xiao, Yueting Zhuang, Yongliang Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.28044) · [PDF](https://arxiv.org/pdf/2612.28044) · [HF](https://huggingface.co/papers/2612.28044)

As single-task agent runtimes stretch over hours, evaluation frameworks must support comparisons across models, harnesses, and environments under fixed tasks and grading criteria while persisting execution state to handle interruptions and enable process reuse. However, existing frameworks often couple interaction control flow to a specific harness or execution backend and retain only task-level outcomes, lacking…

## 27. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies

- 分数：19.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski, Boris Ivanovic, Marco Pavone, Xinshuo Weng
- 链接：[arXiv](https://arxiv.org/abs/2612.29367) · [PDF](https://arxiv.org/pdf/2612.29367) · [HF](https://huggingface.co/papers/2612.29367)

World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation. However, current world models are predominantly trained on safe driving clips and are therefore biased towards generating nominally safe future rollouts, even when the observed driving history indicates unsafe behavior in safety-critical scenarios. To address this, we present DangerWorld, a controllable…

## 28. Geometric Decomposition of Reasoning Logic in Latent Spaces

- 分数：19.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, coding, spec
- 作者：Ziwen Zhao, Haowei He, Shuangyong Song, Menglin Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.28819) · [PDF](https://arxiv.org/pdf/2612.28819) · [HF](https://huggingface.co/papers/2612.28819)

Latent chain-of-thought (CoT) reasoning methods train LLMs to reason with continuous latent states, reducing language CoT tokens to a small fixed budget. However, many latent reasoning methods rely solely on outcome-rewarding objectives which mainly supervise whether the latent chain reaches an answer state while giving little guidance to the reasoning space itself. In this paper, we study latent reasoning from the…

## 29. OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Tahira Kazimi, Connor Dunlop, Shubhankar Borse, Munawar Hayat, Fatih Porikli, Pinar Yanardag
- 链接：[arXiv](https://arxiv.org/abs/2612.29445) · [PDF](https://arxiv.org/pdf/2612.29445) · [HF](https://huggingface.co/papers/2612.29445)

Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events unfold simultaneously: models may entangle distinct behaviors, assigning the effects of one event to the objects involved in another. For example, a scene depicting "smoke rising from an incense stick and honey…

## 30. What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark, spec
- 作者：Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer
- 链接：[arXiv](https://arxiv.org/abs/2612.29446) · [PDF](https://arxiv.org/pdf/2612.29446) · [HF](https://huggingface.co/papers/2612.29446)

In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver's most frequent answer serves as a self-defined "golden label". This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding signal be trusted?…

## 31. Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, evaluation, spec
- 作者：Siqi Miao, Xuehan Xiong, Youbao Tang, Bo Wu, Pan Li, Ting Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.28290) · [PDF](https://arxiv.org/pdf/2612.28290) · [HF](https://huggingface.co/papers/2612.28290)

Search lets agents investigate questions beyond their training data by combining evidence across pages. Post-training can teach agents to retain findings over long searches, judge when the evidence supports an answer, and choose tools and queries to fill gaps. Developing these skills, however, requires repeated, potentially costly searches and questions that remain challenging as the agent improves. We therefore…

## 32. Generative Verification of Evolving Code States for Early Feedback and RL Rewards

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning
- 作者：Zihan Ma, Taolin Zhang, Jiahao Wang, Shudong Liu, Jiashuai Liu, Yifei Li, Zhuoyi Lin, Minnan Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.29253) · [PDF](https://arxiv.org/pdf/2612.29253) · [HF](https://huggingface.co/papers/2612.29253)

Code generation in competitive programming and repository-level engineering is a sequence of decisions over code states: complete programs, ongoing edits, and repository patches. Reinforcement learning with verifiable rewards improves these decisions beyond demonstrations when the policy gets reliable feedback before acting. At scale, short test prefixes leave candidates tied, deeper suites incur long latency tails,…

## 33. WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, large language
- 作者：Yilin Liu, Niladri Shekhar Dutt, Changjian Li, Niloy Mitra
- 链接：[arXiv](https://arxiv.org/abs/2612.09051) · [PDF](https://arxiv.org/pdf/2612.09051) · [HF](https://huggingface.co/papers/2612.09051)

Turning a design brief into a geometric shape that can be built and used means supplying what the brief leaves out: the loads, the joints, and whether they will withstand loading. We study this problem for wooden shelving. Frontier agents built upon multimodal large language models (MLLMs) generate plausible 3D shapes; however, even when given a finite element simulator, they write simplified self-tests and produce…

## 34. Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, language model
- 作者：Adilet Metinov
- 链接：[arXiv](https://arxiv.org/abs/2612.29300) · [PDF](https://arxiv.org/pdf/2612.29300) · [HF](https://huggingface.co/papers/2612.29300)

About 250 poisoned documents backdoor language models regardless of corpus size, but in that finding the trigger never occurs in clean text. We vary counter-evidence: clean documents in which the trigger is followed by ordinary text. Pretraining models from 70M to 1B parameters from scratch, we reproduce a small constant threshold (about 60 poisons where we locate it) without counter-evidence. With it, the threshold…

## 35. UE-Edit: Engine-Rendered High-Consistency Pairs for Instruction-Based Video Editing

- 分数：17.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Yangyi Cao, Yuanhang Li, Lan Chen, Yiren Song, Qi Mao
- 链接：[arXiv](https://arxiv.org/abs/2612.21694) · [PDF](https://arxiv.org/pdf/2612.21694) · [HF](https://huggingface.co/papers/2612.21694)

Training-based instruction-guided video editing relies on paired supervision to learn the desired transformations while preserving unrelated content. However, existing data construction pipelines based on generative models may introduce unintended changes and limit the range of supported editing operations. To address these limitations, we introduce UE-Edit, a controllable data construction pipeline based on Unreal…

## 36. FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Xiao Chen, Xiangmeng Wang, Haitao Li, Changyi Ma, Hongzhi Yin, Qing Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28814) · [PDF](https://arxiv.org/pdf/2612.28814) · [HF](https://huggingface.co/papers/2612.28814)

Natural-language user profiles summarize interaction histories in LLM-based recommender systems, but their quality is typically assessed only indirectly through downstream utility, without verifying whether profile claims are supported by user histories or accurately capture the evolution of user interests. To address this gap, we present \textbf{FaithProfile-Bench}, an evidence-grounded benchmark for evaluating…

## 37. Rethinking Exploration in Online RL with Diffusion-Based Robot Policies

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, benchmark
- 作者：Zeeshan Khan, Javier Alejandro Lopetegui Gonzalez, Paul Pacaud, Shizhe Chen, Cordelia Schmid
- 链接：[arXiv](https://arxiv.org/abs/2612.17766) · [PDF](https://arxiv.org/pdf/2612.17766) · [HF](https://huggingface.co/papers/2612.17766)

Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction. However, exploration spans a high-dimensional space across denoising steps, action chunks, and task episodes, making useful behavioral variations difficult to discover. Guided by an inference-time study of pretrained policies, we propose PACE-GRPO (Persistent Action perturbations…

## 38. Dataset as Policy: Generalizing Dexterity through Agentic Composition

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, language model, large language, coding
- 作者：Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An, Yuxuan Hu, Yuman Gao, Jianfei Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.14378) · [PDF](https://arxiv.org/pdf/2612.14378) · [HF](https://huggingface.co/papers/2612.14378)

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which…

## 39. BSM Atlas: Forces and Matter Beyond the Standard Model

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Davi Bastos Costa, James Evans, Chenhao Tan
- 链接：[arXiv](https://arxiv.org/abs/2612.27739) · [PDF](https://arxiv.org/pdf/2612.27739) · [HF](https://huggingface.co/papers/2612.27739)

Forces and matter are the defining ingredients of the Standard Model and serve as a starting point for classifying its extensions in the BSM Atlas: bsm-atlas.org. Each entry records a theory's gauge algebra, the Lorentz and gauge representations of its matter fields, and their multiplicities, together with references to the papers that study it. To build the atlas, we used AI agents to extract field inventories from…

## 40. DashWorld: Benchmarking Visual World Modeling on Dashboards

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Amirhossein Dabiriaghdam, Amirhossein Abaskohi, Mir Rayat Imtiaz Hossain, Adyesha Singhdeo, Lele Wang, Giuseppe Carenini
- 链接：[arXiv](https://arxiv.org/abs/2612.17885) · [PDF](https://arxiv.org/pdf/2612.17885) · [HF](https://huggingface.co/papers/2612.17885)

Interactive dashboards are critical for data analysis in healthcare, business, and other domains. To collaborate effectively in this setting, however, an AI model must do more than understand what a dashboard currently shows: it must predict the visual consequences of an interaction, such as filtering, selection, or navigation, before observing its outcome. In essence, it needs a reliable world model of the…

## 41. A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reinforcement learning, coding, spec
- 作者：Runyang You, Zhiyuan Liu, Juntao Cheng, Tiezheng Yu, Yongqi Li, Wenjie Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28238) · [PDF](https://arxiv.org/pdf/2612.28238) · [HF](https://huggingface.co/papers/2612.28238)

Multi-teacher on-policy distillation (MOPD) consolidates reinforcement learning (RL) specialists into a single student, yet mainstream methods supervise only the final output, overlooking how predictions take shape across depth. We find that RL specialists diverge most from their shared base model at intermediate layers, where large teacher-student gaps persist under output-only distillation. We propose Depth-MOPD…

## 42. Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, context window, benchmark
- 作者：Haoyu Wang, Zhiyu Yang, Zhen Wang, Hanqing Wang, Kaichen Huang, Shuo Wang, Bo An
- 链接：[arXiv](https://arxiv.org/abs/2612.11030) · [PDF](https://arxiv.org/pdf/2612.11030) · [HF](https://huggingface.co/papers/2612.11030)

Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays correct is hard to study: in existing long-horizon benchmarks a failure may come from a hard step or from wrong state, and worlds that react…

## 43. DECIDE Benchmark: Decision Evaluation in Calls

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala, Sachin Kumar Singh, Siddharth Batra
- 链接：[arXiv](https://arxiv.org/abs/2612.28106) · [PDF](https://arxiv.org/pdf/2612.28106) · [HF](https://huggingface.co/papers/2612.28106)

Voice AI call systems are rapidly transforming from scripted interactive voice response menus to smarter systems that can hold human-like conversations. They are getting widely adopted in customer-facing settings like banking, finance and healthcare. A majority of voice AI systems work on a cascaded architecture, where an automatic speech recognition (ASR) model transcribes the speech to text, and the downstream…

## 44. Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model
- 作者：Mickel Liu, Arman Zharmagambetov, Liwei Jiang, Jacqueline He, Luke Zettlemoyer, Natasha Jaques
- 链接：[arXiv](https://arxiv.org/abs/2612.23707) · [PDF](https://arxiv.org/pdf/2612.23707) · [HF](https://huggingface.co/papers/2612.23707)

Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play eliminates this distribution shift by generating attacks against the current model throughout training, yet existing…

## 45. Φ-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Shuaiyang Xie, Jingyi Zhang, Yuxi Wang, He Guan, Xiuze Xia, Mingren Jia, Junyu Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.06836) · [PDF](https://arxiv.org/pdf/2612.06836) · [HF](https://huggingface.co/papers/2612.06836)

World Action Models (WAMs) have demonstrated the effectiveness of future scene prediction for robotic manipulation. However, existing WAMs predict either pixel-level futures or generic latent representations, both of which may contain control-irrelevant information, such as background and illumination changes. Moreover, predicted futures may deviate from actual outcomes under occlusion, contact ambiguity, and…

## 46. Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yuqing Yang, Wang Bill Zhu, Xinyue Cui, Ziyi Liu, Brihi Joshi, Tengxiao Liu, Yuehan Qin, Linxin Song, Xi Ye, Robin Jia
- 链接：[arXiv](https://arxiv.org/abs/2612.21511) · [PDF](https://arxiv.org/pdf/2612.21511) · [HF](https://huggingface.co/papers/2612.21511)

Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not told. We introduce FIDA-Bench, a benchmark of 260 realistic agentic tasks, 152 easy and 108 challenging. We adapt them from existing…

## 47. Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs

- 分数：13.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：-
- 作者：Sukmin Cho, Seungjae Lim, Sangjin Choi, Hyunsu Ye, Wooseok Gwak, Sumin Lee, Youngjin Kwon
- 链接：[arXiv](https://arxiv.org/abs/2612.28028) · [PDF](https://arxiv.org/pdf/2612.28028) · [HF](https://huggingface.co/papers/2612.28028)

Test-time search improves an LLM's answers by running many units, each generating and judging a candidate step or solution, and aggregating completed solutions into a final answer. A larger search budget answers correctly more often but takes longer. Under a quality-aware SLO requiring correct answers by a deadline, no fixed budget fits every load. Larger budgets can improve accuracy at light load but miss deadlines…

## 48. PhyState: From RGB to Physics-Grounded 4D Latent World Models

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Yuqun Wu, Vikram Voleti, Mallikarjun Byrasandra Ramalinga Reddy, Henry Che, Wei Cao, Derek Hoiem, Shenlong Wang, Shimon Vainer, Mark Boss
- 链接：[arXiv](https://arxiv.org/abs/2612.28870) · [PDF](https://arxiv.org/pdf/2612.28870) · [HF](https://huggingface.co/papers/2612.28870)

We present PhyState, a world model that forecasts the physics-grounded 4D future from RGB. Instead of predicting pixels, PhyState predicts where things will be in 3D, how fast they move, and when they collide. Our key idea is to construct a compact latent space from a pretrained visual encoder for 4D perception and roll it forward to generate diverse futures. From the predicted latents, we decode future 3D point…

## 49. AMoMo: The Future as a Query for World Motion Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, Binbin Huang, Anpei Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.29449) · [PDF](https://arxiv.org/pdf/2612.29449) · [HF](https://huggingface.co/papers/2612.29449)

We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed frame, without…

## 50. PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Lehan Yang, Haitian Zheng, Zhifei Zhang, Daniel Lin, Yiwei Hu, Xin Lin, Zhe Lin, Sheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.27478) · [PDF](https://arxiv.org/pdf/2612.27478) · [HF](https://huggingface.co/papers/2612.27478)

Pixel diffusion models are strong text-to-image generators with high pixel-level fidelity. However, most of them have not sufficiently addressed efficient high-resolution generation, and this inefficiency is more severe in practice, as a user may try several prompts and seeds but intend to keep only the most desirable image. Existing solutions either use larger image patches, which lose fine detail, or upsample a…

## 51. A^2-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Jin Li, Yijun Shen, Mingxi Huang, Boyao Yang, Jingheng Ma, Zhiwei Yu, Sen Cui, Changshui Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.28528) · [PDF](https://arxiv.org/pdf/2612.28528) · [HF](https://huggingface.co/papers/2612.28528)

Joint-embedding predictive architecture (JEPA) world models have proven effective for goal-conditioned planning in latent space. However, they are often trained on expert demonstrations, limiting their ability to generalize to goals beyond expert trajectories. Most existing methods improve the planner or the model, but leave this data limitation unaddressed. We argue that expert-trained models learn continuation…

## 52. LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Chao Liu, Yinhan Zhang, Yi He, Yue Ma, Anyi Rao, Yeying Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.09152) · [PDF](https://arxiv.org/pdf/2612.09152) · [HF](https://huggingface.co/papers/2612.09152)

High-resolution text-to-image generation aims to synthesize images far beyond the training resolution of a diffusion model from a text prompt alone. Existing training-free methods either run a large backbone on the whole canvas, which leaves its trained token grid and pays quadratic attention at the target size, or fuse predictions over native-resolution windows. The latter keeps every call native, yet suffers from…

## 53. Understudy: Training-Free IP Protection for Text-to-Image Generation by Reference-Based Early Audit and Escalating Repair

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Akio Hayakawa, Masato Ishii, Takashi Shibuya, Yuki Mitsufuji
- 链接：[arXiv](https://arxiv.org/abs/2612.27258) · [PDF](https://arxiv.org/pdf/2612.27258) · [HF](https://huggingface.co/papers/2612.27258)

We propose Understudy, a training-free method that prevents text-to-image models from generating a protected IP, such as a copyrighted character, while preserving the rest of the user's request and IP-unrelated outputs. We identify saturated prompts, which produce the IP for nearly every seed, whether they name it (named) or only describe its attributes (attribute-based). On these prompts, steering the generation…

## 54. Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman
- 链接：[arXiv](https://arxiv.org/abs/2612.22924) · [PDF](https://arxiv.org/pdf/2612.22924) · [HF](https://huggingface.co/papers/2612.22924)

Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. Current 360° generative models either perform only panoramic outpainting or require a panorama as input, so they cannot use…

## 55. Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators

- 分数：10.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：-
- 作者：Qin Zhao, Haobo Li, Yanhong Zeng, Xinyang Wang, Zeyu Lou, Yujun Shen, Bo Dai
- 链接：[arXiv](https://arxiv.org/abs/2612.26425) · [PDF](https://arxiv.org/pdf/2612.26425) · [HF](https://huggingface.co/papers/2612.26425)

Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates. Yet prior work scores open-loop replay by video fidelity and closed-loop rollouts by aggregate correlation, leaving unclear whether individual verdicts agree with the real robot and which imagined rollouts can be trusted.…

## 56. SCILINEAGE, a Structural Framework for Survey Timing Audit, White Space Prediction, and Living Domain Genealogies

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Haoyang Su
- 链接：[arXiv](https://arxiv.org/abs/2612.24627) · [PDF](https://arxiv.org/pdf/2612.24627) · [HF](https://huggingface.co/papers/2612.24627)

Research in artificial intelligence now moves faster than static surveys can capture. As tens of thousands of preprints appear each year, the bottleneck is no longer writing prose for a known topic. Instead, two upstream problems must be solved. It must first be decided when and where a new survey is warranted. It must then be tracked how a domain evolves without erasing its history. Existing automated tools operate…

## 57. ULoC: A Sparse Foundation Model for the Unified Ladder of Causation

- 分数：9.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：-
- 作者：Max Pagels
- 链接：[arXiv](https://arxiv.org/abs/2612.27545) · [PDF](https://arxiv.org/pdf/2612.27545) · [HF](https://huggingface.co/papers/2612.27545)

Practitioners are typically interested in answering three types of questions from tabular data: what will happen given what we have observed (association), what will happen if we intervene by changing the value of a variable (intervention), and what would have happened to an individual had some different set of choices been taken (counterfactuals).   We present ULoC (Unified Ladder of Causation), a prior-data fitted…

## 58. The Non-Player Character Bank

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, language model, large language, spec
- 作者：Xiao Zhang, Qianru Meng, Huiyuan Lai
- 链接：[arXiv](https://arxiv.org/abs/2612.28679) · [PDF](https://arxiv.org/pdf/2612.28679) · [HF](https://huggingface.co/papers/2612.28679)

A designed world, however beautiful, is still a script. Open-world games have mastered immersion through narrative, art, and music, yet their inhabitants remain bounded by authored conversations and relationship branches. Game players want more: randomness, free conversation and dynamic relationships. Large language models have begun to loosen the script, but between a model that talks and a character that lives,…

## 59. LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, evaluation, benchmark, spec
- 作者：Siqi Mai, Chao Bian, Baohan Mi, Linkai Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.28703) · [PDF](https://arxiv.org/pdf/2612.28703) · [HF](https://huggingface.co/papers/2612.28703)

As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure connecting agents to the open Web. To systematically evaluate their capabilities, we introduce Webstone (https://github.com/lexmount/webstone), an open evaluation framework supporting end-to-end evaluation across multiple tracks, benchmarks, and methods, with metrics for…

## 60. Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, reinforcement learning, spec
- 作者：Xuyuan Liu, Yeon Seonwoo, Limeng Cui, Tianyu Cao, Duanshun Li, Zhenyu Liao, Sheikh Muhammad Sarwar, Haiyang Zhang, Yujun Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.28717) · [PDF](https://arxiv.org/pdf/2612.28717) · [HF](https://huggingface.co/papers/2612.28717)

Long-horizon capabilities are essential for LLM agents to solve complex tasks that require iterative tool use and multi-step interaction. Reinforcement learning, the predominant training paradigm for such agents, typically provides no intermediate rewards and reveals success only through a terminal reward. Learning from this sparse feedback requires turn-level credit assignment to estimate how each action…

## 61. RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Mengyang Li, Shengmin Song, Youquan Liu, Wenhui Wei, Alan Liang, Yu Yang, Runnan Chen, Yuexin Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.28726) · [PDF](https://arxiv.org/pdf/2612.28726) · [HF](https://huggingface.co/papers/2612.28726)

Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012 m$^2$), 269 routes (15.8 km), and 1,614 PointGoal and…

## 62. LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Hao Wu, Zhenhong Zhou, Zherui Li, Tianlong Xu, Haoyang Li, Xing Fan, Qingsong Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.28730) · [PDF](https://arxiv.org/pdf/2612.28730) · [HF](https://huggingface.co/papers/2612.28730)

Multimodal mathematical error diagnosis and instructional feedback remain challenging for frontier large language models: despite strong problem-solving accuracy, existing models struggle to ground error localization in visible handwritten work and diagrams, deliver targeted remediation, and undergo verifiable pedagogical evaluation. To address these gaps, we introduce PRECDU, a six-dimension, 18-criterion…

## 63. What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, context window, reasoning, benchmark, spec
- 作者：Max Ruiz Luyten, Rahul Duggal, Tomas Pfister, Mihaela van der Schaar, Jinsung Yoon
- 链接：[arXiv](https://arxiv.org/abs/2612.28759) · [PDF](https://arxiv.org/pdf/2612.28759) · [HF](https://huggingface.co/papers/2612.28759)

Should developers optimize a single-agent system (SAS) or build a multi-agent system (MAS)? Intuition suggests that additional agents, through specialized workflows and separate context windows, should improve performance by scaling test-time compute, dividing subtasks, and avoiding context contamination; we ask whether an optimized SAS can match those gains on modern backbones. We compare optimized SAS and MAS…

## 64. The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz, Tomasz Kajdanowicz, Jan Kocoń, Maciej Piasecki, Przemysław Kazienko
- 链接：[arXiv](https://arxiv.org/abs/2612.28760) · [PDF](https://arxiv.org/pdf/2612.28760) · [HF](https://huggingface.co/papers/2612.28760)

The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization strategies that generate sustainable revenues while maintaining user engagement. Advertising offers an opportunity to subsidize user access…

## 65. Inter-Trajectory Dependence Limits Answer Coverage in Local dLLM Repair

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Lingshuai Lin, Xinye Li, Yuhui Yao, Hongcheng Guo, Na Zou
- 链接：[arXiv](https://arxiv.org/abs/2612.28808) · [PDF](https://arxiv.org/pdf/2612.28808) · [HF](https://huggingface.co/papers/2612.28808)

Test-time compute scaling improves large language model performance by allocating more computation during inference. For diffusion large language models (dLLMs), sequential repair offers a natural instantiation: it iteratively remasks low-confidence tokens and regenerates them while retaining the surrounding completion. However, additional repair rounds often yield limited performance gains. While recent work has…

## 66. The Evolution of Foundation Models for Power Systems: From Cross-Domain Foundation Models to Grid-Native Intelligence

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, spec, planning
- 作者：Saleh Sadeghi Gougheri, Wei Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.28845) · [PDF](https://arxiv.org/pdf/2612.28845) · [HF](https://huggingface.co/papers/2612.28845)

Foundation models (FMs) introduce a paradigm shift from task-specific learning toward reusable representations that can be adapted across tasks, domains, and operating conditions. This survey provides a comprehensive review of the evolution of FMs from cross-domain learning to grid-native intelligence. The first part establishes the technical foundations of modern FMs, covering input representations, embeddings,…

## 67. Kwen: From Post-Trained Qwen to Fixed-State Recurrence

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, coding, retrieval
- 作者：Jiajun Huang, Chengyuan Li, Feiyu Yin, TungYu Yeung
- 链接：[arXiv](https://arxiv.org/abs/2612.28848) · [PDF](https://arxiv.org/pdf/2612.28848) · [HF](https://huggingface.co/papers/2612.28848)

Full attention lets language models access any past token, but its key-value (KV) cache grows with context length. Kimi Delta Attention (KDA) avoids this growth by compressing key-value pairs into a fixed-size recurrent state, but later updates can overwrite earlier associations before a relevant query arrives, impairing long-range retrieval. We propose Kwen (KDA reborn in Qwen), a fully recurrent model obtained by…

## 68. Native-RUA: Learning to Use Robots Beyond Action Policies

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reinforcement learning, language model
- 作者：Zidong Wang, Bolun Wang, Zile Wang, Runjia Qian, Guanjie Chen, Fan Xie, Xiaoyang Tang, Yaokun Li, Yuhan Zhou, Xingyu Lai, Zeyu Lu, Xiangyuan Xue, Fan Wu, Yunyi Li, Zexiang Liu, Fei Kang, Mengyin An, Yaohui Wang, Wanli Ouyang, Yang Liu, Yangguang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28879) · [PDF](https://arxiv.org/pdf/2612.28879) · [HF](https://huggingface.co/papers/2612.28879)

Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or producing step-level actions with limited access to…

## 69. History-Aware and Scope-Constrained Skill Evolution for Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding, spec, retrieval
- 作者：Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu, Tao Jiang, Jianfeng Chen, Shuiguang Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.28888) · [PDF](https://arxiv.org/pdf/2612.28888) · [HF](https://huggingface.co/papers/2612.28888)

Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulated knowledge may become outdated or even mislead agents on new tasks, making it necessary for knowledge to evolve alongside the repository.…

## 70. Plan Globally, Act Locally: Adaptive Segment Forecasting for Long-Horizon Human Mobility

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec, planning
- 作者：Yuxi Wang, Haoyu He, Yu Zheng, Guanghui Min, Chen Chen, Jundong Li, Jing Du, Qi R. Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.28895) · [PDF](https://arxiv.org/pdf/2612.28895) · [HF](https://huggingface.co/papers/2612.28895)

Long-horizon human mobility forecasting must predict a user's future movements over multiple days without accumulating errors from repeated short-horizon rollouts. Human mobility has a natural hierarchy: people make high-level plans across days, while their movements appear as fine-grained location choices over time. Following the principle of planning globally and acting locally, we propose PlanCAD (Plan-Critic…

## 71. GCFSim: Learning Goal-Conditioned Functional Similarity for Mobile GUI Navigation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec, retrieval
- 作者：Seyed Mehdi Ayyoubzadeh, Yang Wang, Yuanhao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.28910) · [PDF](https://arxiv.org/pdf/2612.28910) · [HF](https://huggingface.co/papers/2612.28910)

GUI agents trained on large corpora of mobile trajectories can solve diverse user tasks, yet adapting them to a specific application without increasing inference latency remains challenging. Exploring the application offline, storing application-specific knowledge, and retrieving relevant experience during navigation offers a promising solution, raising a key question: which previously observed screen should the…

## 72. Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, memory, reasoning, spec
- 作者： Project Alicization Team, Xiangxiang Ji, Chang Zeng, Xuan Shi, Junqing Ma, Chuanbo Hua, Xuehao Yang, Jun Liu, Xiaolong Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.28911) · [PDF](https://arxiv.org/pdf/2612.28911) · [HF](https://huggingface.co/papers/2612.28911)

Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent Client Protocol (ACP). On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest…

## 73. InMem: Your VLM Already Knows What to Remember in Streaming Video

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Jingyang Chen, Chao Huang, Xianming Hu, Shaojie Zhang, Ruoceng Zhang, Jie Zhang, Kai Zhang, Pei Fu, Jian Luan
- 链接：[arXiv](https://arxiv.org/abs/2612.28931) · [PDF](https://arxiv.org/pdf/2612.28931) · [HF](https://huggingface.co/papers/2612.28931)

Streaming video understanding requires retaining visual history before future queries are known and identifying relevant evidence once they arrive.We present \textbf{InMem}, a framework that uses a frozen answering model's forward representations to organize history and backward prediction signals to guide evidence selection.During streaming, InMem detects event transitions in decoder hidden states and groups frames…

## 74. CodeWeave: Code-Driven Data Synthesis for Interleaved Reasoning in Unified Multimodal Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec, planning
- 作者：Jing Jin, Chenyang Ding, Yan Bai, Jun Zhuang, Zihan Su, Weichu Xie, Ziron Chen, Xuanyu Zhu, Yuying Li, Hangjie Yuan, Tao Feng, Jin Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.28943) · [PDF](https://arxiv.org/pdf/2612.28943) · [HF](https://huggingface.co/papers/2612.28943)

High-quality supervision for interleaved vision-language reasoning remains scarce because textual reasoning, intermediate visual states, and final answers must remain grounded in the same task semantics. We present CodeWeave, a code-driven framework that constructs such supervision from executable game environments. Game-specific generators instantiate tasks, derive reference answers and raw reasoning records, and…

## 75. Hallucination Detection in Diffusion Language Models via Sparse Token Informativeness

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding, spec
- 作者：Jimmy Z. Di, Seongheon Park, Gavin Brown, Sharon Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28946) · [PDF](https://arxiv.org/pdf/2612.28946) · [HF](https://huggingface.co/papers/2612.28946)

Diffusion large language models (DLMs) have recently emerged as a promising alternative to autoregressive LLMs, yet hallucination in DLMs remains underexplored, with limited understanding of how factual errors emerge during the remasking process. Existing DLM-specific detectors exploit denoising trajectories through supervised models over selected sub-traces or structured token interactions, introducing additional…

## 76. Bilge-9B on a Single Laptop: A Local Evaluation of a Turkish Base Language Model against Gemma-2-9b and Qwen3-8B

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, language model
- 作者：İslim Öcalan, Ferhat Uçar, Sercan Karakaş
- 链接：[arXiv](https://arxiv.org/abs/2612.28947) · [PDF](https://arxiv.org/pdf/2612.28947) · [HF](https://huggingface.co/papers/2612.28947)

Bilge-9B-Base is an open-weight Turkish base model that T"UB.ITAK B.ILGEM released in December 2026, and its developers have not published the protocol behind the benchmark scores on its model card. We evaluate the model on one laptop with 64 GB of unified memory and compare it with two base models of the same size, Gemma-2-9b and Qwen3-8B-Base, under one fixed protocol. The evaluation covers ten multiple-choice…

## 77. Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, language model, large language
- 作者：Shihao Xu, Mingcong Zuo, Xinying Zhang, Zhenlin Zhang, Jiani Cheng, Wenbo Wang, Weiling Chen, Yuqi Zhang, Yuting Yan, Jingwen Jin, Haiyang Geng, Dongjie Tao, Minghao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.28948) · [PDF](https://arxiv.org/pdf/2612.28948) · [HF](https://huggingface.co/papers/2612.28948)

Large language models (LLMs) are increasingly deployed for mental-health support. Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of care. We introduce Omni-PsyBench, a Chinese-language benchmark for evaluating both text and speech language models in simulated multi-session…

## 78. TETHER: Causal Plug-and-Play Refinement for Frozen Surgical Stereo Estimators

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation, spec
- 作者：Leonardo Pampaloni, Andreas Møgelmose
- 链接：[arXiv](https://arxiv.org/abs/2612.29012) · [PDF](https://arxiv.org/pdf/2612.29012) · [HF](https://huggingface.co/papers/2612.29012)

Most stereo estimators used in robot-assisted endoscopic surgery process each frame independently, and their predictions can fluctuate under specularities, weak texture, tissue deformation, tool occlusion, and camera motion. Existing video-stereo methods address this instability by coupling temporal reasoning to a specific estimator. We ask whether a single causal refiner can instead be trained once and transferred…

## 79. When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language
- 作者：Zhuotao Lian, Weiyu Wang, Toru Nakanishi, Teruaki Kitasuka, Chunhua Su
- 链接：[arXiv](https://arxiv.org/abs/2612.29021) · [PDF](https://arxiv.org/pdf/2612.29021) · [HF](https://huggingface.co/papers/2612.29021)

Large language models (LLMs) are increasingly deployed as automated evaluators in high-stakes applications such as candidate screening and content ranking, where assessment outcomes are expected to reflect semantic content alone. In this paper, we investigate whether LLM-based evaluators remain consistent when inputs convey identical meaning but differ in stylistic presentation. Using a controlled ranking task in…

## 80. MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec, retrieval
- 作者：Yukai Wu, Yunpeng Huan, Shuai Zheng, Hongguang Zhu, Zhenfeng Zhu, Chuangchuang Tan, Yao Zhao, Kunlun He
- 链接：[arXiv](https://arxiv.org/abs/2612.29028) · [PDF](https://arxiv.org/pdf/2612.29028) · [HF](https://huggingface.co/papers/2612.29028)

Long-term memory systems enable LLM agents to retain and reuse information across long-horizon interactions. Existing systems often achieve strong performance through scenario-specific prompt engineering and manually configured workflows, where memory operations are tailored to particular tasks. Although effective within their target settings, such designs require repeated policy engineering as memory…

## 81. daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark
- 作者：Yikun Wang, Zhen Huang, Xuefeng Li, Chenglin Li, Shijie Xia, Pengfei Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.29038) · [PDF](https://arxiv.org/pdf/2612.29038) · [HF](https://huggingface.co/papers/2612.29038)

Deep research agents are increasingly important for solving complex, information-intensive tasks that require sustained search and evidence integration, and training on synthetic trajectories has enabled open-source agents to achieve performance competitive with proprietary systems. We ask: Can a small set of high-quality trajectories elicit strong deep research capabilities data efficiently through supervised…

## 82. When One Sequence Stops: Stopping Semantics and Batched Expert Computation in Diffusion Language Model Serving

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, coding, spec
- 作者：Tugrahan Karakadioglu
- 链接：[arXiv](https://arxiv.org/abs/2612.29041) · [PDF](https://arxiv.org/pdf/2612.29041) · [HF](https://huggingface.co/papers/2612.29041)

In continuous batching, a server can change one request's answer simply by freezing another request that has finished. Such changes make evaluation runs hard to reproduce even when aggregate accuracy barely moves. In DiffusionGemma, freezing completed rows instead of continuing to update them changed the text of 16 out of 256 answers. Fixing the number of rows in each expert matrix multiplication eliminated the…

## 83. CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Pengyuan Wang, Xutong Mu, Xiao Li, Yuheng Xia, Yiding Zheng, Bo Xu, Xueli Geng, Ke Cheng, Yulong Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.29063) · [PDF](https://arxiv.org/pdf/2612.29063) · [HF](https://huggingface.co/papers/2612.29063)

Agents offer a new route to automating symmetric cryptanalysis, but evaluating their capabilities requires verifying final answers and checking whether analytical conclusions are supported by reliable evidence. Existing benchmarks lack systematic coverage of research-level tasks in symmetric cryptanalysis and struggle to verify whether modelling, solving and verification artifacts jointly support a conclusion. We…

## 84. Instruction Competition: Behavior-Guided Attention Signals for Hierarchy-Aware Prompt-Injection Detection

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Wenxuan Li, Shuo Zhang, Jialei Fan, Geng Hong, Mi Wen, Hui Xue, Mi Zhang, Min Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.29076) · [PDF](https://arxiv.org/pdf/2612.29076) · [HF](https://huggingface.co/papers/2612.29076)

Large language model assistants increasingly process system instructions alongside lower-trust requests and data. When instructions conflict, wording alone is unreliable: the same request can be authorized, quoted as data, or actively redirecting the task. The final response shows which behavior won but not whether the losing instruction was discarded. A small perturbation in decoding offered a clue: the response…

## 85. From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, memory, evaluation, language model, large language
- 作者：Hao Zhou, Yan Xin, Mandar Kulkarni, William Xia, Eyong Kim,  Jianzhong,  Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.29081) · [PDF](https://arxiv.org/pdf/2612.29081) · [HF](https://huggingface.co/papers/2612.29081)

Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can require additional training and interaction. A practical observation is that many real-world agents operate repeatedly within bounded workflow…

## 86. Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Mackenzie Jorgensen, Nneoma Ogbonna, Miri Zilka, Muffy Calder, Marion Oswald
- 链接：[arXiv](https://arxiv.org/abs/2612.29100) · [PDF](https://arxiv.org/pdf/2612.29100) · [HF](https://huggingface.co/papers/2612.29100)

Police forces within England and Wales are building and procuring language-based artificial intelligence (AI) systems at pace, aiming for productivity gains. Inaccurate outputs from these AI systems can have negative real-world effects, damaging the model of policing-by-consent. Current automatic speech recognition (ASR) and large language model (LLM) evaluations do not map well to the complex policing domain, with…

## 87. Quantifying Modality Contribution in Continuous User Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec, retrieval
- 作者：Yurii Laba, Kyrylo Yemets, Viktor Zozulia, Yana Kurliak, Mariya Hirna
- 链接：[arXiv](https://arxiv.org/abs/2612.29118) · [PDF](https://arxiv.org/pdf/2612.29118) · [HF](https://huggingface.co/papers/2612.29118)

Personalized desktop agents must transform continuous, multimodal traces of user activity into a memory that contains enough useful information for retrieval while remaining compact over time. However, it remains unclear which observation modalities capture the most useful user knowledge, how complementary those modalities are, and how repeated observations should be consolidated without losing meaningful updates or…

## 88. SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding
- 作者：Gwihwan Go, Yujue Wang, Chijin Zhou, Quan Zhang, Zhenpeng Chen, Yu Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.29124) · [PDF](https://arxiv.org/pdf/2612.29124) · [HF](https://huggingface.co/papers/2612.29124)

Coding agents spend substantial token budgets exploring repositories through text searches and code reads. These operations return line-based fragments, often prompting additional queries to identify complete definitions and follow relationships between symbols. Existing approaches reduce this overhead through context pruning or structured navigation, but may introduce additional dependencies, such as auxiliary…

## 89. CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding, spec
- 作者：Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji, Wenxi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.29125) · [PDF](https://arxiv.org/pdf/2612.29125) · [HF](https://huggingface.co/papers/2612.29125)

Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk in model training. We therefore seek to formally verify that agent-generated Rust CUDA kernels satisfy their specifications. Verus is a…

## 90. EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, evaluation, benchmark, spec
- 作者：Yifan Zhou, Wenhao Wang, Ruiwen Hu, Yaxin Du, Yijun Lu, Lifeng Fan, Siheng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.29131) · [PDF](https://arxiv.org/pdf/2612.29131) · [HF](https://huggingface.co/papers/2612.29131)

Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments. To address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free data synthesis framework that can dynamically adjust the synthetic distribution of training data based on the current capabilities and…

## 91. Iditarod: What Makes a Good Distributed Trace Representation?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec, retrieval
- 作者：Hugo Miccinilli, Ben Cohen, Ameet Talwalkar, Othmane Abou-Amal, David Asker, Wassila Ouerdane, Mikhail Khodak
- 链接：[arXiv](https://arxiv.org/abs/2612.29133) · [PDF](https://arxiv.org/pdf/2612.29133) · [HF](https://huggingface.co/papers/2612.29133)

Distributed traces (graph-based records of individual request executions) are critical for understanding and operating production software systems across industries, supporting security, performance optimization, and debugging. However, they have received comparatively little attention in machine learning, despite rapid progress in both AI-driven software engineering and graph representation learning. We address…

## 92. ClinTRACE: Benchmarking Clinical Reasoning as Evidence Accumulates

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec, planning
- 作者：Zhiwen You, Austin C. Rezigh, Zihui Yun, Alec B. Rezigh, Saman Nematollahi, Yue Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.29148) · [PDF](https://arxiv.org/pdf/2612.29148) · [HF](https://huggingface.co/papers/2612.29148)

AI-assisted clinical decision support requires large language models (LLMs) to reason and make decisions as evidence accumulates, rather than merely predict final diagnoses. However, existing benchmarks rarely provide expert reasoning traces aligned with the evidence available at each stage, making it difficult to assess how models reason and adapt to new information. To address this gap, we introduce ClinTRACE, a…

## 93. EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Hao Chen, Zhe Jiang, Jun Zhu, Feng Liu, Fenghua Ling, Peiqin Zhuang, Haobo Li, Xinyu Gu, Lei Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.29183) · [PDF](https://arxiv.org/pdf/2612.29183) · [HF](https://huggingface.co/papers/2612.29183)

Transforming heterogeneous Earth data into reliable scientific products requires complex, labor-intensive processing, limiting the pace and scale of research. Although large language model (LLM) agents have demonstrated success in automating a range of scientific tasks, their ability to produce research-quality Earth-science data remains insufficiently assessed. We introduce EarthDataBench, a benchmark of 40…

## 94. TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Jiawei Wang, Shenghao Wang, Zexin Huang, Peijie Ye, Chuanqi Wang, Qiwei Ma, Quanlin Chen, Zheqi Lv, Xueqi Li, Da Cao, Tat-Seng Chua
- 链接：[arXiv](https://arxiv.org/abs/2612.29210) · [PDF](https://arxiv.org/pdf/2612.29210) · [HF](https://huggingface.co/papers/2612.29210)

Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or hierarchical scores, or from a multimodal large language model's comparison of retrieved references. However, these methods decide from…

## 95. ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, spec
- 作者：Hao Shi, Yongxin Guo, Xingyuan Bu, Shilong Li, Hao Zhou, Kai Fan, Qiangpeng Yang, Shilei Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.29305) · [PDF](https://arxiv.org/pdf/2612.29305) · [HF](https://huggingface.co/papers/2612.29305)

In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos. We propose ReelBranch, a reinforcement learning framework that enables local credit assignment and policy updates before the corresponding videos are complete. At each training checkpoint, ReelBranch compares…

## 96. Negotiation-Based Attacks on Language Model Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, language model
- 作者：Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, Tom Goldstein, Eugene Bagdasarian, Adrià Gascón
- 链接：[arXiv](https://arxiv.org/abs/2612.29325) · [PDF](https://arxiv.org/pdf/2612.29325) · [HF](https://huggingface.co/papers/2612.29325)

LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sensitive requests: it must decide during the conversation what the task actually needs. This opens a new threat: a service agent that delivers…

## 97. EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, evaluation, language model, spec
- 作者：Fanzhe Yan, An Wang, Hankun Dai, Ming Hu, Jiaqi Yu, Xuanyu Zheng, Kaiyu Jiang, Bin Wen, Lin Wang, Chengru Song
- 链接：[arXiv](https://arxiv.org/abs/2612.29397) · [PDF](https://arxiv.org/pdf/2612.29397) · [HF](https://huggingface.co/papers/2612.29397)

Long-video reinforcement learning (RL) is essential for advancing the visual understanding capabilities of vision-language models in tasks such as movie comprehension and video question answering. However, group-based RL algorithms such as GRPO generate and optimize multiple trajectories sharing the same visual prompts, incurring substantial computational redundancy across execution stages. Existing systems lack a…

## 98. FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.29424) · [PDF](https://arxiv.org/pdf/2612.29424) · [HF](https://huggingface.co/papers/2612.29424)

Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies. We introduce FrontierCutBench, an end-to-end benchmark of 225 real-world tasks across 9 categories spanning everyday post-production on…

## 99. Rotation-Aware UAV Thermal Geo-localization with Uncertainty-Guided Heading Search

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jiuhong Xiao, Ning Zhang, Adrian Bojko, Giuseppe Loianno
- 链接：[arXiv](https://arxiv.org/abs/2612.23820) · [PDF](https://arxiv.org/pdf/2612.23820) · [HF](https://huggingface.co/papers/2612.23820)

Thermal geo-localization enables Unmanned Aerial Vehicles (UAVs) to navigate without a Global Navigation Satellite System (GNSS) during daytime and nighttime. Matching thermal images to a satellite crop requires heading pre-alignment and failure detection. We present RotSTHN, a rotation-aware deep homography estimator whose architecture tolerates heading errors on low-contrast, textureless terrain far beyond those…

## 100. DP-ZAO: Differentially Private Zeroth-Order Adaptive Optimization for Fine-Tuning LLMs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language
- 作者：Yujie Ying, Feiran You, Kang Wei, Yiyang Ni, Hongyang Du, Jun Li, Shi Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.28713) · [PDF](https://arxiv.org/pdf/2612.28713) · [HF](https://huggingface.co/papers/2612.28713)

Differentially private zeroth-order optimization (DPZO) has emerged as a promising approach to fine-tuning large language models (LLMs), which replaces the exact first-order gradients relying on back-propagation with its random zeroth-order approximations, thereby substantially reducing memory consumption. However, DPZO suffers from utility degradation due to the inaccurate gradients from ZO estimation and…

## 101. Street to Earth: Image Geo-localization with Earth Embedding Fields

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, retrieval
- 作者：Zichao Zeng, Junyuan Liu, Xinglei Wang, Yitai Cheng, Konstantin Klemmer, Tao Cheng, James Haworth, Jan Boehm
- 链接：[arXiv](https://arxiv.org/abs/2612.28734) · [PDF](https://arxiv.org/pdf/2612.28734) · [HF](https://huggingface.co/papers/2612.28734)

Image geo-localization is commonly formulated as retrieval against geo-referenced ground-level images, aerial imagery, or rendered maps. However, such reference galleries can be costly to collect, store, update, and scale to dense geographic coverage. Recent Earth observation foundation models offer a simpler reference source: broadly available satellite observations are transformed into location-indexed, compact,…

## 102. FastRebase: Online Low-Rank State Compression for Linear-Attention Decoding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, coding, retrieval
- 作者：Sangheon Lee, Hyuk-Jae Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.28739) · [PDF](https://arxiv.org/pdf/2612.28739) · [HF](https://huggingface.co/papers/2612.28739)

Linear attention replaces the growing key-value cache of Transformers with a fixed-size recurrent state, but repeatedly accessing this state can still incur substantial memory traffic during batched decoding. Low-rank approximation offers a natural way to reduce this cost. However, maintaining such representations online is challenging due to the cost of repeated singular value decompositions (SVDs). To address…

## 103. Brain-Guided Personalized Calibration for EEG-to-Image Retrieval Beyond Encoder Adaptation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, retrieval
- 作者：Kilichbek Haydarov, Xuhui Liu, Yuqian Fu, Yanchen Wang, Hernando Ombao, Ehsan Adeli, Mohamed Elhoseiny
- 链接：[arXiv](https://arxiv.org/abs/2612.28754) · [PDF](https://arxiv.org/pdf/2612.28754) · [HF](https://huggingface.co/papers/2612.28754)

EEG-to-image retrieval encoders generalise poorly to unseen subjects, which motivates calibrating the encoder to each new subject, the user, with labelled recordings or unlabelled test-time adaptation. We show that such calibration leaves a systematic retrieval bias, as the user's predictions remain concentrated on a small set of gallery images, known as hubs. These hubs are partly specific to the user and stable…

## 104. Pine Voice 1.0: Real-Time Reasoning for Complex Tasks

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark
- 作者：Hao Fu, Rui Jin, Arvin Xu, Noah Shi, Vincent Sun, Stanley Wei
- 链接：[arXiv](https://arxiv.org/abs/2612.28768) · [PDF](https://arxiv.org/pdf/2612.28768) · [HF](https://huggingface.co/papers/2612.28768)

Complex spoken tasks require agents to reason about goals, constraints, and actions while keeping the conversation moving. We present Pine Voice 1.0, a deployed voice agent powered by Pine Live-R1, a model that adaptively interleaves reasoning, spoken responses, tool calls, and speech control. By choosing the order and length of these chunks, the model reasons toward the next conversational decision without waiting…

## 105. Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language
- 作者：Qinglin Zeng, Jusheng Zhang, Luozhang Xu, Jiangqi Huang, Ningyuan Liu, Jin Jiang, Wenhao Wang, Keze Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.28783) · [PDF](https://arxiv.org/pdf/2612.28783) · [HF](https://huggingface.co/papers/2612.28783)

A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should…

## 106. KeySpec: Weight-Internalized Dual-Key Covert Channels in Open-Weight LLMs via Mid-Spectrum Coding and Attention Relay

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, coding, spec
- 作者：FeiYu Wu, Xu Zheng, YiMing Dai, Zhuocheng Wang, Hui Li
- 链接：[arXiv](https://arxiv.org/abs/2612.28786) · [PDF](https://arxiv.org/pdf/2612.28786) · [HF](https://huggingface.co/papers/2612.28786)

Multi-bit LLM watermarking and linguistic steganography rely on sampler hooks that vanish when open-weight checkpoints ship as plain parameters. Prior weight-internalized methods embed zero-bit fingerprints or per-token vocabulary buckets that fail blind gating, hurt reasoning, break under edits, and trigger neural classifiers. We present KeySpec, a dual-key covert channel compiled into plain FP16/BF16 weights with…

## 107. Beyond Fixed Rubrics: An LLM-Written Per-Problem Verifier for Math Diagrams

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Shahrzad Esmat, Sriram Chakaravarthy, Sanyukta Tuti, Aryan Mistry, Kiran Byadarhaly, Ali Jannesari, Harish Kashyap
- 链接：[arXiv](https://arxiv.org/abs/2612.28801) · [PDF](https://arxiv.org/pdf/2612.28801) · [HF](https://huggingface.co/papers/2612.28801)

Large language models (LLMs) are widely used in education, and they can now draw the diagrams for mathematics problems. However, the bottleneck is verifying, at scale, that each diagram is correct. Prior work such as DiagramIR uses a fixed rubric: it looks for the same properties, regardless of what the diagram shows or what the problem asks for. We instead let an LLM write the checks for each problem, in three…

## 108. Flow-Lag: Sensitivity-Aware Primal-Dual Optimization for Safe Flow Policies

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, spec
- 作者：Xuefeng Wang, Xinyi Tang, Lei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.28806) · [PDF](https://arxiv.org/pdf/2612.28806) · [HF](https://huggingface.co/papers/2612.28806)

Flow-based policies can represent expressive action distributions and have recently shown strong performance in reinforcement learning. However, enforcing safety constraints for flow-based policies remains challenging. Most flow-policy optimization methods optimize surrogate objectives defined over the internal flow process, such as flow-matching or path-space objectives, rather than the deployed endpoint policy…

## 109. Towards a Universal Optical Foundation Model for Earth Observation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, coding, spec
- 作者：Xuyang Li, Danfeng Hong, Chenyu Li, Jocelyn Chanussot
- 链接：[arXiv](https://arxiv.org/abs/2612.28858) · [PDF](https://arxiv.org/pdf/2612.28858) · [HF](https://huggingface.co/papers/2612.28858)

Optical remote sensing foundation models are expected to serve as reusable backbones across diverse sensors and spatial resolutions, yet most remain tied to a fixed channel layout and tokenization scale. Transferring them to heterogeneous optical imagery typically requires channel dropping, input-layer reinitialization, or separate model variants. To address this interface-level bottleneck, we propose…

## 110. TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Hengjie Zhu, Yongxin Wang, Dayan Wu, Jingxuan Yu, Sijia Yao, Siyuan Liu, Peng Fu, Zheng Lin, Weiping Wang, Ruqian Shi, Sicheng Zhou, Zhiyong Cao
- 链接：[arXiv](https://arxiv.org/abs/2612.28863) · [PDF](https://arxiv.org/pdf/2612.28863) · [HF](https://huggingface.co/papers/2612.28863)

Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEnv-Bench, a counterfactual benchmark of 93 scripting, systems, and data-engineering tasks paired across baseline and single-variable shifted…

## 111. AdMuse Video: A Video Agent for End-to-End Advertising Video Production

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Yuang Zhang, Haoran Wang, Junqi Cheng, Tianyi Wang, Rong Wang, Lingxiao Lu, Zeyu Chen, Jiaxi Gu, Qiyao Wang, Chunhao Tian, Hongyi Yang, Zixun Zhan, Yihang Li, Qinglin Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.28881) · [PDF](https://arxiv.org/pdf/2612.28881) · [HF](https://huggingface.co/papers/2612.28881)

We present AdMuse Video, an agentic system for automated advertising video production. Given multimodal information about the promoted product, the system aims to generate a comprehensive creative narrative and a set of marketing assets, then compose them into an engaging advertising video. While existing video agents primarily focus on general-purpose video creation, we propose to learn from the collection of…

## 112. UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark
- 作者：Nicholas Waltz, Robbie Coomber, Marcus Hof, Alex Lebedev
- 链接：[arXiv](https://arxiv.org/abs/2612.28897) · [PDF](https://arxiv.org/pdf/2612.28897) · [HF](https://huggingface.co/papers/2612.28897)

Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content is sparse against flat backgrounds and visual changes are aperiodic and driven by actions. This limits their downstream use in multimodal LLMs that have to reason over long web recordings to understand…

## 113. How Flexible Is Mixture-of-Experts Routing? Feasibility, Complexity, and Empirical Limits

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, spec
- 作者：Imad Buljic
- 链接：[arXiv](https://arxiv.org/abs/2612.28906) · [PDF](https://arxiv.org/pdf/2612.28906) · [HF](https://huggingface.co/papers/2612.28906)

How much freedom do we have to change expert routing without significantly changing the model's output, and can we use that freedom to improve load balancing? We study this question for mixture-of-experts (MoE) models, where each token is sent to a few experts and the slowest GPU sets each layer's latency. Replication or alternate routing can reduce overload only if outputs stay close to nominal. For factorized…

## 114. EnergyGradMem: Learning an Energy Function for Test-Time Memory Writing

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, retrieval
- 作者：Matvey Kairov, Ivan Rodkin, Mikhail Burtsev, Yuri Kuratov
- 链接：[arXiv](https://arxiv.org/abs/2612.28909) · [PDF](https://arxiv.org/pdf/2612.28909) · [HF](https://huggingface.co/papers/2612.28909)

Compressing context into a compact memory state lets a language model answer future queries without retaining or reprocessing the original context. GradMem constructs such memories by test-time optimization of a fixed context-reconstruction objective chosen a priori. We introduce EnergyGradMem, which instead learns a query-independent energy function from downstream supervision. Given a new context, it minimizes…

## 115. Phy-Judger: Learned Physics Rewards for Joint Prompt and Video RL

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, evaluation, spec
- 作者：Hui Li, Jun Dan, Chaojie Mao, Yiyi Liao, Yu Liu, Siyu Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.28916) · [PDF](https://arxiv.org/pdf/2612.28916) · [HF](https://huggingface.co/papers/2612.28916)

While modern video generators synthesize visually compelling clips, they frequently violate basic physical laws. Many reinforcement learning (RL) methods for video generation rely on hand-crafted verifiers that use object tracks, 3D estimates, or simulation states to check individual physical properties. These measurements can be unreliable in open-world scenes, and violations outside each verifier's scope go…

## 116. Accuracy within a Millisecond: Hybrid Memory-Based and Neural Next-Token Prediction on One CPU Core

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model
- 作者：Antal van den Bosch
- 链接：[arXiv](https://arxiv.org/abs/2612.28930) · [PDF](https://arxiv.org/pdf/2612.28930) · [HF](https://huggingface.co/papers/2612.28930)

We ask how accurate a next-token predictor can be when it may spend at most one millisecond per token on a single CPU core. Our answer is a hybrid of two memories and a very small neural network. The first memory is a decision tree over the four preceding tokens. The second is a nearest-neighbour search over 83.7 million hidden states of a frozen 14-million-parameter transformer, each stored with the token that…

## 117. LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark
- 作者：Meihao Fan, Yuanlong Larry Di, Hongyang Cheng, Sicheng Hu, Weimin Ouyang, YuTong Chen, Hao Jiang, Gyeryung Oh, Yijie Xu, Peterson Co, Shaolei Zhang, Yuan Zhang, Shiji Zhou, Fangyuan Zhao, Rui Ma, Ju Fan, Zhongxia Zhao, Huajie Tan, Shanghang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.28941) · [PDF](https://arxiv.org/pdf/2612.28941) · [HF](https://huggingface.co/papers/2612.28941)

Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution. We study interaction-induced state memory: retaining the latest valid object states and recovering them upon subsequent revelation. Extended histories, multiple memory targets, distracting events, similar objects, and repeated state updates challenge this capability. Existing benchmarks primarily…

## 118. Gettier strikes again: A benchmark for event-centric multi-video claim verification

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Tyler Skow, Alexander Martin, Andrew Yates, Rama Chellappa, William Walden, Reno Kriz
- 链接：[arXiv](https://arxiv.org/abs/2612.28950) · [PDF](https://arxiv.org/pdf/2612.28950) · [HF](https://huggingface.co/papers/2612.28950)

Video evidence can appear to support a claim about an event while failing to establish crucial facts. Verifying real-world event claims is especially challenging: Systems must reason over incomplete and overlapping multi-modal evidence that spans different locations and times, and establishing a claim may require contextual knowledge beyond what the videos provide or what is available in trusted sources. We…

## 119. Near-optimal PAC Learning for Low-rank MDPs

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, evaluation, planning
- 作者：Ruiquan Huang, Jiawen Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.28975) · [PDF](https://arxiv.org/pdf/2612.28975) · [HF](https://huggingface.co/papers/2612.28975)

Low-rank Markov decision processes (MDPs) provide a general framework for reinforcement learning in large or continuous state spaces with unknown representations. However, whether near-optimal sample complexity can be achieved using only a maximum-likelihood estimation (MLE) oracle and polynomial additional computation remains unclear. In this work, we resolve this question for probably approximately correct (PAC)…

## 120. Modelling Templates: an open, object-oriented modelling language for engineers and agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, coding
- 作者：Mehdi Tarkian
- 链接：[arXiv](https://arxiv.org/abs/2612.29043) · [PDF](https://arxiv.org/pdf/2612.29043) · [HF](https://huggingface.co/papers/2612.29043)

Product development rests on model descriptions owned by proprietary files and reachable only through vendor interfaces. Knowledge-based engineering, design optimisation and product lifecycle management have built considerable automation on these descriptions, but every integration remains an adapter to a model it cannot fully read. Agent harnesses, in which language models carry out engineering tasks through tools,…
