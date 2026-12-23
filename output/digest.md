# 每日 AI 论文

生成时间：2026-12-23 06:01 UTC  ·  共 75 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

- 分数：36.0  ·  HF 赞：50  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, benchmark, planning
- 作者：Chang Nie, Xiaoyu Liu, Yuhao Ji, Shaoqi Dong, Yuxuan Du, Chaoyou Fu
- 链接：[arXiv](https://arxiv.org/abs/2612.35593) · [PDF](https://arxiv.org/pdf/2612.35593) · [HF](https://huggingface.co/papers/2612.35593)

Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed primarily for spoken dialogue and fall short on desktop tasks. This paper presents MiniSkydive, a training-free…

## 2. Ichnia: From General to Medical Deep Research

- 分数：36.0  ·  HF 赞：47  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：The Ichnia Project Team
- 链接：[arXiv](https://arxiv.org/abs/2612.34550) · [PDF](https://arxiv.org/pdf/2612.34550) · [HF](https://huggingface.co/papers/2612.34550)

Deep research agents search iteratively to answer factual questions or synthesize evidence from multiple sources into reports. In medicine, these agents must assess the strength and applicability of evidence and determine when new findings warrant revising scientific understanding or clinical recommendations. We introduce Ichnia, a family of 35B-A3B agents for general (Ichnia-base) and medical (Ichnia-med) deep…

## 3. Keep Moving, Robot

- 分数：36.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：agent, language model, coding, spec
- 作者：Shihua Zhang, Zhenxiong Tan, Shizun Wang, Qiuhong Shen, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.35234) · [PDF](https://arxiv.org/pdf/2612.35234) · [HF](https://huggingface.co/papers/2612.35234)

Vision-language models (VLMs) have emerged as native robot-use agents (RUAs). Given camera views, robot states, and a language instruction, an RUA can directly generate one end-effector (EEF) command per inference. In a typical synchronous loop, the robot observes the effect of each motion and waits for the VLM to decode the next command, disrupting motion continuity. Even if the VLM responds instantly, conventional…

## 4. CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery

- 分数：34.0  ·  HF 赞：166  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Yiyang Chen, Longfei Chen, Junjie Li, Zihan Wang, Keyun Luo, Jiaming Wang, Long Wang, XiaoFeng Wang, Chao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.18102) · [PDF](https://arxiv.org/pdf/2612.18102) · [HF](https://huggingface.co/papers/2612.18102)

LLM agents are increasingly used to audit software repositories, yet benchmarking agentic vulnerability discovery is limited by its data sources: evaluations on known CVEs risk pre-training contamination, and existing synthetic corpora often lack realism. More fundamentally, with inflexible designs and outcome-only evaluation, prior benchmarks mostly reveal which models find more vulnerabilities, while providing…

## 5. Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality

- 分数：34.0  ·  HF 赞：80  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, retrieval
- 作者：Maria Ivanova, Vitaly Kadulin, Dmitrii Babaev
- 链接：[arXiv](https://arxiv.org/abs/2612.33656) · [PDF](https://arxiv.org/pdf/2612.33656) · [HF](https://huggingface.co/papers/2612.33656)

Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured performance. In a six-benchmark audit of 11{,}861 sampled query-code pairs, between 58.9% and 92.6% of candidates marked as relevant by…

## 6. Self-Managing Agent Teams Achieve Collective Intelligence

- 分数：32.0  ·  HF 赞：189  ·  来源：huggingface
- 兴趣命中：agent, language model
- 作者：Xinglang Zhang, Hang Li, Donglin Bai, Yiqiu Guo, Xueting Han, Jing Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.34628) · [PDF](https://arxiv.org/pdf/2612.34628) · [HF](https://huggingface.co/papers/2612.34628)

Teams of language model agents promise Collective Intelligence: achieving together what independent agents cannot at the same cost. For a team, intelligence lies as much in organizing the work as in doing it. Yet most multi-agent systems hand the work to the whole team but leave the organizing to a single mind: a designer who fixes roles, team size, or information flow in advance, or an orchestrator who decides for…

## 7. LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans

- 分数：32.0  ·  HF 赞：43  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Yuheng Liu, Yuelin Xin, Baihan Yang, Chen Wang, Xin Lin, Tiexin Li, Xinke Li
- 链接：[arXiv](https://arxiv.org/abs/2612.34577) · [PDF](https://arxiv.org/pdf/2612.34577) · [HF](https://huggingface.co/papers/2612.34577)

We present LLScenes, a collection of editable 3D scenes reconstructed from images of real environments. The models reproduce the captured views and provide a starting point for physical simulation. The first release includes 1,000 outdoor scenes from DL3DV and 1,000 indoor scenes from ScanNet++. For each scene, a coding agent estimates the layout from multiple views and writes Python code to construct the geometry,…

## 8. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots

- 分数：32.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, benchmark, coding, spec
- 作者：Runpei Dong, Xialin He, Saurabh Gupta, C. Karen Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.35514) · [PDF](https://arxiv.org/pdf/2612.35514) · [HF](https://huggingface.co/papers/2612.35514)

We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified…

## 9. Intellect-4

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, context window, reinforcement learning, evaluation, benchmark, language model, coding
- 作者：Prime Intellect Team, Konstantin Ntounas, Mika Senghaas, Daniel Auras, Phi Nguyen, Fares Obeid, Garrett Goon, Florian Brand, Seth Karten, Sebastian Müller, Elie Bakouch, Mario Sieg, Alex Zhang, Radhika Gaonkar, Eli Gottlieb, Kyle Wong, Parker Pettit, Anirudh Ravichandran, Brendan Rappazzo, Ilija Lichkovski, Hubert Pyskło, Christian Reetz, Will Brown, Damian Barabonkov, Stu Cao, Andrew Kirillov, Simon Kirsten, Aiman Ismail, Sai Krishna, Scott Cabrinha, Minh Hoang, Kevin Thomas, Chi McIsaac, Jannik Straube, Johannes Hagemann, Vincent Weisser, Sami Jaghouar
- 链接：[arXiv](https://arxiv.org/abs/2612.35428) · [PDF](https://arxiv.org/pdf/2612.35428) · [HF](https://huggingface.co/papers/2612.35428)

How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200…

## 10. SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation

- 分数：31.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：agent, memory, spec
- 作者：Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.29342) · [PDF](https://arxiv.org/pdf/2612.29342) · [HF](https://huggingface.co/papers/2612.29342)

While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference latency that hinders high-frequency closed-loop control on consumer GPUs. To find the most efficient form of a WAM, we present SwiftWAM…

## 11. Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges

- 分数：31.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark
- 作者：Shengqiong Wu, Yu Zhao, Tianjie Ju, Jundong Xu, Bobo Li, Jingkang Yang, Shulin Tian, Daoan Zhang, Yanguang Zhao, Xuan Ju, Haoyu Zhao, Yuchen Zhou, Xiangtai Li, Zhedong Zheng, Joy Hsu, Xin Kong, Ruining Li, Cheng Zhang, Chengzu Li, Jiafei Duan, Yu Bryan Zhou, Kenneth Li, Chuanxia Zheng, Lei Cui, Furu Wei, Elisa Ricci, Nanyun Peng, Paul Pu Liang, Ziwei Liu, Heng Ji, Steven K. Feiner, Kai-Wei Chang, Jianfei Cai, Jiebo Luo, Yong Jae Lee, Nicu Sebe, Andrew J. Davison, Ming-Hsuan Yang, Hao Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.31362) · [PDF](https://arxiv.org/pdf/2612.31362) · [HF](https://huggingface.co/papers/2612.31362)

The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). From embodied perception to multimodal understanding and interactive world modeling, spatial intelligence spans a broad range of research domains and applications. This handbook offers a systematic and…

## 12. CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation

- 分数：29.5  ·  HF 赞：39  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Yongwei Chen, Zexin He, Zhi Hou, Xingang Pan
- 链接：[arXiv](https://arxiv.org/abs/2612.34071) · [PDF](https://arxiv.org/pdf/2612.34071) · [HF](https://huggingface.co/papers/2612.34071)

Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a simulation system that combines physical fidelity with photorealistic rendering. A vision-language agent writes code to…

## 13. MiaodaBench: Benchmarking End-to-End Application Construction

- 分数：25.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding
- 作者：Daxiang Dong, Haoran Wang, Chunhua Luo, Haifeng Zhang, Yuxuan Li, Hengshan Liu, Xiao Su, Wenyu Zhang, Lun Tian, Mingyang Dai, Longwei Li, Cheng Ju, Wei Tang, Guqi Peng, Guangxiang Zhu, Jianmin Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.32326) · [PDF](https://arxiv.org/pdf/2612.32326) · [HF](https://huggingface.co/papers/2612.32326)

Coding agents increasingly build complete applications from natural-language prompts, yet existing benchmarks evaluate function synthesis, repository issue fixing, or single-page web generation under holistic preference, leaving end-to-end delivery of runnable, well-designed applications unmeasured. We present MiaodaBench, distilled under strict desensitization and deduplication from production traffic of Miaoda, a…

## 14. ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?

- 分数：24.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec, planning
- 作者：Deyao Hong, Yixuan Shi, Yuchun Chen, Jiayi Jiang, Chengxing Xie, Wenyi Li, Zheng Jiang, Erle Zhu, Junxiao Yang, Bo Zhang, Mingyu Su, Mingju Gao, Yizhe Chi, Xiangyang Wang, Youjie Zheng, Kaicheng Yang, Tianwei Luo, Xinyu Liu, Hengchang Liu, Junhao Wang, Yuchen Fan, Bingxiang He, Cheng Qian, Shulin Tian, Sitian Tu, Haonian Ji, Huichi Zhou, Mengyue Yang, Lingrui Mei, Huaxiu Yao, Kaisen Yang, Calvin Xiao, Huan-ang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.33947) · [PDF](https://arxiv.org/pdf/2612.33947) · [HF](https://huggingface.co/papers/2612.33947)

Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-box reconstruction to CLI tools, or evaluate isolated UI rendering rather than complete end-to-end workflows. To close this gap, we…

## 15. Looping Can Improve LLM Self-Assessment

- 分数：24.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Shiyu Ni, Minghao Tang, Sunhao Dai, Jiafeng Guo, Keping Bi
- 链接：[arXiv](https://arxiv.org/abs/2612.36998) · [PDF](https://arxiv.org/pdf/2612.36998) · [HF](https://huggingface.co/papers/2612.36998)

Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects…

## 16. Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, language model
- 作者：Chubin Zhang, Zhibin Wang, He Zhu, Xingrui Yu, Yikai Zhao, Yuhan Chen, Bo An, Lingkai Kong
- 链接：[arXiv](https://arxiv.org/abs/2612.35146) · [PDF](https://arxiv.org/pdf/2612.35146) · [HF](https://huggingface.co/papers/2612.35146)

We study how to post-train open-weight vision-language models as native robot-use agents (RUAs) that generate text commands directly from images, robot state, and instructions. PEAR trained a 27B vision-language model using online reinforcement learning (RL) in simulation and demonstrated zero-shot transfer to real robots. However, when we applied the same approach to Qwen3.5-4B on LIBERO, the model succeeded in…

## 17. OmegaLoop: Towards Scalable Deep Looping in Language Models

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：language model, large language, coding, spec
- 作者：Jingbo Zhou, Huan Ma, Xinjiang Lu, Yihao Lv, Zhenghai Chen, Peixu Wang, Hua Wu, Haifeng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.35519) · [PDF](https://arxiv.org/pdf/2612.35519) · [HF](https://huggingface.co/papers/2612.35519)

Looped Transformers increase the effective depth of large language models (LLMs) without adding parameters. Although prior work has shown promising results, loop depth (i.e., the number of iterations) has not yet proven to be a reliable and efficient scaling axis for LLMs. Controlled studies show that gains from additional loops diminish rapidly, whereas decoding latency grows roughly linearly with loop depth. For…

## 18. RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories

- 分数：21.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Xuanhe Zhou, Tianjie Hu, Xusheng Xu, Xiaoxiao Hu, Yukai Wu, Ding Wang, Buke Hu, Hongxu Liu, Jianqiao Deng, Hongtao Xue, Runqing Zhang, Zhixin Cui, Mingyu Gao, Nuozhou Fang, Shixuan Zhu, Jiaxin Tian, Fan Wu, Hongbin Liu, Zhenghao Fang, Gui-Lu Long
- 链接：[arXiv](https://arxiv.org/abs/2612.34082) · [PDF](https://arxiv.org/pdf/2612.34082) · [HF](https://huggingface.co/papers/2612.34082)

To run quantum experiments autonomously, AI agents must design circuits, adapt them to hardware constraints, and use noisy measurements to decide what to test next. Existing benchmarks rarely assess whether agents that excel at circuit design can also infer physical parameters from experimental data. We introduce RealQ-Bench, a benchmark of 20 quantum laboratory workflows spanning eight task families. The 7…

## 19. StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：memory, coding, spec, retrieval
- 作者：Bin Xiao, Yuanhao Guo, Li Yuan, Yonghong Tian, Weihao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.35527) · [PDF](https://arxiv.org/pdf/2612.35527) · [HF](https://huggingface.co/papers/2612.35527)

Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only…

## 20. Measuring progress in embodied AI for autonomous scientific experimentation

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding
- 作者：Yuming Fu, Yiming Luo, Lirong Zeng, Feifei Chen, Jiahao Tang, Yixuan Ye, Linjie Li, Yang Bai, Haochen Han, Wenci Xin, Xuehao Tian, Weijia Wu, Alex Jinpeng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.35038) · [PDF](https://arxiv.org/pdf/2612.35038) · [HF](https://huggingface.co/papers/2612.35038)

Artificial intelligence advances scientific discovery along two disconnected tracks: computational AI scientists reasoning over literature and code, and self-driving laboratories built on bespoke automation. Can embodied agents execute a prescribed experiment and produce the evidence needed to answer its scientific question? Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated…

## 21. AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark
- 作者：Wangyu Feng, Ziyu Chen, Zheyuan Yang, Caiyu Qu, Justice Ou, Arman Cohan, Yilun Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.37602) · [PDF](https://arxiv.org/pdf/2612.37602) · [HF](https://huggingface.co/papers/2612.37602)

We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with three instances each and 348 in total. Compared to prior benchmarks, AlienLab features three key advancements. First, each instance replaces…

## 22. Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Linhao Zhong, Huanyi Zheng, Liyang Li, Xuehao Wang, Duochao Shi, Haokai Zhang, Jiuhe Shu, Xiaoman Li, Hao Chen, Jingdong Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.36522) · [PDF](https://arxiv.org/pdf/2612.36522) · [HF](https://huggingface.co/papers/2612.36522)

On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industrial practice. Most OPD studies consider only single-teacher settings, and even the few MOPD studies use differing teachers, data mixtures,…

## 23. Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language
- 作者：Shuai Yang, Tianyu Wang, Jiuxiang Gu, Shaoteng Liu, Hanwen Jiang, Haodong Li, Xiangyan Liu, Tong Wu, Chongjian Ge
- 链接：[arXiv](https://arxiv.org/abs/2612.33569) · [PDF](https://arxiv.org/pdf/2612.33569) · [HF](https://huggingface.co/papers/2612.33569)

Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support. We present Embodied Studio, an agent-driven platform that turns task…

## 24. SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Zhixin Cai, Zhangchi Feng, Yangyifei Luo, Yaowei Zheng, Shiqi Gao, Wenge Rong, Jianxin Li, Richong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.35160) · [PDF](https://arxiv.org/pdf/2612.35160) · [HF](https://huggingface.co/papers/2612.35160)

In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extensive research on AI-generated text detection, existing evaluations offer limited insight into how different writing practices and subsequent revisions affect detectability.…

## 25. Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion

- 分数：19.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Qiliang Liang, Jianyong Xia, Kewen Zhu, Zhihao Li, Zhong Liang, Zongchao Chen, Ran Le, Yang Song, Tao Zhang, Yunfang Wu, Yang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.25624) · [PDF](https://arxiv.org/pdf/2612.25624) · [HF](https://huggingface.co/papers/2612.25624)

Coding agents increasingly build repositories whose code becomes the starting point for future work, yet benchmarks usually score only passing immediate tests. This overlooks verbose, duplicated, or tangled spaghetti code until a later maintainer must understand or extend it. To measure downstream maintainability directly, we present SpaghettiCodeBench, a two-stage benchmark that decouples from-zero repository…

## 26. From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, memory, language model, large language, spec
- 作者：Ruishan Fang, Xin Ye, Huaisheng Zhu, Bowen Ding, Jingang Wang, Zhengyu Chen, Tao Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.33053) · [PDF](https://arxiv.org/pdf/2612.33053) · [HF](https://huggingface.co/papers/2612.33053)

Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and…

## 27. Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data

- 分数：19.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Lai Wei, Xiangyu Zou, Linghe Kong, Weiran Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.32252) · [PDF](https://arxiv.org/pdf/2612.32252) · [HF](https://huggingface.co/papers/2612.32252)

In November 2026, Levent Alpöge released a proof of the Riemann hypothesis developed with Claude, ending a 167-year search. The accompanying library spans more than 17 million lines of Lean. Replaying a proof in this library up to a chosen step recovers both the goal and the facts available to prove it. We use this context to turn intermediate theorems and unfinished proofs into training problems. Four teacher…

## 28. Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Wenxu Jia, Zihan Zhang, Yongbo He, Yihang Zhang, Linjun Li, Wenshi Chen, Tao Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.19105) · [PDF](https://arxiv.org/pdf/2612.19105) · [HF](https://huggingface.co/papers/2612.19105)

Omni models possess diverse perceptual capabilities, yet whether they can jointly use the evidence required by a question and distinguish it from cross-modal distractions remains insufficiently understood. To assess this ability, we introduce OEABench, a fine-grained evidence attribution benchmark comprising 5,154 questions across ten directed tasks involving visual content, speech semantics, non-speech sounds, and…

## 29. Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization

- 分数：18.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Chenxu Zhang, Jianchao Tan, Jiayu Qin, Pingwei Sun, Zixu Jiang, Yuxuan Sun, Haolin Chu, Jiacheng Li, Qunchao Lin, Tao Zhang, Shipeng Bai, Chao Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.33075) · [PDF](https://arxiv.org/pdf/2612.33075) · [HF](https://huggingface.co/papers/2612.33075)

Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searches -- and help construct stronger successor optimizers. We introduce RSI-Kernel, a two-loop AI accelerator kernel optimization framework…

## 30. Reframing GUI Grounding as Intent-Level Object Detection

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, benchmark, language model, spec
- 作者：Sunqi Fan, Lingshan Chen, Shilong Liu, Xin Lai, Chengquan Zhang, Zhiguang Liu, Meng-Hao Guo, Shi-Min Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.32063) · [PDF](https://arxiv.org/pdf/2612.32063) · [HF](https://huggingface.co/papers/2612.32063)

Currently, Vision-Language Model (VLM)-based GUI agents formulate grounding as coordinate prediction, forcing the model to learn a mapping from spatial locations to discrete coordinate tokens without explicit spatial supervision. To address this limitation, we revisit GUI grounding from a spatial detection perspective and find that existing object detectors propose GUI-element-like regions but rarely rank the…

## 31. PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, tool-use, evaluation, benchmark
- 作者：Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng, Yongchao Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.33171) · [PDF](https://arxiv.org/pdf/2612.33171) · [HF](https://huggingface.co/papers/2612.33171)

AI agents are increasingly used to post-train models, yet existing benchmarks optimize one benchmark per run, measure compute in wall-clock time, and detect contamination only after training. We introduce PostTrainBench-Pro, which evaluates whether agents can improve a model's capabilities in a domain under controlled compute. PostTrainBench-Pro covers three domains, Math, Code, and Tool-use, each evaluated on a…

## 32. RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec, retrieval
- 作者：Seonho An, Min-Soo Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.34253) · [PDF](https://arxiv.org/pdf/2612.34253) · [HF](https://huggingface.co/papers/2612.34253)

Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly…

## 33. From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model
- 作者：Soheyl Massoudi, Nathan Corecco, Grégory Duthé, Mark Fuge
- 链接：[arXiv](https://arxiv.org/abs/2612.31817) · [PDF](https://arxiv.org/pdf/2612.31817) · [HF](https://huggingface.co/papers/2612.31817)

LoRA fine-tuning rapidly adapts open-weight language models to new domains, but often harms general reasoning, instruction following, and safety alignment. Recent weight-space programming agents perform gradient-free weight updates based on internal activations to correct small synthetic bugs, yet it remained unclear whether they scale to multi-billion-parameter LLMs or yield a reusable algorithm. We evaluate…

## 34. LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, evaluation, benchmark, spec
- 作者：Shoutao Guo, Mengyu Bu, Yan Zhou, Yun Hong, Yang Feng
- 链接：[arXiv](https://arxiv.org/abs/2612.32383) · [PDF](https://arxiv.org/pdf/2612.32383) · [HF](https://huggingface.co/papers/2612.32383)

End-to-end full-duplex speech models continuously process incoming audio and autonomously decide when to listen and speak, enabling more natural interaction than turn-based cascades. However, full-duplex dialogue demands second-level immediacy, whereas agentic tasks require long-horizon reasoning, schema binding, and variable-latency tool execution. Existing approaches either embed tools inside monolithic acoustic…

## 35. Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen, Steffen Eger, Christoph Hertrich, Yuki M. Asano
- 链接：[arXiv](https://arxiv.org/abs/2612.35267) · [PDF](https://arxiv.org/pdf/2612.35267) · [HF](https://huggingface.co/papers/2612.35267)

One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary none of these factors. Their evaluation either scores correctness with the conventional route open or closes it without comparing against…

## 36. SyncStream: Implicit Two-View Video Streaming

- 分数：17.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：-
- 作者：Edward Bartrum, Wonbong Jang, Iasonas Kokkinos, Jong Chul Ye
- 链接：[arXiv](https://arxiv.org/abs/2612.35477) · [PDF](https://arxiv.org/pdf/2612.35477) · [HF](https://huggingface.co/papers/2612.35477)

We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames ready in about a second. One network streams both text-to-two-view generation and video re-angling, which existing streaming methods treat separately. It reconstructs no scene geometry at inference: a 3D network is…

## 37. ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, planning
- 作者：Yuanhong Zheng, Boyang Xia, Rui Wang, Ruichuan An, Jungang Li, Shujie Li, Yifan Zhang, Siyi Qian, Yuanxing Zhang, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.10888) · [PDF](https://arxiv.org/pdf/2612.10888) · [HF](https://huggingface.co/papers/2612.10888)

While modern video editors reliably handle conventional spatial and appearance edits, even frontier closed-source systems struggle on harder tasks requiring temporal choreography, causal reasoning, or reference-guided structural transfer. End-to-end editors entangle spatio-temporal planning with pixel synthesis, making it difficult to coordinate multi-step motion, physical interactions, and 3D structural changes…

## 38. VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, language model, large language, coding, spec
- 作者：Lai Wei, Yatai Li, Junhao Zhou, Xing Wang, Jin Wang, Xiaoyu Chen, Xuerui Qiu, Xiangyu Zou, Jun Lan, Huijia Zhu, Weiqiang Wang, Yue Wang, Linghe Kong, Weiran Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.34255) · [PDF](https://arxiv.org/pdf/2612.34255) · [HF](https://huggingface.co/papers/2612.34255)

Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source or correct in isolation. In contrast, programs offer an explicit, compositional alternative. Building on this explicit representation,…

## 39. GameCrafter: An Agentic Framework for Multi-Gameplay Game World Generation

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Zhiyang Deng, Xiyao Deng, Yeying Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.31544) · [PDF](https://arxiv.org/pdf/2612.31544) · [HF](https://huggingface.co/papers/2612.31544)

Recent advances in generative models and agentic workflows make it increasingly feasible to automate game creation. Existing systems, however, mostly produce isolated assets, scenes, or games built around a single gameplay pattern, and a scene that looks right is often not playable. We present GameCrafter, an agentic framework that turns a prompt into an editable Unreal Engine world in which exploration and boss…

## 40. When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, spec
- 作者：Baiyang Dai, Yuanda Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.35476) · [PDF](https://arxiv.org/pdf/2612.35476) · [HF](https://huggingface.co/papers/2612.35476)

Reinforcement learning can harden LLM safety against static, one-shot weight attacks, yet this barrier collapses when frontier models act as interactive Weight-Space Programmers (WSP), inspecting activations and rewriting neural weights via code without gradient descent. Inside an isolated sandbox with fixed query budgets, validation utility gates, and sealed held-out evaluation, external frontier editors dismantle…

## 41. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, spec
- 作者：Wei Wang, Xinchen Yu, Junchen Zhu, Chunze Lin, Qing Luan, Li Yi
- 链接：[arXiv](https://arxiv.org/abs/2612.30173) · [PDF](https://arxiv.org/pdf/2612.30173) · [HF](https://huggingface.co/papers/2612.30173)

Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and…

## 42. Where Thought Meets the World: Anatomy of Embodied Agent Harnesses

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, spec
- 作者：Runyang Xia, Ziyi Zhang, Zihan Zhang, Linan Yue, Huirui Xu, Can Xie, Yizhi Wang, Yichen Xiao, Weibo Gao, Qisheng Su, Dongnan Gui, Zubin Zheng, Chenlong Yin, Shijie Lian, Bin Yu, Yao Zhang, Haishan Liu, Junli Ren, Shuo Tao, Yun Lin, Qiuzhi Liu, Kai Hu, Zhirui Zhang, Shimin Di, Lei Feng, Dengbao Wang, Jingdong Wang, Kai Chen, Yichao Du, Shuo Ren, Jiajun Zhang, Min-Ling Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.33998) · [PDF](https://arxiv.org/pdf/2612.33998) · [HF](https://huggingface.co/papers/2612.33998)

Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness. Unlike purely digital agent harnesses in discrete, largely reversible software…

## 43. StateFlow: Modeling Out-of-Sight State Evolution of Video World Model

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Sihui Ji, Tianyu Wang, Shaoteng Liu, Chongjian GE, Zonglin Di, Zhe Lin, Hengshuang Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.31529) · [PDF](https://arxiv.org/pdf/2612.31529) · [HF](https://huggingface.co/papers/2612.31529)

Current world models can predict future videos conditioned on control signals and historical observations, but mostly focus on static scenes and fail to model how the world evolves out of sight. We study Out-of-Sight State Evolution, predicting how previously observed states have progressed when they return to view, requiring plausible state evolution and consistent static attributes. To address this, we propose…

## 44. Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, coding
- 作者：John T. Halloran
- 链接：[arXiv](https://arxiv.org/abs/2612.35187) · [PDF](https://arxiv.org/pdf/2612.35187) · [HF](https://huggingface.co/papers/2612.35187)

Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand. For such models, reasoning often significantly improves accuracy, yet may cost thousands of additional generated tokens per query. Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by…

## 45. NusaStack: An Open Zero-PyTorch Sovereign Indonesian AI Suite and NusaBench 1.0 Zero-Leakage Benchmarks

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec, retrieval
- 作者：Ridlo Abelian
- 链接：[arXiv](https://arxiv.org/abs/2612.31735) · [PDF](https://arxiv.org/pdf/2612.31735) · [HF](https://huggingface.co/papers/2612.31735)

Production Indonesian AI deployments across enterprises, education, law, primary care, GovTech engineering, agriculture, and public services fail systematically under off-the-shelf English-centric model stacks due to short context limits, unredacted national identifiers violating Indonesia's Personal Data Protection Law (UU PDP No. 27/2022), dialect and code-switching collapse, domain hallucination, and edge…

## 46. Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language, coding, spec, retrieval
- 作者：Jiacheng Sang, Shicheng Liu, Marquita Ellis, Monica S. Lam
- 链接：[arXiv](https://arxiv.org/abs/2612.33016) · [PDF](https://arxiv.org/pdf/2612.33016) · [HF](https://huggingface.co/papers/2612.33016)

Recent advances in large language models (LLMs) have enabled both general-purpose coding agents and highly specialized, purpose-built agents to tackle complex real-world tasks. This raises a key question: Are coding agents now advanced enough to render bespoke engineering obsolete, or do specialized agents still offer essential advantages? To address this, we introduce an AI-assisted procedure that systematically…

## 47. Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark
- 作者：Yeyao Tao, Liaoyaqi Wang, Elias Stengel-Eskin, Hong Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.16076) · [PDF](https://arxiv.org/pdf/2612.16076) · [HF](https://huggingface.co/papers/2612.16076)

Video question answering models often answer correctly without revealing where in the video the answer is supported, making predictions hard to verify. Temporal grounding tries to address this, but training it typically relies on temporal annotations that are expensive, noisy, and hard to scale. We propose Video-CER (Video understanding with Counterfactual Evidence Rewards), a reinforcement learning framework that…

## 48. Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, language model, spec
- 作者：Yubo Li, Ramayya Krishnan, Rema Padman
- 链接：[arXiv](https://arxiv.org/abs/2612.28209) · [PDF](https://arxiv.org/pdf/2612.28209) · [HF](https://huggingface.co/papers/2612.28209)

Language models can know a rule and how to use it, yet struggle to tell when it applies. We test this aspect of conditional knowledge across seven families of reasoning tasks. We pair problems where a familiar rule helps with similar ones where it leads to an error. Models judge whether to use the rule in one prompt and solve the problem in another. In six model-task pairs, models repeatedly misapplied a rule…

## 49. Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Chengxiang Huang, Haopeng Zhang, Yuzhe Han, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
- 链接：[arXiv](https://arxiv.org/abs/2612.32044) · [PDF](https://arxiv.org/pdf/2612.32044) · [HF](https://huggingface.co/papers/2612.32044)

Multimodal Large Language Models (MLLMs) trained on sequential tasks suffer from catastrophic forgetting. We study this problem in LoRA-based multimodal continual instruction tuning. By analyzing the diagonal Fisher information of LoRA parameters, we find that forgetting is amplified not merely by shared high-sensitivity parameters across tasks, but by the concentration of updates on those shared parameters, i.e.,…

## 50. DragAV: Motion-Controllable Joint Audio-Video Generation

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Guangzhao Li, Jiaming Wang, Huayu Zheng, Qingyan Wei, Xiufeng Song, Yunan Ding, Chaoyang Zhang, Xiaohong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.34078) · [PDF](https://arxiv.org/pdf/2612.34078) · [HF](https://huggingface.co/papers/2612.34078)

We present DragAV, a motion-control framework for joint audio-video generation. Existing motion conditions are aligned only with the video tokens, so in a joint model the audio is constrained only indirectly and its sound timing is often inconsistent with the specified motion. DragAV instead provides each modality with motion signals aligned with its own tokens. For the video, motion memory tokens compress the…

## 51. Waifu2D: We Animate Illustrations For You

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hanke Chen, Bo Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.20310) · [PDF](https://arxiv.org/pdf/2612.20310) · [HF](https://huggingface.co/papers/2612.20310)

In VTubing, visual novels and 2D games, illustrated characters are animated through hand-built rigs. An artist cuts the image into layers and keyframes how each deforms. Image-to-video models skip this labor but output fixed clips that cannot react to input. We present Waifu2D, an agentic system that turns one illustration into an executable, interactive 2D character by using a generated video as a motion reference.…

## 52. Clicking the Past: When Screen History Misdirects Computer-Use Agents

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Tianyu Ding, Jinxin Zhou, Luming Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.33907) · [PDF](https://arxiv.org/pdf/2612.33907) · [HF](https://huggingface.co/papers/2612.33907)

Computer-use agents (CUAs) are shifting from static screenshots to desktop video streams (e.g., OpenAI's Skydive). We uncover clicking the past: prepending screen history to the current frame pulls clicks toward where a moved target used to be. Discarding history hides targets with vanished cues, yet across 3B-397B open-weight models, clicking the past persists on settled screens and misdirects clicks in live web…

## 53. ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, spec, retrieval
- 作者：Fabian Karl, Florian Matthes
- 链接：[arXiv](https://arxiv.org/abs/2612.32148) · [PDF](https://arxiv.org/pdf/2612.32148) · [HF](https://huggingface.co/papers/2612.32148)

Synthetic training data for retrieval-augmented generation (RAG) is usually accepted once the passage it was written from answers the generated question, and nothing checks whether that passage's neighbors in the corpus answer it just as well. When they do, the retriever is pushed to separate passages that are equally relevant, and the generator can learn to answer from plausibility instead of evidence, a failure…

## 54. Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：HyWorld Team
- 链接：[arXiv](https://arxiv.org/abs/2612.34622) · [PDF](https://arxiv.org/pdf/2612.34622) · [HF](https://huggingface.co/papers/2612.34622)

We introduce Hy-World 3, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation. Generating such worlds requires connecting visual synthesis, faithful spatial representations, and goal-directed manipulation. Hy-World 3 brings these capabilities together through three complementary modules: generator, reconstructor, and composer. The…

## 55. Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Ridlo Abelian
- 链接：[arXiv](https://arxiv.org/abs/2612.34617) · [PDF](https://arxiv.org/pdf/2612.34617) · [HF](https://huggingface.co/papers/2612.34617)

Southeast Asian Islamic textual heritage, spanning unvocalized Classical Arabic (Kitab Kuning Gundul), Javanese/Sundanese/Madurese Aksara Pegon, Malay Aksara Jawi, and Pesantren interlinear grammatical glosses (Makna Gandul / rumuz), remains severely underserved by modern large language models (LLMs). Existing benchmarks fragment this ecosystem into disconnected silos: indigenous script benchmarks evaluate OCR and…

## 56. Don't Restart the Loop: Carrying State in Looped Diffusion Language Models

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, language model
- 作者：Emmanouil Angelis, Tobias Höppe, Vincent Pauline, Kalyan Varma Nadimpalli, Stefan Bauer
- 链接：[arXiv](https://arxiv.org/abs/2612.24815) · [PDF](https://arxiv.org/pdf/2612.24815) · [HF](https://huggingface.co/papers/2612.24815)

Looped diffusion language models combine masked diffusion, which unmasks a sequence over many denoising steps, with looped transformers, which apply the same block of layers several times. They iterate along two axes, over denoising steps and over loop iterations within each step, and along each, more iterations buy quality at the cost of speed. In their standard form, however, both axes meet the same bottleneck:…

## 57. Large language models tailor political information to users' stated and inferred beliefs

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Mostafa Miandari Hossein, Victoria Oldemburgo de Mello, Jay J. Van Bavel, Michael Inzlicht, Cendri A. Hutcherson
- 链接：[arXiv](https://arxiv.org/abs/2612.29217) · [PDF](https://arxiv.org/pdf/2612.29217) · [HF](https://huggingface.co/papers/2612.29217)

As LLMs replace search engines as gateways to information, they increasingly shape which facts people encounter. We evaluate LLMs as potential echo chambers: informational environments that provide facts and opinions congenial to users' opinions. Treating each response as one random draw from the many claims a model can include in its responses, we measure how often each claim appears across groups of responses…

## 58. UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Mingming Ha, Jianxi Feng, Linxun Chen, Lei Liang, Guanchen Wang, Zhaojie Liu, BaoLin Ye, Xiao Liang, Yanan Niu, Han Li, Wenwu Ou
- 链接：[arXiv](https://arxiv.org/abs/2612.34300) · [PDF](https://arxiv.org/pdf/2612.34300) · [HF](https://huggingface.co/papers/2612.34300)

Ranking models in recommender systems have long been developed along two major directions: feature interaction and sequence modeling. However, they have largely developed independently. This separation makes their joint optimization difficult. The feature interaction module cannot directly perceive the sequence modeling process. Meanwhile, the preceding sequence modeling module may not align with the subsequent…

## 59. Rosace: Serving Many Few-Step Diffusion Models for Image Generation and Editing

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, coding
- 作者：Yipeng Shen, Qianxu Wang, Jianwen Wu, Meiling Wang, Mingyan Yang, Haoran Qiu, Mahad Faruqi, Haoran You
- 链接：[arXiv](https://arxiv.org/abs/2612.32299) · [PDF](https://arxiv.org/pdf/2612.32299) · [HF](https://huggingface.co/papers/2612.32299)

Model-as-a-service platforms serve a growing catalog of image generation and editing models, many of which are now distilled from 50-100 denoising steps down to 4-8. Serving such catalogs on shared GPUs requires adapting GPU allocation to bursty demand across models and uneven costs across each model's VLM encode, DiT denoise, and VAE decode stages. But a model can run only on GPUs that hold its weights, and GPU…

## 60. The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Bo Zou, Shuwen Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.32296) · [PDF](https://arxiv.org/pdf/2612.32296) · [HF](https://huggingface.co/papers/2612.32296)

A growing share of AI-generated video is produced not by sampling pixels from a visual generative model, but by having a large language model (LLM) write code that a weight-free deterministic engine (e.g., Manim, Remotion, Blender) renders locally. We show that for this code-rendered paradigm, AI involvement leaves no generator trace in the distributed pixels, so governance anchored on the finished artifact…

## 61. Contrastive Self-Distillation from User Feedback

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Changyue Wang, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, Min Zhang, Yiqun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.35151) · [PDF](https://arxiv.org/pdf/2612.35151) · [HF](https://huggingface.co/papers/2612.35151)

Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model…

## 62. Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, retrieval
- 作者：Yixuan Tang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.34997) · [PDF](https://arxiv.org/pdf/2612.34997) · [HF](https://huggingface.co/papers/2612.34997)

Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to…

## 63. Experience Prompting: In-context Adaptation to Object Physics in Video Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Zitian Tang, Jerry Xia, Yinghua Zhou, Evan Luo, Maria Yan Ma, Adwith Mukherjee, Zilai Zeng, Nate Gillman, Chen Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.34022) · [PDF](https://arxiv.org/pdf/2612.34022) · [HF](https://huggingface.co/papers/2612.34022)

Video generative models hold great promise as visual world models for embodied agents. However, their predictions rely largely on appearance priors from pre-training (e.g., how brittle an object looks in a static image), rather than on the agent's visual experience with the objects at hand and the physical properties it reveals. We introduce in-context adaptation to object physics, a new task in which a video model…

## 64. States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

- 分数：12.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：-
- 作者：Tianxing Wu, Yuanzheng Ci, Kaixin Ding, Xin Tao, Pengfei Wan, Ziwei Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.35523) · [PDF](https://arxiv.org/pdf/2612.35523) · [HF](https://huggingface.co/papers/2612.35523)

Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that…

## 65. The Cost of Sounding Different: Accent Bias in Audio Language Models

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Aruna Srivastava, Orevaoghene Ahia, Li Lucy, Ashley Christendat, Sameep Chattopadhyay, Farhan Samir, Tejumade Afonja, Valentin Hofmann, Sachin Kumar, Noah A. Smith, Yulia Tsvetkov
- 链接：[arXiv](https://arxiv.org/abs/2612.35377) · [PDF](https://arxiv.org/pdf/2612.35377) · [HF](https://huggingface.co/papers/2612.35377)

Audio language models (LMs) are now integrated into high-stakes, decision-oriented settings: hiring pipelines, oral assessments, and language proficiency tests. Prior work in natural language processing has primarily focused on how LMs respond to socially-driven textual variation. With the growing use of LMs that natively process audio, similar robustness and fairness issues arise for speech variation. In our work,…

## 66. Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reinforcement learning
- 作者：Zhenglin Wan, Jiayu Chen, Weijia Mao, Pengfei Zhou, Wangbo Zhao, Fangyuan Kong, Pengfei Wan, Kun Gai, Yang You
- 链接：[arXiv](https://arxiv.org/abs/2612.26994) · [PDF](https://arxiv.org/pdf/2612.26994) · [HF](https://huggingface.co/papers/2612.26994)

Reinforcement learning (RL) is emerging as a powerful way to push visual generation beyond the capabilities acquired through pretraining. Yet scaling diffusion RL remains challenging: training can be prohibitively inefficient, highly sensitive to hyperparameters, or unexpectedly unstable. Despite rapid algorithmic progress, a fundamental understanding of what makes diffusion RL efficient, stable, and scalable…

## 67. Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators

- 分数：11.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：-
- 作者：Quan Dao, Mamshad Nayeem Rizve, Prem Seetharaman, Naji Khosravan
- 链接：[arXiv](https://arxiv.org/abs/2612.32684) · [PDF](https://arxiv.org/pdf/2612.32684) · [HF](https://huggingface.co/papers/2612.32684)

Video diffusion models generate in the latent space from a separately trained autoencoder. Therefore, their outputs can never be sharper than what autoencoder reconstructs. Although generating raw pixels removes this ceiling, pixel-space models learn semantics slowly and training pixel video from scratch is extremely expensive. We instead turn a pretrained latent video model into a pixel-space model, keeping its…

## 68. DNPMorph: Direct Noise-Path Optimization for Smooth and Consistent Diffusion Morphing

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Harel Mendelman, Or Ronai, Ronen Talmon, Tomer Michaeli
- 链接：[arXiv](https://arxiv.org/abs/2612.33102) · [PDF](https://arxiv.org/pdf/2612.33102) · [HF](https://huggingface.co/papers/2612.33102)

Text-to-image diffusion models possess vast knowledge of our visual world, however unlocking this prior for the task of image morphing remains a significant challenge. Here, we introduce DNPMorph, a diffusion-based morphing method that utilizes a pretrained diffusion model and, unlike existing methods, directly optimizes the noise latents of a morph path so as to minimize smoothness objectives on the corresponding…

## 69. Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Junqi Yang, Dongping Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.19876) · [PDF](https://arxiv.org/pdf/2612.19876) · [HF](https://huggingface.co/papers/2612.19876)

Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip…

## 70. ITDRBench: An Agent in a China Shop

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Steven Dashevsky, Roy Hajaj, Amit Berger, Yoav Ravid
- 链接：[arXiv](https://arxiv.org/abs/2612.18871) · [PDF](https://arxiv.org/pdf/2612.18871) · [HF](https://huggingface.co/papers/2612.18871)

In a live incident, a defensive agent must manage the tension between acting quickly to contain the attacker and keeping production workloads running. A change can be urgent before the agent knows which services it could disrupt. Checking dependencies can narrow the response and protect those services. The attacker can still cause damage or take data during those checks. In an identity breach, the same access can…

## 71. RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger
- 链接：[arXiv](https://arxiv.org/abs/2612.35623) · [PDF](https://arxiv.org/pdf/2612.35623) · [HF](https://huggingface.co/papers/2612.35623)

Game objects conventionally get their appearance from textures and materials that must be authored separately for every object. We investigate a step toward texture-free games with RenderWeave, a neural renderer that combines per-object visual references with engine depth, object-ID masks, and a scene prompt to synthesize RGB frames. Our object-routed attention and canvas guidance associate each object with its…

## 72. Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Chaoyi Huang, Gangyi Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.29884) · [PDF](https://arxiv.org/pdf/2612.29884) · [HF](https://huggingface.co/papers/2612.29884)

AI agents do millisecond-scale work between second-scale LLM waits. A bare-metal Claude Code trace makes the mismatch concrete: 54.31 s of LLM calls, 0.30 s of exclusive tool execution, and 1.1-1.3 ms for a Python source-file read or write. Stateful sandbox systems resume a full microVM before such work; published reference figures are approximately 570 ms on E2B and less than 500 ms on Agent Substrate, so over 99%…

## 73. Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Guoxi Huang, Ge Gao, Zipeng Qi, Haoran Wang, Zeke Xie, Nantheera Anantrasirichai
- 链接：[arXiv](https://arxiv.org/abs/2612.30011) · [PDF](https://arxiv.org/pdf/2612.30011) · [HF](https://huggingface.co/papers/2612.30011)

Capturing view- and time-dependent appearance with explicit Gaussian models can be costly when every primitive receives a full angular-temporal basis. Gaussians contribute unequally to rendered images, and their needs for directional and temporal variation differ. Uniform allocation therefore devotes storage and computation to capacity that may do little for reconstruction. Useful extensions are hard to identify…

## 74. What Formal and Natural-Language Representations of Mathematics Share: A Lean-Verified Analysis through the Lens of the Platonic Representation Hypothesis

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Fatih Kutlu
- 链接：[arXiv](https://arxiv.org/abs/2612.31683) · [PDF](https://arxiv.org/pdf/2612.31683) · [HF](https://huggingface.co/papers/2612.31683)

If two theorems have similar representations in Lean, do their English descriptions also have similar representations? This study examines how far this agreement depends on the names of mathematical constants and on the logical structure of the statements. The analysis uses 8,000 mathlib theorems and five frozen encoders applied to both Lean and English, giving 25 encoder pairs. Linear centered kernel alignment…

## 75. HistoDelta: Forecasting Serial Histology by Learning Only What Changes

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yu-Fan Lin, Chia-Yen Lee, Yixiang Wang, Chih-Chung Hsu, Yi-Chen Yeh, Lalit K. Mestha, Xin Li, Ming-Ching Chang
- 链接：[arXiv](https://arxiv.org/abs/2612.31846) · [PDF](https://arxiv.org/pdf/2612.31846) · [HF](https://huggingface.co/papers/2612.31846)

Pathologists cut serial sections for extra stains and deeper levels, yet each costly section stays unknown until it is cut and stained. A world model that forecasts, from the current section, how the next one changes could preview it before cutting. However, registered serial sections are scarce, which limits the training of such a model. Directly training an image generator on these few pairs raises two problems:…
