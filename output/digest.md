# 每日 AI 论文

生成时间：2026-12-25 06:00 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents

- 分数：36.0  ·  HF 赞：206  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, evaluation, benchmark
- 作者：Heng You, Jinyi Liu, Haoran Li, Yuanliang Zhu, Hao Wei, Xiaoyong Chen, Qiyu Wu, Dong Li, Yan Zheng, Jianye Hao
- 链接：[arXiv](https://arxiv.org/abs/2612.37536) · [PDF](https://arxiv.org/pdf/2612.37536) · [HF](https://huggingface.co/papers/2612.37536)

Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the…

## 2. EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works

- 分数：35.0  ·  HF 赞：38  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Heqing Yang, Yang Yi, Zitong Bai, Xuanyu Yin, Fengjiao Chen, Zhe Tang, Qi Lv, Minzhe Niu, Ziwen Wang, Xuezhi Cao, Linjiang Huang, Si Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.34004) · [PDF](https://arxiv.org/pdf/2612.34004) · [HF](https://huggingface.co/papers/2612.34004)

Scalable pretraining and self-improvement of foundation models are promising approaches to embodied generalization, but current benchmarks rely on abundant task-specific fine-tuning that may mask or even harm generalization. In this work, we decompose embodied generalization into 10 controlled dimensions and introduce EmbodiGrade with three evaluation tracks for few-shot, zero-shot, and in-context learning (ICL).…

## 3. ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM

- 分数：34.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model, spec
- 作者：Mingfei Lu, Xixuan Hao, Zinuo Li, Xichong Zhang, Zhuo Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.32186) · [PDF](https://arxiv.org/pdf/2612.32186) · [HF](https://huggingface.co/papers/2612.32186)

Hybrid language models interleave fixed-size linear recurrence with softmax attention to bound long-context KV-cache memory during serving. Yet evicting historical KV entries while retaining valid recurrent states drives hybrid models into severe repetition loops, whereas pure-attention controls remain stable. Across nine hybrid families, we find that a zero initial linear state maps any boundary word to a shared…

## 4. Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning

- 分数：34.0  ·  HF 赞：63  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Chengxiang Huang, Haopeng Zhang, Yuzhe Han, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
- 链接：[arXiv](https://arxiv.org/abs/2612.32044) · [PDF](https://arxiv.org/pdf/2612.32044) · [HF](https://huggingface.co/papers/2612.32044)

Multimodal Large Language Models (MLLMs) trained on sequential tasks suffer from catastrophic forgetting. We study this problem in LoRA-based multimodal continual instruction tuning. By analyzing the diagonal Fisher information of LoRA parameters, we find that forgetting is amplified not merely by shared high-sensitivity parameters across tasks, but by the concentration of updates on those shared parameters, i.e.,…

## 5. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?

- 分数：32.0  ·  HF 赞：204  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yuxuan Zhang, Yiwen Xie, Haoxiang Cao, Shaoyong Li, Hao Zhang, Dingjie Song, Junwen Miao, Tianlin Qu, Xinyang Bai, Yuxuan Wu, Jiarong Liang, Songcheng Cai, Qiulin Shang, Qiqi Lin, Rui-Jie Zhu, Cong Wei, Ruoxi Ning, Ziyang Wu, Yubo Wang, Cheng Luo, Haowen Xue, Yanfu Chen, Yulin Qiu, Liya Zhu, Zonglin Wu, Yipeng Zhu, Xinrui Qin, Xiangchao Chen, Zelin Zhao, Zining Huang, Yueyang Wang, Zehao Jin, Wenlong Deng, Jingyuan Zhang, Mingyang Gao, Jingzhe Ding, Xingwei Qu, Jiajun Shi, Keming Wu, Ziyan Jiang, Weicheng Gu, Xian Wu, Xueguang Ma, Wentao Ma, Yi Lu, Yuyu Zhang, Jimmy Lin, Haodong Duan, Rui Meng, Ge Zhang, Dongfu Jiang, Wenhu Chen, Ping Nie, Shen Yan, Kelsey R. Allen
- 链接：[arXiv](https://arxiv.org/abs/2612.39766) · [PDF](https://arxiv.org/pdf/2612.39766) · [HF](https://huggingface.co/papers/2612.39766)

Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that matches its appearance and behavior. The agent can revisit the reference website throughout development but has no access to its source code.…

## 6. Parallelizing Flows for One-Pass Action Generation

- 分数：32.0  ·  HF 赞：93  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Kangye Ji, Yanze Zou, Hanyun Cui, Zhijian Fang, Yuzhi Huang, Jingyan Jiang, Chenglei Wu, Yuan Meng, Zhi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.37079) · [PDF](https://arxiv.org/pdf/2612.37079) · [HF](https://huggingface.co/papers/2612.37079)

Flow-based robot policies generate high-quality actions, yet iterative denoising bottlenecks their closed-loop responsiveness. Existing methods accelerate generation by reducing computation, sacrificing either generality or quality. We instead scale test-time computation within a single forward pass, denoising multiple timesteps in parallel. Such parallelism, however, conflicts with the sequential nature of…

## 7. Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence

- 分数：32.0  ·  HF 赞：54  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Venus Team, Weizhi Chen, Sunhao Dai, Yong Deng, Jigang Ding, Changlong Gao, Xuanang Gao, Zhangxuan Gu, Yuan Guo, Weitong Huang, Jianrong Jiang, Runze Li, Changle Qu, Shuheng Shen, Xinyan Shi, Minghao Tang, Qiao Tong, Guoqing Wang, Wei Wang, Xiaofeng Wu, Hexiong Yang, Changshuo Zhang, Yunzhu Zhang, Beitong Zhou, Jing Zhou, Shiwen Cui, Xinhao Deng, Xiaohu Du, Yanrui Du, Yue Fang, Zichun Guo, Chunya Liu, Yuxuan Liu, Jianan Ma, Hongliang Mao, Yuqi Qing, Shuo Shao, Wujun Shi, Yuhao Sun, Qiwen Wang, Ming Wen, Jialin Wu, Zhuoer Xu, Zihan Yan, Kun Yang, Sibo Yi, Shenglin Yin, Yitong Zhang, Zhe Zhao, Jinzhen Lin, Nanjun Yu, Wenliang Zeng, Lianrun Zhang, Changhua Meng, Weiqiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.39625) · [PDF](https://arxiv.org/pdf/2612.39625) · [HF](https://huggingface.co/papers/2612.39625)

As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal and capability regressions. We introduce Agent-Venus, a family of intrinsically safe Mixture-of-Experts agents (Agent-Venus-125BA6B and…

## 8. LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation

- 分数：32.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, spec
- 作者：Shuqi Lu, Hongwang Xiao, Hui Wang, Haotian Liu, Angxiao Yue, Chaofan Li, Si Cheng, Rong Liu, Minghui Jiang, Hongteng Xu, Qiwei Ye, Zheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.34691) · [PDF](https://arxiv.org/pdf/2612.34691) · [HF](https://huggingface.co/papers/2612.34691)

Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we still lack a rigorous test of whether they can conduct end-to-end scientific discovery in human genetics.   We introduce LiveGeneBench, a…

## 9. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate

- 分数：30.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：agent, evaluation
- 作者：Guanxu Chen, Qihao Lin, Jingyi Yang, Xiaoya Lu, Xuhao Hu, Bo Zhang, Xia Hu, Zhuan Shi, Jing Shao
- 链接：[arXiv](https://arxiv.org/abs/2612.39353) · [PDF](https://arxiv.org/pdf/2612.39353) · [HF](https://huggingface.co/papers/2612.39353)

We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting…

## 10. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

- 分数：29.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, memory, coding
- 作者：Guangyang Wu, Zhibin Qin, Wenting Luan, Xiufeng Song, Wenzhen Li, Xinchao Wang, Yongbin Zheng, Xiaohong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.38306) · [PDF](https://arxiv.org/pdf/2612.38306) · [HF](https://huggingface.co/papers/2612.38306)

Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it ships. A robot's world offers neither and has no undo, so robot-use agents learn by trial and error on the robot and largely relearn in every…

## 11. Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation

- 分数：28.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Yifan Yang, Yanlin Jin, Bowen Yang, Yunliang Wang, Zishuo Li, Zhaowen Zhou, Changtao Miao, Zhao Zhang, Qun Zhang, Yingtian Xu, Bo Zhang, Zhe Li, Kai Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.37032) · [PDF](https://arxiv.org/pdf/2612.37032) · [HF](https://huggingface.co/papers/2612.37032)

Human egocentric video captures dexterous manipulation at scale. Robots learning from it need supervision for hand-object approach, contact onset, and changes in tactile response during contact. Touch-AoE unifies this supervision using measured geometry and touch. We define the Ego Hand Interface (EHI) to represent hand pose, a surface interaction field (SIF), contact, and relative tactile response on a shared hand…

## 12. Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization

- 分数：27.0  ·  HF 赞：26  ·  来源：huggingface
- 兴趣命中：evaluation, language model, large language
- 作者：Lixin Wu, Yunfei Liu, Qiao Cheng, Yitao Duan
- 链接：[arXiv](https://arxiv.org/abs/2612.36232) · [PDF](https://arxiv.org/pdf/2612.36232) · [HF](https://huggingface.co/papers/2612.36232)

Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam…

## 13. See2Work: Benchmarking Working Agents in Realistic Visual Workspaces

- 分数：27.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Zhen Fang, Xinyu Liu, Zhiming Zhang, Yiran Zhu, Qisheng Su, Haodong Li, Yongxuan Lv, Ziyan Liu, Kou Shi, Yixuan Ye, Zehui Chen, Lin Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39200) · [PDF](https://arxiv.org/pdf/2612.39200) · [HF](https://huggingface.co/papers/2612.39200)

AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and produce structured deliverables that satisfy professional requirements. We introduce See2Work, a benchmark of 120 visual working tasks…

## 14. WorldVerse: Any Views To Compose, One World To Traverse

- 分数：25.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：memory, coding
- 作者：Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39578) · [PDF](https://arxiv.org/pdf/2612.39578) · [HF](https://huggingface.co/papers/2612.39578)

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile…

## 15. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations

- 分数：25.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark
- 作者：Cheng Yang, Youjin Wang, Kun Liu, Haiyuan Wan, Xiang Liu, Yufei Lu, Taiheng Pan, Jieheng Zhang, Xingguo Xu, Xiao Sun, Xiaoying Tang, Jiaxuan Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.31967) · [PDF](https://arxiv.org/pdf/2612.31967) · [HF](https://huggingface.co/papers/2612.31967)

Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capability inside standalone foundation models or wires prompted agents into temporary chat pipelines with fixed roles. While…

## 16. MoRA-World: A World Robots Can Practice In

- 分数：24.0  ·  HF 赞：8  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, evaluation, coding
- 作者：Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.40964) · [PDF](https://arxiv.org/pdf/2612.40964) · [HF](https://huggingface.co/papers/2612.40964)

Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and…

## 17. PixRenderer: VAE-Free Streaming Generative Reference Rendering

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface + arxiv
- 兴趣命中：memory
- 作者：Guian Fang, Dongyue Lu, Shengju Qian, Hanlin Chen, Dixuan Lin, Junchao Huang, Lutao Jiang, Yuchao Gu, Xin Wang, Mike Zheng Shou
- 链接：[arXiv](https://arxiv.org/abs/2612.41443) · [PDF](https://arxiv.org/pdf/2612.41443) · [HF](https://huggingface.co/papers/2612.41443)

Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with the colours of the…

## 18. ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS

- 分数：22.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang
- 链接：[arXiv](https://arxiv.org/abs/2612.38455) · [PDF](https://arxiv.org/pdf/2612.38455) · [HF](https://huggingface.co/papers/2612.38455)

Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel primitives that amplify minor cross-view depth errors into double surfaces, floaters, and out-of-memory failures, whereas dense self-attention in…

## 19. JevBot: Embodied Decision Models as Efficient Robot-Use Agents

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model
- 作者：Tianshan Zhang, Arsh Chawla, Akira Zhao, Yue Yang, Hao Tang, Zeyu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.38446) · [PDF](https://arxiv.org/pdf/2612.38446) · [HF](https://huggingface.co/papers/2612.38446)

Robot-use agents (RUAs) operate a robot in the way that computer-use agents operate a computer: a vision-language model observes the camera images and decides the next move. However, recent RUAs reason for thousands of tokens before every move, so a single round takes seconds even on a datacenter GPU. We present JevBot, an RUA built on a decision model that generates no text: in each round, it answers eight choice…

## 20. LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, coding, spec
- 作者：Yin Xie, Yunyao Yan, Weisong Liu, Feilong Tang, Zijun Li, Kaicheng Yang, Yize Liu, Weiyang Jin, Xinjie Zhang, Xiaoyi Zhang, Xiangru Chen, Yifei Shen, Han Wang, Senqiao Yang, Ming Hu, Xiang An, Manyuan Zhang, Liangchen Liu, Ruqi Huang, Zheyu Yang, Zhangquan Chen, Yuwei Niu, Bin Qin, Zimin Ran, Sihan Xu, Zerui Chen, Xiuwei Zhao, Changrui Chen, Dehua Song, Keming Wu, De Song, Mengdi Xu, Zongyuan Ge, Ziwei Liu, Ziyong Feng, Jiankang Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.38897) · [PDF](https://arxiv.org/pdf/2612.38897) · [HF](https://huggingface.co/papers/2612.38897)

High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous perception during response generation. To this end, we present LLaVA-OneVision-2.5 (OV2.5), a family of 4B and 9B multimodal models that unify…

## 21. Memor: Scaling Flexible Memory Decoding for Spatial Intelligence

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：memory, benchmark, coding, spec
- 作者：Nikhil Keetha, Yuchen Zhang, Johannes Schönberger, Duncan Zauss, Manuel Lopez-Antequera, Mehar Khurana, Darshil Jariwala, Minsik Jeon, Saksham Sharma, Jay Karhade, Omar Alama, Lorenzo Bertoni, Linfei Pan, Kevin Sheridan, Khiem Vuong, Jensen Zhou, Christian Richardt, Peter Hedman, Samuel Rota Bulò, Shubham Tulsiani, Sebastian Scherer, Wenshan Wang, Deva Ramanan, Peter Kontschieder
- 链接：[arXiv](https://arxiv.org/abs/2612.38632) · [PDF](https://arxiv.org/pdf/2612.38632) · [HF](https://huggingface.co/papers/2612.38632)

Models for spatial intelligence are largely built per task, yet they share one computation: they encode images into a latent scene memory and read it out. Since many of these tasks depend on camera motion and metric 3D structure, we ask: can pose and geometry pretraining alone produce one memory that serves them all? We answer with Memor, in which any task can read the same memory with its own queries, ranging from…

## 22. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent, tool use, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei, Yizhou Wang, Dayiheng Liu, Hongsheng Li, Shuai Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.41332) · [PDF](https://arxiv.org/pdf/2612.41332) · [HF](https://huggingface.co/papers/2612.41332)

Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use…

## 23. Nesterov Policy Optimization

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, language model, large language, spec
- 作者：Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, Tengchao Lv, Zhiliang Peng, Shaohan Huang, Li Dong, Lei Cui, Furu Wei
- 链接：[arXiv](https://arxiv.org/abs/2612.41057) · [PDF](https://arxiv.org/pdf/2612.41057) · [HF](https://huggingface.co/papers/2612.41057)

Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In…

## 24. Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Thomas De Min, Dawid J. Kopiczko, Stéphane Lathuilière, Elisa Ricci, Massimiliano Mancini, Yuki M. Asano
- 链接：[arXiv](https://arxiv.org/abs/2612.38888) · [PDF](https://arxiv.org/pdf/2612.38888) · [HF](https://huggingface.co/papers/2612.38888)

Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two…

## 25. Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, spec, planning
- 作者：Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Zixuan Duan, Yucheng Wang, Qi Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.39604) · [PDF](https://arxiv.org/pdf/2612.39604) · [HF](https://huggingface.co/papers/2612.39604)

Instruction-guided video editing requires modifying target content while preserving unrelated structure and motion across time. Existing methods edit directly in pixel or latent space, packing 3D geometry, physical dynamics, and multi-step planning implicitly into neural weights. As a result, they struggle under viewpoint changes, physics-grounded edits, and multi-instruction edits, and leave errors hard to inspect…

## 26. Understanding Active Perception in MLLM-Based Robot Policies

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, planning
- 作者：Sohyun An, Tong Xie, Cho-Jui Hsieh
- 链接：[arXiv](https://arxiv.org/abs/2612.20083) · [PDF](https://arxiv.org/pdf/2612.20083) · [HF](https://huggingface.co/papers/2612.20083)

General-purpose multimodal large language models (MLLMs) have emerged as promising robot policies, yet their ability to perform reliable robotic manipulation remains limited. Despite evolving visual information needs during manipulation, existing MLLM-based robot policies predominantly rely on predefined viewpoints. In this work, we explore active perception as part of the MLLM's decision-making process, allowing…

## 27. SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, benchmark, language model, large language, spec
- 作者：Sicheng Yang, Hongqiu Wang, Haipeng Zhou, Fei Song, Jiashu Xu, Rui Tang, Long Bai, Guang Yang, Nassir Navab, Yike Guo, Lei Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.39464) · [PDF](https://arxiv.org/pdf/2612.39464) · [HF](https://huggingface.co/papers/2612.39464)

Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model…

## 28. Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Wei Cao, Hao Zhang, Jiapeng Tang, Yuxuan Xue, Yulun Wu, Yingying Li, Ning Yu, Yaoyao Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.41441) · [PDF](https://arxiv.org/pdf/2612.41441) · [HF](https://huggingface.co/papers/2612.41441)

Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has a domain gap,…

## 29. WAM Beats VLA on Most Tasks in a Controlled Comparison

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark, spec
- 作者：Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.41454) · [PDF](https://arxiv.org/pdf/2612.41454) · [HF](https://huggingface.co/papers/2612.41454)

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter…

## 30. Imagining: Text-Only Training for Streaming Omni-Modal Interaction

- 分数：19.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Haolin He, Zheqi Dai, Yuan Feng, Kexin Huang, Yudi Shi, Qi Chen, Dongchao Yang, Ziyue Jiang, Qize Yang, Hangrui Hu, Yunfei Chu, Qiuqiang Kong
- 链接：[arXiv](https://arxiv.org/abs/2612.38500) · [PDF](https://arxiv.org/pdf/2612.38500) · [HF](https://huggingface.co/papers/2612.38500)

A streaming omni interaction model (SOIM) processes audio, video, audio-visual, or text input chunk by chunk. After each chunk, the SOIM decides whether to reply in text or remain silent. Learning to stay silent for long intervals and respond proactively requires diverse, precisely annotated streaming data. For example, a user may ask a question long before it can be answered. A single user query can also prompt the…

## 31. Memory as Program: Should Agents Run Their Experience Instead of Rereading It?

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, memory, retrieval
- 作者：Tianyi Tang, Yuyang Li, Jie-Jing Shao, Haiyan Yin
- 链接：[arXiv](https://arxiv.org/abs/2612.38570) · [PDF](https://arxiv.org/pdf/2612.38570) · [HF](https://huggingface.co/papers/2612.38570)

Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values.…

## 32. Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark
- 作者：Shuyao Xu, Xinyu Zhu, Wei-Lin Chen, Zhepei Wei, Rongcan Pei, Kunjun Li, Tongyan Hu, Bryan Hooi, Yu Meng
- 链接：[arXiv](https://arxiv.org/abs/2612.38896) · [PDF](https://arxiv.org/pdf/2612.38896) · [HF](https://huggingface.co/papers/2612.38896)

Language agents are increasingly deployed in complex environments, and every deployment leaves behind trajectories. Rebuilding the environment for post-training, as reinforcement learning requires, is often impractical: it may be proprietary, involve real users, or be too expensive to run again. Environment-free learning, which improves an agent from these trajectories alone, is therefore an important problem. A…

## 33. Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Xiaoyang Yi, Wei Zhang, Qi Guo, Xiang Zeng, Tong Niu, Yuge Huang, Jian Liu, Weiqiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.32047) · [PDF](https://arxiv.org/pdf/2612.32047) · [HF](https://huggingface.co/papers/2612.32047)

Human understanding ranges from reading subtle changes in expression and posture to interpreting behavior in complex social settings. Multimodal large language models can describe an event in considerable detail yet struggle to give a coherent account of each participant's actions. We address this gap with Identity-Aware Human Understanding, a framework that takes the individual as its unit of analysis and relates a…

## 34. Polyphase Looped Language Models

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：reasoning, language model
- 作者：Zekun Wang, Shijie Geng, Huiyuan Chen, Chuanneng Sun, Zekai Wang, Yingqiang Ge
- 链接：[arXiv](https://arxiv.org/abs/2612.39608) · [PDF](https://arxiv.org/pdf/2612.39608) · [HF](https://huggingface.co/papers/2612.39608)

A language model can be viewed as a latent-variable model that infers a latent state from the context and decodes the next token from it. Looped language models use looping as an inductive bias for this inference. They apply one block of layers to the latent state repeatedly, so that the state converges before the next token is decoded, in the hope of better reasoning. No matter how many rounds the loop runs, the…

## 35. Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：benchmark, language model, coding
- 作者：Wanshui Gan, Jinghao Yan, Kaixu Chen, Xinyu Lian, Qiao Yu, Junjie Liu, Jinlong Jiang, Yingxiang Xu, Xueyuan Wei, Yixuan Yang, Xudong Xu, Peizhou Cao, Tao Lu, Linna Yin, Zhaoyang Lyu, Tianfan Xue, Bin Zhao, Chunhua Shen, Weinan Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39846) · [PDF](https://arxiv.org/pdf/2612.39846) · [HF](https://huggingface.co/papers/2612.39846)

We introduce Spatial Coding First Exam, a benchmark for evaluating the native spatial coding capabilities of vision-language models (VLMs) in metric space. The benchmark assesses the ability of VLMs to reconstruct real-world scenes as executable 3D programs across driving, indoor, and tabletop environments, jointly evaluating geometric, semantic, and visual fidelity. Our results show that GPT-6.3 Astra, given a…

## 36. SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者：SingVL Team, Yichen Bai, Jialun Cai, Zhihao Chen, Liangbo He, Yan Hong, Lan Li, Siyuan Li, Wei Li, Yan Li, Zongyi Li, Zhongcai Lyu, Chuanbiao Song, Taoyang Wang, Chao Xu, Zeyu Yan, Xiaofei Yin, Linhan Cao, Xinran Duan, Yatai Li, Zhiheng Li, Ziheng Peng, Haozhan Shen, Lai Wei, Beibei Zhang, Yunxiang Zhang, Yujie Zhou, Jun Lan, Weiqiang Wang, Shuheng Zhou, Huijia Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.33738) · [PDF](https://arxiv.org/pdf/2612.33738) · [HF](https://huggingface.co/papers/2612.33738)

General multimodal competence can coexist with weak local perception, temporal reasoning, perturbed-text recognition, and domain-knowledge application. Improving these abilities separately does not ensure that a single model can use them together. We present SingVL, a unified multimodal model that preserves general capabilities while strengthening and integrating specialist abilities in perception, reasoning, and…

## 37. B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, coding, spec
- 作者：Francesca Stefano, Francesco Zanichelli, Dietmar Jannach
- 链接：[arXiv](https://arxiv.org/abs/2612.36801) · [PDF](https://arxiv.org/pdf/2612.36801) · [HF](https://huggingface.co/papers/2612.36801)

Recommender systems (RS) research is dominated almost entirely by Business-to-Consumer (B2C) benchmarks, such as e-commerce and media streaming, partly because of the wide availability of public datasets in these domains. The Business-to-Business (B2B) domain remains comparatively unexplored, largely because inter-and intra-company transactional data are highly proprietary and no comparable public datasets exist. To…

## 38. Session Master Kit: Running a Long-Lived Autonomous Loop

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, context window, language model, large language, coding
- 作者：Leszek Sliwko
- 链接：[arXiv](https://arxiv.org/abs/2612.39690) · [PDF](https://arxiv.org/pdf/2612.39690) · [HF](https://huggingface.co/papers/2612.39690)

Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from…

## 39. DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, planning
- 作者：Haobo Li, Yanhong Zeng, Zeyu Lou, ZePeng Lin, Haoran Qian, Qin Zhao, Zhihao Xie, Yujun Shen, Zhipeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39173) · [PDF](https://arxiv.org/pdf/2612.39173) · [HF](https://huggingface.co/papers/2612.39173)

Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation. In these settings, a prediction is useful only if it faithfully reflects the consequences of the given actions. We observe that pretrained ACWMs frequently violate this requirement: under identical…

## 40. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Hongbo Zhao, Fanhu Zeng, Mingkun Yang, Fei Zhu, Zhibo Yang, Shuai Bai, Gaofeng Meng, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39741) · [PDF](https://arxiv.org/pdf/2612.39741) · [HF](https://huggingface.co/papers/2612.39741)

Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important…

## 41. Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark
- 作者：Zhuoyu Wu, Wenhui Ou, Qinchen Wu, Mingze Sun, Pei-Sze Tan, Wenqi Fang, Raphaël C. -W. Phan
- 链接：[arXiv](https://arxiv.org/abs/2612.39286) · [PDF](https://arxiv.org/pdf/2612.39286) · [HF](https://huggingface.co/papers/2612.39286)

Endoscopic polyp segmentation models are commonly trained as still-image segmenters, yet their clinical deployment faces video-style failures caused by camera displacement, motion blur, transient defocus, and quality fluctuation. Static augmentation can diversify appearances, but it still treats each manual mask as an isolated supervision event. We propose MEPVA, a motion-cued pseudo-video augmentation framework…

## 42. From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao, Weipeng Zhong, Qiao Yu, Yunsong Zhou, Jiafei Cao, Chunhua Shen, Guang Chen, Bo Dai, Zhaoyang Lyu
- 链接：[arXiv](https://arxiv.org/abs/2612.39800) · [PDF](https://arxiv.org/pdf/2612.39800) · [HF](https://huggingface.co/papers/2612.39800)

Recent advances in 3D generation have enabled high-quality object synthesis, yet most generated assets remain static, limiting their use in physical simulation and embodied learning. A simulation-ready articulated asset must specify not only its geometry and appearance, but also how its components are organized, how they move, and which physical properties govern their interactions. Existing approaches often recover…

## 43. Roll-JEPA: Compressing the World Without Losing Control

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Fan Yang, Yuting Su, Yuncheng You, Zesen Gan, Fugui Fan, Ningyuan Zhao, Xiaobo Wang, Peiguang Jing
- 链接：[arXiv](https://arxiv.org/abs/2612.37438) · [PDF](https://arxiv.org/pdf/2612.37438) · [HF](https://huggingface.co/papers/2612.37438)

Learning compact representations for robot manipulation requires suppressing task-irrelevant variation while preserving information essential for control. We introduce Roll-JEPA, a simple and efficient Joint-Embedding Predictive Architecture for implicit representation compression. Roll-JEPA jointly optimizes two complementary objectives. Future prediction encourages compactness by suppressing unpredictable…

## 44. Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning
- 作者：Stephanie Milani, Zhicheng Zhang, Nicholay Topin, Lirong Xia, Fei Fang
- 链接：[arXiv](https://arxiv.org/abs/2612.32469) · [PDF](https://arxiv.org/pdf/2612.32469) · [HF](https://huggingface.co/papers/2612.32469)

An unaddressed challenge in interpretable reinforcement learning (RL) is to enable AI agents to integrate preference feedback into the policy generation process. Existing methods collect feedback only after training is complete, neglecting opportunities to inform the learning process. To address this gap, we propose a novel framework to align interpretable policies with human feedback during training. Our framework…

## 45. Omni-Agent: Harnessing Agents for Any Modality

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Hao Fei, Mingyang Hao, Tianjie Ju, Bobo Li, Shengqiong Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.35524) · [PDF](https://arxiv.org/pdf/2612.35524) · [HF](https://huggingface.co/papers/2612.35524)

The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open almost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM…

## 46. DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, coding
- 作者：Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin, Silvano Galliani, Christoph Vogel, Sunghwan Hong, Marc Pollefeys
- 链接：[arXiv](https://arxiv.org/abs/2612.35478) · [PDF](https://arxiv.org/pdf/2612.35478) · [HF](https://huggingface.co/papers/2612.35478)

Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves sub-pixel precision but fails to scale to dense correspondences and relies on heuristic, discrete track building. We present DMap, a framework that bridges frozen foundation representations with efficient dense…

## 47. ALBUM: Asset Localization By Unified Matching

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：spec, retrieval
- 作者：Huachen Gao, Xin Zhang, Youjia Zhang, Sibo Wu, Wending Zhou, Binbin Liu, Anpei Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39740) · [PDF](https://arxiv.org/pdf/2612.39740) · [HF](https://huggingface.co/papers/2612.39740)

We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial…

## 48. SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow

- 分数：12.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：-
- 作者：Taekhyun Park, Minseop Kim, Sunghyun Sim, Hyerim Bae
- 链接：[arXiv](https://arxiv.org/abs/2612.38982) · [PDF](https://arxiv.org/pdf/2612.38982) · [HF](https://huggingface.co/papers/2612.38982)

Visual world models still believe in Platonic Forms. A latent state is treated as an Idea, an essence of its own (svabhāva), prior to and apart from the actions it serves. Yet we uncover a Rank--Control Paradox, where states with higher effective rank or linear probe R^2 can yield worse control, because control depends on how a state relates to action. The paradox points to Nāgārjuna, for whom nothing has an…

## 49. OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Zhongrui Gui, Junyu Xie, Tengda Han, Weidi Xie, Andrew Zisserman
- 链接：[arXiv](https://arxiv.org/abs/2612.35372) · [PDF](https://arxiv.org/pdf/2612.35372) · [HF](https://huggingface.co/papers/2612.35372)

Active speaker detection (ASD) determines speaking activity from pre-extracted face tracks, while active speaker localization (ASL) additionally locates speakers through a cascaded detection, tracking, and classification pipeline. We present OmniSpeak, a unified framework that jointly localizes visible speakers and predicts their speaking activity directly from full-frame video. Building on the observation that…

## 50. Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Kazuki Fujii, Hayate Iso, Yueying Li, Pavani Majety, Pantea Zardoshti, Zichao Yue, Shreya Gupta, Rahul Raman, Akash Mehra, Parth Mannan, Terry Kong, Jon Barker, Vitaly Kurin, Jorge Albericio Latorre, Preyesh Dalmia, Jonathan Raiman, Saurabh Mishra, Ashwath Aithal, Mohammad Shoeybi, Bita Darvish Rouhani
- 链接：[arXiv](https://arxiv.org/abs/2612.39594) · [PDF](https://arxiv.org/pdf/2612.39594) · [HF](https://huggingface.co/papers/2612.39594)

Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness (W_{max}), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We formalize how the node ratio shifts…

## 51. The Geometry of Action-Induced Change in World Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, planning
- 作者：Yupu Yao, Lu Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.39633) · [PDF](https://arxiv.org/pdf/2612.39633) · [HF](https://huggingface.co/papers/2612.39633)

World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show that these two requirements need not share the same dimensionality. Counterfactual simulator probes across four visual control benchmarks reveal that immediate action-induced latent responses are locally low-dimensional…

## 52. Gated and Higher-Rank Delta Learning

- 分数：12.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Steve Ta, Yifan Zhang, Shuzhen Li, Jianyi Zhang, Hossein Valavi
- 链接：[arXiv](https://arxiv.org/abs/2612.38228) · [PDF](https://arxiv.org/pdf/2612.38228) · [HF](https://huggingface.co/papers/2612.38228)

Deep Delta Learning (DDL) corrects one key-value prediction per sublayer, leaving the residual state unchanged in directions orthogonal to the key. We derive two extensions from a common weighted ridge regression objective. In Gated Delta Learning (GDL), a ridge penalty scales the entire incoming state by γ_l=1-η_lλ_l. DDL-2 jointly corrects the r most recent predictions with an update of rank at most r. GDL-2…

## 53. Meta-Learning Adaptations for Pretrained Language Models

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Mohammed Mazin, Mishal Muneer
- 链接：[arXiv](https://arxiv.org/abs/2612.23287) · [PDF](https://arxiv.org/pdf/2612.23287) · [HF](https://huggingface.co/papers/2612.23287)

Can a language model learn a classification task from examples once and then classify new cases without reading those examples again? We train the Experience Updater, a 7.9-million-parameter network that predicts how each example should change one layer of a frozen language model. Ridge regression combines these predictions into a single update. With 32 examples per task, the updated model reaches 74.9% accuracy…

## 54. Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Chaoyi Huang, Gangyi Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.29884) · [PDF](https://arxiv.org/pdf/2612.29884) · [HF](https://huggingface.co/papers/2612.29884)

AI agents do millisecond-scale work between second-scale LLM waits. A bare-metal Claude Code trace makes the mismatch concrete: 54.31 s of LLM calls, 0.30 s of exclusive tool execution, and 1.1-1.3 ms for a Python source-file read or write. Stateful sandbox systems resume a full microVM before such work; published reference figures are approximately 570 ms on E2B and less than 500 ms on Agent Substrate, so over 99%…

## 55. CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yan Hong, Ziheng Peng, Yujie Zhou, Zhihao Chen, Jun Lan, Huijia Zhu, Weiqiang Wang, Jianfu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.38977) · [PDF](https://arxiv.org/pdf/2612.38977) · [HF](https://huggingface.co/papers/2612.38977)

When specialist models share a pretrained checkpoint, their weights reveal what changed but rarely which inputs depend on each change. Naive parameter averaging and weight-only objectives struggle when specialist updates overlap across domains and vary widely in norm, while activation-only regressions risk amplifying drift along poorly sampled directions. CalibFlow combines a weight-based proxy with prompt…

## 56. Neural Cellular Automata for Combinatorial Optimization

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Idriss Malek, Abdessalam Ed-dib
- 链接：[arXiv](https://arxiv.org/abs/2612.37874) · [PDF](https://arxiv.org/pdf/2612.37874) · [HF](https://huggingface.co/papers/2612.37874)

Popular heuristics for solving combinatorial optimization problems on graphs, such as greedy descent, simulated annealing, and Langevin-based samplers, often rely on local search and sampling methods. These methods use hand-designed rules to explore the space of feasible solutions. In contrast, neural solvers learn a distribution over the space of feasible solutions, with the goal of assigning more mass to…

## 57. State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Yiheng Sun, Huifei Wang, Yancheng Zhu, Zhenyu Li, Zebin Zhao, Yifan Yuan
- 链接：[arXiv](https://arxiv.org/abs/2612.40097) · [PDF](https://arxiv.org/pdf/2612.40097) · [HF](https://huggingface.co/papers/2612.40097)

LLM agents build on prior work, whether resuming their own tasks or collaborating with others. Natural language offers a flexible way to carry working state across stages. Yet even an agent with a perfect understanding of the past must decide what to carry forward before it knows what will matter next. Each handoff selects, compresses, and reorganizes information for the work ahead. Once the original records fall…

## 58. What does utm_source=chatgpt.com on a visit prove? Measurements on one site, December 2026

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Keisuke Watanabe
- 链接：[arXiv](https://arxiv.org/abs/2612.28568) · [PDF](https://arxiv.org/pdf/2612.28568) · [HF](https://huggingface.co/papers/2612.28568)

Public sources read the address tag utm_source=chatgpt.com on a visit as a sign that ChatGPT used the page as a source, or as proof that the link came from a ChatGPT answer. We tested whether ChatGPT added the tag to the links it displayed in conditions fixed in advance, using clicks we made ourselves on one small, new website in December 2026, with each plan written to a timestamped repository before its first ask.…

## 59. Who Is on the Pitch Matters: Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Andrei Shelopugin, Kirill Klem, Nikita Vasyukhin
- 链接：[arXiv](https://arxiv.org/abs/2612.37769) · [PDF](https://arxiv.org/pdf/2612.37769) · [HF](https://huggingface.co/papers/2612.37769)

Most models that forecast what a soccer player will do with the ball treat the players as interchangeable: two players in the same spot get the same forecast, whoever they are. Most of the few that take identity into account do it through a player ID. An ID adds one dimension per player, so it needs a lot of data for every one of them and overfits when a season or two is all there is; it also says nothing about a…

## 60. The Economic and Financial Foundational Ontology: From Economic Claims to Warranted Conclusions

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Hicham El Kaissi
- 链接：[arXiv](https://arxiv.org/abs/2612.39004) · [PDF](https://arxiv.org/pdf/2612.39004) · [HF](https://huggingface.co/papers/2612.39004)

Studies in economics and finance can use the same term for different quantities or agree on an estimate while sharing the assumption that governs its interpretation. The Economic and Financial Foundational Ontology (EFFO) connects economic propositions to their models, measurements and evidential warrants. It spans four foundations, eight core modules and 39 subject areas (1,905 classes, 493 object properties). An…

## 61. The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Jinwoo Lee, Suin Lee, Hyunjung Shim
- 链接：[arXiv](https://arxiv.org/abs/2612.33904) · [PDF](https://arxiv.org/pdf/2612.33904) · [HF](https://huggingface.co/papers/2612.33904)

3D Gaussian Splatting delivers real-time, high-fidelity view synthesis but lacks explicit object-level decomposition, limiting its use in interactive applications requiring object manipulation. Existing methods address this by attaching learnable identity features to Gaussians and optimizing them through rendered 2D masks. However, this rendering-based formulation ties object identity to image-space supervision…

## 62. Taming Topological Hallucinations in Text-to-SQL via Structural Risk Preference Optimization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Tianyu Cheng, Qun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.40621) · [PDF](https://arxiv.org/pdf/2612.40621) · [HF](https://huggingface.co/papers/2612.40621)

Even though large language models have significantly improved the accuracy of Text-to-SQL, complex real-world schemas still pose daunting challenges. Generated SQLs may contain topological hallucinations, e.g. fabricated schema entities and attributes, and disconnected join paths. The existing approaches that target these errors usually require the gold SQL of every training question, and may even need to execute…

## 63. Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Scott Fleming, Arjun Beniwal, Shreyas Bhave, Minh Phan, Nam Le, Carson Lam, Jason Alan Fries
- 链接：[arXiv](https://arxiv.org/abs/2612.40628) · [PDF](https://arxiv.org/pdf/2612.40628) · [HF](https://huggingface.co/papers/2612.40628)

When answering questions over longitudinal electronic health records (EHRs), large language models (LLMs) routinely commit errors of omission, leaving important patient history out of the response. These errors remain poorly measured because identifying them requires checking each response against the full patient record, which scales poorly and is expensive for clinicians. We developed BlindSpot, an automated,…

## 64. Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Cheng Liu, Xingyu Li, Xiaolei Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.40629) · [PDF](https://arxiv.org/pdf/2612.40629) · [HF](https://huggingface.co/papers/2612.40629)

Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects. Malicious memories can steer an agent to populate sensitive tool arguments with unauthorized values. The fundamental problem is that systems conflate the informational use of memory with authority over tool arguments. Memory…

## 65. Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Li Shi, Shipei Qu, Xuangan Xiao, Chen Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.40648) · [PDF](https://arxiv.org/pdf/2612.40648) · [HF](https://huggingface.co/papers/2612.40648)

System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models directly to privileged OS actuators on devices that hold personal messages, authentication codes, and financial accounts. We evaluate mainstream…

## 66. Do LLMs Transfer Structural Knowledge? Probing Structural Inference as a Cognitive Capability in LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Minsung Hwang, Heehyeon Kim, Kyeongryul Lee, Joyce Jiyoung Whang
- 链接：[arXiv](https://arxiv.org/abs/2612.40670) · [PDF](https://arxiv.org/pdf/2612.40670) · [HF](https://huggingface.co/papers/2612.40670)

Structural knowledge refers to relational patterns that capture an underlying organization beyond the specific entities and contexts in which those relations occur. While recent studies have examined cognitive biases and reasoning behaviors in large language models (LLMs), whether LLMs can infer such structures from natural language and transfer them across contexts remains unclear. We introduce INSTILL, a framework…

## 67. Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language, retrieval
- 作者：Taiwu Yao, Xinjie Hou, Jingqing Liang, Haiyong Guo, Yang Liu, Longxin Lin, Lin Cui
- 链接：[arXiv](https://arxiv.org/abs/2612.40671) · [PDF](https://arxiv.org/pdf/2612.40671) · [HF](https://huggingface.co/papers/2612.40671)

As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for sustained task performance. Existing memory mechanisms often retain experience as textual records, leaving agents to reconstruct executable procedures for subsequent tasks. Although executable skill libraries enable direct reuse, previously…

## 68. TorchSpec: A Framework for Disaggregated Speculative Decode Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, coding, spec
- 作者：Yubo Wang, Yinghui Liu, Qingyang Wu, Doğaç Eldenk, Yineng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.40677) · [PDF](https://arxiv.org/pdf/2612.40677) · [HF](https://huggingface.co/papers/2612.40677)

Speculative decoding is a standard technique for accelerating inference of frontier large language models. Popular draft training algorithms, such as EAGLE-3 and DFlash, require target hidden states for every token and therefore a forward pass through a model with billions to trillions of parameters. For a frontier target such as Kimi-K3, a common data recipe contains about 300K samples of up to 64K tokens. Offline…

## 69. DeRTL: Decoupling Design Reasoning from Implementation for Agentic RTL Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, spec
- 作者：Yan Tan, Xiangchen Meng, Zijun Jiang, Yangdi Lyu
- 链接：[arXiv](https://arxiv.org/abs/2612.40697) · [PDF](https://arxiv.org/pdf/2612.40697) · [HF](https://huggingface.co/papers/2612.40697)

Generating multi-module RTL designs with large language models requires consistent behavior across module boundaries. Existing LLM-based flows entangle specification reasoning with RTL implementation in a single generation step, and integration failures that propagate across modules obscure their root causes. We present DeRTL, an agentic framework that decouples design reasoning from RTL implementation through three…

## 70. BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Yixuan Tang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.40707) · [PDF](https://arxiv.org/pdf/2612.40707) · [HF](https://huggingface.co/papers/2612.40707)

Evaluating AI agents requires testing how they act in real environments, which are costly to build and verify by hand. Existing automated methods either generate static question--answer sets or rely on agents to design and check tasks from scratch, which often yields unreliable tests. We introduce BenchSage, an autonomous pipeline that turns a plain-language request into a verified agent benchmark. BenchSage…

## 71. Calibrated Refusal Optimization for Multimodal Tool-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, reasoning, benchmark, spec
- 作者：Hyemin Boo, Yeongeun Byeon, Jiyoung Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.40753) · [PDF](https://arxiv.org/pdf/2612.40753) · [HF](https://huggingface.co/papers/2612.40753)

Multimodal tool-use agents have solved complex multimodal reasoning tasks beyond their initial perceptual capabilities. However, this work shows that agentic fine-tuning can sharply degrade their ability to recognize unanswerable questions, a phenomenon we term refusal collapse. We present Rotus, a post-training calibration stage that equips existing agents, including CoF, DeepEyesV2, and Metis, with more reliable…

## 72. ORIGIN-0: Embracing Action-Centric Physical AI Pretraining

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding
- 作者：Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, Yiming Wan, Bin Zhang, Ruixiang Sun, Yi Sun, Kai Liang, Ruoyu Chen, Hua Hu, Xingtai Gui, Chuangrong Chen, Jianming Li, Hao Sun, Haokun Wang, Linjunhao Xiao, Lu Zhang, Wei Zhang, Zhaoyuan Zou, Zichao Guo, Peiliang Li, Xiaozhi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.40796) · [PDF](https://arxiv.org/pdf/2612.40796) · [HF](https://huggingface.co/papers/2612.40796)

While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction…

## 73. Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Guilong Li, Qionghua Liao, Yihong Tang, Junlin He, Binyu Yang, Chunyu Wei, Yuhuan Lu, Lijun Sun, Wei Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.40806) · [PDF](https://arxiv.org/pdf/2612.40806) · [HF](https://huggingface.co/papers/2612.40806)

Even with recent advances in reasoning capabilities, large language models (LLMs) often exhibit greedy behavior when faced with the exploration$\unicode{x2013}$exploitation (EE) dilemma, prematurely committing to the option with the highest estimated value despite substantial remaining uncertainty. To investigate the underlying mechanisms, we adapt a computational model to quantify LLM choice behavior across three…

## 74. Do LLMs Open Negotiations Like Humans? Opening Behavior, Anchoring, and Debiasing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Remigiusz Smolinski, Wolfram E. Lipp, Adrian Bauer, Peter Kesting
- 链接：[arXiv](https://arxiv.org/abs/2612.40817) · [PDF](https://arxiv.org/pdf/2612.40817) · [HF](https://huggingface.co/papers/2612.40817)

Large language models (LLMs) exhibit anchoring-like effects in negotiation, but do they open negotiations as humans do? And how do reasoning and anchoring warnings affect their behavior? We replicate and extend three published human negotiation experiments using eight LLMs, comprising 10,080 individual-decision runs and 8,640 autonomous negotiations. We examine how LLMs initiate negotiations, respond to opening…

## 75. TailNLG: A Multilingual Benchmark Addressing Verbalization of Long-Tail Entities

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, retrieval
- 作者：Lia Draetta, Michael Oliverio, Virginia Ramón-Ferrer, Pier Felice Balestrucci, Flaviana Corallo, Carlos Badenes-Olmedo, Alessandro Mazzei, Marco Antonio Stranisci, Rossana Damiano
- 链接：[arXiv](https://arxiv.org/abs/2612.40836) · [PDF](https://arxiv.org/pdf/2612.40836) · [HF](https://huggingface.co/papers/2612.40836)

Automatic verbalization of structured knowledge is a key task for making knowledge graphs accessible to non-expert users and supporting Retrieval-Augmented Generation systems. Although recent advances in Data-to-Text generation have improved multilingual coverage, little attention has been paid to potential biases in the verbalization of rare entities, frequently known as long-tail entities. In this work, we present…

## 76. OphENV: Do VLM Agents Selectively Rely on Real, Imperfect Ophthalmic Diagnostic Tools?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Zhuo Deng, Zhicheng Du, Menghui Zhang, Lan Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.40861) · [PDF](https://arxiv.org/pdf/2612.40861) · [HF](https://huggingface.co/papers/2612.40861)

Vision-language model (VLM) agents increasingly call specialist tools for clinical diagnosis, and their evaluation implicitly assumes that a successful call provides reliable evidence. Real clinical tools break this assumption: they can return plausible, well-formed results that are wrong, without reporting an error. We call these silent tool failures and ask whether agents reject them or follow them. We introduce…

## 77. DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark
- 作者：Yuxiao Cheng, Xinxin Song, Zhao Yang, Kaidi Yang, Shiyu Zhang, Jingduo Pan, Yinan Shi, Yawei Jueluo
- 链接：[arXiv](https://arxiv.org/abs/2612.40869) · [PDF](https://arxiv.org/pdf/2612.40869) · [HF](https://huggingface.co/papers/2612.40869)

Full-duplex speech models enable natural voice interaction by listening, speaking, and handling interruptions simultaneously, yet they cannot call external tools or control a live desktop GUI. Conversely, tool and GUI agents expect turn-based prompts, while cascade and foreground--background pipelines struggle with pause timing and cannot reliably halt or redirect actions mid-execution. We introduce DuplexOne, a…

## 78. How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Masatoshi Hanai, Ryo Ishikawa, Taichi Kusumi, Yuta Suzuki, Masaki Adachi, Toshihiro Hanawa, Toyotaro Suzumura
- 链接：[arXiv](https://arxiv.org/abs/2612.40874) · [PDF](https://arxiv.org/pdf/2612.40874) · [HF](https://huggingface.co/papers/2612.40874)

Self-driving laboratories aim to accelerate scientific discovery by letting AI plan and run experiments in a closed loop, which requires every instrument to be controllable by software. Existing laboratories often fall short of this requirement, because many of their instruments are operated only through a GUI for human use. The instrument PC, which runs the GUI, is kept offline and cannot accept additional…

## 79. Higher-Order Confidence Intervals for Large Language Model Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Hongfu Gao, Yiming Liu, Wang Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.40927) · [PDF](https://arxiv.org/pdf/2612.40927) · [HF](https://huggingface.co/papers/2612.40927)

Large language models (LLMs) are routinely evaluated on fixed benchmarks to understand their capabilities. Since LLM outputs are stochastic, standard errors across repeated runs of the full benchmark are often reported to quantify this variation, but they are costly and their coverage error is not quantified. In this paper, we propose Higher-Order Confidence Intervals (HOCI), a principled framework that quantifies…

## 80. Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, language model, large language, spec, retrieval
- 作者：Jinsu Ra, Sunwoong Yang, Namwoo Kang
- 链接：[arXiv](https://arxiv.org/abs/2612.40937) · [PDF](https://arxiv.org/pdf/2612.40937) · [HF](https://huggingface.co/papers/2612.40937)

Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently structured and difficult to trace. This study presents a large language model (LLM) multi-agent framework employing the house of quality (HoQ) to…

## 81. CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Peng Mi, Zhaoqing Wang, Enneng Yang, Li Shen, Tongliang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.40958) · [PDF](https://arxiv.org/pdf/2612.40958) · [HF](https://huggingface.co/papers/2612.40958)

Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex capabilities poorly understood. To bridge this gap, we introduce \textbf{CoLES}, a continual learning evaluation suite spanning six…

## 82. ComplexLU: An Evidence-Assisted Multi-Modal Dataset for Complex Land-Use Segmentation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, planning
- 作者：Guanjun Zhou, Jienan Lyu, Keyang Zhang, Yihao Gu, Junfei Gou, Yiwen Hu, Miao Yang, Jiyao Zhao, Weihuan Zheng, Runmin Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.40959) · [PDF](https://arxiv.org/pdf/2612.40959) · [HF](https://huggingface.co/papers/2612.40959)

Thematic mapping of complex land-use categories is essential for regional planning and sustainable development. However, complex functional regions exhibit diverse spatial configurations and are often characterized by multiple constituent elements, making their identification and delineation challenging using global visual features alone. We introduce ComplexLU, a high-resolution, evidence-assisted multimodal…

## 83. BenBiasEval: A Multi-Task Benchmark for Evaluating Social Bias in Language Models in Bengali

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Ajwad Abrar, Md Kamrul Hasan, Hasan Mahmud
- 链接：[arXiv](https://arxiv.org/abs/2612.40974) · [PDF](https://arxiv.org/pdf/2612.40974) · [HF](https://huggingface.co/papers/2612.40974)

We present BenBiasEval, a culturally grounded multi-task benchmark for social bias in Bengali language models. It comprises 12,000 prompts across four tasks: 9,000 natively authored Bengali question-answering prompts spanning 15 socially salient categories, and 3,000 English-to-Bengali translation prompts that probe honorific allocation, a bias channel English benchmarks have no equivalent for because Bengali marks…

## 84. EmoLoop: A Looped Vision-Language Model for Emotion Recognition and Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Zijia Song, Zhengyi Ma, Yelin Wang, Haomiao Qiu, Zitong Yu, Yan Li, Miao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.40991) · [PDF](https://arxiv.org/pdf/2612.40991) · [HF](https://huggingface.co/papers/2612.40991)

Emotion recognition and understanding require integrating expressions, behaviors, and scene context to interpret subtle, complex affective cues. However, existing emotion vision-language models (VLMs) are constrained by single-pass forward inference, limiting fine-grained perception and deep reasoning. We therefore propose EmoLoop, a looped VLM that expands representation and reasoning depth via parameter-shared…

## 85. EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Xiangjin Hu, Shaoxiong Yang, Yibo Fan, Jun Xu, Mengshu Sun, Xingyu Lu, Wen Zhang, Huajun Chen, Jun Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.41016) · [PDF](https://arxiv.org/pdf/2612.41016) · [HF](https://huggingface.co/papers/2612.41016)

Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn benchmark that supports fair, turn-by-turn comparisons of deep research agents' ability to adapt to evolving user requirements across 4…

## 86. GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language, spec
- 作者：Qiqi Wan, Jingyun Zhang, Hao Peng, Li Sun, Zhenhao Huang, Na Han, Cunli Mao, Min He, Hui Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.41017) · [PDF](https://arxiv.org/pdf/2612.41017) · [HF](https://huggingface.co/papers/2612.41017)

Multi-agent debate (MAD) has emerged as a promising paradigm for improving the reasoning capabilities of large language models. However, final decisions in existing MAD may be influenced by arguments presented with greater fluency or confidence rather than the actual correctness of reasoning. Moreover, intermediate reasoning errors are often embedded within plausible complete reasoning trajectories, making it…

## 87. Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, coding
- 作者：Haobo Fu, Weiming Liu, Zhengcheng Wang, Hanlin Yang, Xinzhe Ni, Liang Zhu, Zhe Ni, Wentao Zhou, Baofeng Zhang, Liwen Zhu, Wenkai Fang, Yingsha Xie, Xiliang Zhang, Xianliang Wang, Jiahao Wu, Zihang Ma, Xincheng Yao, Haitong Ma, Stefano V. Albrecht, Shumin Deng, Li Shen, Shuai Li, Jialin Liu, Kai Li, Junliang Xing, Fangyun Zhou, Minwen Deng, Qiang Fu, Wei Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.41022) · [PDF](https://arxiv.org/pdf/2612.41022) · [HF](https://huggingface.co/papers/2612.41022)

TypeSafe's System-1 model, Jev, matches frontier large language models (LLMs) on System-1 decision tasks at much lower cost and latency. We study LLM2Jev -- how to adapt a pretrained LLM on labeled tasks into a single-pass Jev model to maximize typed decision quality without autoregressive decoding. Since an LLM's accuracy often relies on autoregressive token-by-token reasoning, we ask whether such reasoning can be…

## 88. Manicraft: Agentic Manipulation of Articulated Objects

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding
- 作者：Fernando Julio Cendra, Shangzhe Wu, Gül Varol
- 链接：[arXiv](https://arxiv.org/abs/2612.41040) · [PDF](https://arxiv.org/pdf/2612.41040) · [HF](https://huggingface.co/papers/2612.41040)

Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent…

## 89. DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, coding
- 作者：Deyu Kong, Ping Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.41054) · [PDF](https://arxiv.org/pdf/2612.41054) · [HF](https://huggingface.co/papers/2612.41054)

Reasoning language models often continue thinking after their answers have stabilized, yet convergence does not guarantee correctness, and generating trial answers to check whether to stop adds decoding overhead and complicates state restoration in hybrid recurrent architectures. We present \textbf{DualGate}, an adaptive early-stopping framework that separates redundancy detection from correctness prediction through…

## 90. Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong
- 链接：[arXiv](https://arxiv.org/abs/2612.41068) · [PDF](https://arxiv.org/pdf/2612.41068) · [HF](https://huggingface.co/papers/2612.41068)

Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional…

## 91. Decomposing the Residue of Deletion Requests in Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, large language
- 作者：Zhimei Chen, Mu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.41075) · [PDF](https://arxiv.org/pdf/2612.41075) · [HF](https://huggingface.co/papers/2612.41075)

Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains. Recent audits show that it often can, both from items derived from the deleted entry…

## 92. FactorLLM1.0 Technical Report

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Yuehan Jin, Ziyang Xu, Kaiqi Zhong, Xiyuan Zhang, Gaochen Wu, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei, Ze Gong, Dongting Xie, Zixiao Zhao, Junqing He, Yi Pang, Zhiyi Chen, Min Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.41077) · [PDF](https://arxiv.org/pdf/2612.41077) · [HF](https://huggingface.co/papers/2612.41077)

We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt…

## 93. Role-aware clinical question answering using Large Language Models in Intensive Care: Dataset Development and Experimental Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Shweta Dayal, Ahmad Aghaebrahimian
- 链接：[arXiv](https://arxiv.org/abs/2612.41123) · [PDF](https://arxiv.org/pdf/2612.41123) · [HF](https://huggingface.co/papers/2612.41123)

Background. Existing clinical question answering (QA) systems generally provide answers without considering the professional role of the user. In an intensive care unit (ICU), physicians, nurses, and medical students have different responsibilities. Therefore, the same clinical question may require a different answer for each role. Existing clinical QA datasets lack parallel role-specific answers, and previous…

## 94. Exploring Argumentative Knowledge in LLMs through Large-Scale Materialization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language
- 作者：Martin Diller, Sarah Alice Gaggl, Yujia Hu, Abdul Rehman Huzaifa, Simon Razniewski, Doreen Straß
- 链接：[arXiv](https://arxiv.org/abs/2612.41160) · [PDF](https://arxiv.org/pdf/2612.41160) · [HF](https://huggingface.co/papers/2612.41160)

Large language models (LLMs) owe much of their success to internalized knowledge whose nature and scope remain poorly understood. This holds in particular for substantive argumentative knowledge - knowledge of arguments and counterarguments on controversial topics. Understanding the extent and quality of this knowledge is of particular interest as LLMs are increasingly used for argumentative tasks and for generating…

## 95. Evolving Agent Expertise from Conversational Feedback

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Changyue Wang, Runzhong Qiao, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, Min Zhang, Yiqun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.41207) · [PDF](https://arxiv.org/pdf/2612.41207) · [HF](https://huggingface.co/papers/2612.41207)

Deployed Large Language Model (LLM) agents accumulate extensive interaction logs in which user feedback implicitly signals where and how the model should improve. Learning from such feedback is difficult because the signal is both weak and mixed. It is weak because it arrives as free-form text with no success oracle, and because each remark covers only a fragment of what a task requires, so a reusable lesson emerges…

## 96. Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Guilong Li, Qionghua Liao, Junlin He, Hanyu Sun, Zihan Wan, Wei Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.41272) · [PDF](https://arxiv.org/pdf/2612.41272) · [HF](https://huggingface.co/papers/2612.41272)

Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods…

## 97. Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, spec
- 作者：Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich
- 链接：[arXiv](https://arxiv.org/abs/2612.41273) · [PDF](https://arxiv.org/pdf/2612.41273) · [HF](https://huggingface.co/papers/2612.41273)

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related…

## 98. Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Aymen Fakhreddine
- 链接：[arXiv](https://arxiv.org/abs/2612.41276) · [PDF](https://arxiv.org/pdf/2612.41276) · [HF](https://huggingface.co/papers/2612.41276)

We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the…

## 99. RL4BEM: a Reinforcement Learning Framework for Building Energy Management

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark
- 作者：Tiziano Tezze, Alessandro Farinelli, Alberto Castellini
- 链接：[arXiv](https://arxiv.org/abs/2612.41278) · [PDF](https://arxiv.org/pdf/2612.41278) · [HF](https://huggingface.co/papers/2612.41278)

Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial uncertainty. Reinforcement Learning (RL) can address this challenge by learning adaptive control policies that respond to changing operating…

## 100. HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, spec, retrieval
- 作者：Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li
- 链接：[arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) · [HF](https://huggingface.co/papers/2612.41283)

While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient…

## 101. Patch-Conditioned Regression Recovery from Partial Success in Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding
- 作者：Lang Hong Nguyet Anh, Ho Viet Duc Luong
- 链接：[arXiv](https://arxiv.org/abs/2612.41320) · [PDF](https://arxiv.org/pdf/2612.41320) · [HF](https://huggingface.co/papers/2612.41320)

Autonomous coding agents are typically evaluated by whether they ultimately produce a patch that resolves a software issue. Yet an agent may reach an intermediate state that is neither a complete failure nor a correct solution: its edit can fix the requested behavior while introducing regressions in functionality that previously worked. We study recovery from such states through Patch-Conditioned Regression Recovery…

## 102. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.41334) · [PDF](https://arxiv.org/pdf/2612.41334) · [HF](https://huggingface.co/papers/2612.41334)

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework…

## 103. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, retrieval
- 作者：Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, Linda O. Nichols, Sharon Bowland, Yunhe Feng, Xiaopeng Zhao, Wenjun Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.41344) · [PDF](https://arxiv.org/pdf/2612.41344) · [HF](https://huggingface.co/papers/2612.41344)

Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually…

## 104. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, memory, benchmark, planning
- 作者：Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.41368) · [PDF](https://arxiv.org/pdf/2612.41368) · [HF](https://huggingface.co/papers/2612.41368)

Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a…

## 105. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, large language, coding
- 作者：Mehmet Iscan
- 链接：[arXiv](https://arxiv.org/abs/2612.41406) · [PDF](https://arxiv.org/pdf/2612.41406) · [HF](https://huggingface.co/papers/2612.41406)

Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the…

## 106. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- 链接：[arXiv](https://arxiv.org/abs/2612.41432) · [PDF](https://arxiv.org/pdf/2612.41432) · [HF](https://huggingface.co/papers/2612.41432)

Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet…

## 107. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, retrieval
- 作者：Guanlin Mo, Kangke Cheng, Hu Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.41435) · [PDF](https://arxiv.org/pdf/2612.41435) · [HF](https://huggingface.co/papers/2612.41435)

Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a…

## 108. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, coding
- 作者：Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin, Chunyang Zhu, Zhen Guo, Zhanpeng Huang, Ranwen Jia, Caizimu Shen, Jialin Zhang, Xu Fu, Lei Ke, Zhijun Chen, Yanghao Li, Wenhao Tang, Wenbo Li, Yinuo Chen, Qi Yao, Ke Yang, Weiyang Wang, Shengbang Liu, Yufan Chen, Haoyang Yu, Tianlin Li, Quanlu Zhang, Boxun Li, Feng Gao, Chao Yu, Yu Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.41437) · [PDF](https://arxiv.org/pdf/2612.41437) · [HF](https://huggingface.co/papers/2612.41437)

Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We…

## 109. What Attention Attends to in Hyperbolic PDE Operator Learning with PITT

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Shuyang Xiang
- 链接：[arXiv](https://arxiv.org/abs/2612.39322) · [PDF](https://arxiv.org/pdf/2612.39322) · [HF](https://huggingface.co/papers/2612.39322)

Transformers such as the Physics-Informed Token Transformer (PITT) are increasingly applied to time-dependent PDEs, yet what their attention actually does, or whether it is even used, is rarely tested. Attention maps offer only correlational evidence: a model can achieve comparable accuracy while ignoring attention. We therefore intervene directly on the attention mechanism of a lightweight grid-token variant of…

## 110. Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Jyoti Leeka
- 链接：[arXiv](https://arxiv.org/abs/2612.40654) · [PDF](https://arxiv.org/pdf/2612.40654) · [HF](https://huggingface.co/papers/2612.40654)

Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries. Synthetic testing provides executable oracles, while production telemetry shows customer exposure, but neither alone connects a suspicious implementation path to a reproducible, prioritized, independently reviewed engineering change. We present Regression Scout, a deployed…

## 111. Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, coding
- 作者：Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu, Ngo Tan Vu Khanh
- 链接：[arXiv](https://arxiv.org/abs/2612.40693) · [PDF](https://arxiv.org/pdf/2612.40693) · [HF](https://huggingface.co/papers/2612.40693)

Coding agents omit security checks their repository already provides. We present code-site threat obligations (STO), a training-free defense: before the agent edits a function, an advisor reads the surrounding file and states which input is attacker-controlled and what must be enforced there. On 138 guard-reusing fixes from 110 Go, npm and PyPI projects, we measure security and behavior where no fix is needed.…

## 112. Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Yu Wang, Xiaofei Zhou, Han Yan, Baicheng Chen, Zhiyuan Zeng, Wei Xu, Yinpeng Dong, Xiaojian Li
- 链接：[arXiv](https://arxiv.org/abs/2612.40708) · [PDF](https://arxiv.org/pdf/2612.40708) · [HF](https://huggingface.co/papers/2612.40708)

Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate these questions, we introduce the Fail or Foul Benchmark (FoFBench). We construct 720 task instances from 15 base tasks by varying failure…

## 113. What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Yongkang Yang, Zhezheng Hao, Jiarui Yu, Hong Wang, Lixin Liu, Qiang Lin, Xiaoyun Liang, Hande Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.40749) · [PDF](https://arxiv.org/pdf/2612.40749) · [HF](https://huggingface.co/papers/2612.40749)

On-Policy Self-Distillation (OPSD) offers an appealing approach to improving the reasoning capabilities of large language models by leveraging privileged context, such as reference solutions or environment feedback. However, recent studies show that such context does not reliably improve reasoning and can even degrade performance. To understand the underlying mechanism of OPSD, we systematically examine how…

## 114. Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, coding, spec
- 作者：Sneha Deshmukh
- 链接：[arXiv](https://arxiv.org/abs/2612.40754) · [PDF](https://arxiv.org/pdf/2612.40754) · [HF](https://huggingface.co/papers/2612.40754)

Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting. Advice on how to split this compute comes from cost models built for large-batch serving, where reading the model weights is shared across many requests. Kinetics, a recent scaling law of this kind, notes that its conclusions may not hold for local use, where…

## 115. Are Images Necessary for Visual Safety Alignment?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Langqi Yang, Tianhang Zheng, Yuhan Li, Kedong Xiu, Mengnan Zhao, Youbang Sun, Qiaosheng Zhang, Chaochao Lu, Zhan Qin, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.40825) · [PDF](https://arxiv.org/pdf/2612.40825) · [HF](https://huggingface.co/papers/2612.40825)

Visual safety alignment for vision-language models (VLMs) typically relies on safety training images. Text-only training, by contrast, is widely assumed to transfer poorly to visual inputs without extra mechanisms to bridge the modality gap between vision and text. Here we present two findings that motivate us to rethink this assumption. First, we find that text specifies safety-relevant conditions more reliably…

## 116. Physical-Semantic Guided Underwater Image Enhancement via Label-Free Transmission Estimation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Ying Zhang, Yuquan Wu, Yali Li
- 链接：[arXiv](https://arxiv.org/abs/2612.40838) · [PDF](https://arxiv.org/pdf/2612.40838) · [HF](https://huggingface.co/papers/2612.40838)

Underwater image enhancement remains challenging due to complex degradation patterns caused by light absorption and scattering. While transmission maps can capture the spatially varying degradation, they lack real labels and are insufficient for reliable global color recovery. To address the above limitations, we propose a Physical-Semantic Guided Underwater Image Enhancement (PS-UIE) method. Specifically, for…

## 117. Predicting Chain-of-Thought Correctness from Trajectory Geometry

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Arjun Balaji
- 链接：[arXiv](https://arxiv.org/abs/2612.40886) · [PDF](https://arxiv.org/pdf/2612.40886) · [HF](https://huggingface.co/papers/2612.40886)

We ask whether the geometry of a chain-of-thought (CoT) trace, meaning how it moves through semantic space beyond its raw length, predicts whether its final answer is correct, and whether that prediction is useful in practice. Across 2,800 traces from five language models on FOLIO, GSM8K, and PrOntoQA, we extract interpretable trajectory features (transition energy, path entropy, semantic drift, loopiness,…

## 118. Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark
- 作者：Antao Xiang, Hohei Chan, Jiexin Wang, Ningning Ding, Huiping Zhuang, Deheng Ye, Mengchen Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.40912) · [PDF](https://arxiv.org/pdf/2612.40912) · [HF](https://huggingface.co/papers/2612.40912)

Diffusion policies are promising for cooperative multi-agent reinforcement learning (MARL) because they can represent multimodal joint action distributions. However, existing methods supervise only the final executed action, leaving intermediate denoising steps unguided. This causes poor coordination when agents execute their denoising processes independently. We propose DiMAC, a novel diffusion-based offline MARL…

## 119. SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec
- 作者：Yichao Fu, Chao Zhang, Wensong Bai, Hanbin Zhao, Hui Qian
- 链接：[arXiv](https://arxiv.org/abs/2612.40925) · [PDF](https://arxiv.org/pdf/2612.40925) · [HF](https://huggingface.co/papers/2612.40925)

Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary…

## 120. Improving DiskANN Search Throughput with Residual Quantization, Query-Dependent Entry Points, and Block Reuse

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Denis Zubarev, Dmitry Devyatkin, Sergey Volkov, Alexander Naumchev, Ilya Sochenkov
- 链接：[arXiv](https://arxiv.org/abs/2612.40938) · [PDF](https://arxiv.org/pdf/2612.40938) · [HF](https://huggingface.co/papers/2612.40938)

DiskANN enables approximate nearest neighbor search on datasets that exceed main memory capacity by storing the search graph on disk. We present a set of complementary extensions to DiskANN to improve search throughput, with a focus on offline batch processing. We combine residual quantization, which improves candidate distance estimates without increasing the per-vector code size, with query-dependent entry points…
