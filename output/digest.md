# 每日 AI 论文

生成时间：2026-12-28 06:34 UTC  ·  共 11 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

- 分数：31.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：reasoning, language model, large language
- 作者：Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo, Jian Luan, Dingkang Liang, Xiang Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.41456) · [PDF](https://arxiv.org/pdf/2612.41456) · [HF](https://huggingface.co/papers/2612.41456)

Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning…

## 2. Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule

- 分数：29.5  ·  HF 赞：35  ·  来源：huggingface
- 兴趣命中：evaluation, language model
- 作者：Chengxiang Huang, Haopeng Zhang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Piotr Koniusz
- 链接：[arXiv](https://arxiv.org/abs/2612.34357) · [PDF](https://arxiv.org/pdf/2612.34357) · [HF](https://huggingface.co/papers/2612.34357)

Muon orthogonalizes momentum so that the norm of each matrix update is fixed by the learning rate and the matrix shape. However, we observe that weight norms keep growing during training while update norms remain nearly constant, so each update moves the weights by a shrinking fraction even at a constant learning rate. We refer to this as implicit step decay: the angular step, i.e., the update norm relative to the…

## 3. Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, language model, large language, spec
- 作者：Debangshu Banerjee, Hrishi Sunder, Changming Xu, Gagandeep Singh
- 链接：[arXiv](https://arxiv.org/abs/2612.39241) · [PDF](https://arxiv.org/pdf/2612.39241) · [HF](https://huggingface.co/papers/2612.39241)

Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed actions, and many offer little guidance after a rejection. This leaves the model with little context for correcting its mistake, often…

## 4. Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface
- 兴趣命中：agent, memory, benchmark, spec, planning
- 作者：Geyi Fan, Yuji Wang, Yi Su, Tong Zhang, Shilin Ma, Mu Lin, Peilang Zou, Yansong Tang
- 链接：[arXiv](https://arxiv.org/abs/2612.37610) · [PDF](https://arxiv.org/pdf/2612.37610) · [HF](https://huggingface.co/papers/2612.37610)

When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic systems remain limited in accounting for interaction history and physical constraints. We introduce Talk2Switch, a benchmark comprising…

## 5. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- 分数：20.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, language model, large language
- 作者：Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.41334) · [PDF](https://arxiv.org/pdf/2612.41334) · [HF](https://huggingface.co/papers/2612.41334)

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework…

## 6. Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, memory, spec, planning
- 作者：Weiyao Zhang, Guojin Zhong, Yue Han, Qirong Wen, Yunbo Tao, Shikun Yang, Conghan Yue, Xingsong Ye, Zhineng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.40783) · [PDF](https://arxiv.org/pdf/2612.40783) · [HF](https://huggingface.co/papers/2612.40783)

Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw…

## 7. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, coding, spec, planning
- 作者：Minghui Guo, Linghao Liu, Meng Luo, Bobo Li, Hao Fei
- 链接：[arXiv](https://arxiv.org/abs/2612.37753) · [PDF](https://arxiv.org/pdf/2612.37753) · [HF](https://huggingface.co/papers/2612.37753)

Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production.…

## 8. Love an Elephant, Write Larger Numbers: Subliminal Traces Carry the Meaning of a Trait

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Keuntae Kim, Beomseok Lee, Yong Suk Choi
- 链接：[arXiv](https://arxiv.org/abs/2612.40074) · [PDF](https://arxiv.org/pdf/2612.40074) · [HF](https://huggingface.co/papers/2612.40074)

Language models leave hidden traces of their traits in data that never mention them. These traces are usually described as statistical patterns with no semantic relation to the trait. Here we show that they carry what the trait means, and that the meaning can be read from the data. We told Qwen3-4B and Llama-3.2-3B that they love one of 28 animals and asked them only to continue lists of three-digit numbers. The…

## 9. Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Shaocong Dong, Xiangjun Gao, Lihe Ding, Ping Yin, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40423) · [PDF](https://arxiv.org/pdf/2612.40423) · [HF](https://huggingface.co/papers/2612.40423)

Coding agents can now write editable CAD programs for 3D scans, yet on thin-walled parts they get the overall shape right and the junctions wrong: where walls, ribs and bosses meet, fillets are left sharp, ribs stop short of their wall, and gussets go missing. Such errors barely change IoU or Chamfer distance, so neither the agent nor standard benchmarks see them. JunctionAgent makes the agent review its model…

## 10. TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory, spec
- 作者：Yufeng Yuan, Shuaiting Li, Jiahao Wang, Jingye Chen, Qiuyu Wang, Hao Ouyang, Yujun Shen, Haibin Shen, Yao Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.35525) · [PDF](https://arxiv.org/pdf/2612.35525) · [HF](https://huggingface.co/papers/2612.35525)

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon…

## 11. HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reasoning, spec
- 作者：Shaocong Dong, Lihe Ding, Feiyu Yao, Chenxiao Yang, Li Yi, Dan Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.40471) · [PDF](https://arxiv.org/pdf/2612.40471) · [HF](https://huggingface.co/papers/2612.40471)

Forecasting hand-object interaction (HOI) in 4D is challenging because severe occlusion and limited HOI annotations make it difficult to learn broad interaction priors from task-specific datasets alone. Meanwhile, large-scale video generation models encode rich semantic and motion regularities, but these priors are not directly accessible for geometry-aware HOI reasoning due to a representation gap between 2D video…
