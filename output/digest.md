# 每日 AI 论文

生成时间：2026-12-16 11:44 UTC  ·  共 77 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. ArcheOne-3D: Grounding Any 3D Object in the Wild

- 分数：36.0  ·  HF 赞：72  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Dingkang Liang, Sifan Tu, Yilin Zhao, Luofei Tan, Xin Zhou, Xianjin Wu, Yiran Guan, Xiang Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.19038) · [PDF](https://arxiv.org/pdf/2612.19038) · [HF](https://huggingface.co/papers/2612.19038)

Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks. However, most existing MLLMs remain fundamentally 2D-centric. These paradigms are insufficient for spatial intelligence systems that must interact with the physical world, where instructions should relate to objects in 3D. We present…

## 2. HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds

- 分数：36.0  ·  HF 赞：59  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, coding, spec
- 作者：Hao Ai, Qi Cai, Jingwen Chen, Yang Chen, Chengmin Gao, Zijian Gong, Dong Li, Yehao Li, Chang Liu, Tao Mei, Yingwei Pan, Yi Peng, Zhaofan Qiu, Zhen Shen, Leilei Shi, Liwu Xu, Jing Wang, Shipeng Wang, Yimeng Wang, Ting Yao, Kai Yu, Yiheng Zhang, Rui Zheng
- 链接：[arXiv](https://arxiv.org/abs/2612.22396) · [PDF](https://arxiv.org/pdf/2612.22396) · [HF](https://huggingface.co/papers/2612.22396)

Video-generation intelligence depends not only on visual fidelity, but on faithful physical dynamics and causal consequences. This report introduces a series of HiDream Video models, namely HiDream-O1-Video and HiDream-A1, as complementary paths toward this objective. HiDream-O1-Video develops learned event coherence through multi-level causal binding at the levels of structure, distribution, and preference: event…

## 3. Thanks for Failing: Better Test-Time Search from Wrong Attempts

- 分数：36.0  ·  HF 赞：52  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, evaluation, benchmark, coding
- 作者：Zirui Wang, Shishir G. Patil, Han Zhang, Wen Ye, Shixing Yu, Yichuan Wang, Qiuyang Mang, Tianyi Jin, Junwei Yu, Jiaxin Ge, Qi Qi, Vishrav Chaudhary, Trevor Darrell, Joseph E. Gonzalez, Ankit Ramchandani
- 链接：[arXiv](https://arxiv.org/abs/2612.21487) · [PDF](https://arxiv.org/pdf/2612.21487) · [HF](https://huggingface.co/papers/2612.21487)

Test-time scaling (TTS) methods are central to both LLM evaluation and post-training pipelines. They not only improve inference-time accuracy but also support rejection sampling and search- or verifier-guided trajectory generation for reinforcement learning. For rollout generation, TTS methods often comprise two primitives: independent sampling from a shared context, and sequential sampling conditioned on previous…

## 4. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

- 分数：34.0  ·  HF 赞：54  ·  来源：huggingface
- 兴趣命中：agent, coding, spec
- 作者：Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.22951) · [PDF](https://arxiv.org/pdf/2612.22951) · [HF](https://huggingface.co/papers/2612.22951)

We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state to preserve such changes, whereas coding agents can build and update explicit worlds but cannot practically model…

## 5. CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications

- 分数：32.5  ·  HF 赞：37  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：CAMEL-AI. org, Guohao Li, Wendong Fan, Ziyi Yang, Aznaur Aliev, Ahmed Awelkair, Canyu Chen, Hongyi Chen, Junting Chen, Linyao Chen, Zikang Chen, Ziqi Chen, Lixue Cheng, Zifeng Ding, Yiqun Duan, Peilin Feng, Hejia Geng, Hasan Abed Al Kader Hammoud, Rui Han, Hesam Sheikh Hassani, Yuan He, Bonian Hu, Xianglong Hu, Shengsong Huang, Hani Itani, Xiaotian Jin, Neil Johnson, Shiyang Lai, Wenxuan Li, Yue Li, Yihan Lin, Yuzhe Lin, Lihua Liu, Yuzhen Mao, Rishabh, Jino Rohit, Yachao Shang, Parth Sharma, Qijia Shen, Xiangyu Shi, Yunmeng Shu, Ishneet Sukhvinder Singh, Zhilong Song, Tao Sun, Tanuj Taneja, Maoquan Wang, Yifeng Wang, Keli Wen, Bowei Xia, Chengxing Xie, Yao Xie, Yuqin Xie, Yujie Xiong, Huihui Xu, Tianqi Xu, Anjie Yang, Qianshuo Ye, Ziyu Ye, Lei Zhang, Puzhen Zhang, Qizheng Zhang, Tong Zhang, Wenjun Zhang, Yuwen Ebony Zhang, Zaibin Zhang, Zecheng Zhang, Zeyu Zhang, Yue Zhao, Yunfei Zhao, Waleed Alzarooni, Chios Chen, Liheng Chen, Sixiang Chen, Sizhou Chen, Lawrence Leroy Tze Yao Chieng, Wuzhenhan Dai, Tianyu Fu, Xin Guo, Zhaoyang Han, Jonathan Hedley, Enhao Huang, Siqi Huang, Xingyue Huang, Zhiqi Huang, Xiangru Jian, Shufan Jiang, Can Jin, Xuanfa Jin, Komal Kumar, Yueming Lai, Yutao Lai, Huatao Li, Hao Liang, Kevin Qinghong Lin, Tengxuan Liu, Zhuohan Long, Samuele Marro, Wei Pang, Kanglu Pei, Siyuan Qian, Rushi Qiang, Sisi Qu, Qiushi Sun, Ziyan Wang, Zhenhao Wong, Minghao Wu, Mingyan Wu, Qingpo Wuwu, Zhiheng Xi, Xiaofei Xie, Guochen Yan, Yingxuan Yang, Yuhang Yao, Rui Ye, Zhenfei Yin, Jialin Yu, Jiongchi Yu, Sukwon Yun, Boer Zhang, Guibin Zhang, Hejia Zhang, Junming Zhang, Kevin Zhang, Liwen Zhang, Xinnan Zhang, Zhiyu Zhao, Dongzhuoran Zhou, Heng Zhou, Yang Zhou, Yuqicheng Zhu, Zeyu Zhu, Boualem Benatallah, Abdelhamid Bouchachia, Josep Carmona, Siheng Chen, Tianlong Chen, Hisham Cholakkal, Yali Du, James Evans, Yi R. Fung, Tao Gui, Xi He, Ivan Laptev, Yiming Li, Francesco Pinto, Fabio Pizzati, Chen Qian, Kui Ren, Qibing Ren, Christian Schroeder, Mike Zheng Shou, Dacheng Tao, Athanasios V. Vasilakos, Benyou Wang, Yu Wang, Zhongyu Wei, Mengyue Yang, Zhaohui Yang, Chao Zhang, Shanghang Zhang, Weinan Zhang, Wentao Zhang, Liang Zheng, M. Tamer Özsu, Bernard Ghanem, Philip Torr
- 链接：[arXiv](https://arxiv.org/abs/2612.18082) · [PDF](https://arxiv.org/pdf/2612.18082) · [HF](https://huggingface.co/papers/2612.18082)

While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of agents, which we hypothesize emerge from scaling the number of agents, environments, and evolution. Guided by this, we propose CAMEL, a multi-agent framework built on four core principles: evolvability, scalability, statefulness, and…

## 6. OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics

- 分数：32.0  ·  HF 赞：144  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Yixiong Chen, Yue Ma, Shujia Liang, Bo Liu, Yichen Feng, Xinyi Bai, Yitong Li, Xinyang Han, Yuetai Li, Cara Li, Yiyou Sun, Sunan Xiang, Weichen Zhang, Zhuofeng Li, Bartłomiej Czech, Xiaoyan Fan, Huanhai Zhou, Uday Singh, Huta Banjade, Somnath Das, Kenneth Shum, Yunlin Peng, Kangkai Liang, Jionghao Wang, Kaouther Tlili, Liangchen Yan, Chenzhuo Xue, Yixian Chen, Hodjat Mariji, Yufeng Wang, Yuan He, Xiao Huang, Ke Lin, Ru Wang, Jinduo Zhang, Morteza Ahmadi, Lakhan Bainsla, Shizai Chu, Sergei Dyda, Paul Escapil-Inchauspé, Chao Han, Kangqiao Liu, Nisha Sheoran, Khuram Walayat, Chongyuan Xu, Saiyang Zhang, Chengqi Zhang, Zehong Zhao, Min Chen, Xiao Cui, Chan Li, Xinge Liu, Zheng Miao, Shang Wang, Fu Xu, Lida Xu, Zhongyi Yang, Allen Zang, Minhan Gao, Fubin Yan, Ruxuan Dong, Jingxu Xie, Liheng Lai, Anthony Qin, Yifan Wang, Ted Rothschild, Anwesha Mishra, Rudra Bharat, Muktahal Birring, Robert S. MacKay, Radha Poovendran, Péter Kránitz, Alan Yuille
- 链接：[arXiv](https://arxiv.org/abs/2612.18501) · [PDF](https://arxiv.org/pdf/2612.18501) · [HF](https://huggingface.co/papers/2612.18501)

Can autonomous AI agents make verifiable advances on open problems in physics? Answering this question requires measuring scientific progress when the optimal solution is unknown. We introduce OpenPhysics-Bench, a benchmark of 50 research tasks across seven subdomains of physics, including 41 open research problems. Each task establishes a research reference from the literature or verified results and uses a…

## 7. NexTron: Next-Generation Training Engine for Frontier Models

- 分数：32.0  ·  HF 赞：96  ·  来源：huggingface
- 兴趣命中：memory, reinforcement learning
- 作者：Zhengqing Yuan, Jiahao Li, Qin Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.20313) · [PDF](https://arxiv.org/pdf/2612.20313) · [HF](https://huggingface.co/papers/2612.20313)

The cost of advancing frontier intelligence depends as much on software as on hardware. We present NexTron, Physion Labs' GPU-agnostic training engine, which introduces a new paradigm for model training by breaking the traditional dependence of model scale and training efficiency on GPU memory capacity through a RAM-centric architecture: persistent model states reside in host RAM, while GPU high-bandwidth memory…

## 8. OpenOCRv2 Technical Report: Towards the 2.0 Era of Open-Source General OCR Systems

- 分数：32.0  ·  HF 赞：41  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Xingsong Ye, Yongkun Du, Yuchen Su, Yanglin Huang, Zhixian Li, Cong Xu, Leyu Zhou, Conghan Yue, Zuxuan Wu, Yu-Gang Jiang, Zhineng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.19433) · [PDF](https://arxiv.org/pdf/2612.19433) · [HF](https://huggingface.co/papers/2612.19433)

Practical optical character recognition (OCR) should return both the text in an image and its location accurately and efficiently across scenes, documents, and languages. General vision-language models (VLMs) can hallucinate text, struggle with text localization, and are difficult to deploy on edge devices. Dedicated OCR systems such as the first-generation OpenOCR read text more efficiently but remain limited by…

## 9. AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue

- 分数：31.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec
- 作者：Yijing Chen, Shaojie Zhang, Kaipeng Huang, Wenhui Tan, Ruoceng Zhang, Xin Cheng, Kaisi Guan, Pei Fu, Jian Luan, Ruihua Song
- 链接：[arXiv](https://arxiv.org/abs/2612.11004) · [PDF](https://arxiv.org/pdf/2612.11004) · [HF](https://huggingface.co/papers/2612.11004)

Natural human-AI interaction in real-world settings is inherently audio-visual and full-duplex: whether speaking or silent, an assistant must continuously integrate incoming audio and visual streams to determine when to change its behavior and when to preserve it. However, existing benchmarks capture only partial interaction dynamics and lack a unified evaluation of both behavioral change and preservation across…

## 10. InnovatorVL-v2: A Multimodal Large Language Model for Scientific Discovery and Industry

- 分数：31.0  ·  HF 赞：30  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark, language model, large language, spec
- 作者：Tianle Niu, Junjie Chen, Yuhang Han, Qinming Zhou, Delin Mao, Haocong He, Xi Fang, Qingyan Wei, Duo Xu, Kang An, Chenxu Du, Siheng Chen, Qibing Ren, Weinan E, Linfeng Zhang, Linfeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.21257) · [PDF](https://arxiv.org/pdf/2612.21257) · [HF](https://huggingface.co/papers/2612.21257)

We introduce InnovatorVL-v2, a dense 9B-parameter multimodal model built on Qwen3.5-9B-Base that strengthens both general and scientific understanding through a training pipeline centred on systematic curation of public multimodal corpora. The training pipeline combines data selection, instruction synthesis, mixture optimisation, and token-level credit assignment. Recursive self-improvement guides data scoring and…

## 11. CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks

- 分数：30.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, coding, spec, planning
- 作者：Kaichen He, Siyuan Cao, Zihao Wang, Yitao Liang, Zilong Zheng, Yiwu Zhong
- 链接：[arXiv](https://arxiv.org/abs/2612.18192) · [PDF](https://arxiv.org/pdf/2612.18192) · [HF](https://huggingface.co/papers/2612.18192)

To solve long-horizon tasks, agentic approaches often leverage a high-level planner powered by a large pretrained model. The planner decomposes a task into skills and invokes low-level controllers to execute them. These controllers can be specialized deep models, code programs, or tools. However, the planner's skill decomposition may not match the capabilities of its controllers. Coarse skills can be difficult to…

## 12. Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation

- 分数：29.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Guangran Cheng, Youqing Fang, Xincong Hu, Lingkai Kong, Xintian Shen, Hanyu Sun, Yanan Sun, Yinhao Tang, Yue Wu, Yicheng Xu, Lin Yang, Zhuo Zhang, Qi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.24800) · [PDF](https://arxiv.org/pdf/2612.24800) · [HF](https://huggingface.co/papers/2612.24800)

Sustaining self-evolving post-training hinges less on training execution than on whether evaluation continuously surfaces genuine capability gaps, as static, exposed benchmarks saturate quickly and invite overfitting or rubric gaming. We present  1.0, an open-source framework built on a dual-loop architecture that pairs model optimization with dynamic capability observation. While observation continuously steers…

## 13. SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis

- 分数：28.5  ·  HF 赞：29  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark, coding
- 作者：Yanfei Zhang, Xu Lin, Gengsheng Li, Guanting Dong, Size Wu, Chengpeng Li, Xiaohui Wu, Shuwei Sun, Jiayi Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.20551) · [PDF](https://arxiv.org/pdf/2612.20551) · [HF](https://huggingface.co/papers/2612.20551)

Sustained LLM self-evolution depends on continually generating training data suited to the model's current state rather than relying on static corpora or manually escalating surface complexity. We introduce SENS (Self-Evolution via Needs-Driven Synthesis), which uses a model's post-RL copy to expose capability gaps via token-level KL divergence, synthesizes targeted problems within a fixed pipeline, and iterates…

## 14. 360°-JEPA: Latent Prediction Is All You Need

- 分数：28.0  ·  HF 赞：134  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yao Zhang, Shijie Lian, Bin Yu, Haishan Liu, Changti Wu, Hang Phung, Zheng Hu, Kai Hu, Yichao Du, Zhirui Zhang, Zhaoyang Zeng, Yu Wu, Kai Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.22573) · [PDF](https://arxiv.org/pdf/2612.22573) · [HF](https://huggingface.co/papers/2612.22573)

Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3D camera rotation neither occludes surfaces nor depends on scene depth: every viewing direction retains its physical identity while undergoing nonlinear deformation on the 2D equirectangular grid. Exploiting this exact ray correspondence, 360^circ-JEPA adapts unmodified visual encoders to unlabeled…

## 15. AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models

- 分数：28.0  ·  HF 赞：46  ·  来源：huggingface
- 兴趣命中：-
- 作者：ZhiYuan Feng, Zhenhua Liu, Yu Deng, Jianfeng Xiang, Sicheng Xu, Qixiu Li, Sen Ye, Chengbo Yuan, Zelong Lv, Lin Luo, Jiaolong Yang, Baining Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.21728) · [PDF](https://arxiv.org/pdf/2612.21728) · [HF](https://huggingface.co/papers/2612.21728)

World action models (WAMs) learn robotic manipulation through joint visual prediction and action generation. Yet reconstructing scene appearance does not explicitly constrain the relative 3D positions of the gripper, the object, and the placement target. A depth error of just a few centimeters can lead to a missed grasp or a misplaced object. Geometry can provide complementary supervision, but studying it through…

## 16. ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

- 分数：26.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, benchmark, coding
- 作者：Yichuan Wang, Zhifei Li, Fangzhou Zhao, Jiacheng Zhu, Shuhua Yu, Tianyu Liu, Davide Italiano, Ravi Netravali, Tri Dao, Alex Dimakis, Ion Stoica, Matei Zaharia, Joseph E. Gonzalez
- 链接：[arXiv](https://arxiv.org/abs/2612.21970) · [PDF](https://arxiv.org/pdf/2612.21970) · [HF](https://huggingface.co/papers/2612.21970)

Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When…

## 17. Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

- 分数：24.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh
- 链接：[arXiv](https://arxiv.org/abs/2612.22942) · [PDF](https://arxiv.org/pdf/2612.22942) · [HF](https://huggingface.co/papers/2612.22942)

We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data,…

## 18. Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

- 分数：23.5  ·  HF 赞：27  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang, Qingda Hu, Yupeng Zheng, Yizhou Hong, Zhiwei Yang, Shuicheng Yan, Si Liu, Wenchao Ding
- 链接：[arXiv](https://arxiv.org/abs/2612.13532) · [PDF](https://arxiv.org/pdf/2612.13532) · [HF](https://huggingface.co/papers/2612.13532)

We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behaviors, capturing diverse within-task strategies, shared contact behaviors under different task constraints, and outcomes spanning success, recovery, partial success, and failure. We further propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm…

## 19. LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：memory, reasoning, retrieval
- 作者：Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.18693) · [PDF](https://arxiv.org/pdf/2612.18693) · [HF](https://huggingface.co/papers/2612.18693)

Wearable assistants and embodied robots must answer spatial questions from continuous video streams, including questions about objects and places no longer in view. Processing the entire observation history for each query is impractical, while uniform frame sampling may miss relevant observations. Moreover, retrieving visual evidence alone may not provide the persistent spatial information needed to reason across…

## 20. SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks

- 分数：23.5  ·  HF 赞：19  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Yifei Li, Zhehao Yin, Jie Yan, Zhensu Sun
- 链接：[arXiv](https://arxiv.org/abs/2612.21946) · [PDF](https://arxiv.org/pdf/2612.21946) · [HF](https://huggingface.co/papers/2612.21946)

As autonomous coding agents achieve strong performance in general software engineering, they are increasingly adopted across quantitative research and trading systems. Unlike general software bugs that surface as explicit crashes, quantitative defects often fail silently: code executes and yields plausible outputs while violating mathematical, statistical, or economic assumptions, undermining research validity and…

## 21. PhysHow: Grounding Procedural Knowledge into Physical Experience

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Jieneng Chen, Ruihong Shen, Chengxin Qian, Evans Han, Haowen Zhou, Sean Wu, Joshua B. Tenenbaum, Zhanpeng He, James Zou, Jiajun Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.17324) · [PDF](https://arxiv.org/pdf/2612.17324) · [HF](https://huggingface.co/papers/2612.17324)

Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills when tilted, details a robot can learn only by trying. We present PhysHow, which grounds written procedures into…

## 22. LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：memory, language model, coding, spec
- 作者：Sukmin Cho, Jihoon Kim, Seungjae Moon, Sangjin Choi, Youngjin Kwon
- 链接：[arXiv](https://arxiv.org/abs/2612.20507) · [PDF](https://arxiv.org/pdf/2612.20507) · [HF](https://huggingface.co/papers/2612.20507)

Looped language models (LoopLMs) iterate a weight-shared Transformer block across multiple loop steps per token, and adaptive-depth decoding varies that depth per request or per token. Existing LLM serving systems schedule only at inter-token boundaries and treat each token as a black box. Preserving exact per-step semantics across diverse LoopLMs, depth modes, and step-indexed 2D KV policies forces prior systems…

## 23. Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：benchmark, language model, coding, spec
- 作者：Sohyun An, Jieyu Lin, Anxhelo Diko, Ziyun Li, Vikas Natesh, Gianmarco Ottavi, Ennio Salemi, Cho-Jui Hsieh, Yuchen Cui, Chiao Liu, Barbara De Salvo, Stefano Ambrogio
- 链接：[arXiv](https://arxiv.org/abs/2612.15996) · [PDF](https://arxiv.org/pdf/2612.15996) · [HF](https://huggingface.co/papers/2612.15996)

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose Edge-Expert VLA (EE-VLA), an…

## 24. MTVEdit-Bench: Benchmarking Editability and Audio-Visual Quality in Multi-Turn Video Editing

- 分数：21.0  ·  HF 赞：14  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, coding
- 作者：Lovart Research, Haofan Wang, Song Wu, Tianyu Lao, Yichen Gong
- 链接：[arXiv](https://arxiv.org/abs/2612.20174) · [PDF](https://arxiv.org/pdf/2612.20174) · [HF](https://huggingface.co/papers/2612.20174)

In multi-turn video editing, each edited clip becomes the input to the next edit. Even when individual edits succeed, brightness loss, visual artifacts, and audio distortion can accumulate until the clip is unsuitable for delivery. We use separate controls to probe how repeated variational autoencoder (VAE) reconstruction, unintended changes introduced by diffusion transformers, and lossy media transcoding…

## 25. BiSeek: Repurposing Generative Video--Language Models for Fine-Grained Perception

- 分数：20.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：language model, coding, spec
- 作者：Deshui Miao, Wenzhao Gao, Xingsen Huang, Xin Li, Haijun Zhang, Ming-Hsuan Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.20721) · [PDF](https://arxiv.org/pdf/2612.20721) · [HF](https://huggingface.co/papers/2612.20721)

Fine-grained video perception requires language understanding to be associated with specific times and regions. Generative video--language models provide semantic context through autoregressive response states, while their native video positions retain temporal and spatial indices. Under a video-first input order, however, causal attention prevents these visual positions from incorporating the subsequent…

## 26. Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

- 分数：20.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, spec
- 作者：Yunsong Zhou, Kailin Li, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi, Kaipeng Fang, Jinchuan Shi, Kaifeng Zhang, Yunzhe Pan, Guanqi He, Xinyu Chen, Letian Wang, Jianyu Chen, Lixin Xu, Hongyang Li, Dong Wang, Lue Fan, Lixin Yang, Hongzi Zhu, Minyi Guo, Cewu Lu, Junchi Yan, Yugang Jiang, Zhaoxiang Zhang, Bin Zhao, Weinan Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.24999) · [PDF](https://arxiv.org/pdf/2612.24999) · [HF](https://huggingface.co/papers/2612.24999)

Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from demonstration, and foundation models such as…

## 27. Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models

- 分数：19.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：-
- 作者：Tao Han, Haiyan Yin, Jie-Jing Shao
- 链接：[arXiv](https://arxiv.org/abs/2612.16507) · [PDF](https://arxiv.org/pdf/2612.16507) · [HF](https://huggingface.co/papers/2612.16507)

Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We show that this also makes them easy to attack. The sibling attack crafts adversarial image perturbations on a public sibling adapted from the same checkpoint as a private target. Across six held-out targets, sibling-crafted perturbations…

## 28. Flux Learns to Write

- 分数：19.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Onkar Susladkar, Tushar Prakash, Kiet A. Nguyen, Adheesh Sunil Juvekar, Tianjiao Yu, Yifan Shen, Sparsh Mittal, Inderjit S Dhillon, Xiaochen Zhao, Ismini Lourentzou
- 链接：[arXiv](https://arxiv.org/abs/2612.06439) · [PDF](https://arxiv.org/pdf/2612.06439) · [HF](https://huggingface.co/papers/2612.06439)

Multimodal Diffusion Transformers (MM-DiTs) jointly attend to image and text tokens, introducing image-to-text feedback and implicit visually grounded semantics, making them promising for unified understanding and generation. However, existing approaches largely expose this capability only through pixel-level grounding and editing, while their reliance on full-sequence text denoising limits coherent long-range…

## 29. PreMortem: Predicting the Payoff of Agentic Code Changes

- 分数：19.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding
- 作者：Shrey Pandit, Yang Li, Yiran Zhao, Jiayu Wang, Shafiq Joty
- 链接：[arXiv](https://arxiv.org/abs/2612.21234) · [PDF](https://arxiv.org/pdf/2612.21234) · [HF](https://huggingface.co/papers/2612.21234)

Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comprising 448 changes proposed, planned, implemented, and evaluated by state-of-the-art agents across 62 tasks in performance engineering,…

## 30. Finding scientific opportunities for artificial intelligence

- 分数：18.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Zhongxiang Sun, Jiahao Zhao, Haolang Lu, Jiayuan Ding, Qi Li, Liang Pang, Kun Wang, Jun Xu, Ji-Rong Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.23625) · [PDF](https://arxiv.org/pdf/2612.23625) · [HF](https://huggingface.co/papers/2612.23625)

Artificial intelligence (AI) has advanced science largely by addressing predefined tasks, yet identifying where AI could further advance scientific knowledge remains challenging. We developed AI Science Navigator to identify research opportunities in the scientific literature. Across 24,349 question records in 24 fields, most research plans prioritized establishing conditions for learning and validation. Among 5,261…

## 31. Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory, reasoning, reinforcement learning
- 作者：Ping Guo, Tiantian Zhang, Rui Zhang, Xiaotian Song, Xi Lin, Mingxuan Yuan
- 链接：[arXiv](https://arxiv.org/abs/2612.20844) · [PDF](https://arxiv.org/pdf/2612.20844) · [HF](https://huggingface.co/papers/2612.20844)

Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present Delta-Softmax Attention, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free…

## 32. TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding

- 分数：18.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：benchmark, language model, coding
- 作者：Kaichen Zhang, Wei Liu, Wei Huang, Peixian Chen, Weibo Gu, Xing Sun, Xiaojuan Qi
- 链接：[arXiv](https://arxiv.org/abs/2612.24502) · [PDF](https://arxiv.org/pdf/2612.24502) · [HF](https://huggingface.co/papers/2612.24502)

Offline video understanding and streaming interaction require broad temporal coverage, but dense frame tokenization makes long videos costly to process. Codec-based methods exploit video predictability to reduce tokens, yet patch selection omits spatial regions and motion/residual interfaces introduce dedicated encoders and alignment stages. We present TileStream, a codec-based omni VLM for both offline video QA and…

## 33. SciSchema.org: A Multidisciplinary Collection of Schemas for Structured Scientific Process Descriptions

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：language model, large language, spec, retrieval
- 作者：Jennifer D'Souza, Sameer Sadruddin, Anisa Rula, Ana Bossler, Andrés Fullana, Enric Bas, Syed Ather, Defne Circi, Anlan Chen, L. Catherine Brinson, Alyssa Columbus, George Demetriou, Dongjun Jeong, Tarun Kumar, Frank Krüger, Sascha Genehr, Kai Budde-Sagert, Anamaria Leonescu, Francesco Lodola, Chiara Florindi, Gagana Balasubramanya Murthy, Samson Oluwapelumi Olagbile, Nazia Riasat, Yan Sha, Kevin Shen, Shaokai Yang
- 链接：[arXiv](https://arxiv.org/abs/2607.27955) · [PDF](https://arxiv.org/pdf/2607.27955) · [HF](https://huggingface.co/papers/2607.27955)

Scientific processes are often described in heterogeneous article discourse, with details needed for comparison, reproducibility, reuse, and automation dispersed across prose, tables, figures, protocols, and supplementary files. We present SciSchema.org, a multidisciplinary collection of 16 expert-annotated schemas spanning Biology & Biotechnology, Materials & Chemistry, Imaging & Measurement, Physics, and…

## 34. CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec
- 作者：Enhao Huang, Kaichun Hu, Yiming Li, Mengze Hong, Di Jiang, Wangze Ni, Zhan Qin, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.24625) · [PDF](https://arxiv.org/pdf/2612.24625) · [HF](https://huggingface.co/papers/2612.24625)

Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the model pick one version, overwrite older entries with newer ones, or resolve conflicts at read time into one value. We show that this assumption…

## 35. Self-Shot In-Context Learning for Robot-Use Agents

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, memory, spec
- 作者：Qihao Zhao, Zeyang Guan, Yangyu Huang, Yalun Dai, Lingao Xiao, Rui Gong, Haozhe Du, Xuehui Yu, Hao Li, Yunqi Cao, Luming Zhan, Ye Lu, Haowen Bai, Scarlett Li, Kim-Hui Yap
- 链接：[arXiv](https://arxiv.org/abs/2612.20074) · [PDF](https://arxiv.org/pdf/2612.20074) · [HF](https://huggingface.co/papers/2612.20074)

General-purpose foundation models can act as robot-use agents that control robots through in-context demonstrations without task-specific training. However, expert demonstrations must be collected for each task and robot, limiting their use when such data are unavailable. We propose self-shot in-context learning, in which a robot-use agent builds its own demonstration from experience during deployment. We introduce…

## 36. Connecting the Dots: Turning Video Collections into Illustrated Learning Reports

- 分数：17.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, memory, spec
- 作者：Zhengyang Liang, Ming Li, Kun Zhu, Lizi Liao
- 链接：[arXiv](https://arxiv.org/abs/2612.21700) · [PDF](https://arxiv.org/pdf/2612.21700) · [HF](https://huggingface.co/papers/2612.21700)

Video understanding systems answer questions about individual videos and retrieve evidence across large collections. Learning from educational collections requires coherent, illustrated resources that connect dispersed knowledge. Generating such reports presents two challenges: organizing this dispersed knowledge and recovering fine-grained visual evidence, such as boardwork and example explanations. To address…

## 37. Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, memory, language model, large language
- 作者：Lejs Behric
- 链接：[arXiv](https://arxiv.org/abs/2612.18291) · [PDF](https://arxiv.org/pdf/2612.18291) · [HF](https://huggingface.co/papers/2612.18291)

Large language models are increasingly trained and deployed in lower-precision formats such as 4-bit and 8-bit floating point. Yet most public recipes for reinforcement-learning (RL) post-training convert such a model to 16-bit or train adapters on its frozen quantised weights. We show that a model released in a low-precision format can be post-trained with RL end to end in that format: the rollout engines and the…

## 38. HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler?

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, language model, large language, spec
- 作者：Krishna Rani, Jennifer D'Souza
- 链接：[arXiv](https://arxiv.org/abs/2612.20086) · [PDF](https://arxiv.org/pdf/2612.20086) · [HF](https://huggingface.co/papers/2612.20086)

We introduce HighSchoolBench, a multimodal benchmark of 9,856 authentic multiple-choice and open-ended questions from 24 Grades 9--12 assessments and competitions across 11 subjects. It preserves required passages, equations, diagrams, charts, maps, and tables; 30.0\% are open-ended and 26.7\% require images. A reusable pipeline combines optical character recognition, source-specific preprocessing, large language…

## 39. CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, benchmark, language model, large language, spec
- 作者：Sghir Abderrahman, Anouar Imel, Fuad Al-Yarimi, Muhammad Uzair, Muhammad Adil, Ali Khan, Izhar Ahmed Khan
- 链接：[arXiv](https://arxiv.org/abs/2612.19911) · [PDF](https://arxiv.org/pdf/2612.19911) · [HF](https://huggingface.co/papers/2612.19911)

Consumer laptops can now keep a small and a large language model resident on one GPU, but answering every request with the large model costs 4.6 times more energy. Routers that pick the model from the prompt barely help: across five benchmarks they gain less than 0.6 points over random routing, because for two models of the same family the prompt says little about which model is needed. We present CG-DIS, a…

## 40. Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, reinforcement learning, planning
- 作者：Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria, George Konidaris
- 链接：[arXiv](https://arxiv.org/abs/2612.20272) · [PDF](https://arxiv.org/pdf/2612.20272) · [HF](https://huggingface.co/papers/2612.20272)

World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Temporally-extended Latent Action World Model (Te-LAWM) and present a hierarchical model-based framework for goal-conditioned reinforcement…

## 41. Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Mingzhe Du, Anh Tuan Luu, Dong Huang, See-Kiong Ng
- 链接：[arXiv](https://arxiv.org/abs/2612.21036) · [PDF](https://arxiv.org/pdf/2612.21036) · [HF](https://huggingface.co/papers/2612.21036)

A high pass rate can hide large differences in the speed of generated GPU programs. We introduce Dragstrip, a benchmark that asks coding agents to port 258 OpenMP C++ programs to CUDA. Its public grader checks outputs on hidden inputs and times each submission against a direct CUDA port on an NVIDIA H100. Timing covers the entire program, including host computation and data transfers. We evaluate fifteen model-agent…

## 42. AstroWM: Recursive World Modeling for Astronomical Transient Forecasting

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：memory, evaluation, benchmark
- 作者：Jingyi Liu, Ge-Peng Ji, Yulian Wu, Chong-Chong He, Salman Khan, Fahad Shahbaz Khan, Rao Muhammad Anwer
- 链接：[arXiv](https://arxiv.org/abs/2612.24370) · [PDF](https://arxiv.org/pdf/2612.24370) · [HF](https://huggingface.co/papers/2612.24370)

We present AstroWM, an astronomical world model for transient forecasting. We build a recursive update-predict loop conditioned on elapsed time (when to observe) and observing configuration (how to measure). To sustain this loop as the observation history grows, we continually reconfigure an updatable, bounded memory layer. This memory operates at two timescales: short-term buffering keeps recent contents, while…

## 43. Agent Memory Scaling Laws for Verified Trainium Kernel Generation

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, memory, language model, coding
- 作者：Simran Kaur, Evan Becker, Benjamin Bowman, Aditya Golatkar, Alessandro Achille, Wei Xia, Stefano Soatto
- 链接：[arXiv](https://arxiv.org/abs/2612.04978) · [PDF](https://arxiv.org/pdf/2612.04978) · [HF](https://huggingface.co/papers/2612.04978)

Coding agents, while powerful, exhibit the tendency to produce voluminous code artifacts that lead to a lack of trust and reliability. Formal verification methods mitigate this by enforcing that the agent's code satisfy a set of predetermined "contracts", where the code must pass a proof-of-correctness check to be admissible. In the limit, any language model with full support will produce a verified solution given…

## 44. Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap

- 分数：16.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, benchmark, spec
- 作者：Xu Lin, Zhifeng Shen, Weifu Fu, Jinlong Peng, Zixu Wang, Zehai Niu, Yanfei Zhang, Ming Ma, Ruilin Yao, Haoran Xu, Zixiang Wang, Chonghan Liu, Yunhang Shen, Xiawu Zheng, Yong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.20089) · [PDF](https://arxiv.org/pdf/2612.20089) · [HF](https://huggingface.co/papers/2612.20089)

When a model misreads a plot, should it inspect the legend at higher resolution or spend more time reasoning about the curves? The answer depends on which evidence the model has retained and how it uses that evidence. We survey visual reasoning as compute-constrained active perceptual inference, a sequence of decisions about what to observe, what to retain, and when to answer. This perspective connects five areas of…

## 45. EraseAnything: A Unified Video Eraser for Objects and Overlays

- 分数：15.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Deshui Miao, Yun Pei, Xingsen Huang, Haijun Zhang, Xin Li, Ming-Hsuan Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.20776) · [PDF](https://arxiv.org/pdf/2612.20776) · [HF](https://huggingface.co/papers/2612.20776)

Removing a selected object can also require removing its shadow or reflection outside the mask, whereas an instruction to erase an overlay may leave its location entirely unspecified. We present EraseAnything, which conditions full-frame reconstruction on spatial or semantic selection and learns complete edits from incomplete cues using paired clean videos. Source--clean differences strengthen supervision for…

## 46. ScaleMore: Scaling Object Motion Representations for Robotic Manipulation

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark
- 作者：Shouwang Huang, Zihui Zhang, Jinxi Li, Hao Li, Yafei Yang, Peng Yun, Jianan Wang, Bo Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.22658) · [PDF](https://arxiv.org/pdf/2612.22658) · [HF](https://huggingface.co/papers/2612.22658)

World action models often struggle with synthesizing redundant pixels rather than modeling object physical dynamics. To address this, we introduce ScaleMore, a new framework that shifts the focus from pixel generation to spatiotemporal, object-centric motion generation. Our approach comprises three key components: 1) an embodiment-agnostic spatiotemporal motion representation extracting object dynamics from 3D…

## 47. Operator Language Model: a world model of PDEs with the precision of numerical solvers

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, language model, large language
- 作者：Juan Diego Toscano, Qile Jiang, George Em Karniadakis
- 链接：[arXiv](https://arxiv.org/abs/2612.22806) · [PDF](https://arxiv.org/pdf/2612.22806) · [HF](https://huggingface.co/papers/2612.22806)

Partial differential equations (PDEs) express the laws of nature, which reach us in many forms: written descriptions, sparse measurements, and example solutions. Obtaining PDE solutions from these forms requires experts or large language models (LLMs) to write dedicated code for every problem, a costly and error-prone process. Here we introduce the operator language model (OLM), a world model of PDEs that obtains…

## 48. MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Dengzhe Hou, Kazunori D Yamada
- 链接：[arXiv](https://arxiv.org/abs/2612.20369) · [PDF](https://arxiv.org/pdf/2612.20369) · [HF](https://huggingface.co/papers/2612.20369)

Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture…

## 49. Dual Stream Visual Perception for High-Frame-Rate Video Understanding

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：language model, large language, spec
- 作者：Yixuan Li, Guangzhi Sun, Zhonghao Zhai, Chao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.21727) · [PDF](https://arxiv.org/pdf/2612.21727) · [HF](https://huggingface.co/papers/2612.21727)

Mainstream Video Large Language Models (Video-LLMs) rely on a single static image-semantic visual encoder paired with sparse frame sampling. While effective for general scene comprehension, this single-stream paradigm fundamentally struggles with high-frame-rate video understanding: static semantic encoders lack native temporal modeling and remain insensitive to rapid, fine-grained variations even with denser…

## 50. Irodori-TTS v5 Technical Report

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Chihiro Arata
- 链接：[arXiv](https://arxiv.org/abs/2612.20156) · [PDF](https://arxiv.org/pdf/2612.20156) · [HF](https://huggingface.co/papers/2612.20156)

We present Irodori-TTS v5, an open Japanese text-to-speech model. It is a diffusion transformer trained with flow matching that generates the continuous latents of an audio variational autoencoder (VAE). A single model supports zero-shot voice cloning from up to 120 seconds of reference audio, voice design from a free-form description of the speaker, style control from a description of the delivery, local control…

## 51. ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Dongxu Wei, Minqing Huang, Tingguang Zhou, Hangning Zhou, Feiyang Tan, Mu Yang, Peidong Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.22746) · [PDF](https://arxiv.org/pdf/2612.22746) · [HF](https://huggingface.co/papers/2612.22746)

World-action models (WAMs) learn future scene dynamics alongside actions for autonomous driving, yet how world representations affect planning remains unclear. We propose ReWAM, a unified framework for studying how world representations shape planning. Under a common architecture, ReWAM instantiates inverse dynamics model, world model, and world-action model across nine representations spanning VAE latents, visual…

## 52. Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation
- 作者：Fanfan Liu, Youyang Yin, Mingxin Huang, Jinyue Chen, Xin Zhao, Kangheng Lin, Yichen Zhang, Zefeng Zhang, Shuaiyi Nie, Zhenyu Zhang, YY
- 链接：[arXiv](https://arxiv.org/abs/2612.24780) · [PDF](https://arxiv.org/pdf/2612.24780) · [HF](https://huggingface.co/papers/2612.24780)

We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-grained visual perception, Unlimited SVG accurately localizes visual elements even in crowded scenes, capturing shapes,…

## 53. Poisson-Kernel Attention Initialization for Sparse MoE Pretraining

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：language model, spec
- 作者：Jiang Wu, Yutong Song, Hongbo Wang, Guanghe Cao, Jeff Lei Liang
- 链接：[arXiv](https://arxiv.org/abs/2612.12933) · [PDF](https://arxiv.org/pdf/2612.12933) · [HF](https://huggingface.co/papers/2612.12933)

Sparse Mixture-of-Experts (MoE) architectures substantially improve language model scaling, but routed experts in shallow layers are observed to stop updating and shrink early in pretraining as expert sparsity grows under AdamW. We address this issue with a simple, hyperparameter-free multi-scale attention initialization based on the Poisson kernel. Given standard rotary attention, our method initializes rotary…

## 54. No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：language model, large language, spec
- 作者：Ting Sun, Yixuan Qiu, Yanru Li, Quzhe Huang, Miaolei Zhang, Guangrong He, Xupeng Miao, ChonLam Lao
- 链接：[arXiv](https://arxiv.org/abs/2612.18018) · [PDF](https://arxiv.org/pdf/2612.18018) · [HF](https://huggingface.co/papers/2612.18018)

Efficient inference is essential to both developing and deploying large language models (LLMs). However, existing inference engines rely on model-specific implementations that struggle to keep pace with rapidly evolving model architectures, leaving many models without efficient inference support even when their definitions and trained weights are available. This calls for ad hoc inference: the ability to run…

## 55. Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：memory, coding, spec
- 作者：Filip Wolf, Blaž Rolih, Luka Čehovin Zajc
- 链接：[arXiv](https://arxiv.org/abs/2612.24482) · [PDF](https://arxiv.org/pdf/2612.24482) · [HF](https://huggingface.co/papers/2612.24482)

Foundation models are increasingly used as pretrained backbones for dense prediction tasks in Earth observation, such as segmentation, where downstream adaptation is commonly performed by attaching large hierarchical decoders, such as UPerNet, to backbone features. While often effective, this design inherits assumptions from classical segmentation pipelines, namely that the extracted features are already well-suited…

## 56. Valen-Decision-1.5 Technical Report

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Valen-Team
- 链接：[arXiv](https://arxiv.org/abs/2612.19976) · [PDF](https://arxiv.org/pdf/2612.19976) · [HF](https://huggingface.co/papers/2612.19976)

Valen-Decision-1.5 is an open family of five fast, non-deliberative (System One) multimodal decision models (0.8B--27B). Given text, images, or video, the models return probabilities for predicates, choices, and ordinal scores in one forward pass without decoding text. We adapt the block-bidirectional attention used in Base Labs' Mammoth-1 and Elephant-1 to process multiple questions over a shared state. In the same…

## 57. How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Wenhan Jiang, Jiabao Wu, Linrui Xu, Lizheng Zu, Yue Zeng, Yanshan Li, Pan Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.06975) · [PDF](https://arxiv.org/pdf/2612.06975) · [HF](https://huggingface.co/papers/2612.06975)

Compressing the visual key-value (KV) cache of vision-and-language navigation (VLN) agents involves two decisions: which entries to retain and at what precision to store them. Hybrid methods typically derive both decisions from a single attention-based importance ranking, which assumes that entries worth retaining also deserve higher precision. We find that an entry can be costly to delete yet tolerate low-precision…

## 58. Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：memory, language model
- 作者：Hao Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.24932) · [PDF](https://arxiv.org/pdf/2612.24932) · [HF](https://huggingface.co/papers/2612.24932)

Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes…

## 59. Normal Is Relative: Time-Series Anomaly Detection as In-Context Comparison

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Quy-Anh Dang, Chris Ngo
- 链接：[arXiv](https://arxiv.org/abs/2612.20787) · [PDF](https://arxiv.org/pdf/2612.20787) · [HF](https://huggingface.co/papers/2612.20787)

Whether a stretch of a time series is anomalous depends on what is normal for the system that produced it. Detectors either fit to a system's normal data, which must be repeated for every system, or are pretrained and score a series with nothing marked as normal. We pose detection as a comparison instead. ICAD (In-Context Anomaly Detector) is a 2.7M-parameter transformer that reads a window next to a reference…

## 60. From States to Transitions: Revisiting Representation Alignment in World-Action Models

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Zhihao Xie, Yuanhao Wang, Jingxin Wang, Yuxin Cheng, Ziyang Ye, Haobo Li, Yanzhe Wu, Boyao Han, Evelyn Zhang, Junchao Huang, Junfeng Wu, Xinting Hu, Li Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.24271) · [PDF](https://arxiv.org/pdf/2612.24271) · [HF](https://huggingface.co/papers/2612.24271)

World-Action Models (WAMs) adapt pretrained video generators for robot manipulation, but pixel-level future prediction entangles action-induced visual changes with scene appearances unrelated to the action, making control brittle under visual distribution shifts. Aligning policies with future static representation, such as semantic or geometric features, offers an alternative source of supervision, but these…

## 61. Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video

- 分数：12.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：-
- 作者：Pingxin Ku, Runze Lv, Siyuan Chen, Jiahong Zhang, Irvine Lu, Xinlei Yi
- 链接：[arXiv](https://arxiv.org/abs/2612.24835) · [PDF](https://arxiv.org/pdf/2612.24835) · [HF](https://huggingface.co/papers/2612.24835)

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal…

## 62. EgoShift: Bounding the Action-Only Shortcut in Egocentric Spatial Updating for Vision-Language Models

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Faisal Ahmed, John Quarles, Kevin Desai
- 链接：[arXiv](https://arxiv.org/abs/2612.20218) · [PDF](https://arxiv.org/pdf/2612.20218) · [HF](https://huggingface.co/papers/2612.20218)

Robots and augmented-reality systems must track objects as their cameras move. A model may name an object correctly yet place it in the wrong direction after the camera turns. Recent benchmarks test this ability. They report one pooled accuracy per model, and guard against guessing with balanced answers, human references and text-only controls. By that measure the strongest models look close to solving the task. We…

## 63. Fish Audio Automatic Turn Detection Technical Report

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Yifan Cheng, Shijia Liao, Jiahua Liu, Qingzheng Wang, Chang Zeng, Haoyang Zhang, Xiangyu Zhang, Xin Chen, Zeyuan Cui, Tianyi Guan, Shidong Li, Tianyu Li, Songting Liu, Gangin Park, Xuehao Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.21921) · [PDF](https://arxiv.org/pdf/2612.21921) · [HF](https://huggingface.co/papers/2612.21921)

Natural spoken interaction with a voice agent requires knowing when to speak, wait, and yield the floor based on semantics, prosody, and conversational context. To enable this, we introduce Fish Audio Automatic Turn Detection (ATD), an open-weight multilingual streaming turn detector built to drop cleanly into modular voice-agent pipelines. Across multiple languages, ATD triggers revocable speculative reply drafting…

## 64. Coarse-to-Sparse Diffusion for Efficient Image and Video Generation

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Howard Xiao, Weiwei Wu, Gordon Wetzstein
- 链接：[arXiv](https://arxiv.org/abs/2612.10446) · [PDF](https://arxiv.org/pdf/2612.10446) · [HF](https://huggingface.co/papers/2612.10446)

Diffusion models have been widely used for visual content generation, but self-attention in diffusion transformers scales quadratically with the number of generated tokens, making it substantially more costly to scale to higher resolutions and longer videos. The power-law spectra of images and videos suggest that diffusion models resolve coarse low-frequency structure early in denoising, with attention increasingly…

## 65. I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Wenzhen Li, Haojian Huang, Chenxu Zhang, Xiaofang Wu, Pingrui Zhang, Yanrui Liu, Li Zhang, Dongfu Yin
- 链接：[arXiv](https://arxiv.org/abs/2612.21000) · [PDF](https://arxiv.org/pdf/2612.21000) · [HF](https://huggingface.co/papers/2612.21000)

In-context robot imitation asks a policy to perform the manipulation task shown in a single human video within its own workspace, without updating weights at test time. Current world action models condition directly on raw human videos and infer the demonstrated interactions only indirectly through future-frame and action losses, which forces them to rely on large robot pretraining corpora and extensive human-robot…

## 66. More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Enhao Huang, Nanjun Zhou, Yiming Li, Mengze Hong, Benying Tan, Zhan Qin, Kui Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.24280) · [PDF](https://arxiv.org/pdf/2612.24280) · [HF](https://huggingface.co/papers/2612.24280)

When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the…

## 67. Continual Facial Deepfake Detection Using Relative Representations

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Gianluca Giuliani, Niccolò Biondi, Andrea Ciamarra, Roberto Caldelli, Alberto Del Bimbo
- 链接：[arXiv](https://arxiv.org/abs/2612.18270) · [PDF](https://arxiv.org/pdf/2612.18270) · [HF](https://huggingface.co/papers/2612.18270)

Facial deepfake detection is increasingly challenged by the rapid emergence of new generative models, whose artifacts may differ substantially from those observed during training. While existing detectors often achieve strong closed-set performance, adapting them to new forgery domains can cause catastrophic forgetting. In this work, we formulate facial image deepfake detection as a dataset-incremental learning…

## 68. Auditing Rank-Based Evaluation with Finite Reference Banks

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Xiaofeng Shi, Qian Kou, Hua Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.21959) · [PDF](https://arxiv.org/pdf/2612.21959) · [HF](https://huggingface.co/papers/2612.21959)

When spatial support is sparse, a rank test can lose precisely the cases a calibrated alternative would reject. We audit an earthquake test that fits and scores the same simulated catalogs and drops observed events outside their support. With 10,000 reference catalogs per day in California, the test returned no verdict for 11 of 980 simulated targets. It passed 874 cases and leave-one-out passed 876, with 64…

## 69. Direct Text-Driven Humanoid Control as Motion Diffusion

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：retrieval
- 作者：Zichong Meng, Zeyu Han, Huaizu Jiang
- 链接：[arXiv](https://arxiv.org/abs/2612.22772) · [PDF](https://arxiv.org/pdf/2612.22772) · [HF](https://huggingface.co/papers/2612.22772)

Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment. We eliminate the separate tracking…

## 70. UniBody: One Decoder Is Enough for Label-Free Acceleration of SAM 3D Body

- 分数：11.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Dara Varam, Taraneh Aminosharieh Najafi, David Atienza
- 链接：[arXiv](https://arxiv.org/abs/2612.24195) · [PDF](https://arxiv.org/pdf/2612.24195) · [HF](https://huggingface.co/papers/2612.24195)

Whole-body 3D human mesh recovery pipelines such as SAM~3D~Body have set a strong standard for accurate 3D reconstruction from a single image. Their accelerated successors have aimed at speeding up this reconstruction without sacrificing accuracy. However, they remain architecturally bottlenecked: by decoupling body and hand estimation, these methods encode two high-resolution hand crops per person, decode them…

## 71. AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots

- 分数：10.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：-
- 作者：Karam Daaboul, Viktor Wiberg, Erik Wallin, Daniel Lindmark, Anna Johansson, Nikolaos Iakovidis, Gerhard Neumann, Martin Servin
- 链接：[arXiv](https://arxiv.org/abs/2612.15111) · [PDF](https://arxiv.org/pdf/2612.15111) · [HF](https://huggingface.co/papers/2612.15111)

Robot learning for machines operating in complex physical environments requires simulation of coupled dynamics, contact, and material deformation. Integrating such models into learning environments, however, demands expertise in both computational physics and robotics. AGX Cave is a framework that connects physics-based simulation with configurable robot-learning environments. Built on AGX Dynamics and OpenPLX, it…

## 72. OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Qichao Wang, Shizhuo Cheng, Junyi Zhang, Yuanchuan Wang, Wenzhe Qian, Min Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.16641) · [PDF](https://arxiv.org/pdf/2612.16641) · [HF](https://huggingface.co/papers/2612.16641)

Particle-based inference-time steering improves diffusion generation by reallocating computation according to intermediate rewards, but typically overlooks inter-particle geometry. Reward-driven replacement can therefore discard promising particles whose potential is not yet reflected in their scores. Our insight is to formulate steering as transport from the current particle distribution to a reward-tilted target…

## 73. MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning
- 作者：Jiahui Li, Chenxu Zhang, Jin Lu, Fei Dou
- 链接：[arXiv](https://arxiv.org/abs/2612.17933) · [PDF](https://arxiv.org/pdf/2612.17933) · [HF](https://huggingface.co/papers/2612.17933)

The strongest reasoning models are served as black boxes that expose neither token probabilities nor their chains of thought, so distilling them usually means fine-tuning a student on text it did not generate. For a student that already thinks step by step, off-policy imitation disrupts its reasoning process, whereas on-policy self-distillation (OPSD) conditions on a full solution that lies far from the student's…

## 74. RuqLM: What Scales in a Small Arabic Language Model? Surface Form and Lexical Diversity Saturate, Entity Persistence Scales

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Ruqiya Bin Safi
- 链接：[arXiv](https://arxiv.org/abs/2612.19103) · [PDF](https://arxiv.org/pdf/2612.19103) · [HF](https://huggingface.co/papers/2612.19103)

TinyStories showed that English language models of a few million parameters generate fluent stories and, under GPT-4 grading, that local grammar plateaus earlier than narrative consistency. Whether that order holds in Arabic is less clear: clitic attachment, gender agreement, and positional orthography make even the surface string costly to form, while 1-5 LLM-judge rubrics hit a ceiling on short synthetic stories.…

## 75. Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data

- 分数：9.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：-
- 作者：Renming Huang, Junxi Lai, Panpan Cai, Cewu Lu
- 链接：[arXiv](https://arxiv.org/abs/2612.19892) · [PDF](https://arxiv.org/pdf/2612.19892) · [HF](https://huggingface.co/papers/2612.19892)

Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data. Ego-MINT maps human hands to…

## 76. Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions

- 分数：9.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：-
- 作者：Sergio Burdisso, Hasindri Watawana, Diego A. Moreno-Galván, Shashi Kumar, Yanis Labrak, Dairazalia Sánchez-Cortés, Esaú Villatoro-Tello, Petr Motlicek
- 链接：[arXiv](https://arxiv.org/abs/2612.04027) · [PDF](https://arxiv.org/pdf/2612.04027) · [HF](https://huggingface.co/papers/2612.04027)

Audio models are increasingly asked for decisions rather than text: which of these labels fits the clip, is this the same speaker, how good is this recording. System One models such as Jev answer such questions in a single forward pass with calibrated probabilities, read from typed output heads, and Qwen-Audio-Jev brought this interface to audio. These heads are fixed in size: one weight row per option slot up to a…

## 77. CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Heyuan Li, Xiaoning Huang, Shujian Yu, Fan Yang, Xiao Cao, Haolin Liu, Chunchao Guo, Yuda Qiu, Xiaoguang Han
- 链接：[arXiv](https://arxiv.org/abs/2612.07945) · [PDF](https://arxiv.org/pdf/2612.07945) · [HF](https://huggingface.co/papers/2612.07945)

Heat Kernel Textures (HKTex) represents mesh appearance directly on the surface using learnable anisotropic heat kernels, avoiding UV seams and parameterization distortion. However, their approximately elliptical footprints and gradually decaying responses leak color across sharp boundaries, resulting in blur and artifacts. HKTex uses signed color residuals to compensate for this leakage, but doing so can trigger…
