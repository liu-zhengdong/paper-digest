# 每日 AI 论文

生成时间：2026-12-29 07:08 UTC  ·  共 27 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

- 分数：34.0  ·  HF 赞：90  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language
- 作者：Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.41456) · [PDF](https://arxiv.org/pdf/2612.41456) · [HF](https://huggingface.co/papers/2612.41456)

Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning…

## 2. Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule

- 分数：32.0  ·  HF 赞：56  ·  来源：huggingface
- 兴趣命中：evaluation, language model
- 作者：Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
- 链接：[arXiv](https://arxiv.org/abs/2612.34357) · [PDF](https://arxiv.org/pdf/2612.34357) · [HF](https://huggingface.co/papers/2612.34357)

Muon orthogonalizes momentum so that the norm of each matrix update is fixed by the learning rate and the matrix shape. However, we observe that weight norms keep growing during training while update norms remain nearly constant, so each update moves the weights by a shrinking fraction even at a constant learning rate. We refer to this as implicit step decay: the angular step, i.e., the update norm relative to the…

## 3. Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

- 分数：31.0  ·  HF 赞：30  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec, planning
- 作者：Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma, Mu Lin, Peilang Zou, Yansong Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.37610) · [PDF](https://arxiv.org/pdf/2612.37610) · [HF](https://huggingface.co/papers/2612.37610)

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising…

## 4. Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies

- 分数：24.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：agent, language model, large language, spec
- 作者：Debangshu Banerjee, Hrishi Sunder, Changming Xu, Gagandeep Singh
- 链接：[arXiv](https://arxiv.org/abs/2612.39241) · [PDF](https://arxiv.org/pdf/2612.39241) · [HF](https://huggingface.co/papers/2612.39241)

Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often…

## 5. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.41334) · [PDF](https://arxiv.org/pdf/2612.41334) · [HF](https://huggingface.co/papers/2612.41334)

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework…

## 6. Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Qize Yu, Ziteng Cui, Yue Chen, Hongming Chen, Haojun Zhang, Duyu Chen, Jiarui Lu, Wenxuan Song, Yan Qin, Minghua He, Zetian Song, Yuran Wang, Jade Yang, Bowen Ping, Zeyu Zhu, Xianming Liu, Haoang Li, Xiaofan Li, Ping Luo, Zijian Wang, Yi Zou, Shuchang Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.27098) · [PDF](https://arxiv.org/pdf/2612.27098) · [HF](https://huggingface.co/papers/2612.27098)

Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and…

## 7. Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training

- 分数：22.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, benchmark, language model, spec
- 作者：Andrea Miele, Riccardo Tripodi, Robin Faro, Kimon Protopapas, Aurelien Lucchi, Ilija Bogunovic
- 链接：[arXiv](https://arxiv.org/abs/2612.37545) · [PDF](https://arxiv.org/pdf/2612.37545) · [HF](https://huggingface.co/papers/2612.37545)

We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about 2times10^{21} FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion…

## 8. Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, memory, spec, planning
- 作者：Weiyao Zhang, Guojin Zhong, Yue Han, Qirong Wen, Yunbo Tao, Shikun Yang, Conghan Yue, Xingsong Ye, Zhineng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.40783) · [PDF](https://arxiv.org/pdf/2612.40783) · [HF](https://huggingface.co/papers/2612.40783)

Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw…

## 9. Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory, benchmark, language model, large language
- 作者：Juhyun Park, Hyunjun Jang, Seungwon Lim, Sunghwan Kim, Junhee Cho, Dongwook Choi, Minseok Kang, Dongha Lee, Jinyoung Yeo
- 链接：[arXiv](https://arxiv.org/abs/2612.32646) · [PDF](https://arxiv.org/pdf/2612.32646) · [HF](https://huggingface.co/papers/2612.32646)

Powered by multimodal large language models, egocentric assistants on smart glasses promise to extend human memory by recalling details of daily life that people have forgotten. Yet everyday life is full of familiar routines whose details change from day to day. An assistant must distinguish these similar experiences and recall the right one when needed. Existing benchmarks rely on recorded histories, whose routines…

## 10. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation

- 分数：19.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, coding, spec, planning
- 作者：Minghui Guo, Linghao Liu, Meng Luo, Bobo Li, Hao Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.37753) · [PDF](https://arxiv.org/pdf/2612.37753) · [HF](https://huggingface.co/papers/2612.37753)

Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production.…

## 11. BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Yixuan Tang, Yi Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.40707) · [PDF](https://arxiv.org/pdf/2612.40707) · [HF](https://huggingface.co/papers/2612.40707)

Evaluating AI agents requires testing how they act in real environments, which are costly to build and verify by hand. Existing automated methods either generate static question--answer sets or rely on agents to design and check tasks from scratch, which often yields unreliable tests. We introduce BenchSage, an autonomous pipeline that turns a plain-language request into a verified agent benchmark. BenchSage…

## 12. Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, tool use, evaluation, benchmark, coding, spec
- 作者：Yangzhuo Li, Yifu Chen, Shengpeng Ji, Shangyue Jia, Hongchen Pan, Changhao Pan, Jingyu Lu, Tianle Liang, Haorong Ying, Wenrui Liu, Fei Liu, Sitong Cheng, Liumeng Xue, Lin Li, Qingyang Hong
- 链接：[arXiv](https://arxiv.org/abs/2612.41890) · [PDF](https://arxiv.org/pdf/2612.41890) · [HF](https://huggingface.co/papers/2612.41890)

We introduce Chronicle and WavAgentBench, a unified data synthesis, post-training, and evaluation framework for voice agents that coordinate a real-time full-duplex front-brain with an asynchronous generalist back-brain. WavAgentBench comprises 1,007 live sandbox instances (749 single-turn snapshots and 258 end-to-end tasks) across code and generalist domains; through a harness-agnostic design, it enables decoupled…

## 13. Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, language model, large language, planning
- 作者：Jianxing Liu, Wan Huang, Siqi Meng, Yilin Xiao, Yu Liu, Lihong Wang, Xixi Rao, Xiangkun Wang, Chaofan Pan, Xuemei Cao, Chuang Zhou, Junnan Dong, Shengyuan Chen, Qinggang Zhang, Xiao Huang, Xin Yang, Lingfei Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.42483) · [PDF](https://arxiv.org/pdf/2612.42483) · [HF](https://huggingface.co/papers/2612.42483)

Large language model (LLM) agents fall short in group workflows because single-user designs overlook distributed knowledge, diverging goals, and asymmetric decision authority. Team agents use one or more software agents to help interdependent human members coordinate information, shared state, and joint action. Yet adding agents does not guarantee better teamwork: without cross-stage governance, they can lose…

## 14. Code2World2Action: Code-Guided World Action Models

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, reasoning, coding, spec
- 作者：Wenrui Bao, Xinxin Liu, Bin Ren, Yunhao Ge, Yuzhang Shang
- 链接：[arXiv](https://arxiv.org/abs/2612.42338) · [PDF](https://arxiv.org/pdf/2612.42338) · [HF](https://huggingface.co/papers/2612.42338)

World action models (WAMs) control robots by predicting a video of how a manipulation task will unfold and acting on this prediction. To generate this video, the model must infer a feasible sequence of robot motions from a language instruction. Errors in the predicted motion can then propagate to the robot's actions. Recent methods guide the prediction with a human video of the task, but the WAM must still adapt the…

## 15. Love an Elephant, Write Larger Numbers: Subliminal Traces Carry the Meaning of a Trait

- 分数：15.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Keuntae Kim, Beomseok Lee, Yong Suk Choi
- 链接：[arXiv](https://arxiv.org/abs/2612.40074) · [PDF](https://arxiv.org/pdf/2612.40074) · [HF](https://huggingface.co/papers/2612.40074)

Language models leave hidden traces of their traits in data that never mention them. These traces are usually described as statistical patterns with no semantic relation to the trait. Here we show that they carry what the trait means, and that the meaning can be read from the data. We told Qwen3-4B and Llama-3.2-3B that they love one of 28 animals and asked them only to continue lists of three-digit numbers. The…

## 16. Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Shaocong Dong, Xiangjun Gao, Lihe Ding, Ping Yin, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40423) · [PDF](https://arxiv.org/pdf/2612.40423) · [HF](https://huggingface.co/papers/2612.40423)

Coding agents can now write editable CAD programs for 3D scans, yet on thin-walled parts they get the overall shape right and the junctions wrong: where walls, ribs and bosses meet, fillets are left sharp, ribs stop short of their wall, and gussets go missing. Such errors barely change IoU or Chamfer distance, so neither the agent nor standard benchmarks see them. JunctionAgent makes the agent review its model…

## 17. MinervaE: Training an Open-Source Multilingual MoE with Two Pivot Languages

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language
- 作者：Luca Moroni, Raffaele Pisano, Bruno Francesco Nocera, Luca Gioffré, Marina Iuliana Aur, Elena Marafatto, Alberte Fernández-Castro, Francesco Ortame, Roberto Navigli
- 链接：[arXiv](https://arxiv.org/abs/2612.27322) · [PDF](https://arxiv.org/pdf/2612.27322) · [HF](https://huggingface.co/papers/2612.27322)

Large Language Models (LLMs) are increasingly capable, yet the data and training processes underlying their capabilities often remain opaque. While recent open-source efforts improve reproducibility, they remain largely English-centric, limiting the study of training strategies that treat multiple languages as equally central. To address this, we introduce MinervaE, an open-source multilingual Mixture-of-Experts…

## 18. TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Yufeng Yuan, Shuaiting Li, Jiahao Wang, Jingye Chen, Qiuyu Wang, Hao Ouyang, Yujun Shen, Haibin Shen, Yao Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.35525) · [PDF](https://arxiv.org/pdf/2612.35525) · [HF](https://huggingface.co/papers/2612.35525)

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon…

## 19. TerraWeld: Persistent 3D Worlds from Imperfect Generated Views

- 分数：13.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：-
- 作者：Yuning Gong, Chenjie Cao, Tengfei Wang, Yisu Zhang, Xuhui Zuo, Junta Wu, Zhenwei Wang, Yuanyuan Gao, Yangfu Li, Hao Yu, Yanci Zhang, Chunchao Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.42213) · [PDF](https://arxiv.org/pdf/2612.42213) · [HF](https://huggingface.co/papers/2612.42213)

World generation requires high-quality novel views as well as persistent 3D reconstructions that preserve scene structure and texture detail at novel viewpoints. We present TerraWeld, which reconstructs persistent 3D Gaussian scenes from sparse generated panoramas by first building a geometric scaffold and then welding visual details into it one location at a time. We refine geometry predicted by a…

## 20. HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, spec
- 作者：Shaocong Dong, Lihe Ding, Feiyu Yao, Chenxiao Yang, Li Yi, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40471) · [PDF](https://arxiv.org/pdf/2612.40471) · [HF](https://huggingface.co/papers/2612.40471)

Forecasting hand-object interaction (HOI) in 4D is challenging because severe occlusion and limited HOI annotations make it difficult to learn broad interaction priors from task-specific datasets alone. Meanwhile, large-scale video generation models encode rich semantic and motion regularities, but these priors are not directly accessible for geometry-aware HOI reasoning due to a representation gap between 2D video…

## 21. Improving Generalist Policies via Contrastive Flow at Test-Time

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Dwip Dalal, Chahit Jain, Aditya Potnis, Paul Pamichev, Yanlin Chen, Svetlana Lazebnik, Unnat Jain
- 链接：[arXiv](https://arxiv.org/abs/2612.27445) · [PDF](https://arxiv.org/pdf/2612.27445) · [HF](https://huggingface.co/papers/2612.27445)

Generalist robot policies often generate actions that follow the action distribution learned in the training scenes, even when the current observation differs. We make an interesting observation: such a policy already localizes the action-relevant visual regions in its text-to-vision attention, yet the generated actions remain under-conditioned on those regions. To ground the actions in these regions, we propose…

## 22. AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：benchmark, coding
- 作者：Yang Liu, Yifeng Fan, Li Wan, Yiteng Huang, Florian Pinel, Yong Xu, Jinxi Guo, Surya Appini, Ankur Bansal, Yangyang Shi, Saurabh Adya, Ming Sun, Florian Metze, Ahmed Aly
- 链接：[arXiv](https://arxiv.org/abs/2612.38166) · [PDF](https://arxiv.org/pdf/2612.38166) · [HF](https://huggingface.co/papers/2612.38166)

Many audio applications need fast decisions, for example about who is speaking, how, and where, rather than transcripts. Recent JEV models make audio decisions in a single forward pass, without decoding an answer. Training a JEV model, however, remains a challenge: when new skills are added with adapters and no replay, the model stops listening. We propose AF-JEV (Audio-Faithful JEV), a JEV model built on the…

## 23. Motion World Models for Robot Control

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Xiang Li, Yichi Zhang, Kanchana Ranasinghe, Ryan Burgert, Michael S. Ryoo
- 链接：[arXiv](https://arxiv.org/abs/2612.41448) · [PDF](https://arxiv.org/pdf/2612.41448) · [HF](https://huggingface.co/papers/2612.41448)

We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer. Given the current RGB observation and a language instruction, the Motion Dreamer predicts a video using view tiling to combine…

## 24. UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Zihao He, Songhua Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.40750) · [PDF](https://arxiv.org/pdf/2612.40750) · [HF](https://huggingface.co/papers/2612.40750)

Visual generative models rely on incompatible VAEs, trapping decoders, super-resolvers, editors, and diffusion transformers in single-tokenizer silos. We present UniLatent, a canonical-space O(N) latent hub enabling pixel-free interoperability across 13 2D and 3D VAEs without non-anchor pairs. Unseen tokenizers onboard to one canonical space U from anchor tuples via analytic phase cores, symmetric grafting, and…

## 25. Product Error Networks: A Deep Learning Framework for Probabilistic Bias Correction of Radar Rainfall Errors across CONUS

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Levi Harris, Danish Mansoor, Auroop Ganguly
- 链接：[arXiv](https://arxiv.org/abs/2612.40160) · [PDF](https://arxiv.org/pdf/2612.40160) · [HF](https://huggingface.co/papers/2612.40160)

Ground radar networks supply near-real-time precipitation observations over large areas, providing essential decision support to transportation managers, aviators, hydrologists, and meteorologists across the contiguous United States (CONUS). For practical reasons, raw radar observations are processed into gridded datasets that enable additional applications to hydrologic modeling, water balance studies, and forecast…

## 26. SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reinforcement learning
- 作者：Xunzhi Zheng, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40950) · [PDF](https://arxiv.org/pdf/2612.40950) · [HF](https://huggingface.co/papers/2612.40950)

Robust 4D reconstruction and tracking are crucial for understanding the dynamic world. While recent feed-forward 4D models scale effectively on synthetic data, adapting them to real-world videos remains largely underexplored. Visual foundation models can provide rich and diverse pseudo-labels from real-world videos to complement training data; however, these labels are inherently noisy, redundant, and unevenly…

## 27. Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers

- 分数：8.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：-
- 作者：Prabal Gupta
- 链接：[arXiv](https://arxiv.org/abs/2612.38874) · [PDF](https://arxiv.org/pdf/2612.38874) · [HF](https://huggingface.co/papers/2612.38874)

Historical archives preserve thousands of diplomatic and personal letters written in substitution ciphers, and many remain unread. Automated decipherment is hard when the ciphertext has no boundaries between cipher elements. It gets harder when one cipher element can stand for more than one letter, several cipher elements can stand for the same letters (homophones), and others stand for no letters at all (nulls and…
