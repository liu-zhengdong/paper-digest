# 每日 AI 论文

生成时间：2026-12-10 14:29 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales

- 分数：40.0  ·  HF 赞：48  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark, coding, retrieval
- 作者：Junjie Zhou, Ke Mei, Lei Li, Tianyi Wang, Qijie Wei, Guanyou He, Jinjing Huang, Chen Ling, Rihong Qiu, Feng Lin, Fengyun Rao, Jing Lyu
- 链接：[arXiv](https://arxiv.org/abs/2612.15097) · [PDF](https://arxiv.org/pdf/2612.15097) · [HF](https://huggingface.co/papers/2612.15097)

In this report, we present WeMM-Embedding-Omni, a family of universal omnimodal embedding models that advances the WeMM-Embedding series across modalities, tasks, and scales. The family spans model sizes from 0.9B to 35B-A3B with flexible output dimensions and supports text, images, visual documents, standalone audio, and native audio--visual videos alongside arbitrarily interleaved inputs. All variants are trained…

## 2. Coding2Anything

- 分数：36.0  ·  HF 赞：94  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Ke Wang, Jingtong Tan, Chengyu Shen, Zhen Hao Wong, Runming He, Haoyuan Liang, Xi Chen, Dave Christian Thio, Yunpu Xu, Guowen Li, Qiuyan Sun, Zhen Huang, Yizhi Gao, Yukang Huo, Fanyu Lin, Xinyu Liu, Bohan Zeng, Zhou Liu, Hongcheng Gao, Shipeng Luo, Guanting Dong, Gangtao Xin, Chong Chen, Zhenyu Liu, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.11844) · [PDF](https://arxiv.org/pdf/2612.11844) · [HF](https://huggingface.co/papers/2612.11844)

Coding agents are extending code generation beyond software development into media production, interactive world building, and physical control. Across these settings, generated code specifies how a result is produced by defining which operations domain tools perform, in what order, and under what conditions. We argue that these developments can be understood within a common production paradigm, Coding2Anything, in…

## 3. CausalViT: A Native Causal Vision Encoder at Million-Token Scale

- 分数：36.0  ·  HF 赞：93  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, benchmark, coding, retrieval
- 作者：Muxi Diao, Lele Yang, Jiankang Chen, Bin Wen, Jiapeng Chen, Yulong Chen, Haonan Fan, Kaiyu Jiang, Yingxin Li, Changyi Liu, Xinwei Long, Na Nie, Yijie Nie, Jianxiong Wang, Qingliu Wu, Yu Xia, Qi Zhang, Tianke Zhang, Xuanyu Zheng, Lingzhi Zhou, Tingting Gao, Chengru Song
- 链接：[arXiv](https://arxiv.org/abs/2612.11463) · [PDF](https://arxiv.org/pdf/2612.11463) · [HF](https://huggingface.co/papers/2612.11463)

We introduce CausalViT, a native causal vision encoder that scales to millions of visual tokens under constant history memory while preserving fine-grained spatial semantics. At its core lies a 3:1 hybrid spatiotemporal backbone pairing intra-frame bidirectional interaction with strict cross-frame causality: Kimi Delta Attention (KDA) propagates long-range temporal context through a fixed-size recurrent state, while…

## 4. ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training

- 分数：36.0  ·  HF 赞：78  ·  来源：huggingface
- 兴趣命中：context window, reasoning, evaluation, benchmark
- 作者：ZGCM Team, Haoxiang Guan, Jiyan He, Yifei Shen, Xiaoqing Zhang, Shuai Chen, Zhangquan Chen, Wenjun Feng, Jinghao Guo, Guang Liang, Xinping Lei, Hao Liu, Shuai Liu, Yuxuan Ren, Jinbo Sun, Chuyang Wei, Yantai Xie, Yanzhi Zhang, Kexin Zhou, Minghang Zhu, Kai Chen, Yitong Duan, Weiyang Jin, Tie-Yan Liu, Duyu Tang, Yu Shi, Zihan Zhang, Shuxin Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.09708) · [PDF](https://arxiv.org/pdf/2612.09708) · [HF](https://huggingface.co/papers/2612.09708)

We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. We introduce ZGCM-1.5-27B, a fully open model built from Qwen3.8-27B. Through Environment-Task RSI, we iteratively convert model failures into new executable tasks and environments and collect verified successful trajectories. The training tasks span…

## 5. RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research

- 分数：36.0  ·  HF 赞：75  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Xinyu Ye, Kaiwen Xiong, Haoqin Tu, Siwei Han, Haonian Ji, Junlin Chen, Meng Chen, Jianwen Chen, Shi Qiu, Wenhao Zheng, Zhaoyang Wang, Huichi Zhou, Sicong Jiang, Haoting Zhang, Jiaqi Liu, Xingbo Du, Yanqing Liu, Nuo Yi, Peng Xia, Xiaoke Huang, Lei Cai, Fang Wu, Zijun Wang, Juncheng Wu, Siyu Lin, Yixuan Wang, Yiyang Zhou, Brian R. Bartoldson, Mingyu Chen, Sasha Cui, Haoyue Dai, Daize Dong, Jiawen Du, Zhenbang Du, Ansel Kaplan Erol, Shicheng Fan, Yangzhenyu Gao, Yifeng Guan, Qijun Han, Yuwei Han, Jinghai He, Thorben Jansen, Nanshan Jia, Yingxin Jia, Yanqiong Jiang, Bhavya Kailkhura, Chenxin Li, Hangqi Li, Jiahan Li, Kaican Li, Shangzhe Li, Yiyao Li, Yuchen Li, Zhi Li, Zhixu Li, Zhongzhi Li, Zongxia Li, Yuanze Lin, Yue Liu, Zhiwei Liu, Mengyao Lu, Yifan Lu, Nanqing Luo, Satya Sai Srinath Namburi GNVV, Junzhi Ning, Peizhi Niu, Mika Okamoto, Shu Pu, Tianhao Qi, Sucheng Ren, Chandan Singh, Haoran Sun, Jiankai Sun, Yehui Tang, Bo Wang, Chao Wang, Feng Wang, Jiayu Wang, Kangrui Wang, Tianfu Wang, Yuhan Wang, Dongxia Wu, Huaijin Wu, Xiyang Wu, Renqiu Xia, Zhiqiu Xia, Weihang Xiao, Hao Xiong, Xinyu Yang, Yaolong Yu, Long Yuan, Kaide Zeng, Congyu Zhang, Rongzhi Zhang, Tiezheng Zhang, Yuhui Zhang, Zhixian Zhang, Zongzheng Zhang, Bingchen Zhao, Haoyu Zhao, Yusheng Zhao, Jie Zhu, Rojin Ziaei, Meng Fang, Jingshen Wang, Zilong Zheng, Yu An, Hector Liu, Jiawei Zhou, Yuejiang Liu, Weitong Zhang, Xiao Wang, Ying Wei, Yao Lu, Tong Xie, Sheng Wang, Dongruo Zhou, Ningyu Zhang, Jiaheng Zhang, Manling Li, Linjie Li, Zhen-Yu Zhang, Calvin Xiao, Huan-ang Gao, Patrick Diamond, Jianqing Fan, Peter Glynn, Yun Li, Tengyu Ma, Yejin Choi, David Pennock, Jun Wang, Lei Xing, Alan Yuille, James Zou, Chaithanya Bandi, Vincent Sunn Chen, Steven Dillmann, Zhen Dong, Yuyin Zhou, Junchi Yan, Hongyi Wang, Linjun Zhang, Zeyu Zheng, Cihang Xie, Huaxiu Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.12838) · [PDF](https://arxiv.org/pdf/2612.12838) · [HF](https://huggingface.co/papers/2612.12838)

Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observes while producing a method that fails on unseen inputs. Existing evaluations largely assess whether an agent can complete a task from a…

## 6. Code Any Shape: Feedforward 3D Program Generation from a Single Image

- 分数：36.0  ·  HF 赞：54  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark, language model, large language, spec
- 作者：Zehan Zheng, Wei Cao, Chenlong Wang, Xingrui Wang, Esther Xu Fei, Jianwen Xie, Yaoyao Liu, Jieneng Chen, Alan Yuille
- 链接：[arXiv](https://arxiv.org/abs/2612.11712) · [PDF](https://arxiv.org/pdf/2612.11712) · [HF](https://huggingface.co/papers/2612.11712)

Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of large language models. However, existing image-to-program methods are either restricted to mechanical CAD models or…

## 7. OpticsLab: Can LLM Agents Run Laboratory Experiments?

- 分数：36.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：agent, reasoning, evaluation, benchmark, language model, large language, spec
- 作者：Hongjin Qian, Jingsong Gao, Lei Xiong, Yuyang Hu, Guanting Dong, Yutao Zhu, Zhicheng Dou, Zheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.13082) · [PDF](https://arxiv.org/pdf/2612.13082) · [HF](https://huggingface.co/papers/2612.13082)

Rapid advances in reasoning and agentic capabilities are pushing large language models (LLMs) across the frontiers of science, even prompting claims of AI-assisted solutions to Millennium Prize Problems such as Navier-Stokes and the Riemann Hypothesis. Yet in experimental science a sound argument is not enough: answers must be won at the bench from noisy, imperfect instruments under a finite budget, and reported…

## 8. Quantization Everywhere with Rotated Fourier Surrogate

- 分数：34.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Tianyi Chen, Sihan Chen, Xiaoyi Qu, Dan Zhao, Ruomei Yan, Can Goksen, Zhou Fang, Jean-Pascal Billaud, Maziar Sanjabi, Jason Li, Philippe Lacaille, Zejun Huang, Kunyu Cai, Christina Huang, Anil Ramakrishna, Daqi Sun, Mingfu Liang, Kavosh Asadi, Baekjin Kim, Loki Chen, Chongyang Bai, Henry Ma, Zaiwei Zhang, Yanhui Guo, Dian Yu, Feng Qi, Ankit Peshin, Yufei Li, Zhou Wang, Zhe Xu, Kevin Huang, Brooke Bian, Zhe Xu, Jongwoo Ko, Pashmina Cameron, Luming Liang, Yuzhen Huang, Shike Mei, Yavuz Yetim, Liyuan Li, Chao Li, Gaoxiang Liu, Sandeep Pandey, Xi Liu, Frank Shyu, Luke Simon
- 链接：[arXiv](https://arxiv.org/abs/2612.00568) · [PDF](https://arxiv.org/pdf/2612.00568) · [HF](https://huggingface.co/papers/2612.00568)

Quantization is essential for efficient neural network deployment, whereas its optimization overwhelmingly relies on the Straight-Through Estimator (STE). However, STE discards the structure of the quantization operator by replacing its derivative with an identity mapping, resulting in a mismatch between the forward and backward passes that can fundamentally limit the achievable quality of quantized models. To…

## 9. PsyPhys-Bench: Can Vision-Language Models Perceive Psychological and Physiological States from Faces?

- 分数：34.0  ·  HF 赞：113  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model
- 作者：Yifei Li, Juncheng Yan, Naichuan Zheng, Jack Tang, Peiyu Wang, Mingyu Zhang, Yiru Zhang, Wenrui Liang, Sicheng Dai, Yuntao Wang, Yuanchun Shi
- 链接：[arXiv](https://arxiv.org/abs/2612.13820) · [PDF](https://arxiv.org/pdf/2612.13820) · [HF](https://huggingface.co/papers/2612.13820)

Vision-language models (VLMs) are increasingly used to infer human states from video. These states show through different cues, from facial expressions of emotion to changes in pulse and breathing after physical exertion. Yet existing human-centric benchmarks focus on facial cues, leaving VLMs' ability to perceive the full range of human states untested. We introduce PsyPhys-Bench, a systematic evaluation of both…

## 10. Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model

- 分数：34.0  ·  HF 赞：46  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, language model
- 作者：Jie Jin, Ziyin Ma, Min Yin, Jinyu Chen, Haigang Song, Zhaoyi Zhang, Shude Yang, Yu Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.12517) · [PDF](https://arxiv.org/pdf/2612.12517) · [HF](https://huggingface.co/papers/2612.12517)

A voice assistant must start replying within a second, but a hard question needs seconds of reasoning. A live news anchor faces the same constraint: the anchor keeps the programme flowing without dead air, while an executive producer (EP) in the earpiece works out the facts, figures and conclusions. We build this division of labour into one full-duplex audio-language model: in Sophon-Realtime v2, a single 27B model…

## 11. TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images

- 分数：32.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：agent, tool-use, evaluation, benchmark, language model, large language, spec
- 作者：Xiaoyu Liu, Yongdong Luo, Yuhao Chen, YiFan Zhang, Minghua Wu, Xiawu Zheng, Yibo Hu, Meiguang Jin, Chaoyou Fu
- 链接：[arXiv](https://arxiv.org/abs/2612.13699) · [PDF](https://arxiv.org/pdf/2612.13699) · [HF](https://huggingface.co/papers/2612.13699)

Multimodal large language models are evolving from passive visual perceivers into active visual agents that transform images with tools or code, a paradigm known as Think-with-Images (TWI). However, existing evaluations largely center on a single focal image, use small fixed tool inventories, and provide rigid process supervision, leaving coordinated visual operations across images largely untested. We introduce…

## 12. WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On

- 分数：31.5  ·  HF 赞：39  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark
- 作者：Mengting Chen, Zuan Gao, Taihang Hu, Yefeng Shen, Xingjian Wang, Zhao Wang, Zhengtao Wu, Hao Yan, Ge Wu, Hao Sun, Tao Liu, Yaqi Cai, Wei Li, Bo Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.13700) · [PDF](https://arxiv.org/pdf/2612.13700) · [HF](https://huggingface.co/papers/2612.13700)

Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and interactive try-on framework. First, we develop an efficient pipeline that constructs training triplets consisting of a…

## 13. Spec2Repo: Benchmarking Coding Agents on Software Generation from Behavioral Specifications

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, coding, spec
- 作者：Chuan Xiao, Zhengbo Jiao, Yiming Cheng, Juanxi Tian, Weiwei Xu, Bingxiang He, Hongyu Xian, Zhikang Chen, Chenhang Cui, Rui Huang, Jiadong Hou, Zhiqian Li, Junming Liu, Tailai Chen, Yuxin Tang, Yanghao Zhou, Jiahao Ni, Yangfu Li, Yanhan Zhou, Chenyu Liu, Zijian Zhou, Kaijie Zhang, Weidong Tang, Xin Yan, Qinglong Wang, Tianle Pu, Lingxiao Jing, Bofan Zhu, Zifan Zhang, Tianyi Jiang, Baojie Wang, Haizhao Fan, Fushun Cui, Qinlei Xie, De Hua, Chenxu Zhang, Jianghan Shen, Haitian Li, Mingyu Luo, Shanyu Rong, Wanhua Li, Zhijiang Guo, Mouxiang Chen, Qi Wang, Jingyuan Zhang, Wei Wang, Bing Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.13254) · [PDF](https://arxiv.org/pdf/2612.13254) · [HF](https://huggingface.co/papers/2612.13254)

Coding agents are increasingly expected to build software from scratch, working from a natural language description of the program and making every design decision themselves. A benchmark in this setting should leave the design to the agent and use unit tests to check the correctness of the code. Existing benchmarks for code generation at the repository level include the module layout or the function signature and…

## 14. SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale

- 分数：31.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, language model, large language
- 作者：Haobo Yuan, Yueyi Sun, Yujing Wang, Ceyuan Yang, Haodong Duan, Xin Zhang, Ming Zeng, Cheng Chen, Guangcan Mai, Lu Qi, Yunhai Tong, Tao Zhang, Yikang Zhou, Yuhao Wang, Haochen Wang, Jiacong Wang, Qingyu Shi, Dengxian Gong, Zhengdong Hu, Yuanzheng Wu, Zhuochen Wang, Bingyue Peng, Ming-Hsuan Yang, Xiangtai Li
- 链接：[arXiv](https://arxiv.org/abs/2612.14240) · [PDF](https://arxiv.org/pdf/2612.14240) · [HF](https://huggingface.co/papers/2612.14240)

Pixel-level abilities let a multimodal large language model (MLLM) perceive and refer to image regions. SAMTok shows that two discrete tokens can represent an object, enabling an unchanged MLLM to learn region understanding and mask generation through next-token prediction. However, its tokenizer requires mask inputs, its training data provide limited dense grounded descriptions, and balancing region understanding…

## 15. Armil: Verifiable Recursive Self-Improvement of AI Infrastructure

- 分数：30.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：language model, large language
- 作者：Xingyu Yi, Chen Zhao, Yunshen Zhou, Xin Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.11567) · [PDF](https://arxiv.org/pdf/2612.11567) · [HF](https://huggingface.co/papers/2612.11567)

Large language models can now optimize the kernels and runtimes that execute them, enabling an optimizer to accelerate its own infrastructure across rounds. Yet when a model runs on and inherits its own modifications, gating promotions solely by aggregate metrics admits silent numerical errors that corrupt the baseline and lock out later repairs. We introduce Armil, a system for verifiable recursive self-improvement…

## 16. Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation

- 分数：29.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Yatai Ji, Shanlin Sun, Tian Xie, Shoufa Chen, Tan Wang, Dake Chen, Mengmeng Xu, Zixuan Ye, Yuanpeng Tu, Zhiheng Liu, Shilong Zhang, Wenyi Wu, Feng Cai, Belinda Zeng, Ping Luo, Zhe Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.09674) · [PDF](https://arxiv.org/pdf/2612.09674) · [HF](https://huggingface.co/papers/2612.09674)

Unified multimodal models aim to understand, generate, and edit visual content within a single network, so that the same visual knowledge can support perception, reasoning, and synthesis. In practice, however, understanding and generation place different demands on a shared backbone: understanding emphasizes high-level semantics, whereas generation requires fine-grained spatial detail. In our gradient analysis, the…

## 17. EdenLive: Real-Time Generative Rendering from Any Visual Reference

- 分数：29.5  ·  HF 赞：31  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Zehuan Huang, Tian-Xing Xu, Chunli Peng, Cheng Zhang, Zeyi Zheng, Yifei Song, Zekai Gu, Zhipeng Yu, Peng Wang, Yan-Pei Cao
- 链接：[arXiv](https://arxiv.org/abs/2612.11880) · [PDF](https://arxiv.org/pdf/2612.11880) · [HF](https://huggingface.co/papers/2612.11880)

We present EdenLive, a real-time generative video renderer for interactive applications in the Project Eden series. EdenLive continuously renders enhanced and stylized video from reference videos of different geometric granularities that range from proxy videos, namely simplified renderings produced by a coding agent or a game engine, to directly recorded videos, with a target first frame and a text prompt as input…

## 18. Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents

- 分数：29.0  ·  HF 赞：26  ·  来源：huggingface
- 兴趣命中：agent, tool use, reasoning, benchmark, spec, planning
- 作者：Shan You, Fei Wang, Wenhao Li, Ruixuan Zhang, Feng Lv, Qiming Zhang, Pu Li, Zheng Zhang, Zeyu Liu, Yuwei Zhang, Kangkang Zhu, Zhi Tao, Cong Wan, Zhisheng Zheng, Qiao Tang, Ziyi Zhang, Qiang Wu, Xiaoming Wu, Xuzeng Fan, Shaopeng Yin, Bixuan Jin, Xiu Su, Tao Huang, Chen Change Loy, Dacheng Tao, Xiaogang Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.00978) · [PDF](https://arxiv.org/pdf/2612.00978) · [HF](https://huggingface.co/papers/2612.00978)

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under…

## 19. ECOS: Exploration-Calibrated On-Policy Self-Distillation

- 分数：28.0  ·  HF 赞：85  ·  来源：huggingface
- 兴趣命中：-
- 作者：Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
- 链接：[arXiv](https://arxiv.org/abs/2612.09310) · [PDF](https://arxiv.org/pdf/2612.09310) · [HF](https://huggingface.co/papers/2612.09310)

On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. Reward extrapolation strengthens this supervision by amplifying teacher--student log-probability gaps, producing more discriminative targets that can improve student learning. However, we observe that training with extrapolated targets can be highly unstable across random seeds, with some runs collapsing within…

## 20. MetroMesh: City Mesh Generation from Sparse Aerial Views via Geometry-Anchored Masked Voxel Completion

- 分数：28.0  ·  HF 赞：47  ·  来源：huggingface
- 兴趣命中：-
- 作者：Minkyung Kwon, Youngjin Shin, Jooho Son, Sangoh Kim, Seungryong Kim, Jin-Hwa Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.13005) · [PDF](https://arxiv.org/pdf/2612.13005) · [HF](https://huggingface.co/papers/2612.13005)

Reconstructing city meshes from aerial images typically relies on per-scene optimization, which requires dense observations and is repeated for every new city. 3D generative models learn a prior that completes unobserved regions from a single image, but they generate objects in a normalized space without metric scale. We present MetroMesh, which brings this prior to city mesh generation from sparse aerial views. It…

## 21. ClickWise: From Target Presence to Actionability in GUI Grounding

- 分数：27.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Yoonsik Park, Doohyuk Jang, Hyun Ryu, Eunho Yang, Joonhyung Park
- 链接：[arXiv](https://arxiv.org/abs/2612.11116) · [PDF](https://arxiv.org/pdf/2612.11116) · [HF](https://huggingface.co/papers/2612.11116)

GUI agents complete tasks by grounding each instruction to a click. Each click sets up the screen for the next step, so one wrong click can derail the whole task. An agent must therefore know not only where to click but also when not to click. However, existing grounding benchmarks focus on target localization and test refusal only when the target is missing, not when it is visible but blocked by a dialog or…

## 22. Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work

- 分数：26.5  ·  HF 赞：13  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, Bolin Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.15352) · [PDF](https://arxiv.org/pdf/2612.15352) · [HF](https://huggingface.co/papers/2612.15352)

Large language models (LLMs) are increasingly deployed as robot-use agents that directly control physical robots. However, most existing embodied benchmarks evaluate only isolated tasks, neglecting continual human interaction, persistent physical state, and cross-day self-improvement.   To address this gap, we introduce Robot Daily Exam (RDE), a benchmark in which an agent works 10 consecutive workdays in each of…

## 23. CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction

- 分数：26.0  ·  HF 赞：24  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning
- 作者：Jisang Han, Pedro Vélez, Mehdi S. M. Sajjadi, Seungryong Kim, Thiemo Alldieck
- 链接：[arXiv](https://arxiv.org/abs/2612.15486) · [PDF](https://arxiv.org/pdf/2612.15486) · [HF](https://huggingface.co/papers/2612.15486)

Recovering fine geometric detail such as thin structures and sharp object boundaries from videos remains a key challenge for feed-forward 3D and 4D reconstruction models. Reconstruction quality is ultimately bounded by representation quality: No decoder can recover fine details that were never captured by the encoder, regardless of query density. We introduce CROSSBOW, an efficient, lightweight adapter that refines…

## 24. AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents

- 分数：25.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Jianbiao He, Dawei Wang, Ruofeng Yang, Haoyuan Hu, Mengru Wang, Haifeng Bai, Lei Yang, Linyi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.10395) · [PDF](https://arxiv.org/pdf/2612.10395) · [HF](https://huggingface.co/papers/2612.10395)

AutoResearch Arena benchmarks end-to-end computational research using shared task specifications and adapters that preserve each agent framework's native workflow. Unlike evaluations that rely heavily on fixed baselines, our suite includes four from-scratch tasks and one with PPO starter code, preserving each framework's native workflow. The benchmark reports final-artifact scores, trajectories from logged…

## 25. DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion

- 分数：24.5  ·  HF 赞：21  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Yeji Choi, Paul Hyunbin Cho, Claire Kim, Jaewon Min, Jin Hyeon Kim, Jihye Park, Hyunhee Park, Park Min Kyu, Hyungju Chun, Jeany Son, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.15485) · [PDF](https://arxiv.org/pdf/2612.15485) · [HF](https://huggingface.co/papers/2612.15485)

Distractor-free 3D reconstruction aims to recover static scenes from casually captured images, where transient objects, or distractors, cause occlusions. Existing approaches filter out distractors, either as outliers during per-scene optimization, which requires dense captures, or as low-confidence regions in feed-forward 3D foundation models. Such filtering, however, only removes distractors without recovering the…

## 26. FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control

- 分数：24.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model
- 作者：Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, Motasem Alfarra, Dharmesh Tailor, Corrado Rainone, Davide Belli, Suparna S Nair, Christos Louizos, Jordi Ros-Giralt, Ork de Rooij, Arash Behboodi, Bence Major
- 链接：[arXiv](https://arxiv.org/abs/2612.06285) · [PDF](https://arxiv.org/pdf/2612.06285) · [HF](https://huggingface.co/papers/2612.06285)

Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those…

## 27. MedSWE-Bench: A Benchmark for Biomedical Software Engineering Agents

- 分数：24.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, coding, spec
- 作者：Zhaoyang Zhu, Sicong Li, Zihan Liao, Luyao Ma, Zhihua Zhang, Lei Liu, Yue Shen, Jian Wang, Jinjie Gu
- 链接：[arXiv](https://arxiv.org/abs/2612.01540) · [PDF](https://arxiv.org/pdf/2612.01540) · [HF](https://huggingface.co/papers/2612.01540)

Biomedical software can pass its tests and still produce a scientifically invalid result. Existing benchmarks offer limited coverage of this failure mode. Coding tasks drawn from public pull requests may expose solutions during pretraining, while biomedical agent benchmarks rarely test repository-level changes across languages against independent checks of scientific correctness. We introduce MedSWE-Bench, a…

## 28. DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer

- 分数：23.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Haoxiang Rao, Kailai Feng, Yuxiang Wei, Bo Chen, Yang Pan, Wei Zhou, Chun Liu, Xiaoming Li, Fang Zhao, Caifeng Shan, Jagmohan Chauhan, Yuan Gao, Daniel K. Du
- 链接：[arXiv](https://arxiv.org/abs/2612.12225) · [PDF](https://arxiv.org/pdf/2612.12225) · [HF](https://huggingface.co/papers/2612.12225)

Despite recent progress in on-device image generation, supporting diverse generation and editing tasks while maintaining high visual quality remains challenging. We introduce DreamLite2, a compact Diffusion Transformer (DiT) that unifies text-to-image generation with instruction-guided single- and multi-image editing on mobile devices. DreamLite2 features a 0.39B-parameter hybrid DiT backbone that combines linear…

## 29. OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents

- 分数：23.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Yaoyin Zhang, Chongjun Tu, Zhibo Wang, Wei Cheng, Shuang Li, Difan Zou, Gang Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.13675) · [PDF](https://arxiv.org/pdf/2612.13675) · [HF](https://huggingface.co/papers/2612.13675)

As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon…

## 30. Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation

- 分数：22.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：reinforcement learning, spec
- 作者：Mohan Jing, Yue Yang, Kaili Zhang, Bo Tang, Tao Liu, Weiqing Li
- 链接：[arXiv](https://arxiv.org/abs/2612.11322) · [PDF](https://arxiv.org/pdf/2612.11322) · [HF](https://huggingface.co/papers/2612.11322)

On-policy distillation (OPD) offers a compute-efficient method for transferring capabilities from reinforcement learning (RL) teachers. However, it remains unclear whether a student can represent its teacher's output distributions. From a statistical manifold perspective, a teacher is unreachable when its output distributions lie off the student's manifold, which is the set of distributions the student architecture…

## 31. RiboLoop: A parameter-efficient and interpretable RNA foundation Model

- 分数：22.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：language model, coding
- 作者：Jiahao Zhang, Shiyu Jiang, Xinyue Xu, Jiayuan Ding, Hao Wang, Mohsen Guizani, Fakhreddine, Karray, Le Song, Chenglong Li, Adrian Weller, Yanjun Li, Lijie Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.12434) · [PDF](https://arxiv.org/pdf/2612.12434) · [HF](https://huggingface.co/papers/2612.12434)

RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we introduce RiboLoop, a family of RNA foundation models that repeatedly apply shared Transformer layers, enabling greater computational depth without additional parameters while allowing representations…

## 32. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

- 分数：22.5  ·  HF 赞：17  ·  来源：huggingface
- 兴趣命中：agent, benchmark, spec
- 作者：Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser
- 链接：[arXiv](https://arxiv.org/abs/2612.13678) · [PDF](https://arxiv.org/pdf/2612.13678) · [HF](https://huggingface.co/papers/2612.13678)

Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We argue that a control representation should (i) encode multiple factors (such as identity, location, motion, timing,…

## 33. DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data

- 分数：21.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：-
- 作者：Ruowen Zhao, Rongxu Cui, Jingrui Pang, Zuyan Liu, Jiangfeng Liu, Jiahui Tian, Shuhe Huang, Chengwen Zhang, Chendong Xiang, Kai Ma, Hengkai Tan, Jun Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.09718) · [PDF](https://arxiv.org/pdf/2612.09718) · [HF](https://huggingface.co/papers/2612.09718)

Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult. In contrast, egocentric human demonstrations offer a scalable source of supervision, but are often noisy and suboptimal for dexterous robot learning. To address this issue, we develop an efficient data curation pipeline that transforms raw human data…

## 34. Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity

- 分数：21.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, benchmark, language model, spec
- 作者：Hanyun Cui, Fansen Meng, Yuan Meng, Yufeng Yao, Kangye Ji, Zhi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.15336) · [PDF](https://arxiv.org/pdf/2612.15336) · [HF](https://huggingface.co/papers/2612.15336)

Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and…

## 35. StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, language model, large language
- 作者：Hongbo Liu, Peixian Chen, Kai Zou, Dian Zheng, Xiaozhe Li, Zican Hu, Peiyuan Zhang, Mengdan Zhang, Sihan Liu, Wei Liu, Weibo Gu, Shengjie Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.11333) · [PDF](https://arxiv.org/pdf/2612.11333) · [HF](https://huggingface.co/papers/2612.11333)

Video understanding has become a standard capability for mainstream Multimodal Large Language Models (MLLMs), improving rapidly with their iterative advancements. However, their performance in streaming video interaction has noticeably stagnated. We attribute this discrepancy to two major gaps. First, the temporal scope required by a streaming query frequently misaligns with the global context assumed in offline…

## 36. MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：memory, evaluation, language model, spec
- 作者：Yongjun He, Boran Han, Annan Yu, Yu Huang, Xiyuan Zhang, Bernie Wang, Shuai Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.15467) · [PDF](https://arxiv.org/pdf/2612.15467) · [HF](https://huggingface.co/papers/2612.15467)

Recurrent computation in latent space has emerged as an efficient and promising paradigm for solving complex and logic-intensive tasks. Recent looped architectures realize this paradigm by recurrently applying the same stack of Transformer layers before generating each token, decoupling the amount of computation from the number of parameters. We observe that varying recurrence depth offers a range of…

## 37. Learning to Reason over Long-Horizon Personal Visual Data

- 分数：21.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, reasoning, benchmark, spec
- 作者：Thao Nguyen, Viet Nguyen, Krishna Kumar Singh, Eli Shechtman, Alexei A. Efros, Yong Jae Lee, Yuheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.15482) · [PDF](https://arxiv.org/pdf/2612.15482) · [HF](https://huggingface.co/papers/2612.15482)

Personal AI agents are gaining popularity, aiming to understand users' context and then act on their behalf, primarily through text-based interactions with users. Yet much of users' data and insights is multimodal, accumulated over years across their smart devices (e.g., photos, screenshots, videos, and slides). As a result, many user requests may involve reasoning over long-horizon multimodal personal data. In this…

## 38. Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps

- 分数：20.5  ·  HF 赞：25  ·  来源：huggingface
- 兴趣命中：-
- 作者：Chih-Hao Lin, Jin Huang, Haoxiang Li, Shenlong Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.11698) · [PDF](https://arxiv.org/pdf/2612.11698) · [HF](https://huggingface.co/papers/2612.11698)

Image and video editors regenerate every token, even for a local edit, so unedited content drifts and every edit pays the cost of a whole new image. We find that a local edit lives in a few latent tokens: pasting only these tokens into the input latent preserves the edit and leaves everything else intact. Inspired by this, we present Revelio, which edits only the tokens that should change. A map predictor,…

## 39. The Erasure Index: Your Model Still Remembers What It Unlearned

- 分数：20.5  ·  HF 赞：21  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Anna Borisiuk, Andrey Savchenko, Alexander Panchenko, Elena Tutubalina
- 链接：[arXiv](https://arxiv.org/abs/2612.05870) · [PDF](https://arxiv.org/pdf/2612.05870) · [HF](https://huggingface.co/papers/2612.05870)

Unlearning benchmarks check whether a model stops producing target facts, which cannot separate removed from hidden knowledge. We show that the cost of relearning can tell them apart. The Erasure Index (EI) divides the steps to relearn forgotten facts by the steps the model needed before unlearning to learn invented facts. We audit three model families (4B to 8B), six methods and three factual question-answering…

## 40. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, tool use
- 作者：Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu, Luoyuan Zhang, Junjie Ma, Yingda Shen, Yuxiang Wang, Zhizheng Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.13684) · [PDF](https://arxiv.org/pdf/2612.13684) · [HF](https://huggingface.co/papers/2612.13684)

We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved…

## 41. Training at Long Context via an Adaptive-Size Refreshable Memory

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, memory, long context, benchmark
- 作者：Farid Adilazuarda, Piotr Nawrot, Edoardo M. Ponti
- 链接：[arXiv](https://arxiv.org/abs/2612.10052) · [PDF](https://arxiv.org/pdf/2612.10052) · [HF](https://huggingface.co/papers/2612.10052)

Memory in Transformers is passively retained: key-value pairs grow linearly with context, dominating peak memory and latency in training and inference. Human and chip memory, by contrast, survives only when actively refreshed. Existing methods either re-assess the whole memory at every step, which does not scale, or evict tokens regardless of future information. We propose Refreshable Memory (RefMem): every…

## 42. What Memory Do World Models Need?

- 分数：19.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.13504) · [PDF](https://arxiv.org/pdf/2612.13504) · [HF](https://huggingface.co/papers/2612.13504)

Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into compact states but can lose fine detail and spatial consistency. Training-free history selection retains detailed observations, yet may…

## 43. Exploring Visual Representations for World-Action Models

- 分数：19.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Jiacheng Dong, Lin-Zhuo Chen, Fangyi Xu, Jiayi Zhang, Yongkun Wen, Kecheng Zheng, Yinghao Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.12528) · [PDF](https://arxiv.org/pdf/2612.12528) · [HF](https://huggingface.co/papers/2612.12528)

In this paper, we study which visual representation a world-action model should use as its state, the space in which it predicts how a scene evolves and which actions to take. Specifically, we conduct a controlled study (VR4WAM) that varies only this space and trains more than 100 world-action models of the same architecture from scratch. We first compare single spaces, two reconstruction latents from video and…

## 44. VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Tiancheng Zhao, Peng Liu, Yibo Ma, Chunxin Fang, Kyusong Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.11416) · [PDF](https://arxiv.org/pdf/2612.11416) · [HF](https://huggingface.co/papers/2612.11416)

Multimodal agents operating in digital and physical environments must repeatedly choose among alternatives grounded in the current observation, from interface elements on a screen to feasible robot trajectories. We introduce VLX-Decide, a System 1 decision model that maps an instruction and multimodal context to a probability distribution over supplied candidates in a single forward pass. VLX-Decide introduces a…

## 45. FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：reasoning, evaluation, benchmark, spec
- 作者：Donggang Li, Yifan Zhou, Peiyuan Zhang, Mingxin Liu, Xuanyi Zhou, Qibing Ren, Xue Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.13637) · [PDF](https://arxiv.org/pdf/2612.13637) · [HF](https://huggingface.co/papers/2612.13637)

Recent advances in text-image-to-video (TI2V) generation have transformed unrealistic outputs into visually convincing videos. Existing benchmarks primarily assess visual quality, temporal consistency, and physical plausibility. However, industrial task fidelity, structural integrity, and operational compliance remain under-evaluated by current benchmarks. To bridge this gap, we introduce FORGE-Bench, a benchmark…

## 46. Learning to Write Contextualized Visual Memories for Personal AI Agents

- 分数：18.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, reinforcement learning
- 作者：Thao Nguyen, Viet Nguyen, Krishna Kumar Singh, Eli Shechtman, Alexei A. Efros, Yong Jae Lee, Yuheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.15489) · [PDF](https://arxiv.org/pdf/2612.15489) · [HF](https://huggingface.co/papers/2612.15489)

Standard image captioning describes images in isolation, overlooking the personal context and connections across images that make them meaningful. We introduce pix2mem-agent, a memory-writing agent that learns to transform isolated image captions into contextualized visual memories. Our agent autonomously explores users' long-term photo histories, connects related observations across images and time, and enriches…

## 47. Task Vector Reuse Along Pre-Training Trajectories: Predicting and Accelerating Post-Training Evaluation

- 分数：18.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Haoran Que, Kai-Xuan Ding, Cheng Li, Xiaoqiang Xia, Yantao Du, Ge Zhang, Ke Shen, Shen Yan, Wei Ye, Shikun Zhang, Y. Chai
- 链接：[arXiv](https://arxiv.org/abs/2612.11879) · [PDF](https://arxiv.org/pdf/2612.11879) · [HF](https://huggingface.co/papers/2612.11879)

Evaluating the post-training potential of checkpoints along a pre-training trajectory can require a separate supervised fine-tuning (SFT) run for every checkpoint, followed by downstream evaluation. We call this procedure SFT-then-Eval, and it can be costly when many checkpoints are considered. We study task vector reuse as a lower cost alternative, transferring the task vector from an anchor checkpoint to other…

## 48. Sample&Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions

- 分数：17.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：-
- 作者：Aaron Olender, Roni Itkin, Ishay Be'ery, Ianir Ideses, Sagie Benaim, Eli Alshan
- 链接：[arXiv](https://arxiv.org/abs/2612.13496) · [PDF](https://arxiv.org/pdf/2612.13496) · [HF](https://huggingface.co/papers/2612.13496)

Feed-forward 3D Gaussian Splatting (3DGS) reconstructs a scene from a few input images in a single pass, but its novel-view renders often lack fine details that the nearby input views clearly capture. Many render enhancers rely on generative priors that are prone to hallucinations, and those that use the input views locate details by image matching or near a single depth per pixel, which can be unreliable where the…

## 49. ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement

- 分数：17.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Xiaoya Lu, Zhichao Wu, Sukai Wang, Zeren Chen, Wenyuan Xie, Feng Han, Runkun Ju, Xiaowei Cai, Chiming Liu, Lu Sheng, Wei Shan, Maoqing Yao, Jing Shao, Guanghui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.01887) · [PDF](https://arxiv.org/pdf/2612.01887) · [HF](https://huggingface.co/papers/2612.01887)

To adapt pretrained vision-language-action (VLA) policies to new environments, self-improvement methods train on rollouts collected by the policies themselves. Successful rollouts tend to come from cases the policy can already handle, leaving little direct supervision for challenging cases where it repeatedly fails. Some methods address these failures by directly correcting action trajectories, often requiring…

## 50. Off-Policy Hindsight Distillation

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, tool use, reinforcement learning
- 作者：Sarthak Harne, Yash Pandya, Akshay Nambi
- 链接：[arXiv](https://arxiv.org/abs/2612.08251) · [PDF](https://arxiv.org/pdf/2612.08251) · [HF](https://huggingface.co/papers/2612.08251)

Reinforcement learning with outcome rewards, as in GRPO, assigns the same scalar reward to every token in a trajectory, which gives a sparse and increasingly weak learning signal on long, multi-turn agentic tasks. On-policy distillation (OPD) supplies a dense, per-token signal from a teacher's log-probabilities. However, it requires a teacher trained in a separate run and a second set of student rollouts, roughly…

## 51. Q-Filtered Decoding: Tuning LLMs While Retaining Their Strengths

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, coding, spec
- 作者：Hen Davidov, Bat-Sheva Einbinder, Yarin Gal, Yaniv Romano, Yee Whye Teh, Patrick Rebeschini
- 链接：[arXiv](https://arxiv.org/abs/2612.11172) · [PDF](https://arxiv.org/pdf/2612.11172) · [HF](https://huggingface.co/papers/2612.11172)

LLMs are highly capable, yet they may still be imperfect with respect to a variety of success criteria, such as safety, contextual faithfulness, or reasoning. Given such a criterion, we seek to take a capable, trained LLM and tune it to increase its rate of successful responses. Raising this rate requires changing the responses that would fail. Changing a response that would succeed is, in contrast, an unnecessary…

## 52. Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec
- 作者：Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk, Yiren Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.12957) · [PDF](https://arxiv.org/pdf/2612.12957) · [HF](https://huggingface.co/papers/2612.12957)

Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Typically, human experts propose a single quantization method and attempt to demonstrate its superiority across all model-hardware combinations, overlooking opportunities for deployment-specific optimization. To this end, we introduce QScientist, the first fully…

## 53. LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation

- 分数：17.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Bo Zhan, Junhao Tan, Rouru Ruan, Heshuai Li, Dongxu Zhou, Liang Zhang, Zhijun Yang, Wenhai Hu, Weihao Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.07734) · [PDF](https://arxiv.org/pdf/2612.07734) · [HF](https://huggingface.co/papers/2612.07734)

Generalist vision-language-action (VLA) models scale to billions of parameters to support open-ended language grounding and cross-task transfer. In industrial workcells, however, an upstream scheduler already specifies the task, so this grounding is redundant and the controller only needs to map visual and proprioceptive observations to actions. We present LiteVA, a 9.54M-parameter task-conditioned vision-action…

## 54. Bind-and-Reconstruct Post-Training for VLA In-Context Learning

- 分数：17.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Taewook Kang, Minjae Lee, Minjae Lee, Jonghyun Choi
- 链接：[arXiv](https://arxiv.org/abs/2612.14355) · [PDF](https://arxiv.org/pdf/2612.14355) · [HF](https://huggingface.co/papers/2612.14355)

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks. However, fine-tuning for each newly encountered task incurs cumulative computational costs and task execution delays. Recent approaches thus enable In-Context Learning (ICL) in VLA policies through post-training, since pretrained VLA policies do not readily support ICL. Yet these approaches do not fully utilize demonstration information given…

## 55. HarnessTax: How Much Does the Harness Matter for Coding Agents?

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia
- 链接：[arXiv](https://arxiv.org/abs/2612.05657) · [PDF](https://arxiv.org/pdf/2612.05657) · [HF](https://huggingface.co/papers/2612.05657)

Every coding agent runs a model inside a harness, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect cost and success rate, and examine where the harness adds cost and when it changes what a model can solve. We evaluate eight models in three production…

## 56. LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, language model, large language, spec, retrieval
- 作者：Seungyoon Lee, Seongtae Hong, Sungbin Han, Jungseob Lee, Chanjun Park, Heuiseok Lim
- 链接：[arXiv](https://arxiv.org/abs/2612.03679) · [PDF](https://arxiv.org/pdf/2612.03679) · [HF](https://huggingface.co/papers/2612.03679)

Effective context compression for Retrieval-Augmented Generation (RAG) requires a careful balance among three competing objectives: preserving evidence for accurate answer generation, achieving substantial context reduction, and minimizing latency introduced by the compression process. However, existing approaches struggle to harmonize these aspects, relying either on heuristic supervision or on large language…

## 57. Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, reasoning, benchmark, language model, large language
- 作者：Zeyu Zhang, Dingyi Rong, Zijian Chen, Zicheng Zhang, Xiongkuo Min, Guangtao Zhai
- 链接：[arXiv](https://arxiv.org/abs/2609.27461) · [PDF](https://arxiv.org/pdf/2609.27461) · [HF](https://huggingface.co/papers/2609.27461)

Most existing visual CAPTCHAs remain spatially solvable: the required information is exposed by static appearance, local structure, and interface state. This assumption is weakened by advances in multimodal large language models (MLLMs) and Graphical User Interface (GUI) agents, which exhibit strong visual perception, reasoning, and browser interaction capabilities. We propose Motion Vision CAPTCHA (MVCAP), a…

## 58. How Predictable Is Expert Routing in MoE Models?

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory, language model, coding, spec
- 作者：Daize Dong, Ximeng Sun, Shwai He, Huanwei Di, Ang Li, Hongyi Wang, Jiang Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.13265) · [PDF](https://arxiv.org/pdf/2612.13265) · [HF](https://huggingface.co/papers/2612.13265)

Mixture-of-Experts (MoE) models have pushed the frontier of open language models by scaling parameters without scaling per-token compute. Many parts of an MoE system need to know which experts a token will use before the router selects them, from loading experts held in slower memory to balancing expert load and speculating on future tokens. This raises a basic question: how much of a model's future computation is…

## 59. A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reinforcement learning, language model, large language, spec
- 作者：Adrian Mircea Nenu, Satya Prakash Dash, Victor M. Yeom-Song, Yingxiao Huo, Beining Zhang, Yihe Zhou, Hossein Abdi, Brendan Bennett, Samuel Kaski, Mingfei Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.11873) · [PDF](https://arxiv.org/pdf/2612.11873) · [HF](https://huggingface.co/papers/2612.11873)

Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stability, and sample efficiency. Expectation-Maximization (EM) brings a probabilistic perspective on policy optimization, viewing it as maximum-likelihood estimation in a latent-variable model, spanning continuous control and robotics, offline RL, preference-based alignment…

## 60. UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, retrieval
- 作者：Md Mubtasim Ahasan, Pranjal Kumar Nandi, Aman Chadha, Amin Ahsan Ali, Md Mofijul Islam, A K M Mahbubur Rahman
- 链接：[arXiv](https://arxiv.org/abs/2612.12298) · [PDF](https://arxiv.org/pdf/2612.12298) · [HF](https://huggingface.co/papers/2612.12298)

Embodied agents use gestures while speaking and listening, and thus require online motion generation conditioned only on the observed speech. However, existing methods often leak future information through their speech encoding and motion decoding. A bidirectional encoder, such as HuBERT, run over the whole window, gives every frame access to later speech despite a causal mask, and a symmetric motion decoder makes…

## 61. PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction

- 分数：15.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.11717) · [PDF](https://arxiv.org/pdf/2612.11717) · [HF](https://huggingface.co/papers/2612.11717)

On-the-fly dynamic reconstruction is crucial for real-time spatial computing and immersive applications, requiring 4D representations that render stably from free viewpoints. Existing feed-forward methods rapidly reconstruct scenes by predicting Gaussian representations aligned with individual input observations, such as views or timesteps. This observation-wise discrete prediction prevents them from directly…

## 62. MaskWM: Object-Centric World Modeling via Mask-Derived Geometry

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Kyungrae Kang, Hyunuk Shin, Dongwon Kim, Suha Kwak
- 链接：[arXiv](https://arxiv.org/abs/2612.07627) · [PDF](https://arxiv.org/pdf/2612.07627) · [HF](https://huggingface.co/papers/2612.07627)

A key question in visual world modeling is how to represent objects to predict their motion and interactions. Many object-centric world models encode geometry implicitly in learned slots or estimate explicit geometric attributes with learned encoders. We introduce MaskWM, an object-centric world model that constructs one state for each tracked object from the masks of a frozen segmentation model. Each state combines…

## 63. MiniMax-H3 on Ascend NPUs: Comprehensive Optimization for Efficient Deployment

- 分数：15.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Yunfeng Wu, Liwei Xu, Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.09934) · [PDF](https://arxiv.org/pdf/2612.09934) · [HF](https://huggingface.co/papers/2612.09934)

We propose Ascend-H3, a full-stack acceleration framework for MiniMax-H3 on NPU, involving sparse kernel designs, generation pipelines, parallelism strategies, etc. First, Video Sparse Attention (VSA) accelerates attention on GPU through dynamic block selection, but its GPU-oriented tiling yields scattered KV accesses and fragmented tiles on Ascend NPUs, limiting Cube utilization. To address these drawbacks, we…

## 64. MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, spec
- 作者：Weiqi Xu, Weiwei Chen, Xunhao Lai, Linxuan Li, Jize Guo, Simin Xiong, Yusen Zhang, Jiaqi Zhuang, Jie Zhang, Shengwen Liang, Junbin Ruan, Yanxi Wu, Xiaolong Li, Vito Zhang, Haichao Zhu, Xinjie Zhang, Mengge Liu, Xingyu Huang, Junjie Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.09588) · [PDF](https://arxiv.org/pdf/2612.09588) · [HF](https://huggingface.co/papers/2612.09588)

Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long…

## 65. A Simple World Action Model

- 分数：14.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：-
- 作者：Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, Chenzhi Liu, Zanyi Wang, Xi Chen, Xiaojuan Qi, Yukang Chen, Zhe Lin, Manmohan Chandraker
- 链接：[arXiv](https://arxiv.org/abs/2612.07966) · [PDF](https://arxiv.org/pdf/2612.07966) · [HF](https://huggingface.co/papers/2612.07966)

World action models (WAMs) use visual world modeling to guide action prediction from current observations. In the setting of next-action-chunk prediction on tasks seen during training, existing WAMs often use downstream visual fine-tuning, future imagination, and iterative action denoising to turn pretrained vision models into robot policies. But are these mechanisms necessary? We show that good pretrained visual…

## 66. JanusWorld: Your World Generator is Also a World Memorizer

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：memory, coding
- 作者：Zhengxuan Wei, Hanzhuo Huang, Xinghui Li, Xu Guo, Xunzhi Xiang, Shengbin Guo, Shaofeng Zhang, Qi Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.13205) · [PDF](https://arxiv.org/pdf/2612.13205) · [HF](https://huggingface.co/papers/2612.13205)

Video world models must preserve scene content throughout camera exploration and revisits. Existing methods retain selected historical frames or compress history with a separate encoder. Frame selection relies on predefined rules that may omit information needed for subsequent generation, while separate encoders require aligning their outputs with the generator's feature space. In contrast to these approaches, our…

## 67. MoI-Bench: A Benchmark for Image Generation and Editing on Mobile Devices

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec
- 作者：Kailai Feng, Haoxiang Rao, Yuxiang Wei, Bo Chen, Junsong Li, Yang Pan, Chengkun Cai, Jagmohan Chauhan
- 链接：[arXiv](https://arxiv.org/abs/2610.37599) · [PDF](https://arxiv.org/pdf/2610.37599) · [HF](https://huggingface.co/papers/2610.37599)

Developing on-device image models requires considering practical user needs, task types and device resource constraints. However, existing benchmarks provide limited guidance on identifying capability gaps between on-device models and server-side models. We introduce MoI-Bench, a benchmark grounded in mobile user needs, comprising 64 subtasks and 1150 samples. It defines 16 operations, such as removal and…

## 68. FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, language model, large language
- 作者：Omar Alama, Rajesh Padgilwar, Anthony Tan, Omid Alizadeh, Sebastian Scherer, Luca Carlone
- 链接：[arXiv](https://arxiv.org/abs/2612.14271) · [PDF](https://arxiv.org/pdf/2612.14271) · [HF](https://huggingface.co/papers/2612.14271)

Grounding natural language in 3D space is a key enabler for embodied intelligence, augmented reality, and other computer vision applications. Yet 3D grounding methods mostly focus on objects, and fail to ground free space and surfaces (e.g., "the space behind the sofa"), which are crucial for search, cleaning, and object placement tasks. The few methods for free-space grounding predict points in a single image, thus…

## 69. Improving Hybrid Attention for Efficient Autoregressive Video Generation

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Liuzhou Zhang, Disen Lan, Harold Haodong Chen, Yuanlei Wang, Jingwen Wu, Kexu Cheng, Zhenhao Zhang, Haoqin Hong, Xinye Li, Harry Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.13428) · [PDF](https://arxiv.org/pdf/2612.13428) · [HF](https://huggingface.co/papers/2612.13428)

Hybrid attention bounds the growing key-value cache in autoregressive video generation, yet adapting pretrained models without training from scratch hinges on two challenges: (i) aligning compact memory updates with chunk-wise generation, and (ii) selecting which layers to replace without compounding errors across depth. We propose Video Hybrid Attention (VHA), which pairs an overlapping local softmax window with…

## 70. Interactive Monitoring: Can Questioning Mitigate Misbehavior?

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Zhengyang Shan, Heming Liu, Michael Lee, Max Fenkell, Udari Madhushani Sehwag
- 链接：[arXiv](https://arxiv.org/abs/2611.40052) · [PDF](https://arxiv.org/pdf/2611.40052) · [HF](https://huggingface.co/papers/2611.40052)

AI monitoring is typically treated as either a control problem, where concerning behavior triggers intervention, or a diagnostic problem of detecting suspicious behavior. Passive monitoring may detect harm only after it occurs, while hard intervention can disrupt legitimate work. We propose interactive monitoring, where a monitor questions an agent during execution without taking control. Once a monitor communicates…

## 71. Learning at and Beyond the Competence Boundary for On-Policy Post-Training

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yilei Zhao, Wentao Zhang, Xuan Wang, Lei Xiao, Wei Yang Bryan Lim
- 链接：[arXiv](https://arxiv.org/abs/2612.06757) · [PDF](https://arxiv.org/pdf/2612.06757) · [HF](https://huggingface.co/papers/2612.06757)

On-policy post-training adapts learning to a model's current behavior, while adaptive curriculum learning adjusts task selection to its evolving competence. Yet adapting responses and selecting from existing tasks still leaves a critical gap: persistent failures reveal capability deficits but do not by themselves create the new practice needed to overcome them. To address this gap, we propose CASE, a…

## 72. MiniMax Code: Harness Engineering for Agent Efficiency

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：MiniMax Code, Bowen Mao, Canyu Cai, Chenhao Zhang, Chunfu Zhou, Dian Li, Dongyang Lian, Fanjing Luo, Guang Zheng, Hanyu Wang, Haotian Long, Hezijian Xiao, Honglin Wang, Hongyan Li, Jiachen Yu, Jiahao Zheng, Jue Dong, Junjie Yan, Kewei Li, Li Xiong, Lirui Wang, Minlong Zhou, Peng Yu, Qihua Han, Qiyue Sun, Shijie Xie, Shuangyuan Wang, Sijie Tong, Tao He, Wenhui Gu, Xiaojie Wu, Xiaoyu Que, Xihao Song, Yan Zhang, Yixuan Diao, Yonghong Duan, Yuan He, Yuan Li, Yuping Guo, Yuting Tao, Zhen Wang, Zhixuan Li, Zijie Han
- 链接：[arXiv](https://arxiv.org/abs/2612.13801) · [PDF](https://arxiv.org/pdf/2612.13801) · [HF](https://huggingface.co/papers/2612.13801)

Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency -- accepted work per unit…

## 73. First-to-Repeat Sampling (F2R): Adaptive Majority Voting at a Fraction of the Cost

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Bar Alon, Din Alon, Lior Wolf
- 链接：[arXiv](https://arxiv.org/abs/2612.08857) · [PDF](https://arxiv.org/pdf/2612.08857) · [HF](https://huggingface.co/papers/2612.08857)

Majority voting, or self-consistency, samples N rollouts per question and returns the most frequent answer. The budget N is fixed in advance and paid in full on every question, including the many questions where the model returns the same answer again and again. We study first-to-repeat sampling (F2R): draw rollouts one at a time and stop the moment some answer appears twice, then return that answer. F2R needs no…

## 74. Code2LiveDeck: Agentic Generation of Dynamic Presentations

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Ruize Ma, Haosheng Zuo, Mingyu Pei, Yilei Jiang, Zheng Ma, Jiatong He, Hao Zheng, Zongpu Zhang, Bo Wang, Yi Feng, Chuanyi Li, Vincent Ng, Xin Wang, Wenxiu Sun, Xiangyu Yue, Zhen Wu, Jianbing Zhang, Xinyu Dai, Lewei Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.11425) · [PDF](https://arxiv.org/pdf/2612.11425) · [HF](https://huggingface.co/papers/2612.11425)

Existing presentation generation systems focus on static slide appearance, overlooking the animations and interactions of live presentations. While recent code-to-video agents use executable programs to create dynamic visuals, they produce non-interactive videos rather than decks that speakers and audiences can control live. We introduce Code2LiveDeck for live HTML presentation generation, transforming natural…

## 75. AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Hongxing Fan, Zhe Huang, Xiaofan Wang, Chaoyan Hu, Lu Sheng
- 链接：[arXiv](https://arxiv.org/abs/2612.10420) · [PDF](https://arxiv.org/pdf/2612.10420) · [HF](https://huggingface.co/papers/2612.10420)

Amodal 3D completion aims to recover the complete 3D geometry of a partially occluded object from a single image. For parts in an assembly, visual plausibility alone is insufficient: when the hidden region contains the mating interface, even small geometric errors can prevent two parts from fitting together. We formulate amodal 3D completion for assembly, where the completed part must both match the visible evidence…

## 76. Be Precise: Enriching Pretrained Generators with Structured Attribute Control

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Hao Phung, Fengbei Liu, Ilan Richter, Deborah Estrin, Mert R. Sabuncu, Hadar Averbuch-Elor
- 链接：[arXiv](https://arxiv.org/abs/2612.08204) · [PDF](https://arxiv.org/pdf/2612.08204) · [HF](https://huggingface.co/papers/2612.08204)

Modern generative models increasingly emphasize open-ended control through natural language. Yet, many real-world applications demand a different capability: the ability to precisely generate content according to a well-defined set of domain-specific attributes. Achieving such control requires learning how numerical measurements and categorical labels manifest visually, as well as how their interdependencies shape…

## 77. Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Song Jin, Jinmin Li, Chenglei Shen, Sai Wang, Haozhe Chi, Guangting Wang, Fengyun Rao, Yong Liu, Rui Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.11792) · [PDF](https://arxiv.org/pdf/2612.11792) · [HF](https://huggingface.co/papers/2612.11792)

Visually grounded reasoning writes the coordinates of the image regions it refers to into the reasoning chain, with the expectation that reasoning tied to explicit regions is more accurate. Existing evidence for this expectation is confounded: most methods fine-tune instruct models, build their traces by distilling from a stronger teacher or synthesizing from annotations, and evaluate on a few categories without a…

## 78. Learning Variable Length Visual Tokens for Efficient Vision Language Models

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Yusen Peng, Valentin Hofmann, Yuki M Asano, Sachin Kumar
- 链接：[arXiv](https://arxiv.org/abs/2612.06803) · [PDF](https://arxiv.org/pdf/2612.06803) · [HF](https://huggingface.co/papers/2612.06803)

Image tokens account for much of the compute cost of vision language models (VLMs), particularly at high resolution. Prior research has sought to reduce this cost by pruning tokens deemed redundant or uninformative, primarily through training-free approaches focusing on general visual understanding tasks. In this work, we show that these approaches incur substantial accuracy losses on text-rich images, where they…

## 79. Effective Lead Time and Decomposition Leakage in Data-Driven Forecasts of Solar Activity Indices

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Tardelli Ronan Coelho Stekel
- 链接：[arXiv](https://arxiv.org/abs/2612.13495) · [PDF](https://arxiv.org/pdf/2612.13495) · [HF](https://huggingface.co/papers/2612.13495)

Data-driven forecasts of solar activity indices are often scored on centred-smoothed targets, and many use a signal decomposition. Using a rolling origin over 13 solar cycles and a protocol written before the final runs, we show how both choices change the reported error. First, a nominal horizon h on the 13-month smoothed sunspot number is an effective lead time of h-6 months, and of h-40 days on the centred 81-day…

## 80. RobotDLSS: Sim-to-Real Rendering from Reference Images

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox
- 链接：[arXiv](https://arxiv.org/abs/2612.14021) · [PDF](https://arxiv.org/pdf/2612.14021) · [HF](https://huggingface.co/papers/2612.14021)

Simulation is fundamental to scaling robot learning, yet images rendered in simulation differ significantly from real images. This visual sim-to-real gap limits the use of simulated data. No standardized sim-to-real rendering technique yet exists for robotics. Existing methods generalize poorly beyond specific scenarios, have weak geometric consistency, and lack flexibility across robotics applications. We present…

## 81. Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Dionysis Christopoulos, Bill Psomas, Sotirios Spanos, Valerio Marsocci, Valsamis Ntouskos, Giorgos Tolias, Konstantinos Karantzalos
- 链接：[arXiv](https://arxiv.org/abs/2612.13564) · [PDF](https://arxiv.org/pdf/2612.13564) · [HF](https://huggingface.co/papers/2612.13564)

Earth observation archives hold decades of imagery, yet finding where and when a described change occurred remains an open problem. We formulate open-vocabulary change localization: given a change query in natural language, find where it happened in an archive of image sequences, when, and both. We contribute two datasets annotated from scratch: FCEarth, 1,529 satellite sequences from around the world, and FCPrague,…

## 82. Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Jia-Kai Dong, Zhao Xu, Tong Xie, Neiv Gupta, Cho-Jui Hsieh, Hung-yi Lee
- 链接：[arXiv](https://arxiv.org/abs/2612.10316) · [PDF](https://arxiv.org/pdf/2612.10316) · [HF](https://huggingface.co/papers/2612.10316)

Optimization-based acoustic jailbreaks can achieve high attack success against undefended large audio-language models (LALMs), but their effectiveness under test-time defenses remains unclear. We evaluate this transfer by optimizing each adversarial input only against the undefended model, freezing it, and evaluating it without adaptation across four defenses and three LALMs. Under this protocol, we find that…

## 83. GroundTeX: From Tagged PDF Compilation to Faithful Training Data for Document Parsing

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Pius Horn, Janis Keuper
- 链接：[arXiv](https://arxiv.org/abs/2612.07483) · [PDF](https://arxiv.org/pdf/2612.07483) · [HF](https://huggingface.co/papers/2612.07483)

Many document parsing models are trained on vast amounts of arXiv papers, yet they still tend to drop content, scramble the reading order, and garble formulas and tables when parsing scientific documents. We show that many of these errors are already present in the annotations that prior pipelines derive from the LaTeX sources, and that models fine-tuned on these annotations reproduce them. We therefore propose a…

## 84. Reading and Writing: Testing Natural Language as a Causal Channel for Refusal

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, coding
- 作者：Ruqiya Bin Safi
- 链接：[arXiv](https://arxiv.org/abs/2612.08720) · [PDF](https://arxiv.org/pdf/2612.08720) · [HF](https://huggingface.co/papers/2612.08720)

Natural Language Autoencoders (NLAs) translate internal activations into fluent English, yet prior audits show that fluency does not guarantee faithfulness. We evaluate an inherited write-back channel as a causal check by encoding contrasting English descriptions through the NLA reconstructor, injecting their difference, and testing refusal against matched controls. On Qwen2.5-7B-Instruct, two human-authored…

## 85. Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, planning
- 作者：Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin, Minghui Wang, Yubo Dong, Kaixuan Wang, Xingyu Zhou, Mingming Yu, Lingzhu Xiang, Ling Chen, Yajuan Zhu, Yueyu Long, Yuchen Si, Zisheng Lu, He Zhang, Zhengyou Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.13810) · [PDF](https://arxiv.org/pdf/2612.13810) · [HF](https://huggingface.co/papers/2612.13810)

Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a…

## 86. Conformal Uncertainty Calibration for 3D Gaussian Splatting

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers
- 链接：[arXiv](https://arxiv.org/abs/2612.15426) · [PDF](https://arxiv.org/pdf/2612.15426) · [HF](https://huggingface.co/papers/2612.15426)

3D reconstruction from images is a fundamentally ambiguous task. Ground-truth 3D representations are rarely available, and reconstructions are vulnerable to errors and uncertainties arising from multiple sources, including sparse views, occlusions, and optimization effects. Existing uncertainty methods provide a variety of scores, but are often designed around particular sources of error or downstream applications.…

## 87. Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3

- 分数：11.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zhonghao Dai, Yunfeng Wu, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.13358) · [PDF](https://arxiv.org/pdf/2612.13358) · [HF](https://huggingface.co/papers/2612.13358)

Modern video generators built on multimodal diffusion transformers (MMDiTs), such as H3, rely on multimodal attention to flexibly handle text-to-video, image-to-video, and video-to-video generation within a single model. In video editing, however, such full bidirectional attention poses two challenges: target video frames depend on future video frames, preventing streaming, and attention cost grows quadratically…

## 88. StreamTAP3D: Streaming 3D Point Tracking with Hybrid Memory

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Zhuoyuan Li, Jiahao Lu, Andrea Emir Sevincel, Yanzhe Liang, Chengfeng Zhao, Haiping Wang, Yu Lu, Zijiao Zeng, Yuan Liu, Bing Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.41415) · [PDF](https://arxiv.org/pdf/2611.41415) · [HF](https://huggingface.co/papers/2611.41415)

Perceiving 3D motion in live video calls for point tracking that responds to each frame as it arrives, without waiting for future observations. Many existing methods rely on offline full-video processing or multi-frame sliding windows, incurring lookahead latency or memory costs that grow with video length. We present StreamTAP3D, a streaming framework that tracks 3D query points from monocular RGB video strictly…

## 89. Objects Have Consequences: Effect-Aware Image Layered Decomposition for Object Removal and Insertion

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Shivam Singh, Srujana Gattupalli, Samarth Gupta, Yezhou Yang, Vidya Narayanan
- 链接：[arXiv](https://arxiv.org/abs/2612.05042) · [PDF](https://arxiv.org/pdf/2612.05042) · [HF](https://huggingface.co/papers/2612.05042)

Modern creative workflows are inherently layered: editors expect to isolate, replace, insert, or remove a single object while leaving the rest of the scene untouched. Yet generative models treat every edit as a flat, single-layer regeneration, and prior mask-conditioned removal or inpainting models recover only an object's directly visible pixels: they strand cast shadows and reflections in the background, and still…

## 90. DoZero: Tiny Portuguese Embedding Models Trained from Scratch

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Tardelli Ronan Coelho Stekel
- 链接：[arXiv](https://arxiv.org/abs/2612.13444) · [PDF](https://arxiv.org/pdf/2612.13444) · [HF](https://huggingface.co/papers/2612.13444)

We present DoZero, a family of Brazilian-Portuguese text-embedding models with 1.5M, 7.5M and 37.5M parameters, trained from random initialization. Each model is a single mixture-of-experts encoder with two output views: a mean-pooled single vector for classification, clustering and similarity, and 128-dimensional per-token vectors scored with MaxSim (late interaction) for search. Training has two stages. The first…

## 91. A^2-R1: Aesthetics Censorship Circumvention via Reinforcement Learning

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reinforcement learning
- 作者：Wenqi Guo, Kuan-Hao Huang, Jiayi Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.14375) · [PDF](https://arxiv.org/pdf/2612.14375) · [HF](https://huggingface.co/papers/2612.14375)

Text-to-image (T2I) models tuned for mainstream beauty often block users from making raw or ``ugly'' (anti-aesthetic) images, a form of aesthetic censorship. Existing fixes need negative prompts or model edits, which many APIs and distilled models do not support. We build ACC-Bench (17 anti-aesthetic dimensions) and A^2-R1, a prompt rewriter trained with reinforcement learning (DAPO) to turn user requests into…

## 92. Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Jie Jin, Ziyin Ma, Min Yin, Jinyu Chen, Haigang Song, Zhaoyi Zhang, Shude Yang, Yu Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.14317) · [PDF](https://arxiv.org/pdf/2612.14317) · [HF](https://huggingface.co/papers/2612.14317)

Speech generators are usually built on representations chosen for how faithfully they reconstruct audio: acoustic codec tokens or semantic speech tokens. We argue for a second criterion: how close a generator trained under a fixed budget gets to the representation's own reconstruction reference, which we call writability. We train the same 350M autoregressive talker, with the same data, architecture, steps and audio…

## 93. GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars

- 分数：10.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：-
- 作者：Shuling Zhao, Andrew Hung, Boyao Zhou, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2611.38753) · [PDF](https://arxiv.org/pdf/2611.38753) · [HF](https://huggingface.co/papers/2611.38753)

One-shot animatable head avatar reconstruction aims to reconstruct a 3D head from a single image and animate it under novel motions. Although recent feed-forward methods have advanced the field with large regression-based transformers, it remains challenging to efficiently model detailed, expression-dependent appearance from a single input image. Consequently, they often produce avatars with stiff expressions and…

## 94. Scene-Graph Steering for Video Diffusion Models

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Leonardo Stoppani, Donald Shenaj, Davide Bacciu
- 链接：[arXiv](https://arxiv.org/abs/2611.37241) · [PDF](https://arxiv.org/pdf/2611.37241) · [HF](https://huggingface.co/papers/2611.37241)

Text-to-video diffusion models can generate remarkable videos, but still struggle when prompts involve multiple relations between objects, often missing or misplacing some of them. Existing approaches tackle this problem using box-based guidance to enforce the desired relations. However, this requires defining the scene layout in advance, manually or using an LLM, for every prompt. This makes the process impractical…

## 95. ReDexT: Training Diversity Improves Residual Policy Generalization for Dexterous Retargeting

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Jin-Chuan Shi, Yangjinhui Xu, Liyang Li, Muzhi Zhu, Jiadong Hong, Yue Hu, Hao Chen, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.02194) · [PDF](https://arxiv.org/pdf/2612.02194) · [HF](https://huggingface.co/papers/2612.02194)

Dexterous retargeting requires robot hands to reproduce human manipulation despite differences in hand morphology and contact geometry. Kinematic mappings provide robot commands, but preserving the demonstrated object motion often requires further optimization for each trajectory. We present ReDexT, a shared residual policy that adjusts these commands using the execution state and reference motion. Our training…

## 96. ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling

- 分数：10.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：-
- 作者：Dahye Kim, Ding Liu, Yilin Wang, Xiaohang Zhan, Eli Shechtman, Zhe Lin, Sohrab Amirghodsi, Deepti Ghadiyaram, Connelly Barnes
- 链接：[arXiv](https://arxiv.org/abs/2612.14085) · [PDF](https://arxiv.org/pdf/2612.14085) · [HF](https://huggingface.co/papers/2612.14085)

Multi-turn image editing requires each new edit to follow its instruction while preserving earlier modifications and unrelated image content. However, unintended changes can accumulate as models repeatedly edit their own outputs, leading to progressive visual drift over long editing sequences. We introduce ReCAST, which combines high-fidelity multi-turn editing trajectories with sequential resampling to address this…

## 97. One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Luca Di Giammarino, Emanuele Giacomini
- 链接：[arXiv](https://arxiv.org/abs/2612.12068) · [PDF](https://arxiv.org/pdf/2612.12068) · [HF](https://huggingface.co/papers/2612.12068)

Visual-inertial odometry requires the camera intrinsics and the extrinsics to an inertial measurement unit (IMU), which are often unknown or outdated. Learned odometry usually assumes a calibrated pinhole camera, and classical systems need initial values for both. We present One-VIO, a learned visual-inertial odometry that starts without intrinsics or extrinsics and estimates them online, for any lens. It tracks the…

## 98. ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Xingjian Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.14415) · [PDF](https://arxiv.org/pdf/2612.14415) · [HF](https://huggingface.co/papers/2612.14415)

KV-cache eviction and prompt compression decide what a long-context model keeps by scoring tokens, chunks, or heads one at a time. Multi-hop questions break that assumption: the answer needs every link of an evidence chain. On MuSiQue, SnapKV keeps 90.5% of gold-evidence tokens across its caches yet answers at 14.3 F1: no cache holds a complete chain. ProofKV reads a document once into a reusable evidence index,…

## 99. Rethinking Capacity in Lightweight 3D Medical Image Segmentation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec, retrieval
- 作者：Xinyu Tong, Meihua Zhou, Haitao Li, Zaiyan Zhang, Tianlong Zheng, Xingyue Zhao, Wenke Huang, Li Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.14732) · [PDF](https://arxiv.org/pdf/2612.14732) · [HF](https://huggingface.co/papers/2612.14732)

Lightweight 3D medical image segmentation has largely advanced through architectural compression. We explore a complementary dimension of capacity: where reusable structural knowledge is maintained and how it is utilized. We propose MemoryPSI, a Memory-guided Prior-State Integration framework that rethinks capacity through parameter--knowledge decoupling. A compact network extracts patient-specific evidence, while a…

## 100. From Software Engineer to Vibe Coder: How LLMs are Redefining Computer Programming

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, coding, spec
- 作者：Tailia Malloy, Tegawendé F. Bissyandé
- 链接：[arXiv](https://arxiv.org/abs/2612.14747) · [PDF](https://arxiv.org/pdf/2612.14747) · [HF](https://huggingface.co/papers/2612.14747)

This perspective article reframes computer programming in response to multi-modal large language model (MLLM) coding agents. Past definitions of the programmer emphasized analytical reasoning, pattern recognition, and logical understanding, and these definitions shaped how software engineers are educated and how teams organize their work. Earlier shifts in software engineering, such as the move from machine code to…

## 101. Locating and Editing Factual Associations in Graph Transformers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Bingqing Liu, Wei Liu, Yuhua Li
- 链接：[arXiv](https://arxiv.org/abs/2612.14774) · [PDF](https://arxiv.org/pdf/2612.14774) · [HF](https://huggingface.co/papers/2612.14774)

Graph Transformers have achieved state-of-the-art performance in complex graph learning, yet the factual knowledge encoded within their parameters remains static post-training. Updating this knowledge to correct errors or incorporate new data is essential, but conventional solution--full retraining and naive fine-tuning--are either computationally prohibitive or prone to severe catastrophic forgetting. Although…

## 102. The Shelf Life of LLM Findings

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model, large language, spec
- 作者：Owen Queen, James Zou
- 链接：[arXiv](https://arxiv.org/abs/2612.14811) · [PDF](https://arxiv.org/pdf/2612.14811) · [HF](https://huggingface.co/papers/2612.14811)

Published findings about large language models (LLMs) shape research, deployment decisions, and public perception about LLM capabilities. Empirical LLM research has often focused on characterizing specific failure modes to track capabilities, risks, and biases, but these studies rarely follow up on such claims as new model generations are released. In this work, we present a longitudinal re-evaluation of 50 findings…

## 103. Exposing the Provenance-as-Falsity Shortcut in Fake News Video Detection via Claim-Preserving T2V Regeneration

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec, planning
- 作者：Yifeng Luo, Dacheng Wen, Yingnan Cong, Liang Lan, Yupeng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.14816) · [PDF](https://arxiv.org/pdf/2612.14816) · [HF](https://huggingface.co/papers/2612.14816)

Reliable benchmarks are essential for developing and evaluating fake news video detection (FNVD) methods, especially as short-video platforms become major news channels and generative AI is increasingly used in both misinformation and legitimate journalism. However, existing FNVD benchmarks include AI-generated videos only as fake-news examples. Methods trained on these benchmarks may therefore learn a…

## 104. Pylon: Exploiting Video Codec Structure for Efficient Agentic Video Analytics

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, language model, coding, retrieval
- 作者：Wenyan Chen, Yulin Zou, Francisco Romero, Dmitrii Ustiugov
- 链接：[arXiv](https://arxiv.org/abs/2612.14823) · [PDF](https://arxiv.org/pdf/2612.14823) · [HF](https://huggingface.co/papers/2612.14823)

Agentic video analytics systems answer queries over long videos via iterative evidence retrieval and vision-language model (VLM) inference. Serving concurrent queries over shared video corpora incurs substantial compute and GPU memory costs for visual encoding and LLM prefilling. Yet our characterization reveals that much of this work is redundant: even distinct queries frequently converge on overlapping video…

## 105. Linguistic Competence as Knowledge of Paradigms: Pattern-Structured Evaluation of LLMs

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec
- 作者：Chunyang Jiang, Paola Merlo
- 链接：[arXiv](https://arxiv.org/abs/2612.14835) · [PDF](https://arxiv.org/pdf/2612.14835) · [HF](https://huggingface.co/papers/2612.14835)

Evaluation of linguistic competence in large language models often relies on binary acceptability judgments over minimal pairs, a single-bit piece of information that compresses behaviour and hides structure. We extend intrinsic evaluation with paradigm-based, pattern-structured tasks. Across 67 phenomena, pattern-based tasks separate models in 88% of cases, where minimal-pair accuracy saturates. An analysis of the…

## 106. Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec, retrieval
- 作者：Bo Yang, Konosuke Temmei, Shinji Takamune, Rui Sugeta, Miho Hashimoto, Akinori Kuriyama, Kengou Higashi, Toshiharu Sassa, Hideyuki Tanaka, Sumihiro Shirai, Hidehisa Soejima, Koichi Nakao, Shuhei Noyori, Junko Watanabe, Mieko Shimizu, Keiichirou Okamoto, Masahiro Kubo
- 链接：[arXiv](https://arxiv.org/abs/2612.14857) · [PDF](https://arxiv.org/pdf/2612.14857) · [HF](https://huggingface.co/papers/2612.14857)

It is inefficient and expensive to have clinicians manually pull information from electronic medical records (EMRs) and decide the inputs for systems like surgical risk calculators, such as extracting relevant information from multiple EMR notes for deciding whether to input "yes" or "no" for "hypertension history" or "smoking history". Recent advances in large language models (LLMs) enable context aware extraction…

## 107. From Trajectories to Skills: Temporal Skill Reuse for Efficient Exploration in Cooperative MARL

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, spec
- 作者：Kangze He, Yuanjun Li, Zhihao Chen, Mingchao Zhang, Kun Hu, Dapeng Li, Lingming Zeng, Bin Zhang, Zhiwei Xu, Zhumin Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.14873) · [PDF](https://arxiv.org/pdf/2612.14873) · [HF](https://huggingface.co/papers/2612.14873)

Effective coordination in cooperative multi-agent reinforcement learning (MARL) often depends on temporally extended behaviors, yet conventional exploration operates at single-step joint actions and fails to explicitly reuse valuable multi-step sequences. In this paper, we propose Temporal Skill Reuse (TSR), a training-time framework that dynamically extracts high-value joint-action fragments from online…

## 108. Alfa 1: Efficient Pretraining of a Small Bilingual Spanish/English Model

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：context window, reasoning, evaluation, benchmark, language model
- 作者：Álvar-Ginés Legaz-Aparicio
- 链接：[arXiv](https://arxiv.org/abs/2612.14880) · [PDF](https://arxiv.org/pdf/2612.14880) · [HF](https://huggingface.co/papers/2612.14880)

We present Alfa 1, a ~520M-parameter language model trained from scratch (own tokenizer, corpus and recipe, no pre-existing weights) with Spanish as the main language of the corpus and a Llama/Qwen-style architecture (RoPE, RMSNorm, SwiGLU, GQA). To the best of our knowledge, it is the first general-purpose model below one billion parameters, with a modern architecture and an Instruct variant, trained from scratch…

## 109. Target-Conditioned Spatial Audio Reasoning in Multi-Event Scenes

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Yongqiang Chen, Peiwei Chang, Yuelan Cheng, Yaru Chen, Liting Gao, Junqi Zhao, Wei Xie, Xiatian Zhu, Wenwu Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.14905) · [PDF](https://arxiv.org/pdf/2612.14905) · [HF](https://huggingface.co/papers/2612.14905)

Large audio-language models (LALMs) have advanced rapidly in semantic audio understanding, but still struggle to reason about the spatial properties of queried sound events under interference, especially in multi-event binaural mixtures. Acoustic scenes often contain a variable number of interfering events, making full-scene decomposition difficult. We therefore study target-conditioned spatial audio reasoning,…

## 110. UNTRACE: Visual Analytics of Uncertainty Dynamics in LLM Reasoning Traces

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Bahar İlgen
- 链接：[arXiv](https://arxiv.org/abs/2612.14917) · [PDF](https://arxiv.org/pdf/2612.14917) · [HF](https://huggingface.co/papers/2612.14917)

Large language models (LLMs) increasingly support decision-making in domains where transparency and reliability are critical. Existing approaches primarily characterise uncertainty at the output level or within individual traces, offering limited insight into how uncertainty evolves within and across multiple reasoning chains. This paper presents UNTRACE, a visual analytics framework for investigating uncertainty…

## 111. Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, retrieval
- 作者：Lulwah Al-Harigy, Hana Al-Nuaim
- 链接：[arXiv](https://arxiv.org/abs/2612.14920) · [PDF](https://arxiv.org/pdf/2612.14920) · [HF](https://huggingface.co/papers/2612.14920)

Many organizations lack affordable legal expertise to review employment contracts for compliance, and manual review is slow and error-prone. To our knowledge, no prior work has addressed automated compliance checking of Arabic employment contracts under the Saudi Labor Law, and no dataset exists for this purpose. We introduce AraEmpCont, the first publicly released LLM-generated (GPT-4.1) dataset for clause-level…

## 112. EchoPed-Agent: A Traceable Multi-Agent Framework for Pediatric Echocardiography Diagnosis

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, language model, large language, spec
- 作者：Bo Xu, Quanhao Zhu, Rui Lin, Boling Zhu, Jiuyan Sun, Xinyu Wang, Hongfei Lin, Feng Xia
- 链接：[arXiv](https://arxiv.org/abs/2612.14933) · [PDF](https://arxiv.org/pdf/2612.14933) · [HF](https://huggingface.co/papers/2612.14933)

Pediatric cardiovascular diseases drive high childhood mortality, which can be significantly mitigated through early echocardiography screening, with Left Ventricular Ejection Fraction (LVEF) as the key indicator. However, due to the vast differences in data characteristics and diagnostic pipeline between pediatric and adult echocardiography, existing mainly adult-specific methods cannot be directly transferred.…

## 113. OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reinforcement learning, benchmark, spec, retrieval
- 作者：Shuochen Liu, Na Luo, Yuhao Chen, Junda Lin, Derong Xu, Haotian Zhang, Xiangyu Zhao, Li Zeng, Tong Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.14993) · [PDF](https://arxiv.org/pdf/2612.14993) · [HF](https://huggingface.co/papers/2612.14993)

Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals. Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards. However, trajectory-level feedback suffers from severe temporal credit…

## 114. CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, benchmark, retrieval
- 作者：Yucan Guo, Saiping Guan, Miao Su, Long Bai, Zhongni Hou, Yufei Zhang, Xiaolong Jin, Jiafeng Guo, Xueqi Cheng
- 链接：[arXiv](https://arxiv.org/abs/2612.14996) · [PDF](https://arxiv.org/pdf/2612.14996) · [HF](https://huggingface.co/papers/2612.14996)

Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieval and reasoning, motivating the extension of GraphRAG to multi-turn settings. However, existing multi-turn GraphRAG methods face two limitations: evidence from earlier turns is often left implicit in…

## 115. Are Cross-View Object Geo-Localization Models Really Grounding the Target?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, spec
- 作者：Bo Lv, Qingwang Zhang, Le Wu, Guoqi Wang, Xiaohan Zhang, Yingying Zhu
- 链接：[arXiv](https://arxiv.org/abs/2612.15088) · [PDF](https://arxiv.org/pdf/2612.15088) · [HF](https://huggingface.co/papers/2612.15088)

Cross-view object geo-localization (CVOGL) aims to locate a target in a satellite reference image, as specified by a point prompt in a ground- or drone-view query image. Despite advances in localization accuracy, whether correct predictions genuinely rely on task-required target-defining information remains insufficiently investigated. We find that models can still correctly localize the original target on a…

## 116. Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language
- 作者：Yuhang Wang, Zhenxing Niu, Haichang Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.15113) · [PDF](https://arxiv.org/pdf/2612.15113) · [HF](https://huggingface.co/papers/2612.15113)

Multi-user large language model (LLM) agents exhibit a Refusal-Leak Paradox: they may explicitly refuse unauthorized requests while still leaking protected information, particularly in long-horizon multi-turn interactions. We find that agents can correctly recognize authorization policies, while leakage persists even when the correct decisions are explicitly provided during generation. We further investigate this…

## 117. Multi-level Equivalent Parallel Exam Papers Generation via Heterogeneous Graph-based Reinforcement Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, evaluation, spec
- 作者：Zhizezhang Gao, Jiaqi Liu, Kaixuan Li, Mohammed Saqr, Xia Sun, Jun Feng
- 链接：[arXiv](https://arxiv.org/abs/2612.15129) · [PDF](https://arxiv.org/pdf/2612.15129) · [HF](https://huggingface.co/papers/2612.15129)

Parallel paper generation (PPG) aims to automatically produce multiple exam papers that are distinct in content yet equivalent in assessment quality, a task increasingly important in smart education. Existing methods largely rely on metaheuristic optimization or deep knowledge tracing, but they treat students, questions, and knowledge as isolated components and overlook rich inter- and intra-layer interactions. As a…

## 118. MIRA: Multimodal Interleaved Reasoning with Adaptive Visual Tokens

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model
- 作者：Kuei-Chun Wang, Hung-Kai Chung, Chang-Hsun Wu, Yu-Yang Sheng, Chi-Pin Huang, Yu-Chiang Frank Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.15131) · [PDF](https://arxiv.org/pdf/2612.15131) · [HF](https://huggingface.co/papers/2612.15131)

Vision-Language Models (VLMs) have demonstrated remarkable semantic understanding. Yet, their reliance on discrete linguistic tokens fundamentally bottlenecks performance on vision-centric tasks that demand fine-grained perceptual understanding, such as spatial localization, depth estimation, and detailed visual recognition. Recent advances in latent reasoning attempt to mitigate this by operating in continuous…

## 119. Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, retrieval
- 作者：Yi Sun, Yu Zheng, Zhengya Wu, Kun Ding, Xinjian Ma, Wenning Hao, Yujian Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.15133) · [PDF](https://arxiv.org/pdf/2612.15133) · [HF](https://huggingface.co/papers/2612.15133)

Large language models (LLMs) encode knowledge in shared parameters and may access external resources at inference time, complicating the identification and delineation of protected objects. Knowledge access control (KAC) governs access to this knowledge and the use of model capabilities according to subject permissions and runtime context. We develop an end-to-end analytical framework spanning authorization,…

## 120. Atlas-Patent: Developing a High-Fidelity Search Agent for Patent Practice

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec, retrieval
- 作者：Inhyuk Cho, Ji Yong Cho, Sungik Choi, Jaeyeon Kihm, Geon-Hyeong Kim, Jaeyoung Kim, Jihyuk Kim, Juyeon Kim, Yu Jin Kim, Moontae Lee, Joongbo Shin, June Yong Yang, Kanghoon Yoon, Daeseong Kim, Jimin Park, Kyungjae Yoo
- 链接：[arXiv](https://arxiv.org/abs/2612.15137) · [PDF](https://arxiv.org/pdf/2612.15137) · [HF](https://huggingface.co/papers/2612.15137)

We introduce Atlas-Patent, a high-fidelity agentic search system that we developed and deployed to support complex, constraint-driven searches in patent practice. Here, fidelity goes beyond conventional retrieval precision: it refers to faithful adherence to user-specified constraints, judgments grounded in the original source text, and verifiable supporting evidence. In this report, we trace the development journey…
