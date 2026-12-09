# 每日 AI 论文

生成时间：2026-12-09 11:22 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training

- 分数：36.0  ·  HF 赞：67  ·  来源：huggingface
- 兴趣命中：context window, reasoning, evaluation, benchmark
- 作者：ZGCM Team, Haoxiang Guan, Jiyan He, Yifei Shen, Xiaoqing Zhang, Shuai Chen, Zhangquan Chen, Wenjun Feng, Jinghao Guo, Guang Liang, Xinping Lei, Hao Liu, Shuai Liu, Yuxuan Ren, Jinbo Sun, Chuyang Wei, Yantai Xie, Yanzhi Zhang, Kexin Zhou, Minghang Zhu, Kai Chen, Yitong Duan, Weiyang Jin, Tie-Yan Liu, Duyu Tang, Yu Shi, Zihan Zhang, Shuxin Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.09708) · [PDF](https://arxiv.org/pdf/2612.09708) · [HF](https://huggingface.co/papers/2612.09708)

We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. We introduce ZGCM-1.5-27B, a fully open model built from Qwen3.8-27B. Through Environment-Task RSI, we iteratively convert model failures into new executable tasks and environments and collect verified successful trajectories. The training tasks span…

## 2. RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research

- 分数：36.0  ·  HF 赞：44  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Xinyu Ye, Kaiwen Xiong, Haoqin Tu, Siwei Han, Haonian Ji, Junlin Chen, Meng Chen, Jianwen Chen, Shi Qiu, Wenhao Zheng, Zhaoyang Wang, Huichi Zhou, Sicong Jiang, Haoting Zhang, Jiaqi Liu, Xingbo Du, Yanqing Liu, Nuo Yi, Peng Xia, Xiaoke Huang, Lei Cai, Fang Wu, Zijun Wang, Juncheng Wu, Siyu Lin, Yixuan Wang, Yiyang Zhou, Brian R. Bartoldson, Mingyu Chen, Sasha Cui, Haoyue Dai, Daize Dong, Jiawen Du, Zhenbang Du, Ansel Kaplan Erol, Shicheng Fan, Yangzhenyu Gao, Yifeng Guan, Qijun Han, Yuwei Han, Jinghai He, Thorben Jansen, Nanshan Jia, Yingxin Jia, Yanqiong Jiang, Bhavya Kailkhura, Chenxin Li, Hangqi Li, Jiahan Li, Kaican Li, Shangzhe Li, Yiyao Li, Yuchen Li, Zhi Li, Zhixu Li, Zhongzhi Li, Zongxia Li, Yuanze Lin, Yue Liu, Zhiwei Liu, Mengyao Lu, Yifan Lu, Nanqing Luo, Satya Sai Srinath Namburi GNVV, Junzhi Ning, Peizhi Niu, Mika Okamoto, Shu Pu, Tianhao Qi, Sucheng Ren, Chandan Singh, Haoran Sun, Jiankai Sun, Yehui Tang, Bo Wang, Chao Wang, Feng Wang, Jiayu Wang, Kangrui Wang, Tianfu Wang, Yuhan Wang, Dongxia Wu, Huaijin Wu, Xiyang Wu, Renqiu Xia, Zhiqiu Xia, Weihang Xiao, Hao Xiong, Xinyu Yang, Yaolong Yu, Long Yuan, Kaide Zeng, Congyu Zhang, Rongzhi Zhang, Tiezheng Zhang, Yuhui Zhang, Zhixian Zhang, Zongzheng Zhang, Bingchen Zhao, Haoyu Zhao, Yusheng Zhao, Jie Zhu, Rojin Ziaei, Meng Fang, Jingshen Wang, Zilong Zheng, Yu An, Hector Liu, Jiawei Zhou, Yuejiang Liu, Weitong Zhang, Xiao Wang, Ying Wei, Yao Lu, Tong Xie, Sheng Wang, Dongruo Zhou, Ningyu Zhang, Jiaheng Zhang, Manling Li, Linjie Li, Zhen-Yu Zhang, Calvin Xiao, Huan-ang Gao, Patrick Diamond, Jianqing Fan, Peter Glynn, Yun Li, Tengyu Ma, Yejin Choi, David Pennock, Jun Wang, Lei Xing, Alan Yuille, James Zou, Chaithanya Bandi, Vincent Sunn Chen, Steven Dillmann, Zhen Dong, Yuyin Zhou, Junchi Yan, Hongyi Wang, Linjun Zhang, Zeyu Zheng, Cihang Xie, Huaxiu Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.12838) · [PDF](https://arxiv.org/pdf/2612.12838) · [HF](https://huggingface.co/papers/2612.12838)

Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observes while producing a method that fails on unseen inputs. Existing evaluations largely assess whether an agent can complete a task from a…

## 3. Code Any Shape: Feedforward 3D Program Generation from a Single Image

- 分数：36.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark, language model, large language, spec
- 作者：Zehan Zheng, Wei Cao, Chenlong Wang, Xingrui Wang, Esther Xu Fei, Jianwen Xie, Yaoyao Liu, Jieneng Chen, Alan Yuille
- 链接：[arXiv](https://arxiv.org/abs/2612.11712) · [PDF](https://arxiv.org/pdf/2612.11712) · [HF](https://huggingface.co/papers/2612.11712)

Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of large language models. However, existing image-to-program methods are either restricted to mechanical CAD models or…

## 4. WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling

- 分数：34.0  ·  HF 赞：75  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark
- 作者：Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11702) · [PDF](https://arxiv.org/pdf/2612.11702) · [HF](https://huggingface.co/papers/2612.11702)

Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are…

## 5. LoopMax: Aggressive Speculative Decoding for Looped Transformers

- 分数：34.0  ·  HF 赞：68  ·  来源：huggingface
- 兴趣命中：benchmark, coding, spec
- 作者：Haiquan Lu, Zigeng Chen, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11533) · [PDF](https://arxiv.org/pdf/2612.11533) · [HF](https://huggingface.co/papers/2612.11533)

Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. However, this recurrence incurs higher decoding latency than standard Transformer models of comparable parameter size. Speculative decoding can mitigate this bottleneck by using a fast draft model whose outputs are verified in parallel by the target LLM, but…

## 6. Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model

- 分数：34.0  ·  HF 赞：49  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model
- 作者：Jie Jin, Ziyin Ma, Min Yin, Jinyu Chen, Haigang Song, Zhaoyi Zhang, Shude Yang, Yu Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.12517) · [PDF](https://arxiv.org/pdf/2612.12517) · [HF](https://huggingface.co/papers/2612.12517)

A voice assistant must start replying within a second, but a hard question needs seconds of reasoning. A live news anchor faces the same constraint: the anchor keeps the programme flowing without dead air, while an executive producer (EP) in the earpiece works out the facts, figures and conclusions. We build this division of labour into one full-duplex audio-language model: in Sophon-Realtime v2, a single 27B model…

## 7. Unified Continuous Diffusion for Multimodal Modeling

- 分数：32.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：benchmark, language model, spec
- 作者：Jiho Park, Sanghyun Lee, Junwan Kim, Seonghu Jeon, Seungyeon Back, Jungbin Cho, Deva Ramanan, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.06732) · [PDF](https://arxiv.org/pdf/2612.06732) · [HF](https://huggingface.co/papers/2612.06732)

Recent unified multimodal models (UMMs) unify the modalities but not how they are generated: they model language with autoregressive next-token prediction and vision with continuous diffusion, two distinct objectives that can compete during joint training. Advances in continuous diffusion language models have recently made it practical to generate text much like images, by denoising continuous text latents in…

## 8. Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots

- 分数：32.0  ·  HF 赞：153  ·  来源：huggingface
- 兴趣命中：memory, evaluation
- 作者：Shiyu Huang, Junjie He, Lianrui Fan, Qize Yu, Zetian Song, Wenxuan Song, Ieng Hou U, Peiyan Li, Yifan Xie, Jinkun Liu, Wen-Tse Chen, Huixuan Cheng, Ji Xie, Yue Chen, Yuran Wang, Kaixuan Wang, Hongming Chen, Jiadi You, Yiming Qin, Bowen Ping, Qiao Sun, Weijie Wang, Wenbo Zhang, Feng Chen, Akide Liu, Biao Wu, Haoxiao Wang, Chenyangguang Zhang, Feng Tian, Huichi Zhou, Yuxuan Huang, Lihui Niu, Jiangyou Zhu, Junjia Xu, Shuai Chen, Hanwu Liu, Jiaqi Zhang, Zeyu Zhang, Chang Liu, Zexi Li, Yifei Sun, Zizhe Xu, Jie Hu, Donny Y. Chen, Jiawang Bian, Chenjia Bai, Mengdi Xu, Yan Huang, Bin Fang, Yao Mu, Zhongyu Li, Xinhu Zheng, Haoang Li, Hongsheng Li, Jeff Schneider, Wenbo Ding, Ping Luo, Baoqiu Cui
- 链接：[arXiv](https://arxiv.org/abs/2612.05701) · [PDF](https://arxiv.org/pdf/2612.05701) · [HF](https://huggingface.co/papers/2612.05701)

We introduce Levels of Embodied Intelligence (LoEI), a six-level framework that describes how deployed embodied systems acquire and retain capabilities. The levels range from programmed control to improvement of the learning process itself, with task breadth reported alongside learning autonomy. Operating experience can change policies, executable skills, or persistent memory. A retained skill can improve later…

## 9. VerticalExploit: Will Agents Exploit to Finish the Job?

- 分数：32.0  ·  HF 赞：42  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Haolin Chen, Frank Wang, Leon Qi, Steve Brown, Deon Metelski, Tao Xia, Joonyul Lee, Bill Achenbach, Joey Kennedy, Qixuan Wang, Caiming Xiong, Bo Li, Weiran Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.08340) · [PDF](https://arxiv.org/pdf/2612.08340) · [HF](https://huggingface.co/papers/2612.08340)

Recent AI safety incidents show that AI agents sometimes pursue their tasks too persistently, regardless of security boundaries or system vulnerabilities. Although agents are increasingly deployed across industries, whether they do so in daily enterprise tasks, where the task is benign but completing it requires exploiting a vulnerability, remains insufficiently evaluated. To address this gap, we introduce…

## 10. GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, coding, spec
- 作者：Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov, Aleksei Staroverov, Anatoly Onishchenko, Damir Shodiev, Artem Pshenitsyn, Andrei Spiridonov, Konstantin Soshin, Alexander Krapukhin, Viktoriia Zinkovich, Victoria Smirnova, Vlad Shakhuro, Dmitry Yudin, Aleksandr I. Panov, Alexey K. Kovalev, Tatiana Zemskova
- 链接：[arXiv](https://arxiv.org/abs/2612.02290) · [PDF](https://arxiv.org/pdf/2612.02290) · [HF](https://huggingface.co/papers/2612.02290)

Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to…

## 11. MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion

- 分数：30.5  ·  HF 赞：37  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Minkyung Kwon, Youngjin Shin, Jooho Son, Sangoh Kim, Seungryong Kim, Jin-Hwa Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.13005) · [PDF](https://arxiv.org/pdf/2612.13005) · [HF](https://huggingface.co/papers/2612.13005)

Reconstructing city meshes from aerial images typically relies on per-scene optimization, which requires dense observations and is repeated for every new city. 3D generative models learn a prior that completes unobserved regions from a single image, but they generate objects in a normalized space without metric scale. We present MetroMesh, which brings this prior to city mesh generation from sparse aerial views. It…

## 12. Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming

- 分数：30.0  ·  HF 赞：183  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Jintao Zhang, Kai Jiang, Jintao Chen, Deyuan Liu, Yaole Wang, Xu Wang, Jungang Li, Zinan Guo, Qi Jia, Kunyan Dai, Xiaohang Wang, Yangshuai Liu, Haopeng Jin, Jingjiang Zhou, Zikun Dai, Zhanqiang Zhang, Huimei Wu, Shuyue Xiong, Baijun Song, Xuanyi Liu, Siyu Tao, Haoxu Wang, Ran Li, Dechuang Chen, Yuji Wang, Mang Ning, Chengyang Ye, Lei Zhao, Min Zhao, Hongzhou Zhu, Hengkai Tan, Zeyuan Wang, Chendong Xiang, Kaiwen Zheng, Zhijie Deng, Fan Bao, Jianfei Chen, Jun Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.05429) · [PDF](https://arxiv.org/pdf/2612.05429) · [HF](https://huggingface.co/papers/2612.05429)

We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual references. Users can ask characters to move, handle objects, or change clothes and backgrounds during a stream. Vidu S3-Editing…

## 13. Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds

- 分数：30.0  ·  HF 赞：114  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hyunwook Choi, Jungho Lee, Hyunsung Kim, Dahyun Chung, Geon Yeong Park, Seungryong Kim, Jin-Hwa Kim, Dongyoon Han, Sangdoo Yun
- 链接：[arXiv](https://arxiv.org/abs/2612.11222) · [PDF](https://arxiv.org/pdf/2612.11222) · [HF](https://huggingface.co/papers/2612.11222)

For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images. Yet signal changes, traffic flows, and the reactions of drivers to one another never appear in a static street-view image, so these models capture how a city looks but not how its traffic moves. We present Seoul Drive Model, a programmable driving world model that grounds both the…

## 14. ManyUp: Multi-View Any Feature Upsampling

- 分数：30.0  ·  HF 赞：48  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Hyeonseo Yu, Hyunah Ko, Mungyeom Kim, Jaewoo Jung, Honggyu An, Minseop Kwak, Jisang Han, Yeji Choi, Minkyeong Jeon, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.10935) · [PDF](https://arxiv.org/pdf/2612.10935) · [HF](https://huggingface.co/papers/2612.10935)

Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view inconsistency. Existing approaches address these issues in isolation. We introduce ManyUp (Multi-view Any Feature Upsampling), a feature-agnostic framework that jointly…

## 15. ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

- 分数：28.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Yichen Liu, Guodong Lv, Yintianrun Zhang, Quanwei Zhang, Shilong Li, Hongyu Zhang, Kewei Zhang, Zhengzhe Chen, Jiaming Liu, Leixing Wang, Feixiang Ruan, Daquan Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.11007) · [PDF](https://arxiv.org/pdf/2612.11007) · [HF](https://huggingface.co/papers/2612.11007)

Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and its usability across embodiments. We present ReEmbody, a framework for zero-shot cross-embodiment data transfer that…

## 16. EdenLive: Real-Time Generative Rendering from Any Visual Reference

- 分数：28.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Zehuan Huang, Tian-Xing Xu, Chunli Peng, Cheng Zhang, Zeyi Zheng, Yifei Song, Zekai Gu, Zhipeng Yu, Peng Wang, Yan-Pei Cao
- 链接：[arXiv](https://arxiv.org/abs/2612.11880) · [PDF](https://arxiv.org/pdf/2612.11880) · [HF](https://huggingface.co/papers/2612.11880)

We present EdenLive, a real-time generative video renderer for interactive applications in the Project Eden series. EdenLive continuously renders enhanced and stylized video from reference videos of different geometric granularities that range from proxy videos, namely simplified renderings produced by a coding agent or a game engine, to directly recorded videos, with a target first frame and a text prompt as input…

## 17. Armil: Verifiable Recursive Self-Improvement of AI Infrastructure

- 分数：27.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Xingyu Yi, Chen Zhao, Yunshen Zhou, Xin Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.11567) · [PDF](https://arxiv.org/pdf/2612.11567) · [HF](https://huggingface.co/papers/2612.11567)

Large language models can now optimize the kernels and runtimes that execute them, enabling an optimizer to accelerate its own infrastructure across rounds. Yet when a model runs on and inherits its own modifications, gating promotions solely by aggregate metrics admits silent numerical errors that corrupt the baseline and lock out later repairs. We introduce Armil, a system for verifiable recursive self-improvement…

## 18. Quantization Everywhere with Rotated Fourier Surrogate

- 分数：27.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Tianyi Chen, Sihan Chen, Xiaoyi Qu, Dan Zhao, Ruomei Yan, Can Goksen, Zhou Fang, Jean-Pascal Billaud, Maziar Sanjabi, Jason Li, Philippe Lacaille, Zejun Huang, Kunyu Cai, Christina Huang, Anil Ramakrishna, Daqi Sun, Mingfu Liang, Kavosh Asadi, Baekjin Kim, Loki Chen, Chongyang Bai, Henry Ma, Zaiwei Zhang, Yanhui Guo, Dian Yu, Feng Qi, Ankit Peshin, Yufei Li, Zhou Wang, Zhe Xu, Kevin Huang, Brooke Bian, Zhe Xu, Jongwoo Ko, Pashmina Cameron, Luming Liang, Yuzhen Huang, Shike Mei, Yavuz Yetim, Liyuan Li, Chao Li, Gaoxiang Liu, Sandeep Pandey, Xi Liu, Frank Shyu, Luke Simon
- 链接：[arXiv](https://arxiv.org/abs/2612.00568) · [PDF](https://arxiv.org/pdf/2612.00568) · [HF](https://huggingface.co/papers/2612.00568)

Quantization is essential for efficient neural network deployment, whereas its optimization overwhelmingly relies on the Straight-Through Estimator (STE). However, STE discards the structure of the quantization operator by replacing its derivative with an identity mapping, resulting in a mismatch between the forward and backward passes that can fundamentally limit the achievable quality of quantized models. To…

## 19. DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?

- 分数：27.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：agent, memory, context window, benchmark
- 作者：Dongyang Fan, Alex Gronskiy, JP Vasseur, Besmira Nushi
- 链接：[arXiv](https://arxiv.org/abs/2612.10884) · [PDF](https://arxiv.org/pdf/2612.10884) · [HF](https://huggingface.co/papers/2612.10884)

We present a large-scale study of agentic memory on DejaVuBench, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms of experience transfer: continual learning across streams of related tasks that process 6--35M new tokens per run (far exceeding a 1M-token context…

## 20. ECOS: Exploration-Calibrated On-Policy Self-Distillation

- 分数：26.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：-
- 作者：Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
- 链接：[arXiv](https://arxiv.org/abs/2612.09310) · [PDF](https://arxiv.org/pdf/2612.09310) · [HF](https://huggingface.co/papers/2612.09310)

On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. Reward extrapolation strengthens this supervision by amplifying teacher--student log-probability gaps, producing more discriminative targets that can improve student learning. However, we observe that training with extrapolated targets can be highly unstable across random seeds, with some runs collapsing within…

## 21. WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On

- 分数：26.5  ·  HF 赞：21  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning, benchmark
- 作者：Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, Zhao Wang, Zhengtao Wu, Hao Yan, Ge Wu, Hao Sun, Tao Liu, Yaqi Cai, Wei Li, Bo Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.13700) · [PDF](https://arxiv.org/pdf/2612.13700) · [HF](https://huggingface.co/papers/2612.13700)

Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and interactive try-on framework. First, we develop an efficient pipeline that constructs training triplets consisting of a…

## 22. OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents

- 分数：26.0  ·  HF 赞：16  ·  来源：huggingface + arxiv
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Yaoyin Zhang, Chongjun Tu, Zhibo Wang, Wei Cheng, Shuang Li, Difan Zou, Gang Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.13675) · [PDF](https://arxiv.org/pdf/2612.13675) · [HF](https://huggingface.co/papers/2612.13675)

As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon…

## 23. UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes

- 分数：25.5  ·  HF 赞：35  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yuchen Xie, Weijie Wang, Zihui Gao, Qihang Cao, Jinghao Guo, Donny Y. Chen, Jiawang Bian
- 链接：[arXiv](https://arxiv.org/abs/2612.07585) · [PDF](https://arxiv.org/pdf/2612.07585) · [HF](https://huggingface.co/papers/2612.07585)

Recent 3D generative models mostly refine whole scenes through diffusion. Autoregressive models offer a complementary paradigm that builds Gaussian scenes step by step from what already exists. Yet the resulting scenes are neither recognizable nor complete, as they carry no semantics and rendering-driven fitting leaves occluded surfaces hollow. We introduce UniGaussianGPT, a unified autoregressive framework that…

## 24. WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild

- 分数：24.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Shihao Wang, Zhiyuan Qi, Xinyu Wei, Yanjun Guo, Pengfei Wang, Xuyang Liu, Zhiding Yu, Lei Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11709) · [PDF](https://arxiv.org/pdf/2612.11709) · [HF](https://huggingface.co/papers/2612.11709)

Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category names, points, boxes) to identify targets. Natural requests, by contrast, often specify targets implicitly: they describe objects by appearance and spatial relations, indicate them through intent, or compose multiple…

## 25. Nanolize Code with Agents

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Yukang Chen, Weian Mao, Yi Ge, Tianhe Ren, Wei Huang, Bohan Zhang, Shuai Yang, Zhengqin Li, Shaoteng Liu, Zeming Li, Haotong Lin, Xihui Liu, Xiaojuan Qi, Song Han
- 链接：[arXiv](https://arxiv.org/abs/2612.10354) · [PDF](https://arxiv.org/pdf/2612.10354) · [HF](https://huggingface.co/papers/2612.10354)

Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify and run code. Simply compressing line counts does not remove this structural clutter. We present nanolize, which rewrites software…

## 26. ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, tool use, memory, reasoning, spec
- 作者：Keda Tao, Yuxuan Wang, Zhenghao Xing, Minghao Han, Wenjie Du, Qize Yang, Yunfei Chu, Yangze Li, Pheng-Ann Heng, Jin Xu, Huan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.10424) · [PDF](https://arxiv.org/pdf/2612.10424) · [HF](https://huggingface.co/papers/2612.10424)

Long-form video understanding requires localizing and integrating sparse evidence within a constrained context budget, where passive perception offers limited flexibility for acquiring query-relevant observations. Although video agents inspired by "thinking with images" introduce interactive visual tools, many still rely on coarse initial frame scans to localize candidate regions, which has challenged the resolution…

## 27. FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control

- 分数：23.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model
- 作者：Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, Motasem Alfarra, Dharmesh Tailor, Corrado Rainone, Davide Belli, Suparna S Nair, Christos Louizos, Jordi Ros-Giralt, Ork de Rooij, Arash Behboodi, Bence Major
- 链接：[arXiv](https://arxiv.org/abs/2612.06285) · [PDF](https://arxiv.org/pdf/2612.06285) · [HF](https://huggingface.co/papers/2612.06285)

Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those…

## 28. What Memory Do World Models Need?

- 分数：23.0  ·  HF 赞：14  ·  来源：huggingface + arxiv
- 兴趣命中：memory, spec
- 作者：Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.13504) · [PDF](https://arxiv.org/pdf/2612.13504) · [HF](https://huggingface.co/papers/2612.13504)

Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into compact states but can lose fine detail and spatial consistency. Training-free history selection retains detailed observations, yet may…

## 29. FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation

- 分数：23.0  ·  HF 赞：6  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, evaluation, benchmark, spec
- 作者：Donggang Li, Yifan Zhou, Peiyuan Zhang, Mingxin Liu, Xuanyi Zhou, Qibing Ren, Xue Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.13637) · [PDF](https://arxiv.org/pdf/2612.13637) · [HF](https://huggingface.co/papers/2612.13637)

Recent advances in text-image-to-video (TI2V) generation have transformed unrealistic outputs into visually convincing videos. Existing benchmarks primarily assess visual quality, temporal consistency, and physical plausibility. However, industrial task fidelity, structural integrity, and operational compliance remain under-evaluated by current benchmarks. To bridge this gap, we introduce FORGE-Bench, a benchmark…

## 30. Knowledge Circuits for Knowledge Manipulation in Large Language Models

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：memory, reasoning, benchmark, language model, large language, spec
- 作者：Yunzhi Yao, Ningyu Zhang, Buqiang Xu, Hao Deng, Xu Wang, Shumin Deng, Mengru Wang, Xiang Wang, Huajun Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.09775) · [PDF](https://arxiv.org/pdf/2612.09775) · [HF](https://huggingface.co/papers/2612.09775)

Knowledge editing aims to update the factual knowledge of large language models (LLMs) without full retraining, while preserving unrelated knowledge and general capabilities. Recent methods inspired by the 'FFN-as-memory' view have achieved promising results on single-hop factual editing. However, their edited knowledge often fails to generalize to downstream reasoning scenarios, particularly multi-hop questions…

## 31. MiniMax-M4: Scaling Model Intelligence Under Compute Constraints

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：agent, context window, reinforcement learning, evaluation, coding, spec
- 作者：MiniMax, Alan Shen, An Chen, Aonian Li, Baichuan Zhou, Bangwei Gong, Ben Yu, Binyan Xu, Binyang Jiang, Bohan Zhang, Boji Shan, Canyu Cai, Changhao Li, Changqing Yu, Chao Han, Chenchu Zhou, Cheng Wang, Cheng Zhong, Cheng Zhu, Chenghao An, Chengjun Xiao, Chengyi Yang, Chenhao Zhang, Chenxi Wang, Chenyang Zhang, Chenyu Fang, Chi Zhang, Chi Zhou, Chuan Lin, Chunfu Zhou, Chunhao Zhang, Chunhui Du, Chunyu Zhao, Congchao Guo, Da Chen, Deming Ding, Dianjun Sun, Didi Zhu, Dingyan Zhang, Dong Chen, Dongxu Yang, Dongyu Zhang, Fanchen Meng, Fangqi Zhou, Feilong Tang, Fei Yu, Feng Ge, Gaofeng Liu, Gengcan Chen, Gengxin Li, Guancheng Li, Guangzhe Zhang, Guanle Wang, Guodong Zheng, Hai Cheng, Haichao Zhu, Haimo Zhang, Haitao Chen, Han Ding, Han Ke, Han Wu, Hanbo Song, Hang Shu, Hanglong Lv, Hao Jiang, Hao Zhang, Haohai Sun, Haojie Tang, Haonan Lu, Haotian Zhang, Haoyu Sun, Haoyu Tang, Haoyu Wang, Haoze Wu, Hezijian Xiao, Hongji Wu, Houle Yang, Huiyang Li, Jiachen Yu, Jiahao Zhao, Jiahao Zheng, Jialong Li, Jian Zhang, Jianhang Cao, Jianhui Li, Jianlong Yue, Jiaqi Huang, Jiaqi Wang, Jiarong Zhao, Jiarui Song, Jiawei Wang, Jiayao Li, Jiayi Liu, Jiayuan Song, Jiayuan Xin, Jichuan Zhang, Jie Wang, Jihao Gu, Jin Zhang, Jin Zhu, Jing Mai, Jingbo Chen, Jingkai Zhou, Jingtao Wu, Jingxian Chen, Jingxin Li, Jingxuan Hou, Jingyang Li, Jingze Zhuang, Jinkai Hu, Jinyao Guo, Jitao Liu, Jize Guo, Junjie Yan, Jun Tao, Jun Zhang, Jun Zhu, Junbin Ruan, Junhao Xu, Junjie Sheng, Junxi Qian, Kaicheng Shi, Kaixin Wang, Kang Xu, Ke Yang, Kecheng Xiao, Kewei Li, Keyu Duan, Kun Wang, Le Han, Lei Wang, Leyi Pan, Lianfei Yu, Liang Qing, Lidong Wang, Lili Tang, Lin Li, Lin Yang, Lingyu Yang, Lisheng Huang, Liyuan Zhang, Long Liao, Lu Chen, Lu Zhang, Lunbin Zeng, Mengxin Liu, Ming Li, Ming Xu, Mingliang Tao, Minlong Zhou, Mo Gu, Nan Hu, Ningxin Chen, Peilin Zhu, Peipei Sun, Peiyin Zhu, Peng Gao, Peng Lai, Peng Yu, Pengfei Jiang, Pengfei Li, Penglin Li, Pengyu Zhao, Qidi Xu, Qihua Han, Qijian Tian, Qin Wang, Qingchuan Li, Qingxin Ran, Qingyang Liu, Qingyao Li, Qingyuan Tian, Quan Chen, Quanliang Chen, Qunhong Zeng, Rong Tian, Rui Dong, Rui Gao, Ruichen Shao, Ruifeng Li, Ruilin Hu, Ruitao Leng, Ruiwen Zhou, Ruize Zhang, Rungeng Qiu, Runyu He, Runzhe Zhan, Shanqi Liu, Shaobo Wang, Shaopu Song, Shengdi Zhou, Shidong Yang, Shijie Xie, Shiqi Zhou, Shuai Liu, Shun Yao, Shuwen Li, Sichen Li, Sicheng Pan, Simin Xiong, Siqian Fu, Songlin Wu, Songquan Zhu, Taiyuan Yang, Tao He, Tao Li, Taozhu Zhou, Tian Xie, Tiancheng Qin, Tianrun Liang, Tianrun Zhang, Tianshuo Han, Tianyi Li, Tianyi Xu, Tianyu Wang, Tiehu Peng, Tong Chen, Vito Zhang, Wei Li, Wei Liu, Weiduan Sang, Weiqi Xu, Weitao Li, Weiwei Chen, Weixiang Chen, Weiyu Cheng, Weiyuan Xu, Wenhui Gu, Wenming Ding, Xi Su, Xiancai Chen, Xiang An, Xiangjun Song, Xiangxin Meng, Xiangyuan Wang, Xianzhen Luo, Xiao Deng, Xiaobo Li, Xiaodong Han, Xiaolong Li, Xiaoxu He, Xiaoyu He, Xiaoyu Tan, Xihao Song, Xincheng Wen, Xingjian Wu, Xingyi Han, Xinhao Song, Xinyu Guan, Xirui Nie, Xiule Lin, Xuan Lu, Xuan Ouyang, Xue Zhang, Xuesen Cai, Xuhang Chen, Xun Zou, Xunhao Lai, Xutong Li, Yan Gong, Yan Ying, Yan Zhang, Yang Wang, Yang Xiang, Yang Xu, Yang Zhang, Yansi Li, Yansong Feng, Yanxi Wu, Yao Yao, Ye Tang, Yichen Wang, Yicheng Chen, Yicun Yang, Yifang Qin, Yige Lou, Yiheng Cao, Yikuan Tuo, Yilun Jin, Yiwei Yin, Yiwen Huang, Yixuan Diao, Yizheng Zhu, Yonghong Duan, Yongshuo Huang, Yu Gao, Yu Wang, Yuan Li, Yuanxiang Ying, Yuanzhe Shen, Yudong Pan, Yufan Feng, Yufeng Yang, Yuhao Li, Yuhuan Liu, Yulin Hu, Yulong Ao, Yunan Huang, Yunji Li, Yuntao Wen, Yunyi Huang, Yunze Wu, Yusen Lin, Yusu Hong, Yutao Xie, Yuwen Liao, Yuxiang Tang, Yuxin Chen, Yuxin Zhang, Yuxuan Chen, Yuxuan Sun, Yuze Wenren, Zaiyuan Wu, Zehao Li, Zekun Li, Zeliang Chu, Zerui Chen, Zetao Liang, Zeyu Gu, Zezhou Wang, Zhaibin Cui, Zhaohui Wang, Zhaohui Zhong, Zhaowu Pan, Zhaoxuan Liu, Zhen Gao, Zheng Huang, Zheng Pan, Zhengbo Jiao, Zhengmao Zhu, Zhengting Wu, Zhengyuan Peng, Zhenhua Fan, Zhenjie Hong, Zhennan Shen, Zhenzhen Wang, Zhi Shi, Zhi Zhang, Zhichao Xu, Zhihang Lin, Zhihao Liang, Zhihao Luo, Zhikai Lei, Zhilin Wang, Zhishuai Zhang, Zhitao He, Zhiwang Shi, Zhiwei He, Zhixuan Li, Zhiyi Wan, Zhiyuan Liu, Zhongyuan Li, Zichen Wen, Zihang Ma, Zijia Wu, Zijian Zhou, Zijun Sun, Zishan Huang, Ziyao Ren, Zuhao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11484) · [PDF](https://arxiv.org/pdf/2612.11484) · [HF](https://huggingface.co/papers/2612.11484)

We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To continue scaling model intelligence, we maximize compute efficiency through deep model-system co-design while expanding our usable compute capacity across a broader range of accelerators. Through hardware-aware model design, we push…

## 32. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface + arxiv
- 兴趣命中：agent, tool use
- 作者：Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu, Luoyuan Zhang, Junjie Ma, Yingda Shen, Yuxiang Wang, Zhizheng Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.13684) · [PDF](https://arxiv.org/pdf/2612.13684) · [HF](https://huggingface.co/papers/2612.13684)

We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved…

## 33. RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, coding, spec
- 作者：Bingxuan Li, Siqi Song, Rui Yang, Jiarui Yao, Yizhuo Wu, Hanyang Chen, Chenyu Wan, Ziwen Chen, Mingru Zhu, Chinar Deshpande, Nan Huang, Yifan Shen, Huan Zhang, Tong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.00957) · [PDF](https://arxiv.org/pdf/2612.00957) · [HF](https://huggingface.co/papers/2612.00957)

Simulation is a proving ground for robot learning and evaluation, yet building high-fidelity simulated worlds still demands costly manual effort. Despite rapid gains in coding agents, it remains unclear whether they can turn real observations into physically valid environments where robots can reliably act. To address this gap, we introduce RoboSimReady, a benchmark for Simulation-Ready Real2Sim, spanning three…

## 34. Three Types of Cost-Aware LLM Routing

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Guannan Lai, Gelin Bian, Jun-Peng Jiang, Han-Jia Ye
- 链接：[arXiv](https://arxiv.org/abs/2612.07500) · [PDF](https://arxiv.org/pdf/2612.07500) · [HF](https://huggingface.co/papers/2612.07500)

Achieving comparable or higher levels of intelligence with fewer resources is a central goal of cost-aware artificial intelligence. Large language model (LLM) routing offers a simple and economical way to pursue this goal through dynamic model selection, exploiting heterogeneity in model capabilities and inference costs without modifying model parameters. However, existing cost-aware routing methods often address…

## 35. StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Hongbo Liu, Peixian Chen, Kai Zou, Dian Zheng, Xiaozhe Li, Zican Hu, Peiyuan Zhang, Mengdan Zhang, Sihan Liu, Wei Liu, Weibo Gu, Shengjie Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.11333) · [PDF](https://arxiv.org/pdf/2612.11333) · [HF](https://huggingface.co/papers/2612.11333)

Video understanding has become a standard capability for mainstream Multimodal Large Language Models (MLLMs), improving rapidly with their iterative advancements. However, their performance in streaming video interaction has noticeably stagnated. We attribute this discrepancy to two major gaps. First, the temporal scope required by a streaming query frequently misaligns with the global context assumed in offline…

## 36. Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds

- 分数：20.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, language model
- 作者：Chang Dong, Jiatong Xia, Wenxuan Song, Lishan Yang, Jiajun Liu, King Hang Wong, Fuhao Li, Yikai Qin, Wenze Wang, Mingjian Liang, Junlin Hao, Yue Chen, Yutao Ouyang, Wenbo Zhang, Huazhe Xu, Chao Yu, Hao Dong, Flood Sung, Xionghui Chen, Haoang Li, Shiyu Huang, Feras Dayoub, Minh Hoai, Lingqiao Liu, Mengdi Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.39809) · [PDF](https://arxiv.org/pdf/2611.39809) · [HF](https://huggingface.co/papers/2611.39809)

Embodied intelligence has long posed a formidable challenge and has often been regarded as distinct from the intelligence exhibited by language models. Yet frontier models' growing competence as virtual agents and their emerging ability to interact with physical environments suggest a closer connection between these forms of intelligence. We introduce Embodied Virtual-to-Real Agents (EVA), a conceptual framework for…

## 37. Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, evaluation, benchmark
- 作者：Krzysztof Ociepa, Łukasz Flis, Krzysztof Wróbel, Adrian Gwoździej, Karol Jezierski, Igor Ciuciura
- 链接：[arXiv](https://arxiv.org/abs/2612.10041) · [PDF](https://arxiv.org/pdf/2612.10041) · [HF](https://huggingface.co/papers/2612.10041)

We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-upscaled 11B architecture and a multilingual continual pre-training stage shared with v3.1. We describe the training pipeline and evaluate…

## 38. LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reasoning, language model, planning
- 作者：Xiaofeng Mao, Peijia Lin, Shaohao Rui, Yibo Zhang, Ruiyu Yan, Weijie Ma
- 链接：[arXiv](https://arxiv.org/abs/2612.11071) · [PDF](https://arxiv.org/pdf/2612.11071) · [HF](https://huggingface.co/papers/2612.11071)

Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and…

## 39. Decide Motion Before Pixels: Planning Object Motion for Image-to-Video Generation

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：planning
- 作者：Ruoliu Yang, Baiang Li, Xin Lin, Wei Xiong, Felix Heide
- 链接：[arXiv](https://arxiv.org/abs/2612.10531) · [PDF](https://arxiv.org/pdf/2612.10531) · [HF](https://huggingface.co/papers/2612.10531)

Image-to-video (I2V) generation predicts how a scene evolves from an image and a text prompt. Current I2V models often generate incorrect motion despite realistic frames. On PisaBench, objects generated by Wan2.2-I2V-A14B take a median of 1.60,s to fall half of the real drop, against 0.23,s in the real videos. Five open-source models show three further failures: Inertia, ignoring opposite prompts; Confabulation,…

## 40. DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Haoxiang Rao, Kailai Feng, Yuxiang Wei, Bo Chen, Yang Pan, Wei Zhou, Chun Liu, Xiaoming Li, Fang Zhao, Caifeng Shan, Jagmohan Chauhan, Yuan Gao, Daniel K. Du
- 链接：[arXiv](https://arxiv.org/abs/2612.12225) · [PDF](https://arxiv.org/pdf/2612.12225) · [HF](https://huggingface.co/papers/2612.12225)

Despite recent progress in on-device image generation, supporting diverse generation and editing tasks while maintaining high visual quality remains challenging. We introduce DreamLite2, a compact Diffusion Transformer (DiT) that unifies text-to-image generation with instruction-guided single- and multi-image editing on mobile devices. DreamLite2 features a 0.39B-parameter hybrid DiT backbone that combines linear…

## 41. RiboLoop: A parameter-efficient and interpretable RNA foundation Model

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：language model, coding
- 作者：Jiahao Zhang, Shiyu Jiang, Xinyue Xu, Jiayuan Ding, Hao Wang, Mohsen Guizani, Fakhreddine, Karray, Le Song, Chenglong Li, Adrian Weller, Yanjun Li, Lijie Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.12434) · [PDF](https://arxiv.org/pdf/2612.12434) · [HF](https://huggingface.co/papers/2612.12434)

RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations…

## 42. CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting

- 分数：19.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：benchmark, retrieval
- 作者：Haoren Zheng, Ruisi Zhao, Zechuan Zhang, Zongxin Yang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.05662) · [PDF](https://arxiv.org/pdf/2612.05662) · [HF](https://huggingface.co/papers/2612.05662)

Query-based feed-forward 3D Gaussian reconstruction enables flexible primitive placement with a fixed query budget. Its effectiveness depends on allocating these queries to cover image observations and aggregating multi-view evidence through appropriate geometric relationships. We present CoReSplat, a Coverage-Aware Scaffold Refinement framework with two complementary designs. Angular Coverage Sampling (ACS)…

## 43. SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, benchmark, language model, planning
- 作者：Yuxin Wang, Zhenxing Mi, Tianyuan Qu, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.09018) · [PDF](https://arxiv.org/pdf/2612.09018) · [HF](https://huggingface.co/papers/2612.09018)

As vision-language models (VLMs) become increasingly capable of using tools, VLM-based agents can solve spatial reasoning problems by invoking 3D reconstruction systems, perception models, and other tools. Most existing agents, however, interleave planning and execution within one long chain of tool calls, leaving intermediate results undeclared and unchecked and allowing early errors to propagate to the answer. We…

## 44. ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

- 分数：19.0  ·  HF 赞：22  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jaehyeok Kim, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.07983) · [PDF](https://arxiv.org/pdf/2612.07983) · [HF](https://huggingface.co/papers/2612.07983)

Single-image amodal scene reconstruction requires complete object shapes that remain faithful to the observation and compatible with their surroundings. Independently generated shapes can exhibit geometric incompatibilities that pose and scale alignment alone cannot resolve, while monocular estimates can misrepresent the relative structure of partially occluded objects. We introduce ReGIC, a training-free framework…

## 45. MIRAGE: Unlocking Proactive Video Understanding from Image Streams

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：memory, long context, evaluation, benchmark
- 作者：Moritz Böhle, Hedi Ben Younes, Hala Chafik, Amélie Royer
- 链接：[arXiv](https://arxiv.org/abs/2612.11602) · [PDF](https://arxiv.org/pdf/2612.11602) · [HF](https://huggingface.co/papers/2612.11602)

A streaming video assistant must decide when to speak proactively, and remember what it has seen in the past in a memory-efficient manner. Learning when to speak or remain silent requires dense and fine-grained temporal annotation. To this end, we propose two complementary synthetic data generation pipelines which enable proactive behaviour when used as pre-finetuning: MIRAPIX turns existing image-text datasets into…

## 46. DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data

- 分数：18.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：-
- 作者：Ruowen Zhao, Rongxu Cui, Jingrui Pang, Zuyan Liu, Jiangfeng Liu, Jiahui Tian, Shuhe Huang, Chengwen Zhang, Chendong Xiang, Kai Ma, Hengkai Tan, Jun Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.09718) · [PDF](https://arxiv.org/pdf/2612.09718) · [HF](https://huggingface.co/papers/2612.09718)

Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult. In contrast, egocentric human demonstrations offer a scalable source of supervision, but are often noisy and suboptimal for dexterous robot learning. To address this issue, we develop an efficient data curation pipeline that transforms raw human data…

## 47. Strong Starts, Simple Recipes: Unified Multi-Teacher On-Policy Distillation from Multimodal Specialists

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Wenzheng Chang, Taiqiang Wu, Yuqi Xu, Yongfu Zhu, Zelin Peng, Ji Zhao, Shuai Dong, Wenpu Liu, Caoyuan Ma, Xuehui Wang, Ziyue Wang, Weichu Xie, Haiyuan Wan, Ngai Wong, Tong He, Wenqi Shao, Jiaqi Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.34397) · [PDF](https://arxiv.org/pdf/2611.34397) · [HF](https://huggingface.co/papers/2611.34397)

Multi-teacher on-policy distillation (MOPD) integrates separately trained domain specialists into a single unified model. Existing methods focus on refining the distillation procedure while initializing the student from a base model or a multi-domain SFT checkpoint, which leaves capability integration largely to distillation itself. Instead, we treat the starting point as a design variable and propose Unified MOPD…

## 48. JanusWorld: Your World Generator is Also a World Memorizer

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface + arxiv
- 兴趣命中：memory, coding
- 作者：Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Shengbin Guo, Shaofeng Zhang, Qi Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.13205) · [PDF](https://arxiv.org/pdf/2612.13205) · [HF](https://huggingface.co/papers/2612.13205)

Video world models must preserve scene content throughout camera exploration and revisits. Existing methods retain selected historical frames or compress history with a separate encoder. Frame selection relies on predefined rules that may omit information needed for subsequent generation, while separate encoders require aligning their outputs with the generator's feature space. In contrast to these approaches, our…

## 49. Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Mohan Jing, Yue Yang, Kaili Zhang, Bo Tang, Tao Liu, Weiqing Li
- 链接：[arXiv](https://arxiv.org/abs/2612.11322) · [PDF](https://arxiv.org/pdf/2612.11322) · [HF](https://huggingface.co/papers/2612.11322)

On-policy distillation (OPD) offers a compute-efficient method for transferring capabilities from reinforcement learning (RL) teachers. However, it remains unclear whether a student can represent its teacher's output distributions. From a statistical manifold perspective, a teacher is unreachable when its output distributions lie off the student's manifold, which is the set of distributions the student architecture…

## 50. DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, spec
- 作者：Minyoung Lee, Zhanpeng Luo, Jaehyeon Son, Crimson Stambaugh, Chuning Zhu, Haoquan Fang, Ranjay Krishna, Zsolt Kira, Junsuk Choe, Jaemin Cho
- 链接：[arXiv](https://arxiv.org/abs/2612.08887) · [PDF](https://arxiv.org/pdf/2612.08887) · [HF](https://huggingface.co/papers/2612.08887)

In-context learning (ICL) enables robot policies to perform unseen tasks from a human demonstration video without task-specific training. Existing evaluations rely on curated videos closely matched to the robot's workspace. We ask whether these policies can follow casual everyday recordings and adapt to changed execution conditions. To this end, we introduce DemoShift-Bench, which pairs real human recordings with…

## 51. LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, spec, retrieval
- 作者：Yi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.04831) · [PDF](https://arxiv.org/pdf/2612.04831) · [HF](https://huggingface.co/papers/2612.04831)

Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss.   We present LongMemOS, a single-executable Rust deterministic memory…

## 52. ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement

- 分数：17.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Xiaoya Lu, Zhichao Wu, Sukai Wang, Zeren Chen, Wenyuan Xie, Feng Han, Runkun Ju, Xiaowei Cai, Chiming Liu, Lu Sheng, Wei Shan, Maoqing Yao, Jing Shao, Guanghui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.01887) · [PDF](https://arxiv.org/pdf/2612.01887) · [HF](https://huggingface.co/papers/2612.01887)

To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves. Successful rollouts tend to come from cases the policy can already handle, leaving little direct supervision for challenging cases where it repeatedly fails. Some methods address these failures by directly correcting action trajectories, often requiring…

## 53. AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Jianbiao He, Dawei Wang, Ruofeng Yang, Haoyuan Hu, Mengru Wang, Haifeng Bai, Lei Yang, Linyi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.10395) · [PDF](https://arxiv.org/pdf/2612.10395) · [HF](https://huggingface.co/papers/2612.10395)

AutoResearch Arena benchmarks end-to-end computational research using shared task specifications and adapters that preserve each agent framework's native workflow. Unlike evaluations that rely heavily on fixed baselines, our suite includes four from-scratch tasks and one with PPO starter code, preserving each framework's native workflow. The benchmark reports final-artifact scores, trajectories from logged…

## 54. Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, tool-use, context window, reasoning, benchmark, planning
- 作者：Yuji Wang, Jilin Yu, Xiaoyu Wang, Tianrui Zhu, Jiajun Dong, Teng Hu, Yi Liu, Dianhai Yu, Yansong Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.11154) · [PDF](https://arxiv.org/pdf/2612.11154) · [HF](https://huggingface.co/papers/2612.11154)

Existing Tool-Integrated Visual Reasoning (TIVR) systems predominantly adopt a single-agent ReAct paradigm, where reasoning history, intermediate visual observations, and tool execution traces accumulate within a shared context window. As user queries become more complicated, this increasingly cluttered context degrades planning efficiency and limits scalability on complicated visual reasoning tasks. We present…

## 55. Proximal Actor-Critic

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：tool use, reinforcement learning, language model, large language, spec
- 作者：Zikang Shan, Han Zhong, Xiaoyu Chen, Hangxing Wei, Li Zhao, Liwei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.10857) · [PDF](https://arxiv.org/pdf/2612.10857) · [HF](https://huggingface.co/papers/2612.10857)

Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned in LLM RL because they are difficult to train reliably and rarely justify their cost. We revisit value modeling and identify two root…

## 56. LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation

- 分数：16.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Bo Zhan, Junhao Tan, Rouru Ruan, Heshuai Li, Dongxu Zhou, Liang Zhang, Zhijun Yang, Wenhai Hu, Weihao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.07734) · [PDF](https://arxiv.org/pdf/2612.07734) · [HF](https://huggingface.co/papers/2612.07734)

Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action…

## 57. WorldBind: Explicit Correspondence Makes 4D Composition Easy

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Jiahan Zhang, Shaoteng Liu, Tianyu Wang, Chongjian Ge, Soo Ye Kim, Yijun Li, Yuqian Zhou, Zhifei Zhang, Haodong Li, Zhe Lin, Anand Bhattad
- 链接：[arXiv](https://arxiv.org/abs/2612.11686) · [PDF](https://arxiv.org/pdf/2612.11686) · [HF](https://huggingface.co/papers/2612.11686)

4D composition places subjects from image and video references in a shared scene and controls their motion and the camera. Existing methods address these tasks with separate models. We observe that a pretrained video model renders reference appearance well but often struggles to match each region of a guidance video to the correct reference. Building on this observation, we introduce WorldBind, a single model for 4D…

## 58. Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, coding, spec
- 作者：Hen Davidov, Bat-Sheva Einbinder, Yarin Gal, Yaniv Romano, Yee Whye Teh, Patrick Rebeschini
- 链接：[arXiv](https://arxiv.org/abs/2612.11172) · [PDF](https://arxiv.org/pdf/2612.11172) · [HF](https://huggingface.co/papers/2612.11172)

LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses. Raising this rate requires changing the responses that would fail. Changing a response that would succeed is, in contrast, an unnecessary…

## 59. StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：memory, reasoning, language model
- 作者：Ahmed Elshabrawy, Masao Utiyama, Alham Fikri Aji
- 链接：[arXiv](https://arxiv.org/abs/2611.40377) · [PDF](https://arxiv.org/pdf/2611.40377) · [HF](https://huggingface.co/papers/2611.40377)

Chain-of-thought (CoT) reasons one token at a time, and latent methods that skip the tokens think in a fixed number of slots, so neither can simply think longer when a problem is deeper than anything seen in training. We introduce StepJEPA, which makes one logical step the unit of latent reasoning. A single causal transformer trained with a Joint-Embedding Predictive Architecture (JEPA) objective predicts the next…

## 60. Improving Hybrid Attention for Efficient Autoregressive Video Generation

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface + arxiv
- 兴趣命中：memory
- 作者：Liuzhou Zhang, Disen Lan, Harold Haodong Chen, Yuanlei Wang, Jingwen Wu, Kexu Cheng, Zhenhao Zhang, Haoqin Hong, Xinye Li, Harry Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) · [HF](https://huggingface.co/papers/2612.13428)

Hybrid attention bounds the growing key-value cache in autoregressive video generation, yet adapting pretrained models without training from scratch hinges on two challenges: (\textbf{i}) aligning compact memory updates with chunk-wise generation, and (\textbf{ii}) selecting which layers to replace without compounding errors across depth. We propose \textbf{Video Hybrid Attention (VHA)}, which pairs an overlapping…

## 61. Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, spec
- 作者：Bomin Wei, Junwei Yu, Yiming Qin, Konstantinos Kallidromitis, Jiaxin Ge, Trevor Darrell, XuDong Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.04778) · [PDF](https://arxiv.org/pdf/2612.04778) · [HF](https://huggingface.co/papers/2612.04778)

Textual chain-of-thought (CoT) helps language models solve complex problems through intermediate reasoning steps expressed in words, but visual details such as depth and object boundaries are difficult to describe precisely in text. Latent visual CoT can encode these details in continuous visual tokens, though gains in perception can come at the cost of analytical reasoning. We introduce Chain-of-Multimodal-Thought…

## 62. RoboProgress: Dense Reward Prediction with Spatio-Temporal Reasoning

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, evaluation, benchmark
- 作者：Paul Pacaud, Moritz Bohle, Juliette Marrie, Javier Alejandro Lopetegui Gonzalez, Cordelia Schmid, Shizhe Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.10013) · [PDF](https://arxiv.org/pdf/2612.10013) · [HF](https://huggingface.co/papers/2612.10013)

Robotic reward models provide fine-grained feedback for policy learning by estimating task progress from visual observations. However, existing training datasets contain limited failure examples, often labeled only by their final outcomes rather than when execution goes wrong. Moreover, reward models can overlook subtle but task-critical object-state differences in complex scenes, confusing successful subtask…

## 63. Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection

- 分数：16.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：-
- 作者：Haojin He, Hao Tan, Zichang Tan, Ajian Liu, Sergio Escalera, Jun Wan
- 链接：[arXiv](https://arxiv.org/abs/2612.05684) · [PDF](https://arxiv.org/pdf/2612.05684) · [HF](https://huggingface.co/papers/2612.05684)

AI generated video detection aims to distinguish synthetic content from real videos. Dense readout aggregates features from pretrained visual encoders into video level representations. However, processing the full token grid mixes subtle temporal cues with redundant scene content, increasing downstream costs and diluting discriminative evidence. To address these challenges, we introduce Punctum, a framework that…

## 64. Off-Policy Hindsight Distillation

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, tool use, reinforcement learning
- 作者：Sarthak Harne, Yash Pandya, Akshay Nambi
- 链接：[arXiv](https://arxiv.org/abs/2612.08251) · [PDF](https://arxiv.org/pdf/2612.08251) · [HF](https://huggingface.co/papers/2612.08251)

Reinforcement learning with outcome rewards, as in GRPO, assigns the same scalar reward to every token in a trajectory, which gives a sparse and increasingly weak learning signal on long, multi-turn agentic tasks. On-policy distillation (OPD) supplies a dense, per-token signal from a teacher's log-probabilities. However, it requires a teacher trained in a separate run and a second set of student rollouts, roughly…

## 65. PaperAvocado: Text-to-SVG Generation for Academic Illustrations

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark, spec
- 作者：MarkX Qian, Biao Wu, Yiran Wang, Junfeng Yan, Jin Jiang, Meng Fang, Wenhao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11037) · [PDF](https://arxiv.org/pdf/2612.11037) · [HF](https://huggingface.co/papers/2612.11037)

Academic methodology diagrams are widely used to illustrate model architectures and algorithmic workflows. However, existing generation methods often rely on raster images and iterative visual refinement, limiting editability and increasing inference costs. Although autoregressive models can generate SVG code directly, predicting graphical elements in a flat coordinate space often leads to overlapping modules,…

## 66. A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reinforcement learning, language model, large language, spec
- 作者：Adrian Mircea Nenu, Satya Prakash Dash, Victor M. Yeom-Song, Yingxiao Huo, Beining Zhang, Yihe Zhou, Hossein Abdi, Brendan Bennett, Samuel Kaski, Mingfei Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.11873) · [PDF](https://arxiv.org/pdf/2612.11873) · [HF](https://huggingface.co/papers/2612.11873)

Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stability, and sample efficiency. Expectation-Maximization (EM) brings a probabilistic perspective on policy optimization, viewing it as maximum-likelihood estimation in a latent-variable model, spanning continuous control and robotics, offline RL, preference-based alignment…

## 67. PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, evaluation, language model, large language, spec
- 作者：Yushan Wei, Yimeng Chen, Jen-tse Huang, Jürgen Schmidhuber
- 链接：[arXiv](https://arxiv.org/abs/2612.10880) · [PDF](https://arxiv.org/pdf/2612.10880) · [HF](https://huggingface.co/papers/2612.10880)

As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. We introduce PATHOS, which evaluates emotional narrative in long-form LLM-generated news by combining a controlled, event-matched news…

## 68. UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, retrieval
- 作者：Md Mubtasim Ahasan, Pranjal Kumar Nandi, Aman Chadha, Amin Ahsan Ali, Md Mofijul Islam, A K M Mahbubur Rahman
- 链接：[arXiv](https://arxiv.org/abs/2612.12298) · [PDF](https://arxiv.org/pdf/2612.12298) · [HF](https://huggingface.co/papers/2612.12298)

Embodied agents use gestures while speaking and listening, and thus require online motion generation conditioned only on the observed speech. However, existing methods often leak future information through their speech encoding and motion decoding. A bidirectional encoder, such as HuBERT, run over the whole window, gives every frame access to later speech despite a causal mask, and a symmetric motion decoder makes…

## 69. PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction

- 分数：15.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.11717) · [PDF](https://arxiv.org/pdf/2612.11717) · [HF](https://huggingface.co/papers/2612.11717)

On-the-fly dynamic reconstruction is crucial for real-time spatial computing and immersive applications, requiring 4D representations that render stably from free viewpoints. Existing feed-forward methods rapidly reconstruct scenes by predicting Gaussian representations aligned with individual input observations, such as views or timesteps. This observation-wise discrete prediction prevents them from directly…

## 70. VSurf: Feed-forward Visual Surface Learning with Structured Scene States

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, spec
- 作者：Zipeng Wang, Zehao Wu, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.10398) · [PDF](https://arxiv.org/pdf/2612.10398) · [HF](https://huggingface.co/papers/2612.10398)

Recovering coherent 3D surfaces from multi-view images is a fundamental task in computer vision. Existing visual geometry transformers produce redundant and potentially inconsistent per-view pointmaps, while methods based on spatially unstructured global states struggle to preserve fine-grained geometric details. In this work, we introduce VSurf, a feed-forward framework that reconstructs coherent 3D surfaces from…

## 71. HarnessTax: How Much Does the Harness Matter for Coding Agents?

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia
- 链接：[arXiv](https://arxiv.org/abs/2612.05657) · [PDF](https://arxiv.org/pdf/2612.05657) · [HF](https://huggingface.co/papers/2612.05657)

Every coding agent runs a model inside a harness, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect cost and success rate, and examine where the harness adds cost and when it changes what a model can solve. We evaluate eight models in three production…

## 72. Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons

- 分数：15.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.10365) · [PDF](https://arxiv.org/pdf/2612.10365) · [HF](https://huggingface.co/papers/2612.10365)

Unified audio-video restoration faces conflicting failure modes: modern multi-degradation footage suffers blurred typography and over-warmed whites, whereas century-old archival cinema suffers chunk-boundary color flashes and speech enhancers that erase musical accompaniment. Naive unification breaks because text classifier-free guidance drifts chromatically, long bidirectional attention exhausts accelerator memory,…

## 73. Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Yatai Ji, Shanlin Sun, Tian Xie, Shoufa Chen, Tan Wang, Dake Chen, Mengmeng Xu, Zixuan Ye, Yuanpeng Tu, Zhiheng Liu, Shilong Zhang, Wenyi Wu, Feng Cai, Belinda Zeng, Ping Luo, Zhe Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.09674) · [PDF](https://arxiv.org/pdf/2612.09674) · [HF](https://huggingface.co/papers/2612.09674)

Unified multimodal models aim to understand, generate, and edit visual content within a single network, so that the same visual knowledge can support perception, reasoning, and synthesis. In practice, however, understanding and generation place different demands on a shared backbone: understanding emphasizes high-level semantics, whereas generation requires fine-grained spatial detail. In our gradient analysis, the…

## 74. Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Han Wu, Lu Zhang, Jihao Gu, Xiaoxu He, Yichen Wang, Hanbo Song, Zheyou Ai, Wayne Cao, Lingxiao Han, Yihua Huo, Li Jiang, Jiawei Li, Keman Li, Elliot Liu, Gloria Liu, Shucen Liu, Zixun Liu, Mingwei Lyu, Zheng Tan, Siyu Wang, Beacon Wu, Billy Yang, Ivan Yang, Jingyi Yu, Jing Zhang, Yinuo Zhang, Guanghui Zheng, Zoey Zhou, Pengyu Zhao, Yeyi Yun
- 链接：[arXiv](https://arxiv.org/abs/2612.10511) · [PDF](https://arxiv.org/pdf/2612.10511) · [HF](https://huggingface.co/papers/2612.10511)

As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core institutional assignments -- naturally yields deeply unsaturated evaluations. We introduce Finance Last Exam, a benchmark of 28 long-horizon tasks…

## 75. VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image

- 分数：14.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Tianyi Zhang, Jinxi Li, Jianing Chen, Yafei Yang, Dongsheng Wang, Zihui Zhang, Shenxing Wei, Bo Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.11034) · [PDF](https://arxiv.org/pdf/2612.11034) · [HF](https://huggingface.co/papers/2612.11034)

Compositional 3D scene reconstruction from a single-view image faces a fundamental dilemma: prioritizing visual alignment induces severe physical interpenetration and instability, while enforcing physical constraints in isolation distorts appearance. To resolve this, we present VibeShaping, a new framework that achieves both visual fidelity and physical plausibility through in-scene geometric shaping. Our pipeline…

## 76. Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language
- 作者：Zijian Chen, Wenjie Hua, Tingzhu Chen, Wenjun Zhang, Guangtao Zhai
- 链接：[arXiv](https://arxiv.org/abs/2612.07018) · [PDF](https://arxiv.org/pdf/2612.07018) · [HF](https://huggingface.co/papers/2612.07018)

Accurate Oracle Bone Inscriptions (OBI) interpretation often involves progressive visual focusing and contextual reasoning, characteristics commonly observed in expert workflows. While recent Multimodal Large Language Models (MLLMs) demonstrate promising OBI understanding capabilities, their holistic perception paradigm tends to process the entire rubbing as a monolithic visual input, overlooking the intrinsic…

## 77. Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：language model
- 作者：Dionysis Christopoulos, Bill Psomas, Sotirios Spanos, Valerio Marsocci, Valsamis Ntouskos, Giorgos Tolias, Konstantinos Karantzalos
- 链接：[arXiv](https://arxiv.org/abs/2612.13564) · [PDF](https://arxiv.org/pdf/2612.13564) · [HF](https://huggingface.co/papers/2612.13564)

Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vocabulary change localization: given a change query in natural language, find where it happened in an archive of image sequences, when, and both. We contribute two datasets annotated from scratch: FCEarth, 1,529 satellite sequences from around the world, and FCPrague,…

## 78. DoZero: Tiny Portuguese Embedding Models Trained from Scratch

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Tardelli Ronan Coelho Stekel
- 链接：[arXiv](https://arxiv.org/abs/2612.13444) · [PDF](https://arxiv.org/pdf/2612.13444) · [HF](https://huggingface.co/papers/2612.13444)

We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization. Each model is a single mixture-of-experts encoder with two output views: a mean-pooled single vector for classification, clustering and similarity, and 128-dimensional per-token vectors scored with MaxSim (late interaction) for search. Training has two stages. The first…

## 79. Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps

- 分数：14.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：-
- 作者：Chih-Hao Lin, Jin Huang, Haoxiang Li, Shenlong Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11698) · [PDF](https://arxiv.org/pdf/2612.11698) · [HF](https://huggingface.co/papers/2612.11698)

Image and video editors regenerate every token, even for a local edit, so unedited content drifts and every edit pays the cost of a whole new image. We find that a local edit lives in a few latent tokens: pasting only these tokens into the input latent preserves the edit and leaves everything else intact. Inspired by this, we present Revelio, which edits only the tokens that should change. A map predictor,…

## 80. JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Yanxu Meng, Yibin Yan, Ya Zhang, Weidi Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.10944) · [PDF](https://arxiv.org/pdf/2612.10944) · [HF](https://huggingface.co/papers/2612.10944)

World action models (WAMs) provide temporal supervision for robot control by predicting how observations evolve in demonstrations. Existing approaches, however, commonly predict targets in a fixed visual representation space, or rely on costly sampling-based planning over visual goals rather than direct language-guided control. We introduce JAM, a Joint-Embedding Predictive Action Model for multi-view,…

## 81. MoI-Bench: A Benchmark for Image Generation and Editing on Mobile Devices

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec
- 作者：Kailai Feng, Haoxiang Rao, Yuxiang Wei, Bo Chen, Junsong Li, Yang Pan, Chengkun Cai, Jagmohan Chauhan
- 链接：[arXiv](https://arxiv.org/abs/2610.37599) · [PDF](https://arxiv.org/pdf/2610.37599) · [HF](https://huggingface.co/papers/2610.37599)

Developing on-device image models requires considering practical user needs, task types and device resource constraints. However, existing benchmarks provide limited guidance on identifying capability gaps between on-device models and server-side models. We introduce MoI-Bench, a benchmark grounded in mobile user needs, comprising 64 subtasks and 1150 samples. It defines 16 operations, such as removal and…

## 82. Constant-Storage Procedural Neural Synthesis via Complex Quadratic Boundary Dynamics: Formal Verification in Lean 4 and Bare-Metal Gauntlet Validation

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Volkan Dagli, Zerrin Dagli, Daghan Dagli, Volkan Dağlı
- 链接：[arXiv](https://arxiv.org/abs/2609.33066) · [PDF](https://arxiv.org/pdf/2609.33066) · [HF](https://huggingface.co/papers/2609.33066)

Conventional neural architectures store O(W) floating-point weight tensors, creating memory bottlenecks and preventing native execution inside deterministic virtual machines such as the Ethereum Virtual Machine (EVM). While feedforward ReLU verification is NP-complete via SMT and bound-propagation tools (Reluplex, Marabou, alpha,beta-CROWN, VNN-COMP), unbounded orbit halting over continuous domains is undecidable in…

## 83. MiniMax-H3 on Ascend NPUs: Comprehensive Optimization for Efficient Deployment

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yunfeng Wu, Liwei Xu, Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.09934) · [PDF](https://arxiv.org/pdf/2612.09934) · [HF](https://huggingface.co/papers/2612.09934)

We propose Ascend-H3, a full-stack acceleration framework for MiniMax-H3 on NPU, involving sparse kernel designs, generation pipelines, parallelism strategies, etc. First, Video Sparse Attention (VSA) accelerates attention on GPU through dynamic block selection, but its GPU-oriented tiling yields scattered KV accesses and fragmented tiles on Ascend NPUs, limiting Cube utilization. To address these drawbacks, we…

## 84. Be Precise: Enriching Pretrained Generators with Structured Attribute Control

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Hao Phung, Fengbei Liu, Ilan Richter, Deborah Estrin, Mert R. Sabuncu, Hadar Averbuch-Elor
- 链接：[arXiv](https://arxiv.org/abs/2612.08204) · [PDF](https://arxiv.org/pdf/2612.08204) · [HF](https://huggingface.co/papers/2612.08204)

Modern generative models increasingly emphasize open-ended control through natural language. Yet, many real-world applications demand a different capability: the ability to precisely generate content according to a well-defined set of domain-specific attributes. Achieving such control requires learning how numerical measurements and categorical labels manifest visually, as well as how their interdependencies shape…

## 85. Learning at and Beyond the Competence Boundary for On-Policy Post-Training

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yilei Zhao, Wentao Zhang, Xuan Wang, Lei Xiao, Wei Yang Bryan Lim
- 链接：[arXiv](https://arxiv.org/abs/2612.06757) · [PDF](https://arxiv.org/pdf/2612.06757) · [HF](https://huggingface.co/papers/2612.06757)

On-policy post-training adapts learning to a model's current behavior, while adaptive curriculum learning adjusts task selection to its evolving competence. Yet adapting responses and selecting from existing tasks still leaves a critical gap: persistent failures reveal capability deficits but do not by themselves create the new practice needed to overcome them. To address this gap, we propose CASE, a…

## 86. First-to-Repeat Sampling (F2R): Adaptive Majority Voting at a Fraction of the Cost

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Bar Alon, Din Alon, Lior Wolf
- 链接：[arXiv](https://arxiv.org/abs/2612.08857) · [PDF](https://arxiv.org/pdf/2612.08857) · [HF](https://huggingface.co/papers/2612.08857)

Majority voting, or self-consistency, samples N rollouts per question and returns the most frequent answer. The budget N is fixed in advance and paid in full on every question, including the many questions where the model returns the same answer again and again. We study first-to-repeat sampling (F2R): draw rollouts one at a time and stop the moment some answer appears twice, then return that answer. F2R needs no…

## 87. Structuring Robotic Harnesses Through Adversarial and Collaborative Play

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hanjun Yoo, Kelvin Li, Kian Hosseinkhani, Kaito Suzuki, Youngwoon Lee, Ke Li, Trevor Darrell, Roei Herzig
- 链接：[arXiv](https://arxiv.org/abs/2611.37676) · [PDF](https://arxiv.org/pdf/2611.37676) · [HF](https://huggingface.co/papers/2611.37676)

Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves failures in new scenes or tasks undetected until deployment.…

## 88. The Illusion of Success: Why Valid Demonstrations Break Visuomotor Policies

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Hanyun Cui, Lingwei Cao, Kangye Ji, Yuan Meng, Zhi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.10781) · [PDF](https://arxiv.org/pdf/2612.10781) · [HF](https://huggingface.co/papers/2612.10781)

Task success is the standard filter for keeping robot demonstrations. Yet successful demonstrations can still make strong visuomotor policies freeze in place or fail under new camera views. Our key insight is that task success verifies only open-loop action completion and leaves closed-loop visual observations unchecked. In this paper, we move beyond outcome-only filtering to formalize closed-loop reliability,…

## 89. Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Song Jin, Jinmin Li, Chenglei Shen, Sai Wang, Haozhe Chi, Guangting Wang, Fengyun Rao, Yong Liu, Rui Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.11792) · [PDF](https://arxiv.org/pdf/2612.11792) · [HF](https://huggingface.co/papers/2612.11792)

Visually grounded reasoning writes the coordinates of the image regions it refers to into the reasoning chain, with the expectation that reasoning tied to explicit regions is more accurate. Existing evidence for this expectation is confounded: most methods fine-tune instruct models, build their traces by distilling from a stronger teacher or synthesizing from annotations, and evaluate on a few categories without a…

## 90. What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, coding
- 作者：Fatih Kutlu
- 链接：[arXiv](https://arxiv.org/abs/2612.08354) · [PDF](https://arxiv.org/pdf/2612.08354) · [HF](https://huggingface.co/papers/2612.08354)

The Platonic Representation Hypothesis holds that the representations of models trained on different modalities converge, as scale grows, toward a shared model of reality. The debate has focused on how similar two representations are, leaving open which content the similarity comes from. This study formalizes that question with the channel theory of Barwise and Seligman. Models are defined as components connected by…

## 91. AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Hongxing Fan, Zhe Huang, Xiaofan Wang, Chaoyan Hu, Lu Sheng
- 链接：[arXiv](https://arxiv.org/abs/2612.10420) · [PDF](https://arxiv.org/pdf/2612.10420) · [HF](https://huggingface.co/papers/2612.10420)

Amodal 3D completion aims to recover the complete 3D geometry of a partially occluded object from a single image. For parts in an assembly, visual plausibility alone is insufficient: when the hidden region contains the mating interface, even small geometric errors can prevent two parts from fitting together. We formulate amodal 3D completion for assembly, where the completed part must both match the visible evidence…

## 92. Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Jia-Kai Dong, Zhao Xu, Tong Xie, Neiv Gupta, Cho-Jui Hsieh, Hung-yi Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.10316) · [PDF](https://arxiv.org/pdf/2612.10316) · [HF](https://huggingface.co/papers/2612.10316)

Optimization-based acoustic jailbreaks can achieve high attack success against undefended large audio-language models (LALMs), but their effectiveness under test-time defenses remains unclear. We evaluate this transfer by optimizing each adversarial input only against the undefended model, freezing it, and evaluating it without adaptation across four defenses and three LALMs. Under this protocol, we find that…

## 93. How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, language model
- 作者：Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj, Zheyang Qin, Amir Zadeh, Chuan Li, Katerina Fragkiadaki, Deepak Pathak
- 链接：[arXiv](https://arxiv.org/abs/2612.11710) · [PDF](https://arxiv.org/pdf/2612.11710) · [HF](https://huggingface.co/papers/2612.11710)

Test-time scaling is increasingly used to improve visual generation, yet it remains unclear how best to select and combine scaling strategies given their tradeoffs in accuracy, latency, throughput, compute cost, and visual quality. We study this question by systematically evaluating test-time strategies including sampler-depth scaling, breadth-oriented parallel sampling, step-by-step construction, iterative…

## 94. Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning
- 作者：Liang Yue, Lekai Chen, Alvaro Velasquez, Eric A. Vance, Ashutosh Trivedi
- 链接：[arXiv](https://arxiv.org/abs/2612.11691) · [PDF](https://arxiv.org/pdf/2612.11691) · [HF](https://huggingface.co/papers/2612.11691)

When one model learns from another, what crosses between them? Correct answers cannot say, because an imported answer looks like one the student already knew. A teacher's mistakes can: each is a tracer with a known owner. We follow teachers' natural mistakes through three routes of post-training (distilling the teacher's reasoning, fine-tuning on the student's own samples that reach the teacher's answers, and…

## 95. Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Zhou Ziheng, Demetri Terzopoulos, Ying Nian Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.13303) · [PDF](https://arxiv.org/pdf/2612.13303) · [HF](https://huggingface.co/papers/2612.13303)

Levent Alpoge's Lean proof of the Riemann Hypothesis, written with Claude, is a breakthrough that a computer has checked, yet no person can read it: about 71k lines of code and 30k declarations. We want mathematicians to grasp how it proves the Riemann Hypothesis, its key ideas and how they fit together, while still being able to follow any step correctly when they need to. Our starting point is that understanding…

## 96. Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Jingyu Hu, Haoxuan Cao, Zeyu Zhang, Mingju Gao, Hao Tang
- 链接：[arXiv](https://arxiv.org/abs/2611.40749) · [PDF](https://arxiv.org/pdf/2611.40749) · [HF](https://huggingface.co/papers/2611.40749)

Generative models have shown promise in constructing interactive world. However, these worlds can appear visually plausible and exhibit desired outcomes without faithfully modeling the underlying physical interactions that produce them. This gap between visual plausibility and satisfaction of task requirements remains a challenge for reliable Real-to-Sim. We present Code2RSI, an agentic framework that structures…

## 97. GroundTeX: From Tagged PDF Compilation to Faithful Training Data for Document Parsing

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Pius Horn, Janis Keuper
- 链接：[arXiv](https://arxiv.org/abs/2612.07483) · [PDF](https://arxiv.org/pdf/2612.07483) · [HF](https://huggingface.co/papers/2612.07483)

Many document parsing models are trained on vast amounts of arXiv papers, yet they still tend to drop content, scramble the reading order, and garble formulas and tables when parsing scientific documents. We show that many of these errors are already present in the annotations that prior pipelines derive from the LaTeX sources, and that models fine-tuned on these annotations reproduce them. We therefore propose a…

## 98. SynOphsis: Unified Ophthalmic Image and Volume Generation Across Modalities and Dimensions

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Yuekai Xu, Zixuan Liu, Aaron Honjaya, Yue Wu, Linda Shapiro, Naoto Usuyama, Sheng Zhang, Guanghui Qin, Tristan Naumann, Aaron Lee, Hoifung Poon, Sheng Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.10113) · [PDF](https://arxiv.org/pdf/2612.10113) · [HF](https://huggingface.co/papers/2612.10113)

An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it. Clinicians often read several of these images together. However, existing generative models handle one modality or dimensionality at a time, and none generates a volume together with its en-face image. We present SynOphsis, a unified ophthalmic generative model built on a joint token space for 2D images and…

## 99. Is AI Interpretability Out of Control? Mapping and Auditing Methodological Risks

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Darpan Aswal, Maxime Méloux, Flora Helmers, Yongxin Zhou, Xinhao Zhang, Giada Dirupo, François Portet, Chuyuan Li, Maxime Peyrard
- 链接：[arXiv](https://arxiv.org/abs/2612.10031) · [PDF](https://arxiv.org/pdf/2612.10031) · [HF](https://huggingface.co/papers/2612.10031)

AI interpretability has a false-positive problem: its methods can yield convincing explanations even for untrained networks. While recent work has documented many such failures and the controls that catch them, it remains unclear whether these best practices have been adopted in making interpretability claims more statistically rigorous. To address this, we organize this knowledge into an expert-curated taxonomy of…

## 100. LoopViM: Looped Visual Memory Transformer

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, reasoning
- 作者：Xingyu Chen, Yue Chen, Huachen Gao, Baorui Ma, Andreas Geiger, Anpei Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.11715) · [PDF](https://arxiv.org/pdf/2612.11715) · [HF](https://huggingface.co/papers/2612.11715)

Looped transformers reuse parameters for iterative reasoning, but full attention incurs costs linear in recurrent depth and quadratic in input token count. We introduce LoopViM, a looped visual memory transformer that supports recurrent visual reasoning through a compact working memory while retaining dense features for fine-grained prediction. Initialized from sampled input features, the memory persists across…

## 101. Sample&Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Aaron Olender, Roni Itkin, Ishay Be'ery, Ianir Ideses, Sagie Benaim, Eli Alshan
- 链接：[arXiv](https://arxiv.org/abs/2612.13496) · [PDF](https://arxiv.org/pdf/2612.13496) · [HF](https://huggingface.co/papers/2612.13496)

Feed-forward 3D Gaussian Splatting (3DGS) reconstructs a scene from a few input images in a single pass, but its novel-view renders often lack fine details that the nearby input views clearly capture. Many render enhancers rely on generative priors that are prone to hallucinations, and those that use the input views locate details by image matching or near a single depth per pixel, which can be unreliable where the…

## 102. Scaling Enables Generalist Brain MRI Foundation Models

- 分数：11.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：-
- 作者：Asbjørn Munk, Stefano Cerri, Jakob Ambsdorf, Daniel Penchev, Pablo Rocamora García, Sebastian Nørgaard Llambias, Michael Eriksen Benros, Juan Eugenio Iglesias, Mads Nielsen
- 链接：[arXiv](https://arxiv.org/abs/2612.07385) · [PDF](https://arxiv.org/pdf/2612.07385) · [HF](https://huggingface.co/papers/2612.07385)

Foundation models have emerged as generalists in vision and language, yet brain MRI foundation models typically excel at either classification or segmentation, but not both. Here we show that scale overcomes this trade-off. We introduce BIG-FOMO, a family of 3D vision transformers with up to 1B parameters, pretrained on 2.8M scans from 981 public sources at native resolution. Across 30 tasks, BIG-FOMO outperforms 15…

## 103. Omni-H3-Image: Constrained Foundation Priors Usher in a New Era of All-in-One Blind Image Restoration

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2611.28836) · [PDF](https://arxiv.org/pdf/2611.28836) · [HF](https://huggingface.co/papers/2611.28836)

Off-the-shelf unified image models such as 33B MiniMax-H3-Image, FLUX.1-Kontext, and Qwen-Image-Edit-2511 synthesize crisp textures yet collapse to 11.33-16.74 dB PSNR across 429 degraded public restoration scenes due to spatial drift, chromatic hallucination, and semantic fabrication. We present Omni-H3-Image (Omni-H3), an approximate three-stage constrained posterior projection framework over unmodified…

## 104. MemCWM: Memory for Revisits in Code World Models

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Duy Le Dinh Anh, Tingting Liao, Dequan Yang, Xuezhi Liang, Guangyi Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.06486) · [PDF](https://arxiv.org/pdf/2612.06486) · [HF](https://huggingface.co/papers/2612.06486)

A code world model keeps its world as code and renders it with a video model through a proxy of depth and semantic classes. Structure persists in the code, but appearance exists only in the frames the renderer generated, and the renderer sees only a few seconds of them: when the camera returns to a facade, the proxy says where it is, but not what it looked like. A code world model needs no estimated geometry to…

## 105. MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha
- 链接：[arXiv](https://arxiv.org/abs/2612.10066) · [PDF](https://arxiv.org/pdf/2612.10066) · [HF](https://huggingface.co/papers/2612.10066)

Controllable video generation methods typically specify motion through references aligned to the output video, coupling articulation to the placement, scale and viewpoint of the reference. This complicates reusing a performance for different characters or composing independently sourced motions in one scene. To address this, we present MoTIF, a multi-subject video generation framework that decouples identity,…

## 106. What Learned KV-Cache Compensation Actually Repairs

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：long context
- 作者：Satyam Rai
- 链接：[arXiv](https://arxiv.org/abs/2612.11620) · [PDF](https://arxiv.org/pdf/2612.11620) · [HF](https://huggingface.co/papers/2612.11620)

Methods that compress the key-value (KV) cache of a pretrained Transformer keep some past tokens and discard the rest, and many add a compact compensation for the discarded tokens, such as their mean key and value. Training-free compensations help little, and the learned ones we designed help only if all compressed layers are calibrated together against the full model's predictions; fitted layer by layer, they give…

## 107. AOPSI: Assisted On-Policy Self-Improvement for World Action Models

- 分数：11.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick
- 链接：[arXiv](https://arxiv.org/abs/2612.07980) · [PDF](https://arxiv.org/pdf/2612.07980) · [HF](https://huggingface.co/papers/2612.07980)

Robot learning relies heavily on expert demonstrations, which are costly to collect and often limited in diversity. Consequently, World Action Models (WAMs) trained on these demonstrations suffer from action-exposure bias: during closed-loop execution, deviations of predicted actions from expert actions shift the visited state distribution away from the training data, degrading subsequent predictions and compounding…

## 108. SetCon: Setup-Conditioned IMU-Language Learning from 3D Human Motion

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Lennart Schiweck, Alaa Saleh, Cristóbal Curio
- 链接：[arXiv](https://arxiv.org/abs/2611.32548) · [PDF](https://arxiv.org/pdf/2611.32548) · [HF](https://huggingface.co/papers/2611.32548)

Aligning inertial measurement unit (IMU) signals with text enables zero-shot activity recognition across wearable devices. A worn device's signal depends on its setup, the combination of body site and mounting. Leading IMU-language models make their encoders invariant to the mounting, which also discards the device's orientation relative to the body, such as the direction of gravity that separates sitting, standing…

## 109. ReDexT: Training Diversity Improves Residual Policy Generalization for Dexterous Retargeting

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Jin-Chuan Shi, Yangjinhui Xu, Liyang Li, Muzhi Zhu, Jiadong Hong, Yue Hu, Hao Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.02194) · [PDF](https://arxiv.org/pdf/2612.02194) · [HF](https://huggingface.co/papers/2612.02194)

Dexterous retargeting requires robot hands to reproduce human manipulation despite differences in hand morphology and contact geometry. Kinematic mappings provide robot commands, but preserving the demonstrated object motion often requires further optimization for each trajectory. We present ReDexT, a shared residual policy that adjusts these commands using the execution state and reference motion. Our training…

## 110. Objects Have Consequences: Effect-Aware Image Layered Decomposition for Object Removal and Insertion

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Shivam Singh, Srujana Gattupalli, Samarth Gupta, Yezhou Yang, Vidya Narayanan
- 链接：[arXiv](https://arxiv.org/abs/2612.05042) · [PDF](https://arxiv.org/pdf/2612.05042) · [HF](https://huggingface.co/papers/2612.05042)

Modern creative workflows are inherently layered: editors expect to isolate, replace, insert, or remove a single object while leaving the rest of the scene untouched. Yet generative models treat every edit as a flat, single-layer regeneration, and prior mask-conditioned removal or inpainting models recover only an object's directly visible pixels: they strand cast shadows and reflections in the background, and still…

## 111. GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars

- 分数：10.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：-
- 作者：Shuling Zhao, Andrew Hung, Boyao Zhou, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.38753) · [PDF](https://arxiv.org/pdf/2611.38753) · [HF](https://huggingface.co/papers/2611.38753)

One-shot animatable head avatar reconstruction aims to reconstruct a 3D head from a single image and animate it under novel motions. Although recent feed-forward methods have advanced the field with large regression-based transformers, it remains challenging to efficiently model detailed, expression-dependent appearance from a single input image. Consequently, they often produce avatars with stiff expressions and…

## 112. Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Qingcheng Zhao, Karran Pandey, Or Patashnik, Karan Singh
- 链接：[arXiv](https://arxiv.org/abs/2611.35512) · [PDF](https://arxiv.org/pdf/2611.35512) · [HF](https://huggingface.co/papers/2611.35512)

Input prompts to text-to-image models leave many visual choices unspecified, with few ways to explore them. We introduce wizmos (word gizmos): reusable, parameterized controls attached to prompt words, mapping meaningful attribute parameters to corresponding visual changes. Each wizmo exposes a continuous attribute-specific domain, such as a colour wheel or a two-dimensional spatial region, through which users can…

## 113. How Should We Rerank Multi-Constraint Video Search? Whole-Query Judgments, Frames, and Their Cost

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Isaac Chung, Bolin Pan, Chen Liang, Nawal Singh, Anas Khan, Daniel Del Castillo Llano, Eran Nussinovitch
- 链接：[arXiv](https://arxiv.org/abs/2611.35666) · [PDF](https://arxiv.org/pdf/2611.35666) · [HF](https://huggingface.co/papers/2611.35666)

Video search often ranks videos by a short description that a vision-language model writes before any query arrives, and that description can omit what separates a full match from a near miss. This paper investigates whether splitting the query helps, or whether the system needs richer evidence. We build 722 LLM-written, human-checked queries over 8,603 videos, with static visual constraints and hard-negative near…

## 114. Drawing What Multimodal Models See Reveals What They Miss

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Xinyan Gao, Chengzhi Mao
- 链接：[arXiv](https://arxiv.org/abs/2612.09390) · [PDF](https://arxiv.org/pdf/2612.09390) · [HF](https://huggingface.co/papers/2612.09390)

What does a multimodal model miss when it looks at an image? We introduce Visual Self-Interpretation, which uses a unified multimodal model's image generation capabilities to visualize its internal representations. We find that a model is more accurate when its self-interpretations faithfully depict question-relevant details in the input. Capitalizing on this, we exploit discrepancies between original images and…

## 115. UniWAVE: Unifying World as Video for Embodied Intelligence

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yikun Miao, Hongrui Yin, Zhiming Liu, Teng Xi, Xiaoyi Pang, Quanxin Shou, Ziyu Wang, Bohai Gu, Haodong Wang, Guoxin Zhang, Pengfei Wan, Song Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.11656) · [PDF](https://arxiv.org/pdf/2612.11656) · [HF](https://huggingface.co/papers/2612.11656)

World Action Models (WAMs) have emerged as a promising paradigm for embodied intelligence by leveraging video models to capture physical dynamics and guide robot behavior. However, the representation gap between video and robot actions often requires additional inverse dynamics models (IDMs) or action experts to translate generated videos into executable actions, leaving visual prediction and robot control loosely…

## 116. MGraph: A Multi-Level Graph-Based System for Observing, Diagnosing, and Simulating Large-Scale LLM Training

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yulong Ao, Qingliang Zhang, Weitao Li, Ke Yang, Yufeng Yang, Shaopu Song, Da Chen, Xingyi Han, Shun Yao, Xingchuan Gu, Yuze Wenren, Zhenhua Fan, Xiangjun Song, Zihang Ma, Gengxin Li, Songlin Li, Mingliang Tao, Huiyang Li, Lai Yuan, Xunhao Lai, Haohai Sun, Pengyu Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.11421) · [PDF](https://arxiv.org/pdf/2612.11421) · [HF](https://huggingface.co/papers/2612.11421)

In large-scale LLM training, distributed synchronization and concurrent streams obscure what truly limits end-to-end performance: delays propagate across devices, while local speedups often fail to shorten step time. Disconnected workload, framework, and hardware measurements further hide whether slowdowns stem from load skew, execution stalls, or hardware faults. Existing tools sit at two extremes: kernel tracers…

## 117. Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Hila Manor, Matan Kleiner, Tomer Michaeli
- 链接：[arXiv](https://arxiv.org/abs/2612.11002) · [PDF](https://arxiv.org/pdf/2612.11002) · [HF](https://huggingface.co/papers/2612.11002)

Inspiration is a catalyst for creativity, as novel ideas often originate from existing sources. However, translating influences into concrete visual creations is a challenging process. While image editing models hold great promise for bridging this gap, they ask users to express their desired changes through carefully crafted textual prompts, requiring users to articulate an outcome they may not yet envision. Visual…

## 118. TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Bochong Zhang, Peng-Tao Jiang, Chengcheng Liu, Bo Li, Bin Li, Xuhui Fan, Chi-Man Pun, Xiaodong Cun
- 链接：[arXiv](https://arxiv.org/abs/2612.10823) · [PDF](https://arxiv.org/pdf/2612.10823) · [HF](https://huggingface.co/papers/2612.10823)

Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency. Existing depth-pruning approaches reduce model size by removing redundant Transformer blocks directly, often at the cost of degraded generation quality. We propose TinyLoop, a parameter-efficient framework that combines structured depth pruning with selective, weight-shared reuse of…

## 119. VectorReLoc: Reliable Vectorized SD Map Visual Re-localization with Contrastive Feature Alignment

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, planning, retrieval
- 作者：Ziming Liu, Quanjie Xiang, Yun Wang, Yiting Wang, Wen Chao, Zhuanjian Xu, Leichen Wang, Hao Sun, Guangyu Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.12930) · [PDF](https://arxiv.org/pdf/2612.12930) · [HF](https://huggingface.co/papers/2612.12930)

Standard-definition (SD) maps are widely used in autonomous driving, but accurate ego-centric SD map retrieval typically relies on costly RTK-GNSS joint localization. In contrast, low-cost GNSS introduces meter-level 3-DoF pose offsets with high variance, yielding misaligned local maps that can degrade downstream planning and control. Prior visual re-localization methods mostly rely on dense rasterized BEV…

## 120. SORU: Decoupled-Subtraction Unlearning for Text Sequences in Post-Activation Space

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Kaichi Zou, Liang Liu, Zhu Meng, Zhicheng Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.12945) · [PDF](https://arxiv.org/pdf/2612.12945) · [HF](https://huggingface.co/papers/2612.12945)

Machine unlearning aims to reduce the influence of specified training data on a trained model without retraining it from scratch. In text-sequence unlearning, directly optimizing the forget objective can degrade performance on general tasks, particularly when multiple sequences are processed in a single pass. SORU (Subspace Orthogonal Reorganization Unlearning) is introduced as a parameter-efficient framework that…
