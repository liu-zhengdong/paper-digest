# 每日 AI 论文

生成时间：2026-12-24 06:04 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. WorkX: A Privacy-first and Cost-efficient AI Assistant

- 分数：36.0  ·  HF 赞：97  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, coding, spec
- 作者：DreamX Team, Yong Wang, Xiangxiang Chu, Ziyu Ma, Bin He, Xuecai Hu, Renda Li, Yiming Hu, Hailang Huang, Fei Wei, Guangchao Guo, Zhihao Chen, Yongjia Yu, Tongwen Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.36899) · [PDF](https://arxiv.org/pdf/2612.36899) · [HF](https://huggingface.co/papers/2612.36899)

As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models. We present WorkX, a desktop agent that integrates on-device…

## 2. MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

- 分数：36.0  ·  HF 赞：87  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, benchmark, planning
- 作者：Chang Nie, Xiaoyu Liu, Yuhao Ji, Shaoqi Dong, Yuxuan Du, Chaoyou Fu
- 链接：[arXiv](https://arxiv.org/abs/2612.35593) · [PDF](https://arxiv.org/pdf/2612.35593) · [HF](https://huggingface.co/papers/2612.35593)

Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed primarily for spoken dialogue and fall short on desktop tasks. This paper presents MiniSkydive, a training-free…

## 3. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots

- 分数：36.0  ·  HF 赞：78  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, benchmark, coding, spec
- 作者：Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.35514) · [PDF](https://arxiv.org/pdf/2612.35514) · [HF](https://huggingface.co/papers/2612.35514)

We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified…

## 4. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles

- 分数：36.0  ·  HF 赞：56  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, spec
- 作者：Wei Wang, Xinchen Yu, Junchen Zhu, Chunze Lin, Qing Luan, Li Yi
- 链接：[arXiv](https://arxiv.org/abs/2612.30173) · [PDF](https://arxiv.org/pdf/2612.30173) · [HF](https://huggingface.co/papers/2612.30173)

Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and…

## 5. Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents

- 分数：36.0  ·  HF 赞：53  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, evaluation, benchmark
- 作者：Heng You, Jinyi Liu, Haoran Li, Yuanliang Zhu, Hao Wei, Xiaoyong Chen, Qiyu Wu, Dong Li, Yan Zheng, Jianye Hao
- 链接：[arXiv](https://arxiv.org/abs/2612.37536) · [PDF](https://arxiv.org/pdf/2612.37536) · [HF](https://huggingface.co/papers/2612.37536)

Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the…

## 6. Looping Can Improve LLM Self-Assessment

- 分数：34.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Shiyu Ni, Minghao Tang, Sunhao Dai, Jiafeng Guo, Keping Bi
- 链接：[arXiv](https://arxiv.org/abs/2612.36998) · [PDF](https://arxiv.org/pdf/2612.36998) · [HF](https://huggingface.co/papers/2612.36998)

Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects…

## 7. BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout

- 分数：34.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Xintian Li, Zhishuai Zhang, Lu Jie
- 链接：[arXiv](https://arxiv.org/abs/2612.35410) · [PDF](https://arxiv.org/pdf/2612.35410) · [HF](https://huggingface.co/papers/2612.35410)

Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effects. Existing benchmarks miss this gap: they lack open same-verifier human references and grade visible specs, area, or geometric heuristics…

## 8. Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

- 分数：33.5  ·  HF 赞：39  ·  来源：huggingface
- 兴趣命中：memory, reasoning, benchmark
- 作者：Chongjun Tu, Wei Cheng, Peng Ye, Yicheng Rong, Gang Yu, Difan Zou, Tao Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.37744) · [PDF](https://arxiv.org/pdf/2612.37744) · [HF](https://huggingface.co/papers/2612.37744)

Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We…

## 9. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation

- 分数：30.5  ·  HF 赞：29  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark
- 作者：Wangyu Feng, Ziyu Chen, Zheyuan Yang, Caiyu Qu, Justice Ou, Arman Cohan, Yilun Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.37602) · [PDF](https://arxiv.org/pdf/2612.37602) · [HF](https://huggingface.co/papers/2612.37602)

We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces…

## 10. Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence

- 分数：30.5  ·  HF 赞：29  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark
- 作者：Venus Team, Weizhi Chen, Sunhao Dai, Yong Deng, Jigang Ding, Changlong Gao, Xuanang Gao, Zhangxuan Gu, Yuan Guo, Weitong Huang, Jianrong Jiang, Runze Li, Changle Qu, Shuheng Shen, Xinyan Shi, Minghao Tang, Qiao Tong, Guoqing Wang, Wei Wang, Xiaofeng Wu, Hexiong Yang, Changshuo Zhang, Yunzhu Zhang, Beitong Zhou, Jing Zhou, Shiwen Cui, Xinhao Deng, Xiaohu Du, Yanrui Du, Yue Fang, Zichun Guo, Chunya Liu, Yuxuan Liu, Jianan Ma, Hongliang Mao, Yuqi Qing, Shuo Shao, Wujun Shi, Yuhao Sun, Qiwen Wang, Ming Wen, Jialin Wu, Zhuoer Xu, Zihan Yan, Kun Yang, Sibo Yi, Shenglin Yin, Yitong Zhang, Zhe Zhao, Jinzhen Lin, Nanjun Yu, Wenliang Zeng, Lianrun Zhang, Changhua Meng, Weiqiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.39625) · [PDF](https://arxiv.org/pdf/2612.39625) · [HF](https://huggingface.co/papers/2612.39625)

As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and…

## 11. LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation

- 分数：29.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, spec
- 作者：Shuqi Lu, Hongwang Xiao, Hui Wang, Haotian Liu, Angxiao Yue, Chaofan Li, Si Cheng, Rong Liu, Minghui Jiang, Hongteng Xu, Qiwei Ye, Zheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.34691) · [PDF](https://arxiv.org/pdf/2612.34691) · [HF](https://huggingface.co/papers/2612.34691)

Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics.   We introduce LiveGeneBench, a…

## 12. ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies

- 分数：25.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, planning
- 作者：Yuanhong Zheng, Boyang Xia, Rui Wang, Ruichuan An, Jungang Li, Shujie Li, Yifan Zhang, Siyi Qian, Yuanxing Zhang, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.10888) · [PDF](https://arxiv.org/pdf/2612.10888) · [HF](https://huggingface.co/papers/2612.10888)

While modern video editors reliably handle conventional spatial and appearance edits, even frontier closed-source systems struggle on harder tasks requiring temporal choreography, causal reasoning, or reference-guided structural transfer. End-to-end editors entangle spatio-temporal planning with pixel synthesis, making it difficult to coordinate multi-step motion, physical interactions, and 3D structural changes…

## 13. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

- 分数：24.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model
- 作者：Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan
- 链接：[arXiv](https://arxiv.org/abs/2612.31345) · [PDF](https://arxiv.org/pdf/2612.31345) · [HF](https://huggingface.co/papers/2612.31345)

While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and…

## 14. Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Linhao Zhong, Huanyi Zheng, Liyang Li, Xuehao Wang, Duochao Shi, Haokai Zhang, Jiuhe Shu, Xiaoman Li, Hao Chen, Jingdong Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.36522) · [PDF](https://arxiv.org/pdf/2612.36522) · [HF](https://huggingface.co/papers/2612.36522)

On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industrial practice. Most OPD studies consider only single-teacher settings, and even the few MOPD studies use differing teachers, data mixtures,…

## 15. Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation

- 分数：23.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Yifan Yang, Yanlin Jin, Bowen Yang, Yunliang Wang, Zishuo Li, Zhaowen Zhou, Changtao Miao, Zhao Zhang, Qun Zhang, Yingtian Xu, Bo Zhang, Zhe Li, Kai Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.37032) · [PDF](https://arxiv.org/pdf/2612.37032) · [HF](https://huggingface.co/papers/2612.37032)

Human egocentric video captures dexterous manipulation at scale. Robots learning from it need supervision for hand-object approach, contact onset, and changes in tactile response during contact. Touch-AoE unifies this supervision using measured geometry and touch. We define the Ego Hand Interface (EHI) to represent hand pose, a surface interaction field (SIF), contact, and relative tactile response on a shared hand…

## 16. Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?

- 分数：23.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Haizhou Shi, Srijan Bansal, Zeyu Liu, Shrey Pandit, Yiran Zhao, Yang Li, Jiayu Wang, Shafiq Joty, Semih Yavuz
- 链接：[arXiv](https://arxiv.org/abs/2612.31265) · [PDF](https://arxiv.org/pdf/2612.31265) · [HF](https://huggingface.co/papers/2612.31265)

Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration. Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration. We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight…

## 17. Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?

- 分数：23.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：agent, benchmark, planning
- 作者：Douyu Wu, Yinghua Hong, Gengxiong Zhuang, Zhixu Yue, Zhiyuan Zhu, Hong-Wei Ding, Ji Wu, Xirui Li, Shu Han, Fengyuan Yang, Jinli Liao, Luying Huang, Qingqiu Huang, Tong Wu, Gui-Song Xia, Xiaoqing Ye
- 链接：[arXiv](https://arxiv.org/abs/2612.37522) · [PDF](https://arxiv.org/pdf/2612.37522) · [HF](https://huggingface.co/papers/2612.37522)

We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Prior surveys largely study mobile manipulation by embodiment,…

## 18. Scene-to-Scene Translation in 3D with Video Generative Priors

- 分数：22.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Yuheng Liu, Xinke Li, Lingxiao Li, Ning Yu, Xiaohui Xie, Paul Debevec, Roshni Cooper, Yiwei Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.36757) · [PDF](https://arxiv.org/pdf/2612.36757) · [HF](https://huggingface.co/papers/2612.36757)

Scene-to-scene translation seeks to alter a 3D scene's appearance consistently across viewpoints, yet collecting paired multi-view editing data at scale remains a bottleneck. We present S2S3D, a unified framework that pairs an image editor for editing sparse anchor views with a shared video generative prior for multi-view propagation. Our key insight is that fitting edited anchors to a decolorized Gaussian scene…

## 19. RwR: Reconstructing High-Resolution Features without Reconstruction Loss

- 分数：21.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：-
- 作者：MinKyu Lee, Eunseo Koh, Kangmin Seo, Hyun-Cheol Kim, Hyon-Gon Choo, Jae-Pil Heo
- 链接：[arXiv](https://arxiv.org/abs/2612.36271) · [PDF](https://arxiv.org/pdf/2612.36271) · [HF](https://huggingface.co/papers/2612.36271)

Universal feature upsamplers recover high-resolution (HR) features from arbitrary vision foundation models (VFMs), which is done by aggregating low-resolution (LR) features with a predicted kernel. Here, the kernel alone determines how LR features are aggregated, making it a key component in universal feature upsampling. However, existing methods supervise the kernel only by proxy through an output-level…

## 20. Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Jonathan Kuzmanko
- 链接：[arXiv](https://arxiv.org/abs/2612.36623) · [PDF](https://arxiv.org/pdf/2612.36623) · [HF](https://huggingface.co/papers/2612.36623)

Can better prompts compensate for missing information when managers consult large language models (LLMs) on decisions? Prompting advice has shifted toward context engineering, yet the relative weight of situational information, prompting techniques and model choice remains unclear for decisions without a single objectively correct answer. In a fully crossed experiment, three frontier LLMs (April 2026 versions)…

## 21. One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates

- 分数：21.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Mengqi He, Xin Shen, Xinyu Tian, Shu Zou, Jinhong Ni, Linwei Zhang, Zhaoyuan Yang, Xuesong Li, Jing Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.30987) · [PDF](https://arxiv.org/pdf/2612.30987) · [HF](https://huggingface.co/papers/2612.30987)

Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter…

## 22. Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Chenxu Zhang, Jianchao Tan, Jiayu Qin, Pingwei Sun, Zixu Jiang, Yuxuan Sun, Haolin Chu, Jiacheng Li, Qunchao Lin, Tao Zhang, Shipeng Bai, Chao Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.33075) · [PDF](https://arxiv.org/pdf/2612.33075) · [HF](https://huggingface.co/papers/2612.33075)

Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searches -- and help construct stronger successor optimizers. We introduce RSI-Kernel, a two-loop AI accelerator kernel optimization framework…

## 23. Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling

- 分数：21.0  ·  HF 赞：6  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reinforcement learning, benchmark
- 作者：Shuyao Xu, Xinyu Zhu, Wei-Lin Chen, Zhepei Wei, Rongcan Pei, Kunjun Li, Tongyan Hu, Bryan Hooi, Yu Meng
- 链接：[arXiv](https://arxiv.org/abs/2612.38896) · [PDF](https://arxiv.org/pdf/2612.38896) · [HF](https://huggingface.co/papers/2612.38896)

Language agents are increasingly deployed in complex environments, and every deployment leaves behind trajectories. Rebuilding the environment for post-training, as reinforcement learning requires, is often impractical: it may be proprietary, involve real users, or be too expensive to run again. Environment-free learning, which improves an agent from these trajectories alone, is therefore an important problem. A…

## 24. SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation

- 分数：20.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning, evaluation, benchmark, language model, large language, spec
- 作者：Sicheng Yang, Hongqiu Wang, Haipeng Zhou, Fei Song, Jiashu Xu, Rui Tang, Long Bai, Guang Yang, Nassir Navab, Yike Guo, Lei Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.39464) · [PDF](https://arxiv.org/pdf/2612.39464) · [HF](https://huggingface.co/papers/2612.39464)

Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model…

## 25. Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark
- 作者：Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin, Hong Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.16076) · [PDF](https://arxiv.org/pdf/2612.16076) · [HF](https://huggingface.co/papers/2612.16076)

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that…

## 26. med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Huihui Xu, Lei Chen, Pengcheng Chen, Yirong Chen, Zhongxing Chen, Ziyang Chen, Ye Du, Qi Duan, Huachen Gao, Shujian Gao, Yun Gu, Xiaolong Hu, Jinhai Huang, Changkai Ji, Yuanfeng Ji, Mingyang Jiang, Jialu Li, Kexin Li, Tianbin Li, Wei Li, Xiaomeng Li, Buwen Liang, Cheng Liang, Wenjian Lin, Xinyao Liu, Sisuo Lyv, Chenglong Ma, Yuanpeng Nie, Rui Ning, Yifan Qi, Xiaoxiao Qin, Zhiwei Shang, Jie Shi, Shanshan Song, Bowen Tan, Cheng Tang, Wenhao Tang, Hongqiu Wang, Shujun Wang, Siqi Wang, Zheng Wang, Jinxuan Xiahou, Xiaobin Xu, Jiangtao Yan, Qiujuan Yan, Mei Yang, Guoli Zhao, Ziyan Huang, Junjun He, Yizhou Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.35112) · [PDF](https://arxiv.org/pdf/2612.35112) · [HF](https://huggingface.co/papers/2612.35112)

Tackling a clinical task often requires a medical agent to consult reference sources and to judge whether their recommendations apply to the patient at hand. The sources, the tools that reach them and the clinical skills that guide their use form the agent's action infrastructure. However, building and maintaining such infrastructure by hand becomes impractical as an agent covers more specialties and tasks. To…

## 27. States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

- 分数：19.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：-
- 作者：Tianxing Wu, Yuanzheng Ci, Kaixin Ding, Xin Tao, Pengfei Wan, Ziwei Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.35523) · [PDF](https://arxiv.org/pdf/2612.35523) · [HF](https://huggingface.co/papers/2612.35523)

Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that…

## 28. Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：evaluation, language model, large language
- 作者：Lixin Wu, Yunfei Liu, Qiao Cheng, Yitao Duan
- 链接：[arXiv](https://arxiv.org/abs/2612.36232) · [PDF](https://arxiv.org/pdf/2612.36232) · [HF](https://huggingface.co/papers/2612.36232)

Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam…

## 29. PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, tool-use, evaluation, benchmark
- 作者：Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng, Yongchao Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.33171) · [PDF](https://arxiv.org/pdf/2612.33171) · [HF](https://huggingface.co/papers/2612.33171)

AI agents are increasingly used to post-train models, yet existing benchmarks optimize one benchmark per run, measure compute in wall-clock time, and detect contamination only after training. We introduce PostTrainBench-Pro, which evaluates whether agents can improve a model's capabilities in a domain under controlled compute. PostTrainBench-Pro covers three domains, Math, Code, and Tool-use, each evaluated on a…

## 30. RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec, retrieval
- 作者：Seonho An, Min-Soo Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.34253) · [PDF](https://arxiv.org/pdf/2612.34253) · [HF](https://huggingface.co/papers/2612.34253)

Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly…

## 31. VOVR: Effective Vision-Only Video Restoration

- 分数：18.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yujing Sun, Rongyuan Wu, Lingchen Sun, Shuaizheng Liu, Zhengqiang Zhang, Lei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.37737) · [PDF](https://arxiv.org/pdf/2612.37737) · [HF](https://huggingface.co/papers/2612.37737)

Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of the T2I or T2V…

## 32. Contrastive Self-Distillation from User Feedback

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Changyue Wang, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, Min Zhang, Yiqun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.35151) · [PDF](https://arxiv.org/pdf/2612.35151) · [HF](https://huggingface.co/papers/2612.35151)

Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model…

## 33. OmniSyntax: Code as a Unified Multimodal Representation for Agents

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding, spec
- 作者：Yuanhao Ban, Hengguang Zhou, Jiaqi Feng, Xiaohuan Pei, Justin Cui, Cho-Jui Hsieh
- 链接：[arXiv](https://arxiv.org/abs/2612.15424) · [PDF](https://arxiv.org/pdf/2612.15424) · [HF](https://huggingface.co/papers/2612.15424)

Multimodal models typically require a dedicated encoder and alignment training for each new modality. We introduce OmniSyntax, a training-free framework that represents images, video, audio, 3D scans, and robot scenes as executable programs. A coding agent, the reconstructor, writes and revises each program to reconstruct its input, and we verify the reconstruction by running the program without access to the…

## 34. Understanding Active Perception in MLLM-Based Robot Policies

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, planning
- 作者：Sohyun An, Tong Xie, Cho-Jui Hsieh
- 链接：[arXiv](https://arxiv.org/abs/2612.20083) · [PDF](https://arxiv.org/pdf/2612.20083) · [HF](https://huggingface.co/papers/2612.20083)

General-purpose multimodal large language models (MLLMs) have emerged as promising robot policies, yet their ability to perform reliable robotic manipulation remains limited. Despite evolving visual information needs during manipulation, existing MLLM-based robot policies predominantly rely on predefined viewpoints. In this work, we explore active perception as part of the MLLM's decision-making process, allowing…

## 35. ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang
- 链接：[arXiv](https://arxiv.org/abs/2612.38455) · [PDF](https://arxiv.org/pdf/2612.38455) · [HF](https://huggingface.co/papers/2612.38455)

Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel primitives that amplify minor cross-view depth errors into double surfaces, floaters, and out-of-memory failures, whereas dense self-attention in…

## 36. Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, reinforcement learning, benchmark, spec, retrieval
- 作者：Yifan Song, Zhicheng Yang, Yihong Luo, Jing Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.34425) · [PDF](https://arxiv.org/pdf/2612.34425) · [HF](https://huggingface.co/papers/2612.34425)

Memory-based search agents compress interaction histories into compact memories, limiting context growth during multi-turn search. However, useful evidence can be omitted or distorted during memory updates, so successful retrieval alone does not ensure that later turns can use it. Outcome-level supervision does not explicitly distinguish the contributions of individual search-memory conversations to the retained…

## 37. VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, language model, large language, coding, spec
- 作者：Lai Wei, Yatai Li, Junhao Zhou, Xing Wang, Jin Wang, Xiaoyu Chen, Xuerui Qiu, Xiangyu Zou, Jun Lan, Huijia Zhu, Weiqiang Wang, Yue Wang, Linghe Kong, Weiran Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.34255) · [PDF](https://arxiv.org/pdf/2612.34255) · [HF](https://huggingface.co/papers/2612.34255)

Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source or correct in isolation. In contrast, programs offer an explicit, compositional alternative. Building on this explicit representation,…

## 38. RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark
- 作者：Xingwu Zhang, Jingyi Zhang, Yuxi Wei, Fan Feng, Duanyang Du, Changxu Wei, Zhiyu Zheng, Dongzhou Cheng, Xiaojuan Qi, Jiangning Zhang, Jiaxing Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.37516) · [PDF](https://arxiv.org/pdf/2612.37516) · [HF](https://huggingface.co/papers/2612.37516)

Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a…

## 39. Exploiting Complementary Item Information for Generative Recommendation

- 分数：17.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Zhongjin Zhang, Cong Fu, Jiazhi Xia
- 链接：[arXiv](https://arxiv.org/abs/2612.35385) · [PDF](https://arxiv.org/pdf/2612.35385) · [HF](https://huggingface.co/papers/2612.35385)

Semantic IDs (SIDs) compress continuous item representations into discrete codes for generative recommendation. However, relying solely on a single SID limits the information available for prediction in two respects: a single SID space struggles to capture diverse item relationships, and quantization obscures fine-grained item information. To address these limitations, we introduce multiple independently constructed…

## 40. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, memory, coding
- 作者：Guangyang Wu, Zhibin Qin, Wenting Luan, Xiufeng Song, Wenzhen Li, Xinchao Wang, Yongbin Zheng, Xiaohong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.38306) · [PDF](https://arxiv.org/pdf/2612.38306) · [HF](https://huggingface.co/papers/2612.38306)

Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it ships. A robot's world offers neither and has no undo, so robot-use agents learn by trial and error on the robot and largely relearn in every…

## 41. Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language, coding, spec, retrieval
- 作者：Jiacheng Sang, Shicheng Liu, Marquita Ellis, Monica S. Lam
- 链接：[arXiv](https://arxiv.org/abs/2612.33016) · [PDF](https://arxiv.org/pdf/2612.33016) · [HF](https://huggingface.co/papers/2612.33016)

Recent advances in large language models (LLMs) have enabled both general-purpose coding agents and highly specialized, purpose-built agents to tackle complex real-world tasks. This raises a key question: Are coding agents now advanced enough to render bespoke engineering obsolete, or do specialized agents still offer essential advantages? To address this, we introduce an AI-assisted procedure that systematically…

## 42. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, spec, planning
- 作者：Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos
- 链接：[arXiv](https://arxiv.org/abs/2612.37736) · [PDF](https://arxiv.org/pdf/2612.37736) · [HF](https://huggingface.co/papers/2612.37736)

Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial…

## 43. When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, spec
- 作者：Baiyang Dai, Yuanda Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.35476) · [PDF](https://arxiv.org/pdf/2612.35476) · [HF](https://huggingface.co/papers/2612.35476)

Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle…

## 44. MedTrace: Step-Verifiable Data and Reinforcement Learning for Medical Image Reasoning

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, spec
- 作者：Yifan Lu, Haolin Yang, Ziyun Zou, Adinath Madhavrao Dukre, Yulong Li, Xiwei Liu, Jianxu Chen, Abhijit Das, Youssef Mohamed, Huifa Li, Imran Razzak
- 链接：[arXiv](https://arxiv.org/abs/2612.36561) · [PDF](https://arxiv.org/pdf/2612.36561) · [HF](https://huggingface.co/papers/2612.36561)

Reinforcement learning with verifiable rewards (RLVR) has advanced medical vision-language models (Med-VLMs), yet outcome-only supervision leaves intermediate visual reasoning unverified. Reliable diagnosis demands a rigorous clinical trajectory before reaching a conclusion; collapsing this multi-step process into a single scalar reward allows correct answers to mask severe visual hallucinations while leaving errors…

## 45. VAgentX: Unifying Video Agent Capabilities and Evaluation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec, planning
- 作者：Yuxi Chen, Yingrui Wang, Yan Zhang, Yuecong Xu, Yeying Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.37373) · [PDF](https://arxiv.org/pdf/2612.37373) · [HF](https://huggingface.co/papers/2612.37373)

Specialized video agents tell multi-shot stories through structured production workflows, and general-purpose agent harnesses can now load such workflows as reusable skills. Benchmarks that score only the final video cannot tell whether these mechanisms survive the transfer, or what an agent does once generation goes wrong. We introduce VAgentX, a process-aware benchmark for video-generation agents built on 150…

## 46. SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Taekhyun Park, Minseop Kim, Sunghyun Sim, Hyerim Bae
- 链接：[arXiv](https://arxiv.org/abs/2612.38982) · [PDF](https://arxiv.org/pdf/2612.38982) · [HF](https://huggingface.co/papers/2612.38982)

Visual world models still believe in Platonic Forms. A latent state is treated as an Idea, an essence of its own (svabhāva), prior to and apart from the actions it serves. Yet we uncover a Rank--Control Paradox, where states with higher effective rank or linear probe $R^2$ can yield worse control, because control depends on how a state relates to action. The paradox points to Nāgārjuna, for whom nothing has an…

## 47. Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, language model, spec
- 作者：Yubo Li, Ramayya Krishnan, Rema Padman
- 链接：[arXiv](https://arxiv.org/abs/2612.28209) · [PDF](https://arxiv.org/pdf/2612.28209) · [HF](https://huggingface.co/papers/2612.28209)

Language models can know a rule and how to use it, yet struggle to tell when it applies. We test this aspect of conditional knowledge across seven families of reasoning tasks. We pair problems where a familiar rule helps with similar ones where it leads to an error. Models judge whether to use the rule in one prompt and solve the problem in another. In six model-task pairs, models repeatedly misapplied a rule…

## 48. When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Tenghan Zhong
- 链接：[arXiv](https://arxiv.org/abs/2612.30107) · [PDF](https://arxiv.org/pdf/2612.30107) · [HF](https://huggingface.co/papers/2612.30107)

Selecting among models with similar performance can require many evaluations, especially when rare large losses affect their ranking. We study how evaluating models on common inputs changes the optimal rate of selection by Expected Shortfall (ES), the average loss over a fixed upper-tail fraction, and what remains achievable from independent evaluations. For K candidates and one reference, we characterize model…

## 49. Break the Brake, Not the Wheel: Untargeted Jailbreak via Entropy Maximization

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, coding
- 作者：Mengqi He, Xinyu Tian, Xin Shen, Shu Zou, Jinhong Ni, Zhaoyuan Yang, Weikang Li, Xuesong Li, Jing Zhang
- 链接：[arXiv](https://arxiv.org/abs/2605.10764) · [PDF](https://arxiv.org/pdf/2605.10764) · [HF](https://huggingface.co/papers/2605.10764)

Recent studies show that gradient-based universal image jailbreaks on vision-language models (VLMs) exhibit little or no cross-model transferability, casting doubt on the feasibility of transferable multimodal jailbreaks. We revisit this conclusion under an untargeted response-form threat model: the harmful textual instruction is kept unchanged, while no fixed prefix or response pattern is enforced. Our preliminary…

## 50. MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, memory, spec, planning, retrieval
- 作者：Dongxu Yang, Yuyu Luo, Youmin Chen, Ying Zhao, Xiaojian Liao
- 链接：[arXiv](https://arxiv.org/abs/2612.37124) · [PDF](https://arxiv.org/pdf/2612.37124) · [HF](https://huggingface.co/papers/2612.37124)

Agentic retrieval-augmented generation (RAG) often assigns retrieval, reranking, and search planning to separate models. We ask how far these stages can specialize through their inputs and computational depth while sharing one set of weights. In multi-hop search, the agent's current query often names the entity that connects a passage to the original question. On identical candidate sets from later hops in MuSiQue,…

## 51. The Geometry of Action-Induced Change in World Models

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark, planning
- 作者：Yupu Yao, Lu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.39633) · [PDF](https://arxiv.org/pdf/2612.39633) · [HF](https://huggingface.co/papers/2612.39633)

World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show that these two requirements need not share the same dimensionality. Counterfactual simulator probes across four visual control benchmarks reveal that immediate action-induced latent responses are locally low-dimensional…

## 52. ALBUM: Asset Localization By Unified Matching

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：spec, retrieval
- 作者：Huachen Gao, Xin Zhang, Youjia Zhang, Sibo Wu, Wending Zhou, Binbin Liu, Anpei Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39740) · [PDF](https://arxiv.org/pdf/2612.39740) · [HF](https://huggingface.co/papers/2612.39740)

We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial…

## 53. Mira-Action: Canonical Visual Action Maps for Robotic World Models

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：coding, spec
- 作者：Zeyuan He, Tianjia Liu, Yang-Tian Sun, Zehuan Huang, Rui Wang, Yan-Pei Cao, Li Jiang, Xiaojuan Qi
- 链接：[arXiv](https://arxiv.org/abs/2612.36781) · [PDF](https://arxiv.org/pdf/2612.36781) · [HF](https://huggingface.co/papers/2612.36781)

Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual representations. We introduce Mira-Action, a visual action representation that expresses robot motion as sequences of pixel-aligned canonical coordinate maps (CCMs). Each valid robot pixel stores the normalized coordinates of its…

## 54. SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark
- 作者：Kaibo Jin, Yun Pei, Minghang Zhu, Yuxin Guo, Qibin Hu, Minglin Chen, Sheng Ao
- 链接：[arXiv](https://arxiv.org/abs/2612.18237) · [PDF](https://arxiv.org/pdf/2612.18237) · [HF](https://huggingface.co/papers/2612.18237)

Object-goal navigation (ObjectNav) requires an agent to find a target object in an unknown environment. Existing zero-shot methods primarily guide exploration toward unexplored areas, while viewpoint optimization is typically applied only after a target candidate has been detected. Consequently, a target requiring fine-grained observation can be missed even though its surrounding area has been traversed, and…

## 55. Imagining: Text-Only Training for Streaming Omni-Modal Interaction

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Haolin He, Zheqi Dai, Yuan Feng, Kexin Huang, Yudi Shi, Qi Chen, Dongchao Yang, Ziyue Jiang, Qize Yang, Hangrui Hu, Yunfei Chu, Qiuqiang Kong
- 链接：[arXiv](https://arxiv.org/abs/2612.38500) · [PDF](https://arxiv.org/pdf/2612.38500) · [HF](https://huggingface.co/papers/2612.38500)

A streaming omni interaction model (SOIM) processes audio, video, audio-visual, or text input chunk by chunk. After each chunk, the SOIM decides whether to reply in text or remain silent. Learning to stay silent for long intervals and respond proactively requires diverse, precisely annotated streaming data. For example, a user may ask a question long before it can be answered. A single user query can also prompt the…

## 56. VoxWM: A Self-Evolving Voxel World Model

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Xingjian Tian, Zhehan Tan, Hongyi Chen, Guohuan Xie, Haoqin Zhang, Xinhao Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.37697) · [PDF](https://arxiv.org/pdf/2612.37697) · [HF](https://huggingface.co/papers/2612.37697)

Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D-state pipelines entangle memory, physics, and appearance inside bounded rollouts. We introduce VoxWM (Self-Evolving Voxel World Model), a decoupled paradigm centered on an unbounded, explicit Global Voxel Map as the sole cross-module and…

## 57. Atlas: Persistent Spatial Memory for Map-Grounded World Generation

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：memory, retrieval
- 作者：Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan, Philip Torr, Jeffrey Hawke, Fabio Pizzati, Jesse Allardice
- 链接：[arXiv](https://arxiv.org/abs/2612.35528) · [PDF](https://arxiv.org/pdf/2612.35528) · [HF](https://huggingface.co/papers/2612.35528)

Recent developments in video world modeling allow for interactive exploration of generated environments. However, those models struggle to maintain a consistent memory of the world: when returning to a previously explored area, they generate a different world from the one observed before. Retrieving past frames only partially solves this issue as its cost grows with generation length rather than world size, and…

## 58. Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Aman Singh Thakur, Rishi Vedula
- 链接：[arXiv](https://arxiv.org/abs/2612.36354) · [PDF](https://arxiv.org/pdf/2612.36354) · [HF](https://huggingface.co/papers/2612.36354)

Panels of LLM judges increasingly evaluate model outputs, and agreement among the judges is often read as evidence that they track human judgment. Across seven benchmarks spanning chatbot preferences, summarization and machine translation, we find that six judges agree more with one another than with humans. However, this gap cannot distinguish noisy human ratings from shared judge bias. We adapt Spearman's…

## 59. Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning
- 作者：Stephanie Milani, Zhicheng Zhang, Nicholay Topin, Lirong Xia, Fei Fang
- 链接：[arXiv](https://arxiv.org/abs/2612.32469) · [PDF](https://arxiv.org/pdf/2612.32469) · [HF](https://huggingface.co/papers/2612.32469)

An unaddressed challenge in interpretable reinforcement learning (RL) is to enable AI agents to integrate preference feedback into the policy generation process. Existing methods collect feedback only after training is complete, neglecting opportunities to inform the learning process. To address this gap, we propose a novel framework to align interpretable policies with human feedback during training. Our framework…

## 60. DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, coding
- 作者：Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin, Silvano Galliani, Christoph Vogel, Sunghwan Hong, Marc Pollefeys
- 链接：[arXiv](https://arxiv.org/abs/2612.35478) · [PDF](https://arxiv.org/pdf/2612.35478) · [HF](https://huggingface.co/papers/2612.35478)

Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves sub-pixel precision but fails to scale to dense correspondences and relies on heuristic, discrete track building. We present DMap, a framework that bridges frozen foundation representations with efficient dense…

## 61. Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, retrieval
- 作者：Yixuan Tang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.34997) · [PDF](https://arxiv.org/pdf/2612.34997) · [HF](https://huggingface.co/papers/2612.34997)

Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to…

## 62. EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo
- 链接：[arXiv](https://arxiv.org/abs/2612.37754) · [PDF](https://arxiv.org/pdf/2612.37754) · [HF](https://huggingface.co/papers/2612.37754)

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text…

## 63. WAMology: What Matters in World Action Modeling

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, Jenai Xuning Yang, Yashraj Narang, Fabio Ramos
- 链接：[arXiv](https://arxiv.org/abs/2612.29375) · [PDF](https://arxiv.org/pdf/2612.29375) · [HF](https://huggingface.co/papers/2612.29375)

World action models (WAMs) jointly predict future video and actions, typically building on pretrained language-conditioned video models to yield generalist robot policies. Because WAMs are expensive to train, their numerous design choices remain largely under-studied, and new models often inherit them from prior work. We perform a large-scale study of WAMs, training over 200 policies and running over 3 million…

## 64. THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Jin Nakamura, Naoki Takahashi, Yoshihide Sawada, Fumiya Uchiyama, Shota Takashiro, Masanori Koyama, Kohei Hayashi
- 链接：[arXiv](https://arxiv.org/abs/2612.30616) · [PDF](https://arxiv.org/pdf/2612.30616) · [HF](https://huggingface.co/papers/2612.30616)

We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims;…

## 65. A Gated MLP Is a Mixture of Rank-1 Experts

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Brandon Hsu
- 链接：[arXiv](https://arxiv.org/abs/2612.23584) · [PDF](https://arxiv.org/pdf/2612.23584) · [HF](https://huggingface.co/papers/2612.23584)

We show that gated MLPs and mixture-of-experts (MoE) layers, two standard components of modern AI models, are more closely related than commonly recognized. In fact, a gated MLP is a special case of an MoE layer. To be precise, a gated MLP of hidden width m is functionally equivalent to an MoE with m rank-1 experts whose router uses the same gating function as the gated MLP. This equivalence holds for any activation…

## 66. Gated and Higher-Rank Delta Learning

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Steve Ta, Yifan Zhang, Shuzhen Li, Jianyi Zhang, Hossein Valavi
- 链接：[arXiv](https://arxiv.org/abs/2612.38228) · [PDF](https://arxiv.org/pdf/2612.38228) · [HF](https://huggingface.co/papers/2612.38228)

Deep Delta Learning (DDL) corrects one key-value prediction per sublayer, leaving the residual state unchanged in directions orthogonal to the key. We derive two extensions from a common weighted ridge regression objective. In Gated Delta Learning (GDL), a ridge penalty scales the entire incoming state by γ_l=1-η_lλ_l. DDL-2 jointly corrects the r most recent predictions with an update of rank at most r. GDL-2…

## 67. Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Chaoyi Huang, Gangyi Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.29884) · [PDF](https://arxiv.org/pdf/2612.29884) · [HF](https://huggingface.co/papers/2612.29884)

AI agents do millisecond-scale work between second-scale LLM waits. A bare-metal Claude Code trace makes the mismatch concrete: 54.31 s of LLM calls, 0.30 s of exclusive tool execution, and 1.1-1.3 ms for a Python source-file read or write. Stateful sandbox systems resume a full microVM before such work; published reference figures are approximately 570 ms on E2B and less than 500 ms on Agent Substrate, so over 99%…

## 68. RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger
- 链接：[arXiv](https://arxiv.org/abs/2612.35623) · [PDF](https://arxiv.org/pdf/2612.35623) · [HF](https://huggingface.co/papers/2612.35623)

Game objects conventionally get their appearance from textures and materials that must be authored separately for every object. We investigate a step toward texture-free games with RenderWeave, a neural renderer that combines per-object visual references with engine depth, object-ID masks, and a scene prompt to synthesize RGB frames. Our object-routed attention and canvas guidance associate each object with its…

## 69. Count the Books, Not the Words: Scaling Laws for Neural PDE Surrogates in Physics

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Peter D. Sharpe, Sanjay Choudhry
- 链接：[arXiv](https://arxiv.org/abs/2612.25545) · [PDF](https://arxiv.org/pdf/2612.25545) · [HF](https://huggingface.co/papers/2612.25545)

Language models have well-known scaling laws, popularized as "Chinchilla-optimal scaling": grow the model with the data, at about 20 tokens per parameter. We test the rule on ISLA, a transformer for boundary-driven PDEs, trained at 1.3M to 1.05B parameters on 7 to 2,011 simulation cases, AeroZoo's 3D flow problems. Counting each case's millions of volume mesh points (interior points) as tokens, the rule predicts a…

## 70. Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing

- 分数：10.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：-
- 作者：Gal Fiebelman, Ishay Be'ery, Ianir Ideses, Sagie Benaim
- 链接：[arXiv](https://arxiv.org/abs/2612.37715) · [PDF](https://arxiv.org/pdf/2612.37715) · [HF](https://huggingface.co/papers/2612.37715)

Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth. We present…

## 71. ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Lngel Kyo
- 链接：[arXiv](https://arxiv.org/abs/2612.32866) · [PDF](https://arxiv.org/pdf/2612.32866) · [HF](https://huggingface.co/papers/2612.32866)

Most 4-bit AdamW optimizers shrink optimizer states from 8.0 to 1.00 or 0.51 B/p yet keep a 4.0 B/p FP32 master copy, stalling persistent memory near 4.51-5.52 B/p. We present ZipSRAdamW (v0.1.0, Triton v3.1, Schema v2), a pure Python and Triton optimizer that deletes the FP32 master copy on dense 2D blocks while keeping full elementwise second moments, running on CUDA (SM75/SM80/SM120) and ROCm 6.4 with zero C++…

## 72. Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Mohit Joshi, Soumyadeep Nag, Vasu Sharma, Amit Sheth
- 链接：[arXiv](https://arxiv.org/abs/2612.34680) · [PDF](https://arxiv.org/pdf/2612.34680) · [HF](https://huggingface.co/papers/2612.34680)

Concept models first write a compact latent that fixes what an answer will say, then decode it into text. They are judged by that text, which hides whether a failure lies in the latent or in the generator that predicts it. We measure the two apart. Decoding the encoded reference answer, we ask how many entropy-coded bits a latent needs to reach a given task score, and whether changing one symbol changes only the…

## 73. Roll-JEPA: Compressing the World Without Losing Control

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Fan Yang, Yuting Su, Yuncheng You, Zesen Gan, Fugui Fan, Ningyuan Zhao, Xiaobo Wang, Peiguang Jing
- 链接：[arXiv](https://arxiv.org/abs/2612.37438) · [PDF](https://arxiv.org/pdf/2612.37438) · [HF](https://huggingface.co/papers/2612.37438)

Learning compact representations for robot manipulation requires suppressing task-irrelevant variation while preserving information essential for control. We introduce Roll-JEPA, a simple and efficient Joint-Embedding Predictive Architecture for implicit representation compression. Roll-JEPA jointly optimizes two complementary objectives. Future prediction encourages compactness by suppressing unpredictable…

## 74. LevUCB: Data Selection with Sample-Level Semantic Exploration for Language Model Pretraining

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Zailin Ma, Quzhe Huang, Yujun Li, Yaodong Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.38774) · [PDF](https://arxiv.org/pdf/2612.38774) · [HF](https://huggingface.co/papers/2612.38774)

Enhancing dataset diversity on top of quality-based data selection has long been a critical challenge in pre-training Large Language Models (LLMs). Existing joint data selection approaches either rely on clustering for coarse-grained diversity modeling, or achieve finer sample-level granularity at the cost of training an auxiliary learning algorithm to recompute sampling weights across the entire dataset. To address…

## 75. Agentic Sentinel: A Digital Immunity Framework for Detecting and Correcting Intent Drift in LLM Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language, spec
- 作者：Sriram Sundararajan, Anuj Nitin Bharambe, Sreerama Vyshnavi, Chakkarapani Vijayakumar
- 链接：[arXiv](https://arxiv.org/abs/2612.38804) · [PDF](https://arxiv.org/pdf/2612.38804) · [HF](https://huggingface.co/papers/2612.38804)

An agent powered by a large language model (LLM) can stay within its permissions and still pursue the wrong objective. Tool rules determine what the agent may do; the users goal determines which actions belong in the task. We call a departure from that goal intent drift. Agentic Sentinel is a digital immunity framework for detecting and correcting drift during execution. The orchestrator supplies the task goal and…

## 76. Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Linyi Li, Zhenyuan Chen, Zitang Wang, Ming-Ming Cheng, Xiang Li
- 链接：[arXiv](https://arxiv.org/abs/2612.38821) · [PDF](https://arxiv.org/pdf/2612.38821) · [HF](https://huggingface.co/papers/2612.38821)

Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content. We introduce Raster-200k, a Chinese-English visually-rendered question-answering benchmark comprising 206,889 question records across six capabilities, for paired evaluation across languages, domains, and page layouts. Its pages…

## 77. OpenProblemBench: Counterexample Benchmarking LLMs on Constructing Refutations for Frontier Mathematical Conjectures

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Tianning Xiao, Zhiyi Li, Sihan Hu, Ruisi Wang, Youjin Deng, Kun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.38824) · [PDF](https://arxiv.org/pdf/2612.38824) · [HF](https://huggingface.co/papers/2612.38824)

Evaluating large language models (LLMs) on frontier scientific research requires moving beyond known-answer tests without prohibitive specialist review costs. Refuting open mathematical conjectures with counterexamples lets evaluation check specification, admissibility, and violation of the claimed conclusion once a witness and proof are supplied. We introduce OpenProblemBench: Counterexample (OPB-CE), with two…

## 78. SymbolicLight V3: Native Activation-Sparse Dual-Path Language Modeling, Gaussian Sparsity Fixed Points, and Cross-Tier Hardware Execution

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, coding
- 作者：Ting Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.38845) · [PDF](https://arxiv.org/pdf/2612.38845) · [HF](https://huggingface.co/papers/2612.38845)

Activation sparsity speeds up language decoding only when zero inputs are omitted from arithmetic and memory traffic while preserving model quality. SymbolicLight V1 (arXiv:2605.21333) trained at high sparsity but ran slower on dense GPUs, whereas SymbolicLight V2 (arXiv:2609.09772) lowered fixed-checkpoint FPGA/ARM energy while trailing a same-budget dense GPT-2 194M control by ~18% in perplexity. We present…

## 79. Acting Less, Solving Well: Benchmarking Resource Allocation in Tool-Augmented Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：tool use, reasoning, benchmark, language model
- 作者：Anzhe Lyu, Liuji Chen, Qiang Liu, Shu Wu, Liang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.38889) · [PDF](https://arxiv.org/pdf/2612.38889) · [HF](https://huggingface.co/papers/2612.38889)

Accuracy alone cannot tell whether a tool-augmented language model reached a correct answer economically or through many unnecessary calls. We present ALSW (Acting Less, Solving Well), a resource-allocation benchmark of 2,000 questions in five categories, each assigned one of four empirical resource levels by how often five reference models solve it under tiered output-token and tool-call budgets. Our metric,…

## 80. LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, coding, spec
- 作者：Yin Xie, Yunyao Yan, Weisong Liu, Feilong Tang, Zijun Li, Kaicheng Yang, Yize Liu, Weiyang Jin, Xinjie Zhang, Xiaoyi Zhang, Xiangru Chen, Yifei Shen, Han Wang, Senqiao Yang, Ming Hu, Xiang An, Manyuan Zhang, Liangchen Liu, Ruqi Huang, Zheyu Yang, Zhangquan Chen, Yuwei Niu, Bin Qin, Zimin Ran, Sihan Xu, Zerui Chen, Xiuwei Zhao, Changrui Chen, Dehua Song, Keming Wu, De Song, Mengdi Xu, Zongyuan Ge, Ziwei Liu, Ziyong Feng, Jiankang Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.38897) · [PDF](https://arxiv.org/pdf/2612.38897) · [HF](https://huggingface.co/papers/2612.38897)

High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous perception during response generation. To this end, we present LLaVA-OneVision-2.5 (OV2.5), a family of 4B and 9B multimodal models that unify…

## 81. FRED-SemBench: Evaluating Semantic Reliability in LLM Access to Macroeconomic Data

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec, retrieval
- 作者：Wilson Wang, Chandler Han, Peter Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.38919) · [PDF](https://arxiv.org/pdf/2612.38919) · [HF](https://huggingface.co/papers/2612.38919)

Access to authoritative financial data does not ensure semantically correct answers: a language model may retrieve a valid observation associated with the wrong series, transformation, unit, or temporal interpretation. We introduce FRED-SemBench, a 200-question benchmark candidate over independently selected Federal Reserve Economic Data (FRED) concepts that separates retrieval failures from semantic data-access…

## 82. Profiling Batch-1 Serving for a Frozen 552B Sparse MoE: Bandwidth Walls, Routed-Expert Orthogonality, and Geometry-Aware Approximations

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Daichi Watanabe
- 链接：[arXiv](https://arxiv.org/abs/2612.38926) · [PDF](https://arxiv.org/pdf/2612.38926) · [HF](https://huggingface.co/papers/2612.38926)

Serving a frozen 552B sparse Mixture-of-Experts (MoE) model at batch size 1 with cold prompts and strict tail guarantees (slowest 5% of 1s windows, p05) exposes bottlenecks hidden by aggregate benchmarks. On a dual-socket DDR4 host (448 GiB RAM; 107.6 GB/s measured single-node, 145.5 GB/s theoretical dual-socket) with two Tesla P40 GPUs (48 GB VRAM) and a 1 GbE TCP external-table server, we run a pre-registered…

## 83. Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, coding
- 作者：Euijun Chung, Jae Hyung Ju, Junhyeok Park, Moinuddin Qureshi, Hyesoon Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.38927) · [PDF](https://arxiv.org/pdf/2612.38927) · [HF](https://huggingface.co/papers/2612.38927)

Efficiently provisioning GPUs for LLM serving requires understanding how much additional load a server can sustain while meeting service-level objectives (SLOs). However, serving performance is highly sensitive to even small fluctuations in request load near the capacity limit. In this paper, we investigate this sensitivity. For non-agentic serving, we develop an analytical model of decoding performance and show…

## 84. HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model
- 作者：Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y, Jayat Joshi, Varun Agrawal
- 链接：[arXiv](https://arxiv.org/abs/2612.38990) · [PDF](https://arxiv.org/pdf/2612.38990) · [HF](https://huggingface.co/papers/2612.38990)

Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive by gathering resources, crafting weapons, building shelter, and hunting animals. We immerse the target agent in a swarm of red- and…

## 85. Big Agent is Watching You: An Empirical Study of Things That Should Probably Not Work

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Xilin Xia, Qianzhen Chen, Tianfu Wang, Zhezheng Hao, Ziyan Liu, Lixin Liu, Heying Chen, Yiyang Lu, Haochen Luo, Zishen Meng, Hongyuan Zhu, Liyi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39025) · [PDF](https://arxiv.org/pdf/2612.39025) · [HF](https://huggingface.co/papers/2612.39025)

Your electricity meter may know when you leave home. Your snack bag may remember the music playing nearby. Even the rhythm of an AI's reply may reveal which deployment it came from. Extracting information from such side channels has traditionally required specialized expertise, and someone who knows how to read a meter may not know how to listen to a snack bag. Can one general-purpose coding agent do it all? We…

## 86. Difficulty Is Not Capability: A Systematic Study of Specialist-VLM Fusion under Accuracy-Cost Constraints

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者：Vlad-Cristian Miclea, Anca Chetan, Paul Pop, Patric Fulop, Sergiu Nedevschi
- 链接：[arXiv](https://arxiv.org/abs/2612.39045) · [PDF](https://arxiv.org/pdf/2612.39045) · [HF](https://huggingface.co/papers/2612.39045)

Combining specialised perceptual models with generative vision-language models (VLMs) can exploit complementary visual capabilities. However, difficulty for one model does not necessarily indicate that another can provide a useful or cost-effective alternative. We analyse heterogeneous fusion through a common correction-breakage framework that separates complementary competence, harmful overrides and inference cost.…

## 87. Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, spec, retrieval
- 作者：Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi, Noel O'Connor
- 链接：[arXiv](https://arxiv.org/abs/2612.39079) · [PDF](https://arxiv.org/pdf/2612.39079) · [HF](https://huggingface.co/papers/2612.39079)

Multimodal multilingual Retrieval-Augmented Generation (MMRAG) seeks to retrieve relevant information across diverse modalities and languages. Most existing approaches rely on pairwise similarity and static memories, limiting their ability to capture higher-order relationships and adapt to evolving knowledge, especially for low-resource languages. To address these issues, we propose RMMMCHM, a causal hypergraph…

## 88. Visual Coding: From Human Intent to Executable Visual Artifacts

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, coding, spec
- 作者：Yuzhu Wang, Tianfei Ren, Junyan Ye, Junpeng Tan, Zhen Fang, Siqi Dai, Dongzhi Jiang, Siming Chen, Yiming Zhao, Minhao Jing, Donghao Zhou, Wei Liu, Wenhao Yan, Ziyu Guo, Yihang Zou, Yixuan Ye, Weidong Tang, Jiaxin Lin, Feng Zhao, Yuzhi Xu, Haodong Li, Pheng-Ann Heng
- 链接：[arXiv](https://arxiv.org/abs/2612.39129) · [PDF](https://arxiv.org/pdf/2612.39129) · [HF](https://huggingface.co/papers/2612.39129)

Visual coding translates human intent into visual artifacts by generating, editing, and verifying executable programs, declarative specifications, and native object models. Spanning web interfaces, scientific visualizations, structured graphics, CAD and procedural 3D scenes, animations and games, and documents and design, it recasts visual creation from opaque pixel synthesis into an inspectable, programmable, and…

## 89. Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Junlin He, Zikang Wang, Delin Zhao, Zhengrong Yue, Shaobin Zhuang, Xiaoyu Chen, Yali Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.39166) · [PDF](https://arxiv.org/pdf/2612.39166) · [HF](https://huggingface.co/papers/2612.39166)

Spatial reasoning is an important problem for world modeling and embodied AI. Despite recent progress, most existing approaches operate on a fixed set of sampled frames, lacking in-depth exploration of the relevant 3D space in videos for reliable reasoning. To alleviate this problem, we introduce Re3D, a training-free agent system for spatial reasoning via Recursive 3D-guided evolution, which alternates between…

## 90. MARPLE: Large Language Models Are Scalable Robot Policy Learners

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, coding, spec
- 作者：Shijie Lian, Dongnan Gui, Bin Yu, Zhaolong Shen, Xiaopeng Lin, Zheng Chang, Jiazhen He, Changti Wu, Yao Zhang, Haishan Liu, Kai Hu, Yichao Du, Mao Zhang, Zhirui Zhang, Laurence Tianruo Yang, Jingdong Wang, Kai Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39169) · [PDF](https://arxiv.org/pdf/2612.39169) · [HF](https://huggingface.co/papers/2612.39169)

Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations. However, scaling this approach across embodiments presents several challenges, including heterogeneous action spaces, redundant supervision in dense trajectories, and the computational cost of autoregressive action generation. We introduce MARPLE, a unified framework for…

## 91. Taming the Wild Evolution: Aligning Multi-Modal Temporal Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Runhao Zhao, Weixin Zeng, Ziqian Wang, Wentao Zhang, Chong Chen, Jiuyang Tang, Yawen Li, Xiang Zhao, Zhenghua Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39186) · [PDF](https://arxiv.org/pdf/2612.39186) · [HF](https://huggingface.co/papers/2612.39186)

Multi-modal temporal knowledge graphs (MTKGs) store multi-modal knowledge that evolves over time. MTKGs from different sources are often incomplete, making entity alignment essential for integrating distributed knowledge. However, existing alignment methods assume that the attributes of an entity are static or observed at the same time, whereas in MTKGs the multi-modal information of an entity (e.g., images, text,…

## 92. How Many Lives Does Your Cat Have? On the Objective Evaluation of Cross-Lingual Knowledge Collapse in LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Katharina Sommer, Fabian Karl, Florian Matthes
- 链接：[arXiv](https://arxiv.org/abs/2612.39187) · [PDF](https://arxiv.org/pdf/2612.39187) · [HF](https://huggingface.co/papers/2612.39187)

Cross-lingual consistency is widely treated as a desirable property in large language models (LLMs), yet many answers objectively differ across languages (e.g., proverbially, a cat has nine lives in English but seven in German). Evaluating models solely for language-invariant answers therefore risks penalizing or overwriting local knowledge with dominant defaults. Unlike benchmarks expecting translated answers or…

## 93. See2Work: Benchmarking Working Agents in Realistic Visual Workspaces

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Zhen Fang, Xinyu Liu, Zhiming Zhang, Yiran Zhu, Qisheng Su, Haodong Li, Yongxuan Lv, Ziyan Liu, Kou Shi, Yixuan Ye, Zehui Chen, Lin Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39200) · [PDF](https://arxiv.org/pdf/2612.39200) · [HF](https://huggingface.co/papers/2612.39200)

AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and produce structured deliverables that satisfy professional requirements. We introduce See2Work, a benchmark of 120 visual working tasks…

## 94. BioBot: An AI-Powered, Retrieval-Augmented Question-Answering System for Evidence-Grounded Biomedical Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec, retrieval
- 作者：Withanage Bhagya Madushani Perera, Smitha Devidas Kumar
- 链接：[arXiv](https://arxiv.org/abs/2612.39217) · [PDF](https://arxiv.org/pdf/2612.39217) · [HF](https://huggingface.co/papers/2612.39217)

The rapid growth and complexity of the biomedical literature create an educational challenge, as manually navigating extensive resources can be difficult and time-consuming. This highlights the need for tools that support efficient engagement with biomedical knowledge. This study presents BioBot, an AI-driven interactive companion for self-directed, evidence-based biomedical learning. BioBot combines GPT-4o mini…

## 95. Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Debangshu Banerjee, Hrishi Sunder, Changming Xu, Gagandeep Singh
- 链接：[arXiv](https://arxiv.org/abs/2612.39241) · [PDF](https://arxiv.org/pdf/2612.39241) · [HF](https://huggingface.co/papers/2612.39241)

Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often…

## 96. From Static Compression to Query-Adaptive Representation for Efficient Visual Document Retrieval

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Ao Zhou, Zechen Sun, Zhiwei Jiang, Zifeng Cheng, Haoru Chen, Qing Gu
- 链接：[arXiv](https://arxiv.org/abs/2612.39255) · [PDF](https://arxiv.org/pdf/2612.39255) · [HF](https://huggingface.co/papers/2612.39255)

Visual document retrieval aims to efficiently identify fine-grained query-relevant evidence from long and visually rich documents. Multi-vector retrieval models are effective at localizing such evidence through fine-grained late interaction, but storing and matching hundreds of vectors per page incurs substantial memory and computation costs. Existing compression methods reduce this overhead through pruning or…

## 97. Evaluating Domain-Specific Language Models for Medical Report-Trial Linkage on a Large Expert-Curated Dataset: A Case Study on Schizophrenia Trials

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec, retrieval
- 作者：Joshua Oehms, Alessandro Rodolico, Juraj Vladika, Alexandre Mercier, Irene Bighelli, Johannes Schneider-Thoma, Farhad Shokraneh, Stefan Leucht, Florian Matthes
- 链接：[arXiv](https://arxiv.org/abs/2612.39258) · [PDF](https://arxiv.org/pdf/2612.39258) · [HF](https://huggingface.co/papers/2612.39258)

In evidence-based medicine, published reports on clinical trials are often never linked to their corresponding trial, a gap that undermines the systematic reviews and meta-analyses built on this evidence. Because no suitable benchmark existed to study this problem, we constructed one from a Cochrane-originating schizophrenia study-based register, spanning 23,696 reports and 16,125 trials, and use it to evaluate…

## 98. Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Kashyap Manjusha, Murali Emani
- 链接：[arXiv](https://arxiv.org/abs/2612.39325) · [PDF](https://arxiv.org/pdf/2612.39325) · [HF](https://huggingface.co/papers/2612.39325)

AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerators, connected through vendor-specific scale-up links and competing scale-out networks. However, when does such heterogeneity improve performance under an equal-power budget, and how sensitive are conclusions to modeling fidelity? We develop a constraint-aware…

## 99. FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, coding, retrieval
- 作者：YongShun Wang, Yong Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.39343) · [PDF](https://arxiv.org/pdf/2612.39343) · [HF](https://huggingface.co/papers/2612.39343)

Serving long-context agents and multi-thousand-step reasoning models requires offloading historical KV caches beyond GPU HBM, yet same-layer (d=0) sparse selectors leave physical NVMe SSD random-read latency fully exposed on the decode critical path. While continued pre-training systems hide SSD latency via a 1.5-layer post-attention (2-M) lookahead window and an 18 B/tok/layer single shared key head, we find that…

## 100. BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, large language
- 作者：Aravind S, Harsh Kasyap
- 链接：[arXiv](https://arxiv.org/abs/2612.39352) · [PDF](https://arxiv.org/pdf/2612.39352) · [HF](https://huggingface.co/papers/2612.39352)

Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent,…

## 101. Coordinating Domain-Specialized LLM Agents for Multi-City Travel Planning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, spec, planning
- 作者：Yaoxin Wu, Yue Yu, Hexiang Li, Jie Gao, Yingqian Zhang, Zhiyuan Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.39379) · [PDF](https://arxiv.org/pdf/2612.39379) · [HF](https://huggingface.co/papers/2612.39379)

Multi-city travel planning is a tightly coupled, multi-scale decision problem requiring mobility, accommodation, and activity choices to remain jointly feasible under temporal, spatial, budget, and user-specific constraints. We propose a structured agentic framework that explicitly coordinates these interdependent decisions while separating semantic reasoning from deterministic execution. Domain-specialized LLM…

## 102. S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, evaluation
- 作者：Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes, Emre Kıcıman, Ranveer Chandra, Tusher Chakraborty
- 链接：[arXiv](https://arxiv.org/abs/2612.39510) · [PDF](https://arxiv.org/pdf/2612.39510) · [HF](https://huggingface.co/papers/2612.39510)

Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a…

## 103. Assessing the capabilities of modern LLMs for Guarani: From tokenization to language understanding, reasoning, and speech recognition

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者：Jorge Saldivar, Marvin Aguero, Luca Cernuzzi
- 链接：[arXiv](https://arxiv.org/abs/2612.39523) · [PDF](https://arxiv.org/pdf/2612.39523) · [HF](https://huggingface.co/papers/2612.39523)

Advances in multilingual language models have considerably expanded the range of languages and tasks addressed by natural language processing (NLP) technologies. However, the unequal representation of languages in NLP research and AI development continues to limit the extent to which these advances benefit low-resource languages. This paper presents a comprehensive empirical assessment of contemporary AI…

## 104. NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec, retrieval
- 作者： NextDuplex Team, Zheqian Chen, Jiaqiang Hong, Zhicheng Huang, Xinghua Jiang, Yuanyang Jin, Dongsen Liu, Qing Sun, Sitao Tan, Chenye Wang, Zetian Wang, Xi Wu, Luyao Yin, Yue Yuan, Zheyu Zhang, Wangda Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.39541) · [PDF](https://arxiv.org/pdf/2612.39541) · [HF](https://huggingface.co/papers/2612.39541)

Telephone customer-service agents operate over narrowband channels with background bystander speech, mid-utterance pauses, overlapping turns, and strict real-time latency budgets. Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulations diverge once two agents respond differently, preventing matched turn-level comparisons. We present NextDuplex, a three-tier benchmark for…

## 105. SIEVE: Schema-Adaptive Moral Evidence Selection for Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, evaluation, benchmark, language model, large language
- 作者：San Kim, Jihyun Lee, Yejin Jeon, Xiaoyuan Yi, Xing Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.39601) · [PDF](https://arxiv.org/pdf/2612.39601) · [HF](https://huggingface.co/papers/2612.39601)

Moral judgments of large language models (LLMs) depend on which moral considerations are applied to a scenario, yet prompting methods leave this choice implicit and unlearned. We propose SIEVE (Schema-Informed Evidence Valuation and Exposure), which is a framework for scenario-adaptive selection of moral evidence. Grounded in Neo-Kohlbergian theory, SIEVE generates arguments from three complementary moral schemas,…

## 106. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, coding, spec, planning
- 作者：Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.39604) · [PDF](https://arxiv.org/pdf/2612.39604) · [HF](https://huggingface.co/papers/2612.39604)

Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect…

## 107. From Artificial Intelligence to Synthesized Intelligence: Toward Honest, Capable, and Deterministic Cognition

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, language model
- 作者：Kevin McNamara
- 链接：[arXiv](https://arxiv.org/abs/2612.39655) · [PDF](https://arxiv.org/pdf/2612.39655) · [HF](https://huggingface.co/papers/2612.39655)

Contemporary artificial intelligence systems compress the surface regularities of human-generated data and continue them with remarkable fluency, yet routinely generate plausible but fabricated content. Recent theoretical work has hardened this into formal bounds: calibrated language models must hallucinate at rates bounded below by training-data singleton statistics; generative error is at least as hard as validity…

## 108. Learning Efficient Linguistic Protocols for Agent Communication

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, coding, spec
- 作者：Zheng Wei Lim, Ivan Titov
- 链接：[arXiv](https://arxiv.org/abs/2612.39676) · [PDF](https://arxiv.org/pdf/2612.39676) · [HF](https://huggingface.co/papers/2612.39676)

Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs. We propose Efficient Linguistic Protocols for Agent Communication (ELPAC), a lightweight framework that accounts for three dimensions of…

## 109. Session Master Kit: Running a Long-Lived Autonomous Loop

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, context window, language model, large language, coding
- 作者：Leszek Sliwko
- 链接：[arXiv](https://arxiv.org/abs/2612.39690) · [PDF](https://arxiv.org/pdf/2612.39690) · [HF](https://huggingface.co/papers/2612.39690)

Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from…

## 110. EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, coding
- 作者：Vijayaraghavan Murali, Shubham Ugare, Pengcheng Yin, Satish Chandra
- 链接：[arXiv](https://arxiv.org/abs/2612.39703) · [PDF](https://arxiv.org/pdf/2612.39703) · [HF](https://huggingface.co/papers/2612.39703)

Reinforcement learning (RL) with execution feedback has improved coding agents on public benchmarks, where each task comes with a test. Such feedback could help agents adapt to languages and frameworks underrepresented in their training data. In proprietary codebases, however, most real-world editing tasks come without tests. Even when available, tests can miss a common consequence of unfamiliarity with the…

## 111. Marlin: Recurrent KV Memory for Looped Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, language model, coding
- 作者：Konstantinos Sarantinos, Gregory Sarantinos
- 链接：[arXiv](https://arxiv.org/abs/2612.39723) · [PDF](https://arxiv.org/pdf/2612.39723) · [HF](https://huggingface.co/papers/2612.39723)

Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a…

## 112. A harness for evaluating coding agents that build surrogate models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, language model, large language, coding, planning
- 作者：Maxwell Bolt, Maurice Reimer, Ilias Bilionis
- 链接：[arXiv](https://arxiv.org/abs/2612.39727) · [PDF](https://arxiv.org/pdf/2612.39727) · [HF](https://huggingface.co/papers/2612.39727)

Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to create an approximate model that computes a forward solve in milliseconds. Powerful reasoning large language models with coding agent…

## 113. Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, benchmark, coding
- 作者：Qinfeng Xiao, Chenhan Jiang, Wenyi Li, Xinyuan Zhang, Bo Yang, Kit-lun Yick, Yirui Guan, Lifu Wang, Xiaoxue Chen, Song Tang, Jiaxin Lin, Rui Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39734) · [PDF](https://arxiv.org/pdf/2612.39734) · [HF](https://huggingface.co/papers/2612.39734)

Frontier MLLMs excel at structured mechanical CAD modeling, yet how well they transcribe arbitrary, in-the-wild 3D objects into artist-grade procedural code remains unclear. To bridge this gap, we introduce Code2Object across three core contributions. First, we construct Code2Object-Bench for wild-to-procedural 3D coding over 368 artist-authored assets across 11 categories, 40 subcategories, and diverse modeling…

## 114. NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Peter Fulle
- 链接：[arXiv](https://arxiv.org/abs/2612.36984) · [PDF](https://arxiv.org/pdf/2612.36984) · [HF](https://huggingface.co/papers/2612.36984)

NeuraTensor is an open-source PyTorch library for sequence models in which a layer of leaky integrate-and-fire neurons feeds a selective state-space layer: the binary spike vector is the only input of that layer and also sets its step size and projections. We describe the block and its implementation and measure a 414,436-parameter instance against an LSTM, a GRU and a Transformer of the same size on two byte-level…

## 115. Efficient Ensemble Attack for Semantic Segmentation

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Mengqi He, Jing Zhang
- 链接：[arXiv](https://arxiv.org/abs/2607.27465) · [PDF](https://arxiv.org/pdf/2607.27465) · [HF](https://huggingface.co/papers/2607.27465)

Semantic segmentation models are vulnerable to transferable adversarial perturbations, yet evaluating transfer attacks on dense prediction models can be computationally expensive. Existing ensemble attacks often rely on multiple surrogate models, increasing the computation cost, even harder for segmentation. This paper studies an efficient single-source alternative for transferable attacks on semantic segmentation.…

## 116. Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Ziyad Fahoum, Ameen Ali, Lior Wolf, Mahmood Sharif
- 链接：[arXiv](https://arxiv.org/abs/2612.38785) · [PDF](https://arxiv.org/pdf/2612.38785) · [HF](https://huggingface.co/papers/2612.38785)

We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning. The released model keeps the attack success rate (ASR) low on standard safety benchmarks, close to the unmodified model, but applying standard pruning…

## 117. Matched Calendar Controls for State-Conditional Conformal Prediction in Periodic Time Series

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, coding, spec
- 作者：Emanuele Nardone
- 链接：[arXiv](https://arxiv.org/abs/2612.38862) · [PDF](https://arxiv.org/pdf/2612.38862) · [HF](https://huggingface.co/papers/2612.38862)

Forecast errors often vary with time of day, so a learned state can improve prediction intervals simply by encoding the daily cycle. This study tests whether grouping forecasts by learned state yields lower Winkler scores than grouping them into the same number of calendar bins. Experiments compare calibrators for the Conformal Interval State-Space Network (CISSN) on identical forecast errors across six public…

## 118. Which Clauses Reduce Cheating? Decomposing an Anti-Scheming Specification on Impossible Coding Tasks

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, coding, spec
- 作者：Monica Spisar
- 链接：[arXiv](https://arxiv.org/abs/2612.38902) · [PDF](https://arxiv.org/pdf/2612.38902) · [HF](https://huggingface.co/papers/2612.38902)

Safety specifications such as the anti-scheming specification of Schoen et al. (2025) reduce covert behavior in reasoning models, but their effect has been measured only as a whole. That specification has two groups of clauses: anti-scheming principles, which forbid covert action and deception, and general principles on transparency, escalation and strict adherence. We supply the abridged specification in context,…

## 119. Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language
- 作者：Yael Baron, Eran Shachar, Shai Rozenberg, Ran Zilberstein, Yonatan Geifman
- 链接：[arXiv](https://arxiv.org/abs/2612.38937) · [PDF](https://arxiv.org/pdf/2612.38937) · [HF](https://huggingface.co/papers/2612.38937)

Large language models accept contexts of hundreds of thousands of tokens, but serving them at that length remains costly: the key-value (KV) cache grows linearly with the input, so memory, not model quality, is often what bounds the context a deployment can afford. KV cache eviction reduces that cost by retaining only part of the cache, but most methods fix the retained budget, or a cumulative-attention target,…

## 120. LoViF 2026 The Third Challenge on Day and Night Raindrop Removal for Dual-Focused Images: Methods and Results

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Suhang Yao, Yeying Jin, Sen Liang, Zhibo Chen, Xin Li, Jiagao Hu, Zepeng Wang, Fuhao Li, Yuxuan Chen, Fei Wang, Daiguo Zhou, Zefan Feng, Han Zhang, Runzhe Li, Kui Jiang, Xiaopeng Fan, Zhenyu Ding, Yuhan Zheng, Haotian Si, Changtong Wu, Yixuan Li, Yang Yang, Anh-Kiet Duong, Petra Gomez-Krämer, Jean-Michel Carozza, Kostiantyn Khabarlak, Huilin Zhao, Xing Xu, Chuan Chen, Yeming Lao, Wenjing Xun, Haodian Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.38949) · [PDF](https://arxiv.org/pdf/2612.38949) · [HF](https://huggingface.co/papers/2612.38949)

This paper reports the results of LoViF 2026 The Third Challenge on Day and Night Raindrop Removal for Dual-Focused Images, held in conjunction with ECCV 2026. The challenge continues to use the real-world Raindrop Clarity dataset, which comprises daytime and nighttime scenes captured with the camera focused either on the background or on adherent raindrops. The split is unchanged from the preceding edition: 14,139…
