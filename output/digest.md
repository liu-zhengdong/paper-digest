# 每日 AI 论文

生成时间：2026-12-26 05:54 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

- 分数：38.0  ·  HF 赞：132  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, coding
- 作者：Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, Ruiqi Chen, Yuhang Tian, Haozhe Wang, Haotian Ren, Honglin Lin, Huanxuan Liao, Zichen Xu, Xiatao Sun, Shuo Lu, Yunyi Yang, Juanxi Tian, Runkun Chen, Liyang Li, Jianyong Xia, Guangyue Peng, Cheng Yang, Fanjunduo Wei, Shijie Guo, Ellis Xu, Qiuhe Hong, Yanjie Liang, Chenxin Li, Ming Xu, Shubo Li, Zequn Xie, Haoyang Zhang, Guanyu Jiang, Qiliang Liang, Shuwen Xu, Haodong Li, Zhenheng Tang, Yanjun Zhao, Hao Wang, Xianpan Zhou, Dubing Chen, Zihan Wang, Weijie Wang, Pyuyi Chufeng Huang, Yifan Zhou, Hongbo Wang, Tianfu Wang, Hongshan Lin, Junwei He, Jianye Pang, Junyi Zhu, Yunhao Zhuang, Zenghao Guan, Wei Feng, Chunji Lv, Songhan Zuo, Xinyi Huang, Yuchen Li, Xiuyuan Zhu, Zihao Ji, Muzhen Cai, Siyuan Liang, Yuan Liu, Hao Wang, Haoning Xu, Xuanyi Liu, Junlong Li, Wenkui Yang, Yuzhe Zhang, Liyang Gao, Quan He, Siyuan Qiu, Juntao Li, Yupu Wang, Meng Liu, Ziyi Guo, Dehan Li, Jun Feng, Xiao Cui, Chenyue Wang, Junhao Shi, Bizhe Bai, Dongyang Chen, Jialin Zhang, Yuzheng Xu, Yifan Jiang, Jiehang Zhong, Diandian Zhang, Donghao Zhou, Yanzhe Liang, Chen Huang, Yucong Sun, Haojie Hu, Youxin Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.41291) · [PDF](https://arxiv.org/pdf/2612.41291) · [HF](https://huggingface.co/papers/2612.41291)

Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the user requested. We introduce 3DGameAgentBench, a benchmark that follows 65 browser-based 3D games through 529 user requests. For each…

## 2. RSIBench: Can AI Agents Improve Their Own Harnesses?

- 分数：38.0  ·  HF 赞：103  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, language model
- 作者：Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, Yiwen Xie, Zhishang Xiang, Junwen Miao, Dingjie Song, Zining Huang, Liya Zhu, Jiarong Liang, Cong Wei, Rui-Jie Zhu, Ruoxi Ning, Haohang Huang, Xuan Lu, Wenlong Deng, Jingzhe Ding, Yifu Luo, Zehao Jin, Zelin Zhao, Hao Yu, Shukai Liu, Siwei Wu, Zhiheng Lyu, Jiajun Shi, Yu Wang, Yueyang Wang, Yuxuan Wu, Jingyuan Zhang, Han Zhou, Penghui Du, Xingwei Qu, Haodong Duan, Ziyang Wu, Cheng Luo, Jun Feng, Yuyu Zhang, Mohan Zhang, Xiaoyu Shen, Yaxin Du, Chengyi Yang, Zhiling Yan, Yuwen Li, Haotian Luo, Xian Wu, Jiajun Wu, Shaoyong Li, Yipeng Zhu, Zhengkang Guo, Tuney Zheng, Jian Yang, Yuhao Wu, Chenghua Lin, Ge Zhang, Dongfu Jiang, Ping Nie, Rui Meng, Wenhu Chen, Shen Yan, Kelsey R. Allen
- 链接：[arXiv](https://arxiv.org/abs/2612.41450) · [PDF](https://arxiv.org/pdf/2612.41450) · [HF](https://huggingface.co/papers/2612.41450)

Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness…

## 3. ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM

- 分数：36.0  ·  HF 赞：72  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model, spec
- 作者：Mingfei Lu, Xixuan Hao, Zinuo Li, Xichong Zhang, Zhuo Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.32186) · [PDF](https://arxiv.org/pdf/2612.32186) · [HF](https://huggingface.co/papers/2612.32186)

Hybrid language models interleave fixed-size linear recurrence with softmax attention to bound long-context KV-cache memory during serving. Yet evicting historical KV entries while retaining valid recurrent states drives hybrid models into severe repetition loops, whereas pure-attention controls remain stable. Across nine hybrid families, we find that a zero initial linear state maps any boundary word to a shared…

## 4. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

- 分数：35.5  ·  HF 赞：31  ·  来源：huggingface + arxiv
- 兴趣命中：agent, tool-use, memory, benchmark, planning
- 作者：Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.41368) · [PDF](https://arxiv.org/pdf/2612.41368) · [HF](https://huggingface.co/papers/2612.41368)

Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a…

## 5. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations

- 分数：34.0  ·  HF 赞：79  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark
- 作者：Cheng Yang, Youjin Wang, Kun Liu, Haiyuan Wan, Xiang Liu, Yufei Lu, Taiheng Pan, Jieheng Zhang, Xingguo Xu, Xiao Sun, Xiaoying Tang, Jiaxuan Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.31967) · [PDF](https://arxiv.org/pdf/2612.31967) · [HF](https://huggingface.co/papers/2612.31967)

Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capability inside standalone foundation models or wires prompted agents into temporary chat pipelines with fixed roles. While…

## 6. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate

- 分数：32.0  ·  HF 赞：47  ·  来源：huggingface
- 兴趣命中：agent, evaluation
- 作者：Guanxu Chen, Qihao Lin, Jingyi Yang, Xiaoya Lu, Xuhao Hu, Bo Zhang, Xia Hu, Zhuan Shi, Jing Shao
- 链接：[arXiv](https://arxiv.org/abs/2612.39353) · [PDF](https://arxiv.org/pdf/2612.39353) · [HF](https://huggingface.co/papers/2612.39353)

We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting…

## 7. LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence

- 分数：32.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, coding, spec
- 作者：Yin Xie, Yunyao Yan, Weisong Liu, Feilong Tang, Zijun Li, Kaicheng Yang, Yize Liu, Weiyang Jin, Xinjie Zhang, Xiaoyi Zhang, Xiangru Chen, Yifei Shen, Han Wang, Senqiao Yang, Ming Hu, Xiang An, Manyuan Zhang, Liangchen Liu, Ruqi Huang, Zheyu Yang, Zhangquan Chen, Yuwei Niu, Bin Qin, Zimin Ran, Sihan Xu, Zerui Chen, Xiuwei Zhao, Changrui Chen, Dehua Song, Keming Wu, De Song, Mengdi Xu, Zongyuan Ge, Ziwei Liu, Ziyong Feng, Jiankang Deng
- 链接：[arXiv](https://arxiv.org/abs/2612.38897) · [PDF](https://arxiv.org/pdf/2612.38897) · [HF](https://huggingface.co/papers/2612.38897)

High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous perception during response generation. To this end, we present LLaVA-OneVision-2.5 (OV2.5), a family of 4B and 9B multimodal models that unify…

## 8. WorldVerse: Any Views To Compose, One World To Traverse

- 分数：30.0  ·  HF 赞：36  ·  来源：huggingface
- 兴趣命中：memory, coding
- 作者：Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39578) · [PDF](https://arxiv.org/pdf/2612.39578) · [HF](https://huggingface.co/papers/2612.39578)

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile…

## 9. Omni-Agent: Harnessing Agents for Any Modality

- 分数：29.5  ·  HF 赞：35  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Hao Fei, Mingyang Hao, Tianjie Ju, Bobo Li, Shengqiong Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.35524) · [PDF](https://arxiv.org/pdf/2612.35524) · [HF](https://huggingface.co/papers/2612.35524)

The data that people and instruments produce extend far beyond text, images, audio and video: medical volumes, physiological and seismic signals, radar, 3D scans, and their combinations. Native omni-modal models ingest only 15 of the 126 modalities in the atlas we compile, and coding agents open almost any file yet often misread its content. We present Omni-Agent, an open-source agent harness that lets any LLM…

## 10. MoRA-World: A World Robots Can Practice In

- 分数：28.5  ·  HF 赞：17  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, evaluation, coding
- 作者：Ye Fang, Shuai Yang, Xin Ma, Yixuan Li, Dongzhou Cheng, Gengxiong Zhuang, Weizhi Xue, Taoran Yi, Owen Cheng, Xingwu Zhang, Maoke Yang, Weizhi Chen, Yuxi Wei, Fan Feng, Xiruo Wang, Yikai Kang, Biyin Feng, Yao Li, Chufeng Tang, Jiaxing Huang, Jie Gui, Wenyao Jin, Siyuan Dong, Tianwei Lin, Xiaoqing Ye, Tai Wang, Qingqiu Huang, Tong Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.40964) · [PDF](https://arxiv.org/pdf/2612.40964) · [HF](https://huggingface.co/papers/2612.40964)

Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes. Given this guidance and…

## 11. PixRenderer: VAE-Free Streaming Generative Reference Rendering

- 分数：26.0  ·  HF 赞：24  ·  来源：huggingface + arxiv
- 兴趣命中：memory
- 作者：Guian Fang, Dongyue Lu, Shengju Qian, Hanlin Chen, Dixuan Lin, Junchao Huang, Lutao Jiang, Yuchao Gu, Xin Wang, Mike Zheng Shou
- 链接：[arXiv](https://arxiv.org/abs/2612.41443) · [PDF](https://arxiv.org/pdf/2612.41443) · [HF](https://huggingface.co/papers/2612.41443)

Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with the colours of the…

## 12. Nesterov Policy Optimization

- 分数：25.0  ·  HF 赞：10  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark, language model, large language, spec
- 作者：Yuzhong Zhao, Lingjie Jiang, Yilin Jia, Xun Wu, Daixuan Cheng, Tengchao Lv, Zhiliang Peng, Shaohan Huang, Li Dong, Lei Cui, Furu Wei
- 链接：[arXiv](https://arxiv.org/abs/2612.41057) · [PDF](https://arxiv.org/pdf/2612.41057) · [HF](https://huggingface.co/papers/2612.41057)

Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In…

## 13. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning

- 分数：24.0  ·  HF 赞：8  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
- 链接：[arXiv](https://arxiv.org/abs/2612.41432) · [PDF](https://arxiv.org/pdf/2612.41432) · [HF](https://huggingface.co/papers/2612.41432)

Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet…

## 14. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows

- 分数：24.0  ·  HF 赞：8  ·  来源：huggingface + arxiv
- 兴趣命中：agent, tool use, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei, Yizhou Wang, Dayiheng Liu, Hongsheng Li, Shuai Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.41332) · [PDF](https://arxiv.org/pdf/2612.41332) · [HF](https://huggingface.co/papers/2612.41332)

Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question through computer-aided design (CAD), a representative productivity domain that demands visual-spatial reasoning and long-horizon tool use…

## 15. Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Wei Cao, Hao Zhang, Jiapeng Tang, Yuxuan Xue, Yulun Wu, Yingying Li, Ning Yu, Yaoyao Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.41441) · [PDF](https://arxiv.org/pdf/2612.41441) · [HF](https://huggingface.co/papers/2612.41441)

Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has a domain gap,…

## 16. WAM Beats VLA on Most Tasks in a Controlled Comparison

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark, spec
- 作者：Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.41454) · [PDF](https://arxiv.org/pdf/2612.41454) · [HF](https://huggingface.co/papers/2612.41454)

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter…

## 17. What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic Contrast

- 分数：21.0  ·  HF 赞：6  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Yongkang Yang, Zhezheng Hao, Jiarui Yu, Hong Wang, Lixin Liu, Qiang Lin, Xiaoyun Liang, Hande Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.40749) · [PDF](https://arxiv.org/pdf/2612.40749) · [HF](https://huggingface.co/papers/2612.40749)

On-Policy Self-Distillation (OPSD) offers an appealing approach to improving the reasoning capabilities of large language models by leveraging privileged context, such as reference solutions or environment feedback. However, recent studies show that such context does not reliably improve reasoning and can even degrade performance. To understand the underlying mechanism of OPSD, we systematically examine how…

## 18. Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Xiaoyang Yi, Wei Zhang, Qi Guo, Xiang Zeng, Tong Niu, Yuge Huang, Jian Liu, Weiqiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.32047) · [PDF](https://arxiv.org/pdf/2612.32047) · [HF](https://huggingface.co/papers/2612.32047)

Human understanding ranges from reading subtle changes in expression and posture to interpreting behavior in complex social settings. Multimodal large language models can describe an event in considerable detail yet struggle to give a coherent account of each participant's actions. We address this gap with Identity-Aware Human Understanding, a framework that takes the individual as its unit of analysis and relates a…

## 19. SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者：SingVL Team, Yichen Bai, Jialun Cai, Zhihao Chen, Liangbo He, Yan Hong, Lan Li, Siyuan Li, Wei Li, Yan Li, Zongyi Li, Zhongcai Lyu, Chuanbiao Song, Taoyang Wang, Chao Xu, Zeyu Yan, Xiaofei Yin, Linhan Cao, Xinran Duan, Yatai Li, Zhiheng Li, Ziheng Peng, Haozhan Shen, Lai Wei, Beibei Zhang, Yunxiang Zhang, Yujie Zhou, Jun Lan, Weiqiang Wang, Shuheng Zhou, Huijia Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.33738) · [PDF](https://arxiv.org/pdf/2612.33738) · [HF](https://huggingface.co/papers/2612.33738)

General multimodal competence can coexist with weak local perception, temporal reasoning, perturbed-text recognition, and domain-knowledge application. Improving these abilities separately does not ensure that a single model can use them together. We present SingVL, a unified multimodal model that preserves general capabilities while strengthening and integrating specialist abilities in perception, reasoning, and…

## 20. Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：benchmark, language model, coding
- 作者：Wanshui Gan, Jinghao Yan, Kaixu Chen, Xinyu Lian, Qiao Yu, Junjie Liu, Jinlong Jiang, Yingxiang Xu, Xueyuan Wei, Yixuan Yang, Xudong Xu, Peizhou Cao, Tao Lu, Linna Yin, Zhaoyang Lyu, Tianfan Xue, Bin Zhao, Chunhua Shen, Weinan Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39846) · [PDF](https://arxiv.org/pdf/2612.39846) · [HF](https://huggingface.co/papers/2612.39846)

We introduce Spatial Coding First Exam, a benchmark for evaluating the native spatial coding capabilities of vision-language models (VLMs) in metric space. The benchmark assesses the ability of VLMs to reconstruct real-world scenes as executable 3D programs across driving, indoor, and tabletop environments, jointly evaluating geometric, semantic, and visual fidelity. Our results show that GPT-6.3 Astra, given a…

## 21. The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：memory, coding, retrieval
- 作者：Lucian Bicsi
- 链接：[arXiv](https://arxiv.org/abs/2612.40502) · [PDF](https://arxiv.org/pdf/2612.40502) · [HF](https://huggingface.co/papers/2612.40502)

Long-context LLM inference is bottlenecked by the KV cache. On Qwen3-4B, storing one token's keys and values in bf16 takes 147 KB, so a 24 GB GPU runs out of memory at just four concurrent 32k-token sequences (and at two on Llama-3.1-8B). We compress all layers' keys and values of a token 64-72x into a single shared 2 KB int4 code and attend to it directly in a fused Triton kernel, never unpacking keys or values…

## 22. SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, tool-use, language model, spec
- 作者：Yunheng Li, Hao Li, Yi Zhang, Yanqing Sheng, Qibin Hou, Ming-Ming Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.30876) · [PDF](https://arxiv.org/pdf/2612.30876) · [HF](https://huggingface.co/papers/2612.30876)

Previous spatial understanding approaches typically rely on vision-language models (VLMs) to generate spatial answers either directly from video or with the aid of geometric features and tools. However, we observe that these methods often give different answers to semantically equivalent questions about the same scene, revealing an inconsistency between their predictions and the geometry of the referenced objects…

## 23. Big Agent is Watching You: An Empirical Study of Things That Should Probably Not Work

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Xilin Xia, Qianzhen Chen, Tianfu Wang, Zhezheng Hao, Ziyan Liu, Lixin Liu, Heying Chen, Yiyang Lu, Haochen Luo, Zishen Meng, Hongyuan Zhu, Liyi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.39025) · [PDF](https://arxiv.org/pdf/2612.39025) · [HF](https://huggingface.co/papers/2612.39025)

Your electricity meter may know when you leave home. Your snack bag may remember the music playing nearby. Even the rhythm of an AI's reply may reveal which deployment it came from. Extracting information from such side channels has traditionally required specialized expertise, and someone who knows how to read a meter may not know how to listen to a snack bag. Can one general-purpose coding agent do it all? We…

## 24. Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark
- 作者：Jie Ying
- 链接：[arXiv](https://arxiv.org/abs/2612.41229) · [PDF](https://arxiv.org/pdf/2612.41229) · [HF](https://huggingface.co/papers/2612.41229)

LLMs increasingly help both write and review scientific papers. This overlap raises a fairness question: do LLM reviewers favor LLM-rewritten manuscripts over human-written versions of the same work? Such a preference could disadvantage authors who do not use LLMs, even when the science is unchanged. A deeper concern is whether the response persists when a rewrite goes beyond the source evidence. We introduce…

## 25. Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model, spec
- 作者：Emilio Ferrara
- 链接：[arXiv](https://arxiv.org/abs/2612.34295) · [PDF](https://arxiv.org/pdf/2612.34295) · [HF](https://huggingface.co/papers/2612.34295)

Can a language model recognize when a contextual cue changes its own behavior, and does explicit reasoning help it see the shift? Emerging AI oversight proposals rely on self-reports, post-hoc interrogation, and chain-of-thought monitoring to catch covert evaluation-conditional behavior, or emergent defeat devices. Testing 3 open-weight models from 2 families across direct and chain-of-thought modes (11,520 trials),…

## 26. World2Code: Rethinking the Role of Video Diffusion in Code World Models

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reasoning
- 作者：Xuechen Wang, Yangguang Zhang, Yanming Yang, Bingshan Hu, Wenguan Wang, Weiwei Xu, Chi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.41084) · [PDF](https://arxiv.org/pdf/2612.41084) · [HF](https://huggingface.co/papers/2612.41084)

Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency. Code World Models (CWMs) address these challenges through executable code and explicit 3D proxies. However, their reliance on detailed geometric proxies makes complex dynamics costly to model and often reduces video models to passive…

## 27. DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, planning
- 作者：Haobo Li, Yanhong Zeng, Zeyu Lou, ZePeng Lin, Haoran Qian, Qin Zhao, Zhihao Xie, Yujun Shen, Zhipeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39173) · [PDF](https://arxiv.org/pdf/2612.39173) · [HF](https://huggingface.co/papers/2612.39173)

Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation. In these settings, a prediction is useful only if it faithfully reflects the consequences of the given actions. We observe that pretrained ACWMs frequently violate this requirement: under identical…

## 28. BambooSR: Super-Resolving Dark Matter Detection with Physics-Aware Implicit Neural Representation

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Xiaoyan Fan, Lin Gu, Youhui Yun, Chencheng Han, Xun Chen, Jiamin Wang, Xu Wang, Shibo Zhang, Yuhan Xie, Shuhong Liu, Ning Zhou, Ziteng Cui
- 链接：[arXiv](https://arxiv.org/abs/2612.31909) · [PDF](https://arxiv.org/pdf/2612.31909) · [HF](https://huggingface.co/papers/2612.31909)

Dark matter direct-detection experiments reconstruct rare particle interactions from faint optical signals. In the PandaX-4T detector, the transverse position of an interaction is encoded in a secondary-scintillation (S2) light pattern that is sparsely and irregularly sampled by 169 top-array photomultiplier tubes, with inactive channels and incomplete coverage further degrading reconstruction near the detector…

## 29. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Hongbo Zhao, Fanhu Zeng, Mingkun Yang, Fei Zhu, Zhibo Yang, Shuai Bai, Gaofeng Meng, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.39741) · [PDF](https://arxiv.org/pdf/2612.39741) · [HF](https://huggingface.co/papers/2612.39741)

Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important…

## 30. Language Models as Observers of Their Own Bias

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark, language model, spec
- 作者：Emilio Ferrara
- 链接：[arXiv](https://arxiv.org/abs/2612.34280) · [PDF](https://arxiv.org/pdf/2612.34280) · [HF](https://huggingface.co/papers/2612.34280)

Self-diagnosis, self-critique, and cheap bias audits assume that a language model can report its own behavioral tendencies. We test whether models have privileged access to their stereotype bias before answering, or merely infer prompt risk like an outside observer. Across Qwen3.6-27B, Gemma-4-31B, and Mistral Small 3.2 (ten builds, seven quantized), 160 CEB stereotype-continuation prompts, and 400 judge-free BBQ…

## 31. Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems

- 分数：15.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Marlena Flüh, Tolga Erdönmez, Johannes Lohmöller, Soo-Yon Kim, Sandra Geisler, Daniel Truhn, Klaus Wehrle, Jan Pennekamp
- 链接：[arXiv](https://arxiv.org/abs/2612.37946) · [PDF](https://arxiv.org/pdf/2612.37946) · [HF](https://huggingface.co/papers/2612.37946)

In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt infection can lead to data exfiltration and unauthorized actions. So far, architecture-level defenses, such as FIDES and CaMeL, are limited to enforcing…

## 32. MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Yi Ren, Zhihang Yuan, Chenhao Xue, Shenglu Hua, Bingzhe Wu, Runsheng Wang, Yuan Xie, Yibo Lin, Guangyu Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.35130) · [PDF](https://arxiv.org/pdf/2612.35130) · [HF](https://huggingface.co/papers/2612.35130)

Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA.   We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks. The standalone tasks cover register-transfer level (RTL) design, gate-level netlist construction,…

## 33. Adaptive Gradient Descent Breaks the Silver Rate

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Maxim Divilkovskiy
- 链接：[arXiv](https://arxiv.org/abs/2612.38130) · [PDF](https://arxiv.org/pdf/2612.38130) · [HF](https://huggingface.co/papers/2612.38130)

Determining the optimal convergence rate of adaptive gradient descent is a fundamental problem in first-order optimization. For smooth convex minimization, the Silver Stepsize Schedule attains the optimal worst-case rate Θ(T^{-s}) among deterministic schedules fixed in advance, where s=log_2(1+2)approx 1.2716. We construct a deterministic adaptive stepsize policy that achieves a last-iterate objective error of…

## 34. From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Xinyu Lian, Jian Mao, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao, Weipeng Zhong, Qiao Yu, Yunsong Zhou, Jiafei Cao, Chunhua Shen, Guang Chen, Bo Dai, Zhaoyang Lyu
- 链接：[arXiv](https://arxiv.org/abs/2612.39800) · [PDF](https://arxiv.org/pdf/2612.39800) · [HF](https://huggingface.co/papers/2612.39800)

Recent advances in 3D generation have enabled high-quality object synthesis, yet most generated assets remain static, limiting their use in physical simulation and embodied learning. A simulation-ready articulated asset must specify not only its geometry and appearance, but also how its components are organized, how they move, and which physical properties govern their interactions. Existing approaches often recover…

## 35. State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Yiheng Sun, Huifei Wang, Yancheng Zhu, Zhenyu Li, Zebin Zhao, Yifan Yuan
- 链接：[arXiv](https://arxiv.org/abs/2612.40097) · [PDF](https://arxiv.org/pdf/2612.40097) · [HF](https://huggingface.co/papers/2612.40097)

LLM agents build on prior work, whether resuming their own tasks or collaborating with others. Natural language offers a flexible way to carry working state across stages. Yet even an agent with a perfect understanding of the past must decide what to carry forward before it knows what will matter next. Each handoff selects, compresses, and reorganizes information for the work ahead. Once the original records fall…

## 36. SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Hongjian Zhou, Sean Wu, Jinge Wu, Jaewon Lee, Junchi Yu, Fenglin Liu, Lei Clifton, David A. Clifton
- 链接：[arXiv](https://arxiv.org/abs/2612.37326) · [PDF](https://arxiv.org/pdf/2612.37326) · [HF](https://huggingface.co/papers/2612.37326)

A safety monitor may need to check the same conversation for several behaviours, including some that are hard to infer from the reply alone. SafeJev-9B compresses a frozen language model's activations once and scores a batch of trained yes/no questions over the resulting vectors. Across six detection tasks on Llama-3.3-70B, it achieves a mean AUROC of 0.768 versus 0.692 for a prompted probe. The gain comes from…

## 37. CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yan Hong, Ziheng Peng, Yujie Zhou, Zhihao Chen, Jun Lan, Huijia Zhu, Weiqiang Wang, Jianfu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.38977) · [PDF](https://arxiv.org/pdf/2612.38977) · [HF](https://huggingface.co/papers/2612.38977)

When specialist models share a pretrained checkpoint, their weights reveal what changed but rarely which inputs depend on each change. Naive parameter averaging and weight-only objectives struggle when specialist updates overlap across domains and vary widely in norm, while activation-only regressions risk amplifying drift along poorly sampled directions. CalibFlow combines a weight-based proxy with prompt…

## 38. From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Yichong Zhang, Jiayi Qian, Yanxiang Zhu, Zizhuo Wang, Jason Jabbour, Zishen Wan
- 链接：[arXiv](https://arxiv.org/abs/2612.40954) · [PDF](https://arxiv.org/pdf/2612.40954) · [HF](https://huggingface.co/papers/2612.40954)

Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference…

## 39. WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：WorldEngine AI Inc., Boqian Li, Changhao Song, Jieyu Zhao, Haonan Chang, Jiawei Yang, Di Huang, Yue Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.40532) · [PDF](https://arxiv.org/pdf/2612.40532) · [HF](https://huggingface.co/papers/2612.40532)

We present WEDex, a real-world benchmark in which frontier models control a bimanual robot with two five-fingered hands. Every model uses the same harness: at each decision it sees three camera images and a text state report and answers with tool calls that locate points, move the arms and shape the hands. We evaluate seven models, each at its provider's high reasoning setting, on 33 tasks in 4,305 trials, and a…

## 40. PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Lngel Kyo
- 链接：[arXiv](https://arxiv.org/abs/2612.41052) · [PDF](https://arxiv.org/pdf/2612.41052) · [HF](https://huggingface.co/papers/2612.41052)

GPU-parallel controllers for contact-rich manipulation face three coupled failure modes. Planners exploit deterministic 4-bit quantization staircases to hallucinate reward. QP filters stall under divisions and warp divergence. Meanwhile, fixed-model barrier shields lock up when contact wrenches shift.   We present PhysBarrier-WM, a three-layer control and safety-shield architecture. Stateless subtractive antithetic…

## 41. Taming Topological Hallucinations in Text-to-SQL via Structural Risk Preference Optimization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Tianyu Cheng, Qun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.40621) · [PDF](https://arxiv.org/pdf/2612.40621) · [HF](https://huggingface.co/papers/2612.40621)

Even though large language models have significantly improved the accuracy of Text-to-SQL, complex real-world schemas still pose daunting challenges. Generated SQLs may contain topological hallucinations, e.g. fabricated schema entities and attributes, and disconnected join paths. The existing approaches that target these errors usually require the gold SQL of every training question, and may even need to execute…

## 42. Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Scott Fleming, Arjun Beniwal, Shreyas Bhave, Minh Phan, Nam Le, Carson Lam, Jason Alan Fries
- 链接：[arXiv](https://arxiv.org/abs/2612.40628) · [PDF](https://arxiv.org/pdf/2612.40628) · [HF](https://huggingface.co/papers/2612.40628)

When answering questions over longitudinal electronic health records (EHRs), large language models (LLMs) routinely commit errors of omission, leaving important patient history out of the response. These errors remain poorly measured because identifying them requires checking each response against the full patient record, which scales poorly and is expensive for clinicians. We developed BlindSpot, an automated,…

## 43. Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Cheng Liu, Xingyu Li, Xiaolei Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.40629) · [PDF](https://arxiv.org/pdf/2612.40629) · [HF](https://huggingface.co/papers/2612.40629)

Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects. Malicious memories can steer an agent to populate sensitive tool arguments with unauthorized values. The fundamental problem is that systems conflate the informational use of memory with authority over tool arguments. Memory…

## 44. Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Li Shi, Shipei Qu, Xuangan Xiao, Chen Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.40648) · [PDF](https://arxiv.org/pdf/2612.40648) · [HF](https://huggingface.co/papers/2612.40648)

System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models directly to privileged OS actuators on devices that hold personal messages, authentication codes, and financial accounts. We evaluate mainstream…

## 45. Do LLMs Transfer Structural Knowledge? Probing Structural Inference as a Cognitive Capability in LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Minsung Hwang, Heehyeon Kim, Kyeongryul Lee, Joyce Jiyoung Whang
- 链接：[arXiv](https://arxiv.org/abs/2612.40670) · [PDF](https://arxiv.org/pdf/2612.40670) · [HF](https://huggingface.co/papers/2612.40670)

Structural knowledge refers to relational patterns that capture an underlying organization beyond the specific entities and contexts in which those relations occur. While recent studies have examined cognitive biases and reasoning behaviors in large language models (LLMs), whether LLMs can infer such structures from natural language and transfer them across contexts remains unclear. We introduce INSTILL, a framework…

## 46. Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language, retrieval
- 作者：Taiwu Yao, Xinjie Hou, Jingqing Liang, Haiyong Guo, Yang Liu, Longxin Lin, Lin Cui
- 链接：[arXiv](https://arxiv.org/abs/2612.40671) · [PDF](https://arxiv.org/pdf/2612.40671) · [HF](https://huggingface.co/papers/2612.40671)

As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for sustained task performance. Existing memory mechanisms often retain experience as textual records, leaving agents to reconstruct executable procedures for subsequent tasks. Although executable skill libraries enable direct reuse, previously…

## 47. TorchSpec: A Framework for Disaggregated Speculative Decode Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, language model, large language, coding, spec
- 作者：Yubo Wang, Yinghui Liu, Qingyang Wu, Doğaç Eldenk, Yineng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.40677) · [PDF](https://arxiv.org/pdf/2612.40677) · [HF](https://huggingface.co/papers/2612.40677)

Speculative decoding is a standard technique for accelerating inference of frontier large language models. Popular draft training algorithms, such as EAGLE-3 and DFlash, require target hidden states for every token and therefore a forward pass through a model with billions to trillions of parameters. For a frontier target such as Kimi-K3, a common data recipe contains about 300K samples of up to 64K tokens. Offline…

## 48. DeRTL: Decoupling Design Reasoning from Implementation for Agentic RTL Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, spec
- 作者：Yan Tan, Xiangchen Meng, Zijun Jiang, Yangdi Lyu
- 链接：[arXiv](https://arxiv.org/abs/2612.40697) · [PDF](https://arxiv.org/pdf/2612.40697) · [HF](https://huggingface.co/papers/2612.40697)

Generating multi-module RTL designs with large language models requires consistent behavior across module boundaries. Existing LLM-based flows entangle specification reasoning with RTL implementation in a single generation step, and integration failures that propagate across modules obscure their root causes. We present DeRTL, an agentic framework that decouples design reasoning from RTL implementation through three…

## 49. BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Yixuan Tang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.40707) · [PDF](https://arxiv.org/pdf/2612.40707) · [HF](https://huggingface.co/papers/2612.40707)

Evaluating AI agents requires testing how they act in real environments, which are costly to build and verify by hand. Existing automated methods either generate static question--answer sets or rely on agents to design and check tasks from scratch, which often yields unreliable tests. We introduce BenchSage, an autonomous pipeline that turns a plain-language request into a verified agent benchmark. BenchSage…

## 50. Calibrated Refusal Optimization for Multimodal Tool-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, reasoning, benchmark, spec
- 作者：Hyemin Boo, Yeongeun Byeon, Jiyoung Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.40753) · [PDF](https://arxiv.org/pdf/2612.40753) · [HF](https://huggingface.co/papers/2612.40753)

Multimodal tool-use agents have solved complex multimodal reasoning tasks beyond their initial perceptual capabilities. However, this work shows that agentic fine-tuning can sharply degrade their ability to recognize unanswerable questions, a phenomenon we term refusal collapse. We present Rotus, a post-training calibration stage that equips existing agents, including CoF, DeepEyesV2, and Metis, with more reliable…

## 51. ORIGIN-0: Embracing Action-Centric Physical AI Pretraining

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding
- 作者：Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, Yiming Wan, Bin Zhang, Ruixiang Sun, Yi Sun, Kai Liang, Ruoyu Chen, Hua Hu, Xingtai Gui, Chuangrong Chen, Jianming Li, Hao Sun, Haokun Wang, Linjunhao Xiao, Lu Zhang, Wei Zhang, Zhaoyuan Zou, Zichao Guo, Peiliang Li, Xiaozhi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.40796) · [PDF](https://arxiv.org/pdf/2612.40796) · [HF](https://huggingface.co/papers/2612.40796)

While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction…

## 52. Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Guilong Li, Qionghua Liao, Yihong Tang, Junlin He, Binyu Yang, Chunyu Wei, Yuhuan Lu, Lijun Sun, Wei Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.40806) · [PDF](https://arxiv.org/pdf/2612.40806) · [HF](https://huggingface.co/papers/2612.40806)

Even with recent advances in reasoning capabilities, large language models (LLMs) often exhibit greedy behavior when faced with the exploration$\unicode{x2013}$exploitation (EE) dilemma, prematurely committing to the option with the highest estimated value despite substantial remaining uncertainty. To investigate the underlying mechanisms, we adapt a computational model to quantify LLM choice behavior across three…

## 53. Do LLMs Open Negotiations Like Humans? Opening Behavior, Anchoring, and Debiasing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language
- 作者：Remigiusz Smolinski, Wolfram E. Lipp, Adrian Bauer, Peter Kesting
- 链接：[arXiv](https://arxiv.org/abs/2612.40817) · [PDF](https://arxiv.org/pdf/2612.40817) · [HF](https://huggingface.co/papers/2612.40817)

Large language models (LLMs) exhibit anchoring-like effects in negotiation, but do they open negotiations as humans do? And how do reasoning and anchoring warnings affect their behavior? We replicate and extend three published human negotiation experiments using eight LLMs, comprising 10,080 individual-decision runs and 8,640 autonomous negotiations. We examine how LLMs initiate negotiations, respond to opening…

## 54. TailNLG: A Multilingual Benchmark Addressing Verbalization of Long-Tail Entities

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, retrieval
- 作者：Lia Draetta, Michael Oliverio, Virginia Ramón-Ferrer, Pier Felice Balestrucci, Flaviana Corallo, Carlos Badenes-Olmedo, Alessandro Mazzei, Marco Antonio Stranisci, Rossana Damiano
- 链接：[arXiv](https://arxiv.org/abs/2612.40836) · [PDF](https://arxiv.org/pdf/2612.40836) · [HF](https://huggingface.co/papers/2612.40836)

Automatic verbalization of structured knowledge is a key task for making knowledge graphs accessible to non-expert users and supporting Retrieval-Augmented Generation systems. Although recent advances in Data-to-Text generation have improved multilingual coverage, little attention has been paid to potential biases in the verbalization of rare entities, frequently known as long-tail entities. In this work, we present…

## 55. OphENV: Do VLM Agents Selectively Rely on Real, Imperfect Ophthalmic Diagnostic Tools?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Zhuo Deng, Zhicheng Du, Menghui Zhang, Lan Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.40861) · [PDF](https://arxiv.org/pdf/2612.40861) · [HF](https://huggingface.co/papers/2612.40861)

Vision-language model (VLM) agents increasingly call specialist tools for clinical diagnosis, and their evaluation implicitly assumes that a successful call provides reliable evidence. Real clinical tools break this assumption: they can return plausible, well-formed results that are wrong, without reporting an error. We call these silent tool failures and ask whether agents reject them or follow them. We introduce…

## 56. DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, benchmark
- 作者：Yuxiao Cheng, Xinxin Song, Zhao Yang, Kaidi Yang, Shiyu Zhang, Jingduo Pan, Yinan Shi, Yawei Jueluo
- 链接：[arXiv](https://arxiv.org/abs/2612.40869) · [PDF](https://arxiv.org/pdf/2612.40869) · [HF](https://huggingface.co/papers/2612.40869)

Full-duplex speech models enable natural voice interaction by listening, speaking, and handling interruptions simultaneously, yet they cannot call external tools or control a live desktop GUI. Conversely, tool and GUI agents expect turn-based prompts, while cascade and foreground--background pipelines struggle with pause timing and cannot reliably halt or redirect actions mid-execution. We introduce DuplexOne, a…

## 57. How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Masatoshi Hanai, Ryo Ishikawa, Taichi Kusumi, Yuta Suzuki, Masaki Adachi, Toshihiro Hanawa, Toyotaro Suzumura
- 链接：[arXiv](https://arxiv.org/abs/2612.40874) · [PDF](https://arxiv.org/pdf/2612.40874) · [HF](https://huggingface.co/papers/2612.40874)

Self-driving laboratories aim to accelerate scientific discovery by letting AI plan and run experiments in a closed loop, which requires every instrument to be controllable by software. Existing laboratories often fall short of this requirement, because many of their instruments are operated only through a GUI for human use. The instrument PC, which runs the GUI, is kept offline and cannot accept additional…

## 58. Higher-Order Confidence Intervals for Large Language Model Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Hongfu Gao, Yiming Liu, Wang Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.40927) · [PDF](https://arxiv.org/pdf/2612.40927) · [HF](https://huggingface.co/papers/2612.40927)

Large language models (LLMs) are routinely evaluated on fixed benchmarks to understand their capabilities. Since LLM outputs are stochastic, standard errors across repeated runs of the full benchmark are often reported to quantify this variation, but they are costly and their coverage error is not quantified. In this paper, we propose Higher-Order Confidence Intervals (HOCI), a principled framework that quantifies…

## 59. Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, language model, large language, spec, retrieval
- 作者：Jinsu Ra, Sunwoong Yang, Namwoo Kang
- 链接：[arXiv](https://arxiv.org/abs/2612.40937) · [PDF](https://arxiv.org/pdf/2612.40937) · [HF](https://huggingface.co/papers/2612.40937)

Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently structured and difficult to trace. This study presents a large language model (LLM) multi-agent framework employing the house of quality (HoQ) to…

## 60. CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Peng Mi, Zhaoqing Wang, Enneng Yang, Li Shen, Tongliang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.40958) · [PDF](https://arxiv.org/pdf/2612.40958) · [HF](https://huggingface.co/papers/2612.40958)

Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex capabilities poorly understood. To bridge this gap, we introduce \textbf{CoLES}, a continual learning evaluation suite spanning six…

## 61. ComplexLU: An Evidence-Assisted Multi-Modal Dataset for Complex Land-Use Segmentation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, planning
- 作者：Guanjun Zhou, Jienan Lyu, Keyang Zhang, Yihao Gu, Junfei Gou, Yiwen Hu, Miao Yang, Jiyao Zhao, Weihuan Zheng, Runmin Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.40959) · [PDF](https://arxiv.org/pdf/2612.40959) · [HF](https://huggingface.co/papers/2612.40959)

Thematic mapping of complex land-use categories is essential for regional planning and sustainable development. However, complex functional regions exhibit diverse spatial configurations and are often characterized by multiple constituent elements, making their identification and delineation challenging using global visual features alone. We introduce ComplexLU, a high-resolution, evidence-assisted multimodal…

## 62. BenBiasEval: A Multi-Task Benchmark for Evaluating Social Bias in Language Models in Bengali

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Ajwad Abrar, Md Kamrul Hasan, Hasan Mahmud
- 链接：[arXiv](https://arxiv.org/abs/2612.40974) · [PDF](https://arxiv.org/pdf/2612.40974) · [HF](https://huggingface.co/papers/2612.40974)

We present BenBiasEval, a culturally grounded multi-task benchmark for social bias in Bengali language models. It comprises 12,000 prompts across four tasks: 9,000 natively authored Bengali question-answering prompts spanning 15 socially salient categories, and 3,000 English-to-Bengali translation prompts that probe honorific allocation, a bias channel English benchmarks have no equivalent for because Bengali marks…

## 63. EmoLoop: A Looped Vision-Language Model for Emotion Recognition and Understanding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Zijia Song, Zhengyi Ma, Yelin Wang, Haomiao Qiu, Zitong Yu, Yan Li, Miao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.40991) · [PDF](https://arxiv.org/pdf/2612.40991) · [HF](https://huggingface.co/papers/2612.40991)

Emotion recognition and understanding require integrating expressions, behaviors, and scene context to interpret subtle, complex affective cues. However, existing emotion vision-language models (VLMs) are constrained by single-pass forward inference, limiting fine-grained perception and deep reasoning. We therefore propose EmoLoop, a looped VLM that expands representation and reasoning depth via parameter-shared…

## 64. EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Xiangjin Hu, Shaoxiong Yang, Yibo Fan, Jun Xu, Mengshu Sun, Xingyu Lu, Wen Zhang, Huajun Chen, Jun Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.41016) · [PDF](https://arxiv.org/pdf/2612.41016) · [HF](https://huggingface.co/papers/2612.41016)

Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn benchmark that supports fair, turn-by-turn comparisons of deep research agents' ability to adapt to evolving user requirements across 4…

## 65. GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, large language, spec
- 作者：Qiqi Wan, Jingyun Zhang, Hao Peng, Li Sun, Zhenhao Huang, Na Han, Cunli Mao, Min He, Hui Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.41017) · [PDF](https://arxiv.org/pdf/2612.41017) · [HF](https://huggingface.co/papers/2612.41017)

Multi-agent debate (MAD) has emerged as a promising paradigm for improving the reasoning capabilities of large language models. However, final decisions in existing MAD may be influenced by arguments presented with greater fluency or confidence rather than the actual correctness of reasoning. Moreover, intermediate reasoning errors are often embedded within plausible complete reasoning trajectories, making it…

## 66. Self Decision Distillation: From Token Prediction to Jev-Like Typed Decision Making

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, coding
- 作者：Haobo Fu, Weiming Liu, Zhengcheng Wang, Hanlin Yang, Xinzhe Ni, Liang Zhu, Zhe Ni, Wentao Zhou, Baofeng Zhang, Liwen Zhu, Wenkai Fang, Yingsha Xie, Xiliang Zhang, Xianliang Wang, Jiahao Wu, Zihang Ma, Xincheng Yao, Haitong Ma, Stefano V. Albrecht, Shumin Deng, Li Shen, Shuai Li, Jialin Liu, Kai Li, Junliang Xing, Fangyun Zhou, Minwen Deng, Qiang Fu, Wei Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.41022) · [PDF](https://arxiv.org/pdf/2612.41022) · [HF](https://huggingface.co/papers/2612.41022)

TypeSafe's System-1 model, Jev, matches frontier large language models (LLMs) on System-1 decision tasks at much lower cost and latency. We study LLM2Jev -- how to adapt a pretrained LLM on labeled tasks into a single-pass Jev model to maximize typed decision quality without autoregressive decoding. Since an LLM's accuracy often relies on autoregressive token-by-token reasoning, we ask whether such reasoning can be…

## 67. Manicraft: Agentic Manipulation of Articulated Objects

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding
- 作者：Fernando Julio Cendra, Shangzhe Wu, Gül Varol
- 链接：[arXiv](https://arxiv.org/abs/2612.41040) · [PDF](https://arxiv.org/pdf/2612.41040) · [HF](https://huggingface.co/papers/2612.41040)

Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent…

## 68. DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache Probing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, coding
- 作者：Deyu Kong, Ping Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.41054) · [PDF](https://arxiv.org/pdf/2612.41054) · [HF](https://huggingface.co/papers/2612.41054)

Reasoning language models often continue thinking after their answers have stabilized, yet convergence does not guarantee correctness, and generating trial answers to check whether to stop adds decoding overhead and complicates state restoration in hybrid recurrent architectures. We present \textbf{DualGate}, an adaptive early-stopping framework that separates redundancy detection from correctness prediction through…

## 69. Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, coding, spec
- 作者：Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu, Aixi Zhang, Jason Li, Hao Jiang, Yunhai Tong
- 链接：[arXiv](https://arxiv.org/abs/2612.41068) · [PDF](https://arxiv.org/pdf/2612.41068) · [HF](https://huggingface.co/papers/2612.41068)

Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional…

## 70. Decomposing the Residue of Deletion Requests in Agent Memory

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, large language
- 作者：Zhimei Chen, Mu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.41075) · [PDF](https://arxiv.org/pdf/2612.41075) · [HF](https://huggingface.co/papers/2612.41075)

Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains. Recent audits show that it often can, both from items derived from the deleted entry…

## 71. FactorLLM1.0 Technical Report

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Yuehan Jin, Ziyang Xu, Kaiqi Zhong, Xiyuan Zhang, Gaochen Wu, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei, Ze Gong, Dongting Xie, Zixiao Zhao, Junqing He, Yi Pang, Zhiyi Chen, Min Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.41077) · [PDF](https://arxiv.org/pdf/2612.41077) · [HF](https://huggingface.co/papers/2612.41077)

We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt…

## 72. Role-aware clinical question answering using Large Language Models in Intensive Care: Dataset Development and Experimental Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Shweta Dayal, Ahmad Aghaebrahimian
- 链接：[arXiv](https://arxiv.org/abs/2612.41123) · [PDF](https://arxiv.org/pdf/2612.41123) · [HF](https://huggingface.co/papers/2612.41123)

Background. Existing clinical question answering (QA) systems generally provide answers without considering the professional role of the user. In an intensive care unit (ICU), physicians, nurses, and medical students have different responsibilities. Therefore, the same clinical question may require a different answer for each role. Existing clinical QA datasets lack parallel role-specific answers, and previous…

## 73. Exploring Argumentative Knowledge in LLMs through Large-Scale Materialization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language
- 作者：Martin Diller, Sarah Alice Gaggl, Yujia Hu, Abdul Rehman Huzaifa, Simon Razniewski, Doreen Straß
- 链接：[arXiv](https://arxiv.org/abs/2612.41160) · [PDF](https://arxiv.org/pdf/2612.41160) · [HF](https://huggingface.co/papers/2612.41160)

Large language models (LLMs) owe much of their success to internalized knowledge whose nature and scope remain poorly understood. This holds in particular for substantive argumentative knowledge - knowledge of arguments and counterarguments on controversial topics. Understanding the extent and quality of this knowledge is of particular interest as LLMs are increasingly used for argumentative tasks and for generating…

## 74. Evolving Agent Expertise from Conversational Feedback

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Changyue Wang, Runzhong Qiao, Qingyao Ai, Mo Yu, Blaze Chen, Weihang Su, Min Zhang, Yiqun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.41207) · [PDF](https://arxiv.org/pdf/2612.41207) · [HF](https://huggingface.co/papers/2612.41207)

Deployed Large Language Model (LLM) agents accumulate extensive interaction logs in which user feedback implicitly signals where and how the model should improve. Learning from such feedback is difficult because the signal is both weak and mixed. It is weak because it arrives as free-form text with no success oracle, and because each remark covers only a fragment of what a task requires, so a reusable lesson emerges…

## 75. Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State Inference: Leveraging LLM-Augmented Knowledge Graphs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Guilong Li, Qionghua Liao, Junlin He, Hanyu Sun, Zihan Wan, Wei Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.41272) · [PDF](https://arxiv.org/pdf/2612.41272) · [HF](https://huggingface.co/papers/2612.41272)

Comprehensive traffic state awareness is essential for modern transportation management, yet full sensor coverage across urban transportation systems remains impractical due to cost constraints. To bridge this gap, this study targets zero-shot urban traffic state inference for unseen nodes lacking detector deployment by proposing a Semantically-guided Dynamic Metric Learning (SDML) framework. Unlike existing methods…

## 76. Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, spec
- 作者：Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich
- 链接：[arXiv](https://arxiv.org/abs/2612.41273) · [PDF](https://arxiv.org/pdf/2612.41273) · [HF](https://huggingface.co/papers/2612.41273)

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related…

## 77. Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Aymen Fakhreddine
- 链接：[arXiv](https://arxiv.org/abs/2612.41276) · [PDF](https://arxiv.org/pdf/2612.41276) · [HF](https://huggingface.co/papers/2612.41276)

We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as most suspicious. Ranking by the true likelihood ratio of the monitor scores maximizes overall violation recall at a fixed budget under the…

## 78. RL4BEM: a Reinforcement Learning Framework for Building Energy Management

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark
- 作者：Tiziano Tezze, Alessandro Farinelli, Alberto Castellini
- 链接：[arXiv](https://arxiv.org/abs/2612.41278) · [PDF](https://arxiv.org/pdf/2612.41278) · [HF](https://huggingface.co/papers/2612.41278)

Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial uncertainty. Reinforcement Learning (RL) can address this challenge by learning adaptive control policies that respond to changing operating…

## 79. HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model, spec, retrieval
- 作者：Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li
- 链接：[arXiv](https://arxiv.org/abs/2612.41283) · [PDF](https://arxiv.org/pdf/2612.41283) · [HF](https://huggingface.co/papers/2612.41283)

While large vision-language models scale to ultra-long sequences, the quadratic complexity of softmax attention becomes a severe bottleneck for both multimodal understanding and video generation. Existing inter-layer hybrids retain expensive full-attention layers, uniform intra-layer hybrids ignore modality-specific structure, and sparse video methods often preserve the full KV cache. We argue that efficient…

## 80. Patch-Conditioned Regression Recovery from Partial Success in Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding
- 作者：Lang Hong Nguyet Anh, Ho Viet Duc Luong
- 链接：[arXiv](https://arxiv.org/abs/2612.41320) · [PDF](https://arxiv.org/pdf/2612.41320) · [HF](https://huggingface.co/papers/2612.41320)

Autonomous coding agents are typically evaluated by whether they ultimately produce a patch that resolves a software issue. Yet an agent may reach an intermediate state that is neither a complete failure nor a correct solution: its edit can fix the requested behavior while introducing regressions in functionality that previously worked. We study recovery from such states through Patch-Conditioned Regression Recovery…

## 81. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.41334) · [PDF](https://arxiv.org/pdf/2612.41334) · [HF](https://huggingface.co/papers/2612.41334)

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework…

## 82. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, retrieval
- 作者：Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, Linda O. Nichols, Sharon Bowland, Yunhe Feng, Xiaopeng Zhao, Wenjun Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.41344) · [PDF](https://arxiv.org/pdf/2612.41344) · [HF](https://huggingface.co/papers/2612.41344)

Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or general text quality. These criteria are necessary but insufficient for dementia caregiver support, where a response may be factually…

## 83. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, language model, large language, coding
- 作者：Mehmet Iscan
- 链接：[arXiv](https://arxiv.org/abs/2612.41406) · [PDF](https://arxiv.org/pdf/2612.41406) · [HF](https://huggingface.co/papers/2612.41406)

Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a last-place memory rule with a prepaid loss account is developed. The LLM first works without memory. Only when all its attempts fail the…

## 84. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, retrieval
- 作者：Guanlin Mo, Kangke Cheng, Hu Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.41435) · [PDF](https://arxiv.org/pdf/2612.41435) · [HF](https://huggingface.co/papers/2612.41435)

Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a…

## 85. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, coding
- 作者：Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin, Chunyang Zhu, Zhen Guo, Zhanpeng Huang, Ranwen Jia, Caizimu Shen, Jialin Zhang, Xu Fu, Lei Ke, Zhijun Chen, Yanghao Li, Wenhao Tang, Wenbo Li, Yinuo Chen, Qi Yao, Ke Yang, Weiyang Wang, Shengbang Liu, Yufan Chen, Haoyang Yu, Tianlin Li, Quanlu Zhang, Boxun Li, Feng Gao, Chao Yu, Yu Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.41437) · [PDF](https://arxiv.org/pdf/2612.41437) · [HF](https://huggingface.co/papers/2612.41437)

Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We…

## 86. R^2: Geometric Regressors Are Effective Point Cloud Registration Learners

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Hao Deng, Xiangtai Yang, Runzhao Yao, Hao Hu, Zhiqiang Tian, Lin Wang, Shaoyi Du
- 链接：[arXiv](https://arxiv.org/abs/2612.37025) · [PDF](https://arxiv.org/pdf/2612.37025) · [HF](https://huggingface.co/papers/2612.37025)

We propose R^2, a point cloud registration framework that recasts registration as one-shot shared geometry regression. Instead of learning explicit correspondences or descriptors, R^2 predicts a shared, pair-conditioned canonical space for both partial observations. Using a compact set of geometric anchors, R^2 assigns canonical coordinates to sampled points from both views, including points outside the overlapping…

## 87. Knowledge Distillation as Conditional Generation

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jiequan Cui, Beier Zhu, Qingshan Xu, Pengguang Chen, Bei Yu, Hanwang Zhang, Richang Hong
- 链接：[arXiv](https://arxiv.org/abs/2507.14503) · [PDF](https://arxiv.org/pdf/2507.14503) · [HF](https://huggingface.co/papers/2507.14503)

Knowledge distillation (KD) typically transfers knowledge by matching paired teacher and student representations or predictions, overlooking potential variations in the predictability of teacher knowledge from student representations. In this paper, we reformulate KD as a conditional generative problem and propose Conditional Generation for Knowledge Distillation (CondKD), which models the conditional distribution…

## 88. Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Jyoti Leeka
- 链接：[arXiv](https://arxiv.org/abs/2612.40654) · [PDF](https://arxiv.org/pdf/2612.40654) · [HF](https://huggingface.co/papers/2612.40654)

Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries. Synthetic testing provides executable oracles, while production telemetry shows customer exposure, but neither alone connects a suspicious implementation path to a reproducible, prioritized, independently reviewed engineering change. We present Regression Scout, a deployed…

## 89. Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, coding
- 作者：Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu, Ngo Tan Vu Khanh
- 链接：[arXiv](https://arxiv.org/abs/2612.40693) · [PDF](https://arxiv.org/pdf/2612.40693) · [HF](https://huggingface.co/papers/2612.40693)

Coding agents omit security checks their repository already provides. We present code-site threat obligations (STO), a training-free defense: before the agent edits a function, an advisor reads the surrounding file and states which input is attacker-controlled and what must be enforced there. On 138 guard-reusing fixes from 110 Go, npm and PyPI projects, we measure security and behavior where no fix is needed.…

## 90. Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Yu Wang, Xiaofei Zhou, Han Yan, Baicheng Chen, Zhiyuan Zeng, Wei Xu, Yinpeng Dong, Xiaojian Li
- 链接：[arXiv](https://arxiv.org/abs/2612.40708) · [PDF](https://arxiv.org/pdf/2612.40708) · [HF](https://huggingface.co/papers/2612.40708)

Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate these questions, we introduce the Fail or Foul Benchmark (FoFBench). We construct 720 task instances from 15 base tasks by varying failure…

## 91. Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, coding, spec
- 作者：Sneha Deshmukh
- 链接：[arXiv](https://arxiv.org/abs/2612.40754) · [PDF](https://arxiv.org/pdf/2612.40754) · [HF](https://huggingface.co/papers/2612.40754)

Reasoning models answer better when they spend more compute at inference: a larger model, a longer chain of thought, or several samples combined by voting. Advice on how to split this compute comes from cost models built for large-batch serving, where reading the model weights is shared across many requests. Kinetics, a recent scaling law of this kind, notes that its conclusions may not hold for local use, where…

## 92. Are Images Necessary for Visual Safety Alignment?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Langqi Yang, Tianhang Zheng, Yuhan Li, Kedong Xiu, Mengnan Zhao, Youbang Sun, Qiaosheng Zhang, Chaochao Lu, Zhan Qin, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.40825) · [PDF](https://arxiv.org/pdf/2612.40825) · [HF](https://huggingface.co/papers/2612.40825)

Visual safety alignment for vision-language models (VLMs) typically relies on safety training images. Text-only training, by contrast, is widely assumed to transfer poorly to visual inputs without extra mechanisms to bridge the modality gap between vision and text. Here we present two findings that motivate us to rethink this assumption. First, we find that text specifies safety-relevant conditions more reliably…

## 93. Physical-Semantic Guided Underwater Image Enhancement via Label-Free Transmission Estimation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Ying Zhang, Yuquan Wu, Yali Li
- 链接：[arXiv](https://arxiv.org/abs/2612.40838) · [PDF](https://arxiv.org/pdf/2612.40838) · [HF](https://huggingface.co/papers/2612.40838)

Underwater image enhancement remains challenging due to complex degradation patterns caused by light absorption and scattering. While transmission maps can capture the spatially varying degradation, they lack real labels and are insufficient for reliable global color recovery. To address the above limitations, we propose a Physical-Semantic Guided Underwater Image Enhancement (PS-UIE) method. Specifically, for…

## 94. Predicting Chain-of-Thought Correctness from Trajectory Geometry

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Arjun Balaji
- 链接：[arXiv](https://arxiv.org/abs/2612.40886) · [PDF](https://arxiv.org/pdf/2612.40886) · [HF](https://huggingface.co/papers/2612.40886)

We ask whether the geometry of a chain-of-thought (CoT) trace, meaning how it moves through semantic space beyond its raw length, predicts whether its final answer is correct, and whether that prediction is useful in practice. Across 2,800 traces from five language models on FOLIO, GSM8K, and PrOntoQA, we extract interpretable trajectory features (transition energy, path entropy, semantic drift, loopiness,…

## 95. Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark
- 作者：Antao Xiang, Hohei Chan, Jiexin Wang, Ningning Ding, Huiping Zhuang, Deheng Ye, Mengchen Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.40912) · [PDF](https://arxiv.org/pdf/2612.40912) · [HF](https://huggingface.co/papers/2612.40912)

Diffusion policies are promising for cooperative multi-agent reinforcement learning (MARL) because they can represent multimodal joint action distributions. However, existing methods supervise only the final executed action, leaving intermediate denoising steps unguided. This causes poor coordination when agents execute their denoising processes independently. We propose DiMAC, a novel diffusion-based offline MARL…

## 96. SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec
- 作者：Yichao Fu, Chao Zhang, Wensong Bai, Hanbin Zhao, Hui Qian
- 链接：[arXiv](https://arxiv.org/abs/2612.40925) · [PDF](https://arxiv.org/pdf/2612.40925) · [HF](https://huggingface.co/papers/2612.40925)

Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the agent's robustness. However, existing PBT frameworks often fail in real-world interactions where human partners exhibit non-stationary…

## 97. Improving DiskANN Search Throughput with Residual Quantization, Query-Dependent Entry Points, and Block Reuse

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Denis Zubarev, Dmitry Devyatkin, Sergey Volkov, Alexander Naumchev, Ilya Sochenkov
- 链接：[arXiv](https://arxiv.org/abs/2612.40938) · [PDF](https://arxiv.org/pdf/2612.40938) · [HF](https://huggingface.co/papers/2612.40938)

DiskANN enables approximate nearest neighbor search on datasets that exceed main memory capacity by storing the search graph on disk. We present a set of complementary extensions to DiskANN to improve search throughput, with a focus on offline batch processing. We combine residual quantization, which improves candidate distance estimates without increasing the per-vector code size, with query-dependent entry points…

## 98. SURCO: Survivor Compensation for Recurrent State Pruning of State Space Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, long context, language model
- 作者：Apurba Prasad Padhy, Fernando Camacho, Saibal Mukhopadhyay
- 链接：[arXiv](https://arxiv.org/abs/2612.40980) · [PDF](https://arxiv.org/pdf/2612.40980) · [HF](https://huggingface.co/papers/2612.40980)

State-space language models replace a growing KV cache with a fixed-size recurrent state, but this state can still become a substantial inference cost at scale. Recent state-pruning methods show that the recurrent state dimension can be reduced considerably while retaining useful model quality, making state pruning a direct lever for reducing inference cost. We study an orthogonal question: once a pruning mask and…

## 99. Surface, Pairwise, or Joint: When to Escalate Context Selection under Reducible Uncertainty

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark
- 作者：Guoquan Qi, Zhilin He, Hongming Zhang, Bo Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.41020) · [PDF](https://arxiv.org/pdf/2612.41020) · [HF](https://huggingface.co/papers/2612.41020)

When a language agent's history exceeds its context budget, selecting what to retain is challenging because message-level scores can favor repeated information, while pairwise values can miss redundancy that emerges only across larger sets. Existing methods retrieve memories using recency, importance, and relevance, page information between active context and external memory, and link memory notes. However, they…

## 100. WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang
- 链接：[arXiv](https://arxiv.org/abs/2612.41035) · [PDF](https://arxiv.org/pdf/2612.41035) · [HF](https://huggingface.co/papers/2612.41035)

In Weight Space Programming, a large language model writes a program that computes a weight update. To assess the potential of this approach for efficient and stable robot learning, we test how well edits transfer across tasks and which skills the robot retains. We study a program that edits one visual projection in a vision-language-action policy. It uses the projection's original output on a clean image as the…

## 101. Turning Sampling Uncertainty into Risk Guarantees for MLLM-Based Video Temporal Grounding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Ao Li, Yongxin Ge, Huijun Liu, Shuanghong Huang, Heng Zhao, Joey Tianyi Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.41065) · [PDF](https://arxiv.org/pdf/2612.41065) · [HF](https://huggingface.co/papers/2612.41065)

Multimodal large language models are now the prevailing approach to video temporal grounding, verbalizing the timestamps of a queried moment in a textual response. Such a response is equally fluent whether its timestamps are accurate or erroneous, providing no calibrated indication of how reliable the estimate is. In this paper, we formalize reliable temporal grounding as a risk control problem and turn the point…

## 102. Clarification Timing under a Fixed Search Budget

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model
- 作者：Zhimei Chen, Mu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.41080) · [PDF](https://arxiv.org/pdf/2612.41080) · [HF](https://huggingface.co/papers/2612.41080)

Top-leading solutions for deep search let an agent issue many searches on behalf of a user and return a grounded answer, and increasingly let it ask a clarifying question when a request admits several readings. The agent must then decide when to ask: before the first search, or after a round of exploration, on the presumption that what it finds will make the question better informed. Whether this presumption holds…

## 103. Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Guodong Zheng, Qiyang Zhou, Enneng Yang, Sijie Yang, Yihan Chen, Yan Sun, Peng Wang, Xiaochun Cao, Li Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.41191) · [PDF](https://arxiv.org/pdf/2612.41191) · [HF](https://huggingface.co/papers/2612.41191)

In continual reinforcement learning (CRL), an agent's ability to learn new tasks can gradually decline as training progresses, a phenomenon known as loss of plasticity. Recent studies have explored orthogonal regularization to mitigate this decline. However, our analysis of several such methods reveals a trade-off between enforcing orthogonality in the weight matrices and adapting to new tasks. We also find that (1)…

## 104. MIF-Diag: LLM-based metric-log fusion for metrics-insufficient fault diagnosis in big-data platforms

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Xuewei Chen, Gou Tan, Pengfei Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.41219) · [PDF](https://arxiv.org/pdf/2612.41219) · [HF](https://huggingface.co/papers/2612.41219)

Fault diagnosis is important for timely recovery in big-data platforms. Existing multimodal methods combine metrics and logs for fault diagnosis. However, metrics collected within a monitoring window can provide limited information for distinguishing fault types. Existing studies mainly examine the effect of removing metrics and provide limited evidence about fault diagnosis under this condition. We define such…

## 105. Parrot: Pareto-Guided Search for Compositional Perturbation Testing of Deep Learning Systems

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Arooj Arif, Tobias Hartung, Elena Botoeva, Alexandros Koliousis
- 链接：[arXiv](https://arxiv.org/abs/2612.41227) · [PDF](https://arxiv.org/pdf/2612.41227) · [HF](https://huggingface.co/papers/2612.41227)

Deep learning models remain vulnerable to input perturbations, particularly when multiple corruptions co-occur. Compositional robustness testing poses two challenges: the combinatorial growth of the perturbation space and identifying configurations that expose model weaknesses without severely distorting the inputs. We present Parrot, a Pareto-guided framework for configuration-level compositional robustness…

## 106. DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Zhexuan Gu, Zonglin Yang, Guan Wang, Yancheng Yuan
- 链接：[arXiv](https://arxiv.org/abs/2612.41241) · [PDF](https://arxiv.org/pdf/2612.41241) · [HF](https://huggingface.co/papers/2612.41241)

Post-training quantization (PTQ) substantially reduces the deployment costs of large language models (LLMs), yet preserving model quality remains challenging at extremely low bit widths. In this paper, we propose DuetQ, an efficient optimization framework that jointly optimizes the codebooks and assignments for PTQ. The key idea is to decouple continuous layer-wise reconstruction loss from discrete quantization by…

## 107. SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Yuqi Chen, Sixuan Li, Qinglin He, Xueai Li, Henry Hengyuan Zhao, Arden Sun, Sijie Hu, Zhan Lin, Yunfeng Cai, Bin Zhu, Zhiwu Chen, Ying Li
- 链接：[arXiv](https://arxiv.org/abs/2612.41259) · [PDF](https://arxiv.org/pdf/2612.41259) · [HF](https://huggingface.co/papers/2612.41259)

Must a large language model (LLM) reason about every individual to simulate a society accurately? We find that learning to predict individual actions can improve collective forecasts, yet accurate social simulation does not require reasoning about every individual. We introduce SocietyFold, which preserves individual interactions while adapting the scale of prediction. We train a unified social world model using…

## 108. MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, spec
- 作者：Kefei Yan, Ziyi Yang, Hanlong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.41301) · [PDF](https://arxiv.org/pdf/2612.41301) · [HF](https://huggingface.co/papers/2612.41301)

Can an agent solve the same logic puzzle from a floor plan and from a written description of it? MurdokuBench pairs these views on 1,000 puzzles and includes 60 larger text puzzles. Agents can inspect and edit the board and run code. They must place every person correctly and identify the culprit. Three models solved 98.1-98.7% of the paired puzzles in a text interface and 47.3-71.0% in a screenshot interface. On…

## 109. Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language
- 作者：Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer, Majid Jaberi-Douraki
- 链接：[arXiv](https://arxiv.org/abs/2612.41316) · [PDF](https://arxiv.org/pdf/2612.41316) · [HF](https://huggingface.co/papers/2612.41316)

The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines deterministic signal detection, multidimensional evidence profiling, and agentic investigation with external scientific evidence. We processed…

## 110. Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.41397) · [PDF](https://arxiv.org/pdf/2612.41397) · [HF](https://huggingface.co/papers/2612.41397)

A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and…

## 111. Discriminative Flow Matching: A Teacher-Guided Feature Regularize

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, retrieval
- 作者：Om Govind Jha, Manoj Bamniya, Ayon Borthakur
- 链接：[arXiv](https://arxiv.org/abs/2612.41405) · [PDF](https://arxiv.org/pdf/2612.41405) · [HF](https://huggingface.co/papers/2612.41405)

We investigate whether a teacher-guided latent vector field can serve as a feature-space regularizer for discriminative visual representation learning. We introduce Discriminative Flow Matching (DFM), pairing a strongly augmented student representation with a weakly augmented exponential-moving-average (EMA) teacher representation. A conditional vector field is trained along linear interpolations between the two…

## 112. GeoPlan: Geometric Foundation Model as a Planner

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, planning
- 作者：Zanming Huang, Zixun Huang, Cho-Ying Wu, Jinsu Yoo, Hengyuan Zhang, Zheda Mai, Xinyu Huang, Wei-Lun Chao, Liu Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.41410) · [PDF](https://arxiv.org/pdf/2612.41410) · [HF](https://huggingface.co/papers/2612.41410)

We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-pose prediction capabilities, GeoPlan generates future trajectories without an additional planning head. Specifically, we introduce learnable prompts as placeholders for future image frames, enabling the GFM to predict…

## 113. MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi
- 链接：[arXiv](https://arxiv.org/abs/2612.41428) · [PDF](https://arxiv.org/pdf/2612.41428) · [HF](https://huggingface.co/papers/2612.41428)

Large language models are highly sensitive to prompt design, motivating reflective optimization methods that automate prompt refinement. Recent approaches such as GEPA use natural-language reflection to diagnose failures and propose prompt mutations. However, practical optimization often involves competing objectives, such as maximizing task accuracy while minimizing inference cost. We propose Multi-Objective GEPA…

## 114. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, coding
- 作者：You Qin, Bobo Li, Roger Zimmermann, Hao Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.41453) · [PDF](https://arxiv.org/pdf/2612.41453) · [HF](https://huggingface.co/papers/2612.41453)

Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames. We present StreamFork, a dual-system framework for parallel streaming video reasoning. A lightweight monitor scores…

## 115. WorldShop: Training-Free Scene Editing for Interactive World Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, spec, retrieval
- 作者：Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag
- 链接：[arXiv](https://arxiv.org/abs/2612.41455) · [PDF](https://arxiv.org/pdf/2612.41455) · [HF](https://huggingface.co/papers/2612.41455)

Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive…

## 116. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.41456) · [PDF](https://arxiv.org/pdf/2612.41456) · [HF](https://huggingface.co/papers/2612.41456)

Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning…

## 117. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, retrieval
- 作者：Shengqiong Wu, Michael Ying Yang, Long Chen, Angela Dai, Ranjay Krishna, Hao Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.41457) · [PDF](https://arxiv.org/pdf/2612.41457) · [HF](https://huggingface.co/papers/2612.41457)

Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it…

## 118. DeCoRF-Net: Depth Consistency Enhancement and Cross-Modal Residual Fusion for Small Object Detection in UAV Imagery

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec
- 作者：Jinqi Bai, Chang Liu, Haimiao Zhang, Ligen Shi, Mohan Xu, Jun Qiu
- 链接：[arXiv](https://arxiv.org/abs/2612.40617) · [PDF](https://arxiv.org/pdf/2612.40617) · [HF](https://huggingface.co/papers/2612.40617)

Distant small objects occupy few pixels in UAV imagery and are difficult to distinguish from cluttered backgrounds. Monocular depth estimation on the full image can also blur their depth boundaries. To address these problems, we propose DeCoRF-Net, a small object detector that enhances depth consistency and uses residual fusion across modalities. A monocular depth estimator with fixed weights predicts depth for both…

## 119. CARGO: Capacity-Aligned Routing via Generated Orders for the k-Delivery Traveling Salesman Problem

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, coding
- 作者：Jiajun He
- 链接：[arXiv](https://arxiv.org/abs/2612.40635) · [PDF](https://arxiv.org/pdf/2612.40635) · [HF](https://huggingface.co/papers/2612.40635)

Bike-sharing rebalancing requires short routes that move bicycles from surplus to deficit stations without exceeding vehicle capacity. The k-delivery Traveling Salesman Problem (k-dTSP) models this task with interchangeable units. A capacity-K vehicle must serve every pickup or delivery event exactly once, keep its load between 0 and K throughout the tour, and minimize travel distance. Existing neural combinatorial…

## 120. QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, spec
- 作者：Ziyang Dou, Ao Liu, Linjing Li, Haoran Ou, Beibei Li
- 链接：[arXiv](https://arxiv.org/abs/2612.40649) · [PDF](https://arxiv.org/pdf/2612.40649) · [HF](https://huggingface.co/papers/2612.40649)

In this work, we study inference-time jailbreak defense against multimodal attacks on vision-language models (VLMs). Existing defenses often estimate jailbreak risk directly in the raw hidden space or subspaces derived from it, and then apply fixed interventions. Such designs have two limitations. First, the representation spaces retain residual benign task semantics that may interfere with risk estimation. Second,…
