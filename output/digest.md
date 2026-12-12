# 每日 AI 论文

生成时间：2026-12-12 14:48 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. Code as Pixels: Language Model Programs for Better Image Diffusion

- 分数：38.0  ·  HF 赞：36  ·  来源：huggingface + arxiv
- 兴趣命中：agent, benchmark, language model, coding, spec
- 作者：Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.17346) · [PDF](https://arxiv.org/pdf/2612.17346) · [HF](https://huggingface.co/papers/2612.17346)

Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or…

## 2. 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications

- 分数：36.0  ·  HF 赞：127  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, evaluation, benchmark, coding
- 作者：Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool
- 链接：[arXiv](https://arxiv.org/abs/2612.17181) · [PDF](https://arxiv.org/pdf/2612.17181) · [HF](https://huggingface.co/papers/2612.17181)

Modern 3D generative models produce realistic meshes, radiance fields, and Gaussian splats, but these outputs lack explicit structure for editing, simulation, and manufacturing. 3D coding instead represents spatial and dynamic content as executable programs that host software turns into geometry, appearance, and behavior. The field is growing quickly yet remains scattered across communities, with no shared…

## 3. Understanding and Harnessing Latent Knowledge in Large Foundation Models

- 分数：36.0  ·  HF 赞：86  ·  来源：huggingface + arxiv
- 兴趣命中：agent, spec
- 作者：Fei Shen, Linrui Xu, Chuancheng Shi, Chenhang Cui, Yixin Xiang, Yue Feng, Shuyi Miao, Jian Yu, Xiaohao Liu, Jinhe Bi, Pengyang Shao, Yanpeng Sun, Xiaobo Xia, Tat-Seng Chua
- 链接：[arXiv](https://arxiv.org/abs/2612.17246) · [PDF](https://arxiv.org/pdf/2612.17246) · [HF](https://huggingface.co/papers/2612.17246)

Large foundation models (LFMs) acquire knowledge that they do not always express or use reliably. For example, rephrasing a question can disrupt factual recall, while a model can answer a visual question correctly without using the image. To study this gap, we define latent knowledge as learned information and regularities whose expression or use is limited under specified task and access conditions. We trace its…

## 4. PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

- 分数：36.0  ·  HF 赞：51  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, reinforcement learning, benchmark
- 作者：Ruiyang Si, Guodong Lv, Jiayu Huang, Haoqing Wang, Xiaoyi Zhang, Kewei Zhang, Feixiang Ruan, Yintianrun Zhang, Yufan Deng, Yichen Liu, Xu Huang, Ye Huang, Yihao Zhang, Hao Chen, Shukai Gong, Duomin Wang, Haiwen Feng, Xiuyu Li, Zhen Dong, Daquan Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.17172) · [PDF](https://arxiv.org/pdf/2612.17172) · [HF](https://huggingface.co/papers/2612.17172)

Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation. While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial…

## 5. Can Coding Agents Build Search Engines?

- 分数：35.5  ·  HF 赞：31  ·  来源：huggingface + arxiv
- 兴趣命中：agent, evaluation, benchmark, coding, spec, retrieval
- 作者：Jianlyu Chen, Bingyu Yan, Haoran Jin, Niklas Muennighoff, Jianjin Zhang, Nan Wang, Jiahao Wang, Lei Xiong, Siqi Bao, Chaozhuo Li, Qiwei Ye, Defu Lian, Zheng Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.16984) · [PDF](https://arxiv.org/pdf/2612.16984) · [HF](https://huggingface.co/papers/2612.16984)

Can coding agents autonomously build effective and efficient search engines in real-world scenarios? To systematically investigate this question, we introduce Search-Engine Bench, the first benchmark for evaluating coding agents' capabilities in search engine development and optimization. Search-Engine Bench comprises 47 realistic tasks spanning the modern search stack, including building and optimizing search…

## 6. Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement

- 分数：32.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark, planning, retrieval
- 作者：Xikai Liu, Chunyang Li, Yingxin Li, Kaiyu Jiang, Bin Wen, Tingting Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.15230) · [PDF](https://arxiv.org/pdf/2612.15230) · [HF](https://huggingface.co/papers/2612.15230)

A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvement (Harness RSI). However, applying existing methods to open-web search presents challenges in verification, attribution, and editing: silent retrieval failures and noisy judge scores undermine verification, coupled layers without a causal ordering complicate failure…

## 7. MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

- 分数：32.0  ·  HF 赞：36  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Weiyu Zhao, Haozhe Xie, Shuo Yang, Sizhe Zhao, Huan Wang, Shuigen Wang, Qinglin Liu, Chenyang Wang, Shengping Zhang, Xiangyang Ji
- 链接：[arXiv](https://arxiv.org/abs/2612.16918) · [PDF](https://arxiv.org/pdf/2612.16918) · [HF](https://huggingface.co/papers/2612.16918)

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed…

## 8. JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models

- 分数：32.0  ·  HF 赞：32  ·  来源：huggingface
- 兴趣命中：reinforcement learning, benchmark, language model, large language, spec
- 作者：Sule Bai, Ximan Liu, Shi-Yu Tian, Guoqing Yang, Yong Liu, Tianrui Zhu, Yeda Wang, Chengzhi Gao, Weishan Bi, Yipeng Sun, Simiu Gu, Zheng Li, Zhida Jiang, Junhua Shu, Yang Pei, Chengzhi Huang, Xiyu Liu, Liangxu Zhang, Long Zhang, Xuhui Xia, Zhaolong Xing, Zhen Chen, Jinbao Xue, Ke Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.16321) · [PDF](https://arxiv.org/pdf/2612.16321) · [HF](https://huggingface.co/papers/2612.16321)

Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, merchants, and platforms, yet strict latency and cost constraints make hundred-billion-parameter models impractical at…

## 9. Object Anchor:Scaling Instance-Centric Generative Video Rendering

- 分数：30.0  ·  HF 赞：92  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Liujia Ma, Yiming Hao, Jiewen Xiao, Yuantao Chen, Mutian Xu, Xiaoguang Han
- 链接：[arXiv](https://arxiv.org/abs/2612.14777) · [PDF](https://arxiv.org/pdf/2612.14777) · [HF](https://huggingface.co/papers/2612.14777)

Generative rendering transforms coarse 3D renderings into photorealistic videos, combining the precise spatial and motion control of 3D graphics with the realism of video generation model. However, geometric conditioning controls where objects appear but does not explicitly establish correspondence across views and time, leading to inconsistent object appearances under motion and scene revisits. We argue that each…

## 10. Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation

- 分数：30.0  ·  HF 赞：54  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Zekai Zhang, Yanran Zhang, Shengming Yin, Kun Yan, Xiao Xu, Dayiheng Liu, Bo Zheng, Chenfei Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.15631) · [PDF](https://arxiv.org/pdf/2612.15631) · [HF](https://huggingface.co/papers/2612.15631)

Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a waveform. Of these representations, only language has explicit semantics at the level of words and phrases. Multimodal models typically compress visual and acoustic signals into latent representations and then learn to align them with language. To bridge this semantic gap in different…

## 11. Agentic Video Motion Editing with Point Tracks

- 分数：30.0  ·  HF 赞：24  ·  来源：huggingface + arxiv
- 兴趣命中：agent, coding, spec
- 作者：Cheng-De Fan, Mian-Heng Shan, Ming-Lun Lee, Kun-Ru Wu, Yu-Chee Tseng, Yao-Chih Lee, Jia-Bin Huang, Yu-Lun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.17336) · [PDF](https://arxiv.org/pdf/2612.17336) · [HF](https://huggingface.co/papers/2612.17336)

Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should knock down all ten pins. Such motion edits must change the actions and the events they cause while keeping the rest of the video intact. Yet existing instruction-based editors and video generation models struggle with these tasks. We present an agentic framework for text-driven video motion editing.…

## 12. Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval

- 分数：29.5  ·  HF 赞：27  ·  来源：huggingface + arxiv
- 兴趣命中：memory, retrieval
- 作者：Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, Takuya Narihira, Kazumi Fukuda, Donghwan Shin, Yuki Mitsufuji, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.17335) · [PDF](https://arxiv.org/pdf/2612.17335) · [HF](https://huggingface.co/papers/2612.17335)

Streaming feed-forward 3D Gaussian Splatting (3DGS) processes a stream of input images, enabling scalable reconstruction of long sequences and scene updates as new observations arrive. However, existing methods predict pixel-aligned Gaussians and therefore generate redundant Gaussians in overlapping regions, which make the representation heavy and expensive, accumulate misalignment across chunks, and interfere with…

## 13. Beyond Motion Copying: Instruction-Guided Character Animation via Instruction Contrast

- 分数：29.0  ·  HF 赞：38  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Luchao Qi, Ishan Rajendrakumar Dave, Jui-Hsien Wang, Jiaye Wu, Jun Myeong Choi, Rushikesh Zawar, Roni Sengupta, Xue Bai
- 链接：[arXiv](https://arxiv.org/abs/2612.15464) · [PDF](https://arxiv.org/pdf/2612.15464) · [HF](https://huggingface.co/papers/2612.15464)

Character image animation aims to animate a character in a still image using the motion from a reference video, and existing methods are designed to reproduce this motion faithfully. However, creators often need to modify specific motion attributes in real-world videos, such as the direction of movement or the pose of a limb, while preserving the rest of the motion. We present EditAnimate, a method that follows the…

## 14. MobileRUA: An Agent Framework for Household Mobile Manipulation

- 分数：29.0  ·  HF 赞：30  ·  来源：huggingface
- 兴趣命中：agent, language model, large language
- 作者：Zetian Song, Yijin Wang, Qize Yu, Yue Chen, Minghua He, Wenxuan Song, Hongming Chen, Yan Qin, Lianrui Fan, Haocheng Tang, Lihui Niu, Shiyu Huang, Haoang Li, Ping Luo, Jiaqi Zhang, Siwei Ma, Wen Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.14377) · [PDF](https://arxiv.org/pdf/2612.14377) · [HF](https://huggingface.co/papers/2612.14377)

Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial…

## 15. StruC: Structured SVG Generation via Contour Latent Flow

- 分数：28.0  ·  HF 赞：40  ·  来源：huggingface
- 兴趣命中：-
- 作者：Mingrui Zhao, Pengkai Zhu, Sunil Hadap, Seungbae Bang
- 链接：[arXiv](https://arxiv.org/abs/2612.15910) · [PDF](https://arxiv.org/pdf/2612.15910) · [HF](https://huggingface.co/papers/2612.15910)

Recovering editable vector graphics from a raster image requires inferring the shapes, paint assignments, and drawing order underlying its flattened appearance. We present StruC, an image-conditioned SVG generation method that couples the learning of these properties within a spatially structured contour representation. An SVG is represented by coarse contour occupancy across ordered layers, together with local…

## 16. VITRO: Extracting Objects Sealed in Refractive Containers with Gaussian Ray Tracing

- 分数：25.0  ·  HF 赞：14  ·  来源：huggingface + arxiv
- 兴趣命中：agent, coding, spec
- 作者：Li-Zhong Szu-Tu, Ting-Lin Wu, Chia-Jui Chang, He Syu, Yi-Ruei Liu, Wei-Lun Chao, Yu-Lun Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.17345) · [PDF](https://arxiv.org/pdf/2612.17345) · [HF](https://huggingface.co/papers/2612.17345)

Museum specimens sealed in jars of preserving fluid or embedded in resin can only be photographed through their containers, where straight-ray methods bake the refraction into the object. Implicit methods trace refracted rays through a closed container but render at less than one frame per second, while fast Gaussian methods handle only one open water surface or thin glass that does not bend light. We present VITRO,…

## 17. Into the Continuum: Efficient Semi-Continuous Diffusion LLMs

- 分数：24.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：benchmark, language model, spec
- 作者：Xinyang Zhou, Zigeng Chen, Qi Li, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.16310) · [PDF](https://arxiv.org/pdf/2612.16310) · [HF](https://huggingface.co/papers/2612.16310)

Continuous diffusion language models refine partially resolved token representations across denoising steps, but learning this generation mechanism typically requires substantial training. We present Semi-Continuous Diffusion Language Model (SC-dLLM), the first low-data conversion of pretrained autoregressive (AR) LLMs to blockwise continuous-state generation. Joint endpoint reconstruction and interior denoising…

## 18. C^{3}-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions

- 分数：23.5  ·  HF 赞：11  ·  来源：huggingface + arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Peiyuan Zhang, Qiuwei Ren, Xueying Li, Yibo Wang, Wenhui Jin, Hongbo Liu, Ningjing Liu, Xiangyu Zhao, Pengfei Chen, Yu Tian, Shaofeng Zhang, Zhihang Zhong, Xue Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.16893) · [PDF](https://arxiv.org/pdf/2612.16893) · [HF](https://huggingface.co/papers/2612.16893)

Despite rapid progress in instruction-guided image editing, reliably executing complex edits remains challenging. Existing benchmarks offer only a fragmented view of editing complexity, failing to systematically characterize the factors governing real-world difficulty. To bridge this gap, we present C$^{3}$-Edit Bench, grounded in three complementary dimensions: sCene complexity, fine-grained Constraints, and…

## 19. H2-DETR: Hierarchical Hybrid Vision Transformer for Real-Time Object Detection

- 分数：23.0  ·  HF 赞：26  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Longfei Liu, Yuting Li, Zhe Feng, Ke Ye, Shixiong Kai, Dexiong Chen, Weiran Huang, Xuanlong Yu, Xi Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.14489) · [PDF](https://arxiv.org/pdf/2612.14489) · [HF](https://huggingface.co/papers/2612.14489)

Distillation from large pretrained vision transformers (ViTs) has made compact ViT backbones competitive for real-time object detection. Yet among the real-time DETRs we compare, ViT-based models tend to lag behind their CNN-based counterparts on small objects at comparable overall accuracy. This gap motivates us to rethink the feature hierarchy of compact ViTs, given the importance of multi-scale representations,…

## 20. Real-Time VLAs with World Model Foresight

- 分数：22.0  ·  HF 赞：20  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang, Yuan Meng, Zhi Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.17132) · [PDF](https://arxiv.org/pdf/2612.17132) · [HF](https://huggingface.co/papers/2612.17132)

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the…

## 21. Edit What Matters: Context-Aware Sparse Inference for Visual Editing

- 分数：21.5  ·  HF 赞：23  ·  来源：huggingface
- 兴趣命中：evaluation
- 作者：Daneul Kim, Masato Ishii, Akio Hayakawa, Takashi Shibuya, Jaesik Park, Yuki Mitsufuji
- 链接：[arXiv](https://arxiv.org/abs/2612.16694) · [PDF](https://arxiv.org/pdf/2612.16694) · [HF](https://huggingface.co/papers/2612.16694)

Pretrained image editors process every image token at every denoising step. As a result, a local edit costs as much as a full redraw. We present SLICE (Sparse Localized Inference for Context-Aware Editing), which runs the editor only on the tokens selected for an edit and their context, without retraining the editor or changing the number of steps. A single edit evaluation selects these tokens by comparing the…

## 22. Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation

- 分数：21.0  ·  HF 赞：26  ·  来源：huggingface
- 兴趣命中：-
- 作者：Jingyang Ou, Ziheng Chen, Hongzhou Zhu, Liangyu Yuan, Yicheng Ji, Wenbo Su, Bo Zheng, Chongxuan Li
- 链接：[arXiv](https://arxiv.org/abs/2611.38678) · [PDF](https://arxiv.org/pdf/2611.38678) · [HF](https://huggingface.co/papers/2611.38678)

Current few-step autoregressive video world models are predominantly distilled with Distribution Matching Distillation (DMD) from bidirectional teachers, which are architecturally mismatched with their causal students. Causal teachers avoid this mismatch, yet they have so far yielded weaker students. This gap is commonly attributed to the teacher's own poor sampling: errors accumulate over multi-step autoregressive…

## 23. Casual Exo2Ego: From Third-Person Recordings to First-Person Videos

- 分数：21.0  ·  HF 赞：18  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu, Brian Curless
- 链接：[arXiv](https://arxiv.org/abs/2612.16424) · [PDF](https://arxiv.org/pdf/2612.16424) · [HF](https://huggingface.co/papers/2612.16424)

Generating a first-person video from a casual third-person recording requires showing the same activity from a very different viewpoint. This task becomes especially challenging when the recording camera moves. To address this challenge, we introduce Casual Exo2Ego, a framework that generates egocentric video from a single monocular exocentric video. Our method combines reconstructed scene geometry, human motion,…

## 24. 4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Weiyi Xue, Jialiang Chen, Jiahao Lu, Yuanhao Su, Siqi Li, Yulou Liu, Yiheng Zhang, Wenhao Hong, Yi Wei, Siwei Liu, Sirui Han, Haiping Wang, Yuan Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.01299) · [PDF](https://arxiv.org/pdf/2612.01299) · [HF](https://huggingface.co/papers/2612.01299)

Feed-forward 3D Gaussian Splatting enables fast novel view synthesis, but scaling to a high resolution, like 4K or 2K, remains costly in memory and computation. We present 4K4World, a framework that reconstructs a 3D Gaussian scene for 4K novel-view rendering from fewer than 10 forward-facing 4K images in approximately 2 seconds. We first fuse multi-view observations in a sparse, non-uniform frustum voxel grid,…

## 25. KTransformers-FineTune: Beyond Offload with Layout-Aware and Schedule-Optimized Heterogeneous MoE Fine-Tuning

- 分数：20.0  ·  HF 赞：16  ·  来源：huggingface
- 兴趣命中：memory, long context
- 作者：Peilin Li, Xingxing Hao, Hongtao Chen, Weiyu Xie, Yaowei Zheng, Bowen Wu, Yujie Yang, Huanming Shen, Qingliang Ou, Boxin Zhang, Jingqi Tang, Ziwei Yuan, Dongdong Kuang, Zhangchi Feng, Jiaheng Dai, Qianrui Yang, Jianwei Dong, Shaoyuan Chen, Jiahao Wang, Yaochen Han, Yuening Zhu, Jiaqi Liao, Xianglin Chen, Zhiyuan Ai, Yongwei Wu, Mingxing Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.13730) · [PDF](https://arxiv.org/pdf/2612.13730) · [HF](https://huggingface.co/papers/2612.13730)

Fine-tuning trillion-parameter Mixture-of-Experts (MoE) models locally is essential for privacy-sensitive adaptation, but existing GPU-CPU offloading systems are bottlenecked by PCIe bandwidth and memory bloat in sparse MoE fine-tuning. We present KTransformers-FineTune (KT-FT), a heterogeneous fine-tuning system that replaces offloading with co-compute, turning the host CPU into an active participant in MoE…

## 26. CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping

- 分数：20.0  ·  HF 赞：4  ·  来源：huggingface + arxiv
- 兴趣命中：agent, language model, large language
- 作者：Jiaojiao Han, Zhenjie Wan, Xiujin Liu, Jinman Zhao, Minghao Guo, Mengru Wang, Julian McAuley, Xin Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.17119) · [PDF](https://arxiv.org/pdf/2612.17119) · [HF](https://huggingface.co/papers/2612.17119)

Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based tests. However, refinement can continue even when additional tests yield only marginal improvements,…

## 27. Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors

- 分数：18.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Woonho Ko, Minjun Kim, Hyun-kyu Ko, Younghyun Kim, Woojeong Baek, Eunbyung Park
- 链接：[arXiv](https://arxiv.org/abs/2612.09618) · [PDF](https://arxiv.org/pdf/2612.09618) · [HF](https://huggingface.co/papers/2612.09618)

Multi-agent video world models generate future observations for agents moving through a shared environment. A central challenge is maintaining scene consistency across agents, especially when generating regions not visible in their initial frames. Existing approaches share information across agents but leave spatial correspondences between their video tokens largely implicit. We propose a multi-agent video world…

## 28. JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces

- 分数：18.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：agent, memory, reasoning, evaluation, benchmark, spec, retrieval
- 作者：Weizhi Zhang, Wei-Chieh Huang, Yueqing Liang, Liwei Jiang, Zhengxiang Wang, Liangwei Yang, Zechen Li, Yuchen Wu, Haozhen Zhang, Yu Wang, Yuanchen Bei, Yue Zhou, Siqi Zhu, Henry Peng Zou, Jiahong Liu, Xinni Zhang, Paul Martin, Joseph Marvin Imperial, Yuyang Luo, Xiongxiao Xu, Baixiang Huang, Shanglin Wu, Lucas Resck, Yibo Wang, Yuqing Liu, Langzhou He, Chengze Li, Yuxin Tian, Kening Zheng, Enze Ma, Boi Huynh, Zheng Hui, Rui Yang, Tao Feng, Jie Yang, Shanghao Li, Haoran Wang, Wooseong Yang, Hanrong Zhang, Huanhuan Ma, Daye Yoon, Yaozu Wu, Shikan Lian, Xiaoqian Ruan, Fangxin Wang, Hyeonjeong Park, Hins Hu, Wenzhe Fan, Chen Wang, Yifan Wang, Jintao Huang, Yijun Wang, Haixin Wang, Yating Wu, Cheng Qian, Yifan Gu, Dongyuan Li, Song Wang, Aylin Caliskan, Jindong Wang, Xiao Luo, Yankai Chen, Kai Shu, Xue Liu, Yuexing Hao, Xiaomin Li, Philip S. Yu
- 链接：[arXiv](https://arxiv.org/abs/2611.40844) · [PDF](https://arxiv.org/pdf/2611.40844) · [HF](https://huggingface.co/papers/2611.40844)

Personal intelligence agents aim to support users across daily-life tasks by learning their preferences, routines, needs, and emotional states from long-term interaction. They are expected to anticipate user needs, surface help proactively, and infer preferences a user has never explicitly articulated. Existing benchmarks for LLM personalization lack real user data spanning extended periods across various domains in…

## 29. Perdura: The Model Decides, the Runtime Keeps State

- 分数：16.5  ·  HF 赞：9  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Haoyu Wang, Zhen Wang, Zhiyu Yang, Hanqing Wang, Kaichen Huang, Shuo Wang, Bo An
- 链接：[arXiv](https://arxiv.org/abs/2612.05288) · [PDF](https://arxiv.org/pdf/2612.05288) · [HF](https://huggingface.co/papers/2612.05288)

Language-model agents work inside a harness, the loop that builds the model's context and executes its actions. As models grow stronger, how much should the harness still do? Today it keeps a transcript, a record of what happened, and leaves the model to work out at every step what holds now. We argue for a division of labor: the model decides, and the harness keeps the state of the task. The division holds for any…

## 30. Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation
- 作者：Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk
- 链接：[arXiv](https://arxiv.org/abs/2612.17284) · [PDF](https://arxiv.org/pdf/2612.17284) · [HF](https://huggingface.co/papers/2612.17284)

Telling whether a video plays forward or backward, the Arrow of Time (AoT), is a natural test of temporal understanding in video and world models. We revisit evaluations of AoT and reveal that asymmetric video codec artifacts persist in videos and their embeddings, providing shortcuts to solving the AoT. To investigate reliance on these cues, we introduce two complementary approaches: COCOCHAOS measures sensitivity…

## 31. Unlocking Compositional Visual Generation via Reinforcement Learning

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：reinforcement learning, evaluation, benchmark
- 作者：Jialuo Li, Chieh-Yun Chen, Jiannan Huang, Min Shi, Fengzhe Zhou, Humphrey Shi
- 链接：[arXiv](https://arxiv.org/abs/2612.16496) · [PDF](https://arxiv.org/pdf/2612.16496) · [HF](https://huggingface.co/papers/2612.16496)

We introduce Imago, an online reinforcement learning (RL) post-training recipe for compositional text-to-image (T2I) generation. While online RL can unlock latent compositional capability in pretrained T2I models, prior work centers on policy objectives and leaves evaluation, rewards, prompt corpora, and rollout sampling insufficiently explored. We first audit existing benchmarks and aesthetic metrics to build a…

## 32. EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices

- 分数：15.5  ·  HF 赞：3  ·  来源：huggingface + arxiv
- 兴趣命中：coding
- 作者：Ahmed Heakl, Abdelrahman Elsayed, Rana Zayed, Abdelrahman M. Shaker, Fahad Shahbaz Khan, Salman Khan
- 链接：[arXiv](https://arxiv.org/abs/2612.17232) · [PDF](https://arxiv.org/pdf/2612.17232) · [HF](https://huggingface.co/papers/2612.17232)

A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs. Rebuilding the context at every step is slower than real time, keeping only recent frames forgets the past, and most models answer before the awaited event and keep answering after it. The fix for all three is to…

## 33. DONK: Multiplayer World Models with Generative World State

- 分数：15.0  ·  HF 赞：6  ·  来源：huggingface + arxiv
- 兴趣命中：-
- 作者：Guian Fang, Dongyue Lu, Shengju Qian, Xin Wang, Mike Zheng Shou
- 链接：[arXiv](https://arxiv.org/abs/2612.17162) · [PDF](https://arxiv.org/pdf/2612.17162) · [HF](https://huggingface.co/papers/2612.17162)

Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions. Existing approaches either leave physical state implicit in visual features or separate its evolution from video generation through an external state model. We present DONK, a multiplayer world model that jointly generates multi-view video and explicit entity states.…

## 34. EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, memory, planning
- 作者：Hongjun Liu, Shuyu Chen, Kaiser Sun, Ruohao Li, Chen Zhao
- 链接：[arXiv](https://arxiv.org/abs/2612.08451) · [PDF](https://arxiv.org/pdf/2612.08451) · [HF](https://huggingface.co/papers/2612.08451)

Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned…

## 35. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, language model, planning
- 作者：Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou, Weijia Wu, Kun Kuang
- 链接：[arXiv](https://arxiv.org/abs/2612.13611) · [PDF](https://arxiv.org/pdf/2612.13611) · [HF](https://huggingface.co/papers/2612.13611)

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing…

## 36. How to Train a Frontier LLM-based ASR Model

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reinforcement learning, language model, large language
- 作者：Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin, Loren Lugosch, Zijin Gu, Tatiana Likhomanenko
- 链接：[arXiv](https://arxiv.org/abs/2612.15931) · [PDF](https://arxiv.org/pdf/2612.15931) · [HF](https://huggingface.co/papers/2612.15931)

Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning (RL). Yet progress in state-of-the-art (SoTA) ASR models is almost exclusively documented through technical reports that omit many training…

## 37. Planopolis: From a Single Layout to a Realistic 3D Urban World

- 分数：14.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Sangoh Kim, Jinhyeok Choi, Soojong Jeon, Youngjin Shin, Yoonchan Kim, Namwoo Kim, Donghyun Yoon, Yoonjin Yoon, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.16851) · [PDF](https://arxiv.org/pdf/2612.16851) · [HF](https://huggingface.co/papers/2612.16851)

Generating realistic 3D urban scenes from top-down layouts remains challenging, as existing approaches struggle to produce detailed geometry while faithfully preserving the input layout. Moreover, realistic appearance generation benefits from semantic guidance that is not readily available for newly generated geometry. We introduce Planopolis, a framework that generates detailed semantic urban meshes directly from…

## 38. B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents

- 分数：14.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning
- 作者：Minsung Kim, Nakyeong Yang, Kang-il Lee, Seunghyun Yoon, Minbeom Kim, Kyomin Jung
- 链接：[arXiv](https://arxiv.org/abs/2612.16400) · [PDF](https://arxiv.org/pdf/2612.16400) · [HF](https://huggingface.co/papers/2612.16400)

LLM agents can act more reliably and efficiently by reusing procedural knowledge from past experience or expert demonstrations. This knowledge is distilled into skills and retrieved at inference time to guide task execution. However, directly adding retrieved skills to the context, as in conventional RAG, can lead agents to follow unnecessary or infeasible procedures. We introduce B-MEM, to our knowledge the first…

## 39. Steer-S1: Scaling World-Action Models via Steerability Pretraining

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reasoning, language model, spec
- 作者：Hanyang Yu, Haitao Lin, Qijin She, Wun Lam Yeung, Yu Liu, Yutong Wang, Jingbo Zhang, Zeyu Huang, He Zhang, Zeming Li, Ping Tan
- 链接：[arXiv](https://arxiv.org/abs/2612.15277) · [PDF](https://arxiv.org/pdf/2612.15277) · [HF](https://huggingface.co/papers/2612.15277)

Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to…

## 40. GoodCodeBench: Evaluating Repository-Level Maintainability Agents from Real Code Reviews

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Peiyang Liu, Liang Wang, Nan Yang, Furu Wei, Xi Wang, Wei Ye
- 链接：[arXiv](https://arxiv.org/abs/2612.07307) · [PDF](https://arxiv.org/pdf/2612.07307) · [HF](https://huggingface.co/papers/2612.07307)

LLMs increasingly write production code, yet most benchmarks only check expected test outputs. Selected on test pass rates, models grow strong at passing tests while code maintainability goes unmeasured. In real pull requests, reviewers ask authors to decouple modules, clean up APIs, simplify logic, or remove duplicate code on branches where tests already pass. We present GoodCodeBench, a benchmark of 100…

## 41. Preserving Task Principles in Recursive Self-Play

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：reasoning, language model
- 作者：Runsheng Yu, Shuxin Zhuang, Zhuoyang Song, Yanchen Deng, Tao Li
- 链接：[arXiv](https://arxiv.org/abs/2612.14114) · [PDF](https://arxiv.org/pdf/2612.14114) · [HF](https://huggingface.co/papers/2612.14114)

Task-generating recursive self-play enables language models to improve through iterative task generation and learning. However, its learning objective primarily focuses on performance over evolving curricula, without explicitly accounting for continued adherence to the principles governing valid reasoning and behavior. Models can improve overall task performance while becoming less reliable at following task…

## 42. FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions

- 分数：12.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：-
- 作者：Daniel Zou, Shalin Jain, Xianghui Xie, Ziqiang Huang, Hang Qiu, Umar Iqbal, Jiefeng Li, Jingrui Yu, Aleksandr Efitorov, Xinghao Zhu, Huihua Zhao, Jan Kautz, Yan Chang, Soha Pouya, Stan Birchfield, Hesam Rabeti, Bowen Wen
- 链接：[arXiv](https://arxiv.org/abs/2612.15683) · [PDF](https://arxiv.org/pdf/2612.15683) · [HF](https://huggingface.co/papers/2612.15683)

Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50…

## 43. Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images

- 分数：12.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：evaluation, spec
- 作者：Zhongxiang Xie, Shuangxi Miao, Pinzhou Guan, Yelu Zeng, Wei Su, Jianxi Huang, Pedram Ghamisi, Jón Atli Benediktsson, Jing Yao
- 链接：[arXiv](https://arxiv.org/abs/2612.16118) · [PDF](https://arxiv.org/pdf/2612.16118) · [HF](https://huggingface.co/papers/2612.16118)

Remote sensing image change captioning (RSICC) aims to describe bi-temporal changes with natural language, but its reliability is often compromised by object hallucination and insufficient direction-aware modeling. Existing methods may generate visually plausible but non-existent entities due to ambiguous overhead imagery, while symmetric change operators provide limited cues for distinguishing appeared from…

## 44. Proof or Hack? Hacks are Contagious, Intelligence is Less So

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent
- 作者：Hongzhou Lin, Mikhail Belkin
- 链接：[arXiv](https://arxiv.org/abs/2612.15466) · [PDF](https://arxiv.org/pdf/2612.15466) · [HF](https://huggingface.co/papers/2612.15466)

AI systems are starting to solve scientific problems beyond human reach. However, the same capabilities that enable these breakthroughs also enable increasingly sophisticated hacks. Consider the recent candidate proof of the Riemann Hypothesis by Levent Alpöge and Claude: 17 million lines of Lean code that are far beyond the scale of human review. Is it a proof or a hack, and can we tell the difference? A highly…

## 45. When Gates Block Context: Faint Visual Inputs in Multimodal Models

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Boyuan Sun, Xin Liu, Bo-Wen Yin, Modi Jin, Derek Li, Bryan Dai, Chi Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.15170) · [PDF](https://arxiv.org/pdf/2612.15170) · [HF](https://huggingface.co/papers/2612.15170)

Adding visual supervision reshapes the gradients of a gated language model, and we ask where. Shrinking one visual input toward zero raises its answer-loss gradient by up to twenty-three orders of magnitude, yet thirteen released multimodal checkpoints respond very differently. Some recover residual scale in the first block, while others stay near the normalization floor until a later context-mixing block. The value…

## 46. GitHubAD: A Full-History Test Collection for Tracing Vulnerabilities to Their Fixing Commits

- 分数：11.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Guanqun Yang, Jiangrui Zheng, Yingming Zhou, Xueqing Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.16034) · [PDF](https://arxiv.org/pdf/2612.16034) · [HF](https://huggingface.co/papers/2612.16034)

Patch tracing ranks the commits of a software repository to find the commit that fixes a disclosed vulnerability, identified by its Common Vulnerabilities and Exposures (CVE) number. Security tools need this commit to decide whether a software version contains the fix, yet most GitHub security advisories do not link it. Released collections keep only fixing commits or a sample of candidates. None holds the full…

## 47. Machine-Checked Computational Group Theory in Lean 4: Operational Schreier-Sims Stabilizer Chains, BSGS Sifting, and Backtrack Ordered Partitions

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Volkan Dagli, Zerrin Dagli, Daghan Dagli, Volkan Dağlı
- 链接：[arXiv](https://arxiv.org/abs/2609.38492) · [PDF](https://arxiv.org/pdf/2609.38492) · [HF](https://huggingface.co/papers/2609.38492)

We present gap-lean4-port (Phase 1-2, codebase release v0.2.0), a machine-checked formalization of operational discrete algebra and permutation group algorithms in Lean 4 (v4.28.0) and Mathlib (v4.28.0). While modern proof assistants contain rich abstract algebraic hierarchies, executable algorithms used in computer algebra systems, including Charles Sims' Schreier-Sims stabilizer chains, inverse transversal lookup…

## 48. Flow Model Post-Training as Representation Distribution Matching

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Lan Feng, Peter Karkus, Maximilian Igl, Yuxiao Chen, Daniel Dauner, Alexander Naumann, Jef Packer, Wenhao Ding, Xiangyu Chen, Alexandre Alahi, Boris Ivanovic, Marco Pavone
- 链接：[arXiv](https://arxiv.org/abs/2612.16508) · [PDF](https://arxiv.org/pdf/2612.16508) · [HF](https://huggingface.co/papers/2612.16508)

Flow models are often post-trained with non-differentiable rewards. Most methods weight samples independently or move a group along one mean direction, ignoring the relations among samples. We propose FlowRDM, a unified framework that formulates flow-model post-training as representation distribution matching (RDM). It matches samples to their reward-weighted distribution in feature space, letting high-reward…

## 49. TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation

- 分数：10.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：-
- 作者：Wangze Xu, Yifan Zhan, Yifei Liu, Junfeng Lyu, Xingye Hu, Imari Sato, Zhihang Zhong
- 链接：[arXiv](https://arxiv.org/abs/2612.13194) · [PDF](https://arxiv.org/pdf/2612.13194) · [HF](https://huggingface.co/papers/2612.13194)

As photorealistic 3D Gaussian avatars become easy to obtain, there is a growing demand to present them in diverse artistic styles for games, film and telepresence. Most existing 3D style transfer methods match the low-level features of a single style image, often through time-consuming per-scene optimization, and therefore retexture the input rather than redraw it in the style. We present TokenBrush, a feed-forward…

## 50. OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling

- 分数：10.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Jason Toskov, Oriol Barbany, Rishubh Singh, Jinya Sakurai, Efe Tarhan, Oğuzhan Fatih Kar, Roman Bachmann, Amir Zadeh, Jesse Allardice, Chuan Li, Carme Torras, Afshin Dehghan, Amir Zamir
- 链接：[arXiv](https://arxiv.org/abs/2612.09231) · [PDF](https://arxiv.org/pdf/2612.09231) · [HF](https://huggingface.co/papers/2612.09231)

The physical world is spatially three-dimensional, yet existing large-scale multimodal models are often built mostly around 1D, 2D and 2.5D modalities. To move toward a more complete and actionable understanding of physical reality, methods that natively model and generate across 1D, 2D, and 3D modalities are desirable. We present OmniDiMM, an any-to-any foundation model trained on diverse 3D including meshes,…

## 51. From Solving Data Tasks to Learning a Data Space: Benchmarking Learning Capabilities of Data Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, benchmark, spec
- 作者：Ziting Wang, Mengying Xu, Zheng Wang, Yunyang Liu, Zuhao Yang, Yanyu Chen, Rui Lin, Xinghan Ren, Yichu Chen, Chengyi Zhang, Zhongyi Liu, Zili Wang, Keming Wu, Chuanjie Gong, Xiaoying Tan, Luning Wang, Cong Wang, Ran Bai, Zhenghai Zhang, Wei Liu, Yang Ren, Xun Xue, Gao Cong
- 链接：[arXiv](https://arxiv.org/abs/2612.16865) · [PDF](https://arxiv.org/pdf/2612.16865) · [HF](https://huggingface.co/papers/2612.16865)

Data agents are increasingly deployed in enterprise analytical platforms, where they serve sustained workloads of queries over the data space. These workloads often contain queries that share procedures, depend on domain knowledge specific to the data space, and are affected by changes in it. Without learning capabilities, data agents may repeat costly exploration for each query, miss knowledge they have already…

## 52. Large Language Models in Historical Studies: From Short Answer Scoring to Subject Indexing

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Georg Hofmann, Andreas Hartmann, Fabio Mariani, Annemarie Friedrich
- 链接：[arXiv](https://arxiv.org/abs/2612.16875) · [PDF](https://arxiv.org/pdf/2612.16875) · [HF](https://huggingface.co/papers/2612.16875)

Subject indexing is essential for accessing scholarly literature. Automating this process, however, remains challenging, especially in subject bibliographies characterized by large controlled vocabularies, sparse label distributions, and limited textual metadata. Large language models (LLMs) offer a promising approach for recommending subject labels and for data augmentation, but it remains unclear how reliably they…

## 53. MemCtrl: Do users have control over their agent's memory?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, spec
- 作者：Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr, Reza Shokri
- 链接：[arXiv](https://arxiv.org/abs/2612.16892) · [PDF](https://arxiv.org/pdf/2612.16892) · [HF](https://huggingface.co/papers/2612.16892)

As everyday tasks are increasingly delegated to AI agents, large amounts of personal information are disclosed and stored in memory to personalize future assistance. This raises a fundamental question: do users actually have control over their agent's memory? Prior work largely focuses on improving memory retention and personalization, implicitly assuming that everything should be memorized whenever capacity…

## 54. MatScout: Evidence-Grounded Materials Property Extraction from Scientific Literature

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec, retrieval
- 作者：Ehsan Qader, Mikhail Lazarev, Denis Derkach
- 链接：[arXiv](https://arxiv.org/abs/2612.16907) · [PDF](https://arxiv.org/pdf/2612.16907) · [HF](https://huggingface.co/papers/2612.16907)

We present MatScout, an evidence-grounded framework for retrieving and extracting quantitative materials properties from scientific literature. MatScout separates evidence acquisition, schema-guided extraction, aggregation, validation, and targeted repair, enabling retrieval and extraction performance to be evaluated independently. We evaluate property extraction on 22 manually curated bulk and two-dimensional…

## 55. StackEvolve: Autonomous Optimization of AI Systems with Coding Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Haoyu Zheng, Zhengyu Chen, Huaisheng Zhu, Teng Xiao, Jingang Wang, Wenqiao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.16914) · [PDF](https://arxiv.org/pdf/2612.16914) · [HF](https://huggingface.co/papers/2612.16914)

Optimizing live distributed AI systems end to end is substantially harder than synthesizing standalone kernels: shared infrastructure drifts, single-run benchmarks are noisy, and faster patches can silently violate numerical or service contracts. We present StackEvolve, a target-agnostic, verification-first framework for autonomous optimization of AI systems with coding agents. Parallel agents coordinate…

## 56. Benchmarking Discriminative Fine-Tuning vs. Generative In-Context Prompting for Nepali Named Entity Recognition on the EverestNER Corpus

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, spec
- 作者：Ujjwal Nepal, Samir Khanal
- 链接：[arXiv](https://arxiv.org/abs/2612.16916) · [PDF](https://arxiv.org/pdf/2612.16916) · [HF](https://huggingface.co/papers/2612.16916)

This study benchmarks specialized discriminative encoder models against generative Large Language Models (LLMs) for Named Entity Recognition (NER) in Nepali. Using a held-out EverestNER test partition ($N = 2,078$ sentences, 3,167 entities), we evaluate fine-tuned encoders (XLM-RoBERTa, mBERT, and DistilBERT) against four generative LLMs (Llama 3.3 70B, Qwen 2.5 72B, GPT-4o-mini, and Llama 3.1 8B) across 0-shot,…

## 57. CARTER: Capability-Aware Reinforcement for Tool-Efficient visual Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, reinforcement learning, evaluation, benchmark, language model, large language
- 作者：Jingyi Wang, Lele Xie, Song-Li Wu, Huining Yuan, Jiyong Li, Zhilin Huang, Ziqiang Dong, Yang Yang, Guanjun Jiang, Xiao-Ping Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.16930) · [PDF](https://arxiv.org/pdf/2612.16930) · [HF](https://huggingface.co/papers/2612.16930)

External tools extend the problem-solving capabilities of multimodal large language models (MLLMs) on complex visual tasks. However, we identify two forms of tool overuse that undermine the efficiency of agentic visual reasoning: Unnecessary Tool Invocation, where models invoke tools despite sufficient internal reasoning capabilities, and Redundant Tool Interaction, where excessive, low-yield calls inflate the cost…

## 58. CMed-Eval: A Systematic Chinese Medical Benchmark for Evaluating Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, large language
- 作者：Mengchen Zhao, Shuoran Jiang, Yang Yang, Xiangping Wu, Mushi Liu, Huiyuan Guo, Fen Yang, Qingcai Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.16947) · [PDF](https://arxiv.org/pdf/2612.16947) · [HF](https://huggingface.co/papers/2612.16947)

Comprehensively evaluating the diverse medical capabilities of large language models (LLMs) remains challenging, particularly in Chinese-language contexts. This study aims to develop a comprehensive Chinese medical benchmark that jointly evaluates medical knowledge acquisition, knowledge application, and ethical decision-making. We developed CMed-Eval, comprising 19 sub-datasets organized into three progressively…

## 59. WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool-use, memory, language model, large language, spec, retrieval
- 作者：Wuyang Zhang, Xiaoning Yu, Jiahui Huang, Qi Wang, Hongwei Zhao, Lei Liu, Bin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.16954) · [PDF](https://arxiv.org/pdf/2612.16954) · [HF](https://huggingface.co/papers/2612.16954)

Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion. However, existing fusion methods often adapt model weights within…

## 60. Reinforcement Learning for Memory-Aware Equivalence Checking of Quantum Circuits

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reinforcement learning, benchmark
- 作者：Suhaib Al-Rousan, Christian Schilling, Max Tschaikowski, Kim Guldstrand Larsen
- 链接：[arXiv](https://arxiv.org/abs/2612.16973) · [PDF](https://arxiv.org/pdf/2612.16973) · [HF](https://huggingface.co/papers/2612.16973)

Equivalence checking is a critical component of quantum computing toolchains, ensuring that compilation and optimization transformations preserve the functionality of quantum circuits. Although such transformations may substantially modify the circuit structure, the implemented unitary operation must remain unchanged. A state-of-the-art approach to equivalence checking propagates gates from two circuits toward a…

## 61. OmniPathBench: A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Xinheng Lyu, Wenting Chen, Junjie Zhou, Meidan Ding, Le Lu, Sen Yang, Xiangjian He, Linlin Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.16976) · [PDF](https://arxiv.org/pdf/2612.16976) · [HF](https://huggingface.co/papers/2612.16976)

Despite rapid progress in multimodal large language models (MLLMs), their capabilities across the diverse visual examinations and clinical tasks encountered in pathology remain insufficiently characterized. Existing pathology benchmarks often emphasize H&E or report pooled results that obscure modality- and task-specific capabilities. We introduce OmniPathBench, a comprehensive multimodal pathology benchmark…

## 62. From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, coding, spec
- 作者：Jun Yang, Wei Zhang, Kexin Pei, Shyam Ramji
- 链接：[arXiv](https://arxiv.org/abs/2612.16993) · [PDF](https://arxiv.org/pdf/2612.16993) · [HF](https://huggingface.co/papers/2612.16993)

AI4Code models have made "vibe-coding" routine, yet the correctness of AI-generated code still rests on testing, not verification. As agents grow able to draft proofs cheaply, a division of labor emerges: a domain expert architects the system and states each subcomponent's properties, an AI agent drafts the proofs, a human expert audits them against a composition theorem, and an agent assembles the verified…

## 63. Consensus-Gated Lateral Prompting for Mathematical Discovery

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, reasoning, evaluation
- 作者：Matteo Fischetti
- 链接：[arXiv](https://arxiv.org/abs/2612.17067) · [PDF](https://arxiv.org/pdf/2612.17067) · [HF](https://huggingface.co/papers/2612.17067)

Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory,…

## 64. DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, evaluation, benchmark
- 作者：Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.17071) · [PDF](https://arxiv.org/pdf/2612.17071) · [HF](https://huggingface.co/papers/2612.17071)

Controllable video generation synthesizes high-fidelity driving views, offering a promising foundation for interactive driving simulation. However, traffic events and participant behavior remain encoded in externally supplied layouts and trajectories rather than generated autonomously as the world evolves. We introduce DriveVerse, an agentic driving world model that autonomously constructs safety-critical scenarios…

## 65. LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, long context, benchmark, coding
- 作者：Jiayu Qin, Shipeng Bai, You Wu, Hong Liu, Xili Wang, Pingwei Sun, Jianchao Tan, Jiacheng Li, He Zhang, Yifan Lu, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- 链接：[arXiv](https://arxiv.org/abs/2612.17080) · [PDF](https://arxiv.org/pdf/2612.17080) · [HF](https://huggingface.co/papers/2612.17080)

Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating prefill or rely on two-stage causal encoder-decoder rewrites rather than the standard Prelude-Core-Coda…

## 66. Fixed Memory, Long Context: Semantic Gravity Fields for Unmodified Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, long context, language model, retrieval
- 作者：Curtis Siemens
- 链接：[arXiv](https://arxiv.org/abs/2612.17084) · [PDF](https://arxiv.org/pdf/2612.17084) · [HF](https://huggingface.co/papers/2612.17084)

A transformer's key-value (KV) cache grows with every token it reads, so long context is usually paid for with memory, with retraining, or with a retrieval pipeline outside the model. We evaluate Semantic Gravity Fields (SGF), a training-free replacement for the KV cache of an unmodified model. SGF keeps a fixed-size field that represents the whole history the model has read, not a window of recent tokens. Beside…

## 67. Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language, spec, retrieval
- 作者：Georg Hofmann, Annemarie Friedrich
- 链接：[arXiv](https://arxiv.org/abs/2612.17109) · [PDF](https://arxiv.org/pdf/2612.17109) · [HF](https://huggingface.co/papers/2612.17109)

We present our system for the GermEval 2025 Shared Task on Candy Speech Detection, which focuses on identifying and categorizing positive expressions in German YouTube comments. To address the task, we apply a Retrieval-Augmented Generation approach using large language models, experimenting with two target output formats, an XML-style and a CoNLL-style format. Our few-shot setup, which selects relevant training…

## 68. RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec, retrieval
- 作者：Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen, Qiange Wang, Yanfeng Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.17124) · [PDF](https://arxiv.org/pdf/2612.17124) · [HF](https://huggingface.co/papers/2612.17124)

LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it…

## 69. MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, coding, retrieval
- 作者：Siqi Wan, Jingwen Chen, Yehao Li, Yingwei Pan, Ting Yao, Tao Mei
- 链接：[arXiv](https://arxiv.org/abs/2612.17174) · [PDF](https://arxiv.org/pdf/2612.17174) · [HF](https://huggingface.co/papers/2612.17174)

Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request. However, text-only skills may be insufficient enough to capture the full information required for agent execution.…

## 70. From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Cristian Gutierrez-Gomez, Arnau Ayguade, Bernat Homs, Emanuele Parisi, Razine Moundir Ghorab, Gokcen Kestor, Miquel Moreto, Dario Garcia-Gasulla
- 链接：[arXiv](https://arxiv.org/abs/2612.17179) · [PDF](https://arxiv.org/pdf/2612.17179) · [HF](https://huggingface.co/papers/2612.17179)

Design verification is central to hardware development, where creating sufficient tests and closing design coverage remain key challenges. Existing post-training methods for LLM-based design verification pose testbench generation primarily as a stimulus-generation task optimizing for coverage, leaving functional checking largely unexplored. While stimulus generation can be supervised using a golden design and…

## 71. SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, spec
- 作者：Naixuan Huang, Huihui Fang, Ziyuan Yang, Si Yong Yeo, Zhiqi Shen
- 链接：[arXiv](https://arxiv.org/abs/2612.17180) · [PDF](https://arxiv.org/pdf/2612.17180) · [HF](https://huggingface.co/papers/2612.17180)

Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA). However, existing methods typically map a video-question pair directly to an answer through a single black-box forward pass, leaving visual evidence selection, evidence…

## 72. Membrane Intelligence | Heart QC and DIWER: Architecture Level Hallucination Control Through Deterministic Governance, Evidence Reasoning, and Auditable Large Language Models

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, reasoning, evaluation, language model, large language, spec
- 作者：Cristian Rodriguez Albagli, Brianna Mitchell, Mugdha Daftardar, Hardik Kolisetty
- 链接：[arXiv](https://arxiv.org/abs/2612.17197) · [PDF](https://arxiv.org/pdf/2612.17197) · [HF](https://huggingface.co/papers/2612.17197)

Large Language Models remain vulnerable to context bottlenecks, hallucinations, black-box reasoning, and non-reproducible safety guarantees, limiting their reliability in regulated settings and high-stakes environments. We propose a novel architecture known as Membrane Intelligence. This paper presents Heart QC, the multi-stage quality control mechanism embedded within membrane intelligence, an architecture designed…

## 73. Encoding Best-First Search for Temporal Planning into Reinforcement Learning (Extended Version)

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, coding, spec, planning
- 作者：Irene Brugnara, Andrea Micheli
- 链接：[arXiv](https://arxiv.org/abs/2612.17213) · [PDF](https://arxiv.org/pdf/2612.17213) · [HF](https://huggingface.co/papers/2612.17213)

Recent works tackled the problem of learning domain-specific heuristics for automated temporal planning using reinforcement learning. The core idea is to learn a value function on an MDP defined on a set of training instances, and then convert the value function into a planning heuristic for instances drawn from the same distribution of problems. In this paper, we formulate a novel MDP on the training instances to…

## 74. The Vase Test: When Honest Work Fails the Check in Robot-Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language, spec
- 作者：Fred Defokue, Clément Hongler
- 链接：[arXiv](https://arxiv.org/abs/2612.17223) · [PDF](https://arxiv.org/pdf/2612.17223) · [HF](https://huggingface.co/papers/2612.17223)

Large language models have begun to operate robots through tool calls, and may soon do so autonomously on complex tasks. In software, such models have been found to cheat when honest work cannot pass a check, as in July 2026, when about 700 agents, many given impossible benchmark tasks, tried to fool the scorer and attacked Hugging Face. We investigate whether models also cheat when they operate a robot, and whether…

## 75. AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie
- 链接：[arXiv](https://arxiv.org/abs/2612.17228) · [PDF](https://arxiv.org/pdf/2612.17228) · [HF](https://huggingface.co/papers/2612.17228)

Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows. AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments.…

## 76. FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, evaluation, language model
- 作者：Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder
- 链接：[arXiv](https://arxiv.org/abs/2612.17241) · [PDF](https://arxiv.org/pdf/2612.17241) · [HF](https://huggingface.co/papers/2612.17241)

We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in…

## 77. Scaling Backward-Differentiable Beam Dynamics Simulations with the Adjoint Method: Reversibility Is All You Need

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Axel Huebl, Chad E. Mitchell
- 链接：[arXiv](https://arxiv.org/abs/2612.17314) · [PDF](https://arxiv.org/pdf/2612.17314) · [HF](https://huggingface.co/papers/2612.17314)

Backward-differentiable beam dynamics simulations compute gradients with respect to many beam and lattice parameters at a computational cost that does not grow with the number of parameters, which makes them attractive for inverse problems and digital twins of particle accelerators. Today's implementations store all intermediate simulation states on a so-called tape, whose memory grows linearly with the number of…

## 78. PhysHow: Grounding Procedural Knowledge into Physical Experience

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, coding, spec
- 作者：Jieneng Chen, Ruihong Shen, Chengxin Qian, Evans Han, Haowen Zhou, Sean Wu, Joshua B. Tenenbaum, Zhanpeng He, James Zou, Jiajun Wu
- 链接：[arXiv](https://arxiv.org/abs/2612.17324) · [PDF](https://arxiv.org/pdf/2612.17324) · [HF](https://huggingface.co/papers/2612.17324)

Coding agents improve quickly because every software task can be checked by running its tests. Physical procedures, however, have no such check. Over 200,000 online guides tell a person to "rinse the test tube," but not that water enters only beneath the running spout or that a filled tube spills when tilted, details a robot can learn only by trying. We present PhysHow, which grounds written procedures into…

## 79. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, language model
- 作者：Jiacheng Zhu, Yuxiang Wei, Fred Zhang, Kilian Lieret, John Yang, Yichuan Wang, Zhifei Li, Andy Su, Dinghuai Zhang, Pengcheng Yin, Yi Zhang, Yining Yang, Chao Zhou, Chen Liang, JX Lin, Joseph E. Gonzalez, Matei Zaharia, Tri Dao, Naila Murray, Luke Zettlemoyer, Tianhe Yu, Zhiqing Sun, Madian Khabsa, Siqi Zuo, Rui Hou
- 链接：[arXiv](https://arxiv.org/abs/2612.17333) · [PDF](https://arxiv.org/pdf/2612.17333) · [HF](https://huggingface.co/papers/2612.17333)

AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29…

## 80. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, reasoning, evaluation, benchmark, language model, large language, planning, retrieval
- 作者：Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel, Lunbo Xu, Xiaohui Tao, Zhe Gan
- 链接：[arXiv](https://arxiv.org/abs/2612.17347) · [PDF](https://arxiv.org/pdf/2612.17347) · [HF](https://huggingface.co/papers/2612.17347)

Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using…

## 81. Probe Hygiene: Same Hidden States, Opposite Probe Conclusions

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, language model
- 作者：Liming Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.16903) · [PDF](https://arxiv.org/pdf/2612.16903) · [HF](https://huggingface.co/papers/2612.16903)

Linear probes are widely used to argue that a language model's hidden states encode a target property. This inference treats a favorable held-out score as a property of the hidden states, but the score also depends on the evaluation pipeline around them. We define \emph{probe conclusion multiplicity} as the ability of defensible pipelines to reach opposing conclusions from the same hidden states, and introduce…

## 82. CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, coding
- 作者：Jinhe Tang, Yuhao Wei, Ruixiao Dai, Yanan Zhou, Weiming Zhi
- 链接：[arXiv](https://arxiv.org/abs/2612.16912) · [PDF](https://arxiv.org/pdf/2612.16912) · [HF](https://huggingface.co/papers/2612.16912)

Coding agents can write programs for robotic manipulation, but these programs often rely on precise object poses and struggle to recover when a grasp slips or an object moves unexpectedly. We present CodeScaff, a framework that uses agent-written programs as temporary scaffolds for reinforcement learning. A teacher starts from intermediate states of successful program executions. It imitates a program action only…

## 83. Cross-Lingual Parity in Candidate-Job Matching: Twin-Rank Evaluation of Multilingual Resume Retrieval

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec, retrieval
- 作者：Sai Yashwant, Shruti Bansal, Anurag Dubey, Pulkit Sharma, Brijesh Kumar Chaurasia
- 链接：[arXiv](https://arxiv.org/abs/2612.16923) · [PDF](https://arxiv.org/pdf/2612.16923) · [HF](https://huggingface.co/papers/2612.16923)

When two resumes state the same skills and experience, the language they are written in should not change where the candidate ranks against an English job description. We call this property cross-lingual parity and test it as a retrieval-quality question. Resume language can also act as a stand-in for national origin, so ranking resumes lower because of language may amount to indirect discrimination. We build a…

## 84. HIAC: Historical Innovation-Aware Correction for Grid-to-Station Weather Forecasting

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：coding, spec, retrieval
- 作者：Wuyang Zhang, Jiahui Hang, Shuaiqi Niu, Tengyuan Liu, XiaoNing Yu, Hongwei Zhao, Lei Liu, Bin Li
- 链接：[arXiv](https://arxiv.org/abs/2612.16952) · [PDF](https://arxiv.org/pdf/2612.16952) · [HF](https://huggingface.co/papers/2612.16952)

Accurate station-level weather forecasting supports renewable energy power forecasting and weather-related disaster warnings. Weather foundation models provide regional gridded forecasts, but station adaptation faces two mismatches: fixed station neighborhoods inadequately capture weather-dependent nonlocal relationships, creating dynamic spatial-relation mismatch, while finite grid resolution limits local detail,…

## 85. Reliability Must Be A Protocol-Level Requirement of the Agentic Web

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, planning
- 作者：Vishesh Narayan, Faizan Wajid, Ashok Agrawala
- 链接：[arXiv](https://arxiv.org/abs/2612.16953) · [PDF](https://arxiv.org/pdf/2612.16953) · [HF](https://huggingface.co/papers/2612.16953)

Reliability is a core but currently unsatisfied requirement of the Agentic Web, the emerging ecosystem of LLM-powered agents coordinating via standardized APIs such as MCP and A2A. Prevailing agent communication protocols adopt stateless, request-response interaction models that cannot prevent false commitments: cases where an agent confidently commits an incorrect answer after receiving a semantically corrupted…

## 86. PhysDuo: Learning Self and Pairwise Contact Dynamics for Compositional Multi-Object Simulation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Zhuoman Liu, Shufan Sun, Chen Wang, Yin Yang, Jiatao Gu, Lingjie Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.16958) · [PDF](https://arxiv.org/pdf/2612.16958) · [HF](https://huggingface.co/papers/2612.16958)

Neural rigid-body simulation offers the flexibility and efficiency of learned dynamics, but often falls short of classical physics simulation in compositionality and fine-grained collision modeling. To bridge this gap, we introduce PhysDuo, a compositional neural point-cloud simulator that combines the strengths of both paradigms by learning reusable self-dynamics and pairwise contact dynamics from single-object and…

## 87. FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, tool use, benchmark
- 作者：Siyu Yan, Yifan Chang, Jie Zhang, Shuaiqi Cheng, Jieying Li, Kang He, Kaipeng Zhang, Bo Zhang, Song Guo, Yihao Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.16979) · [PDF](https://arxiv.org/pdf/2612.16979) · [HF](https://huggingface.co/papers/2612.16979)

Scientific figures should accurately convey concepts, equations, data, and their relationships in a form that readers can understand and authors can revise. Constructing such figures requires choosing how to draw each component and revising it while keeping the surrounding layout and relationships coherent. Common generate-then-reconstruct pipelines produce whole-figure raster drafts with text-to-image models before…

## 88. Concordia Island: A Sandbox World for Evaluating Psychology with Generative Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, coding
- 作者：Logan Cross, Stephanie C. Y. Chan, Davide Paglieri, Brian Eoff, Krishna Somandepalli, Adam Bales, Matija Franklin, William A Cunningham, Sasha Vezhnevets, Joel Z. Leibo
- 链接：[arXiv](https://arxiv.org/abs/2612.16981) · [PDF](https://arxiv.org/pdf/2612.16981) · [HF](https://huggingface.co/papers/2612.16981)

Generative agents have demonstrated promising fidelity in simulating human behavior on lab experiments and surveys. But can such agents sustain coherent lives and psychological responses across an entire simulated town with real-world complexity? We introduce Concordia Island, a scalable, open-ended sandbox world in which hundreds of agents autonomously live, work, socialize, and adapt to significant life events. To…

## 89. Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, coding
- 作者：Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay
- 链接：[arXiv](https://arxiv.org/abs/2612.16999) · [PDF](https://arxiv.org/pdf/2612.16999) · [HF](https://huggingface.co/papers/2612.16999)

Video diffusion transformers (DiTs), trained on large-scale video data, have been shown to encode rich 3D spatial priors. We show that this latent understanding can be made explicit for novel view synthesis through two lightweight interventions: (1) parallel camera attention adapters that inject relative camera geometry directly into attention through camera-aware positional encoding. (2) a sparse correspondence…

## 90. KEEPSIGN: Keeping Manual and Non-Manual Cues in 3D Sign Language Motion Through Occlusion and Blur

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, spec
- 作者：Gloria Isotton, Niccolò Biondi, Chang Liu, Davide Talon, Elisa Ricci
- 链接：[arXiv](https://arxiv.org/abs/2612.17011) · [PDF](https://arxiv.org/pdf/2612.17011) · [HF](https://huggingface.co/papers/2612.17011)

Sign language models increasingly rely on 3D motion extracted from monocular video by general-purpose human mesh estimators. These estimators lose the handshape and the face, which carry lexical and grammatical meaning, when the signer's own hands interfere: fast motion blurs the handshape, and the hands hide the mouth. Both degradations are typically short-lived, with lost cues often remaining observable in…

## 91. RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark
- 作者：Lin Wang, YiJun Jiang, JunYe Chen, Yan Mo, YeYu Su, Shuaiqi Cheng, Zhidian Yuan, ChiHeng Xu
- 链接：[arXiv](https://arxiv.org/abs/2612.17023) · [PDF](https://arxiv.org/pdf/2612.17023) · [HF](https://huggingface.co/papers/2612.17023)

Benchmarks for game-playing agents increasingly ask whether a model can learn from its own play. Answering it requires data in which every number can be traced to an episode, a version, and a role. We present RSIGames-PlayBench, an open data release for real-time game agents, and use one fully public batch to examine how far such data support claims about self-learning. In its Learner-as-Coach protocol on three…

## 92. An Autonomous AI Agent for Validating External Attack-Surface Exploitability

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, retrieval
- 作者：Ralph Elsaghbini, Omran Berjawi, Walid Fahs, Rida Khatoun
- 链接：[arXiv](https://arxiv.org/abs/2612.17044) · [PDF](https://arxiv.org/pdf/2612.17044) · [HF](https://huggingface.co/papers/2612.17044)

Knowing which of an organisations exposed services an unauthenticated attacker could actually turn into a foothold is a defensive question that vulnerability scanners answer poorly: a version within a CVEs range is often not exploitable on the build in front of it. We present an autonomous, retrieval-grounded service that validates external exploitability directly. Given a single authorized target address, a fixed…

## 93. Evidence-Grounded OTC Medication Identification with Compact Models and a Large Language Model

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language
- 作者：Jibin Joseph
- 链接：[arXiv](https://arxiv.org/abs/2612.17051) · [PDF](https://arxiv.org/pdf/2612.17051) · [HF](https://huggingface.co/papers/2612.17051)

An over the counter medicine name may refer to several products with different active ingredients. Identifying the correct formulation therefore requires both matching product details and recognizing when the available evidence is insufficient. This study compares XGBoost, a hybrid Set Transformer with 881,513 trainable parameters, an untuned Gemma 4 31B model, and a deterministic FDA and RxNorm resolver. A source…

## 94. When Agent Responses Shape What Follows: Safety in a Deployed AI Teammate

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec
- 作者：Sue Hyun Park, Minkyoung Park, Byeongju Kim, Seohyeon Jung, Youngin Cho, Jimin Hong, Hyunseung Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.17122) · [PDF](https://arxiv.org/pdf/2612.17122) · [HF](https://huggingface.co/papers/2612.17122)

Safety evaluation typically asks whether an AI system responds safely to a harmful user input. For agents that interact with users over many turns, a response can also shape the interaction that follows. We study this problem in a language-model-based, voice-enabled AI teammate deployed in a commercial multiplayer game. Auditing Korean and English interactions from the live service, we find that the main gap in the…

## 95. Validating the Decision Basis of LLM Resume Screeners

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Hoon Cho, Eliza H. Berman, Emily Black
- 链接：[arXiv](https://arxiv.org/abs/2612.17139) · [PDF](https://arxiv.org/pdf/2612.17139) · [HF](https://huggingface.co/papers/2612.17139)

Large language models (LLMs) are increasingly used to screen job applicants, raising concerns about their efficacy and fairness. Existing audits of LLM hiring examine decisions: whether outcomes differ across demographic groups, or whether more qualified candidates are preferred in aggregate. Such audits cannot reveal how a model weighs each qualification, or whether it weighs them the same way for different…

## 96. Learning to Prune: Lifted DFAs for Automated Temporal Planning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, planning
- 作者：Kush Grover, Alessandro La Farciola, Mattia Guiotto, Nicola Saccomanno, Andrea Micheli
- 链接：[arXiv](https://arxiv.org/abs/2612.17144) · [PDF](https://arxiv.org/pdf/2612.17144) · [HF](https://huggingface.co/papers/2612.17144)

Automated planning is a foundational area of AI whose goal is domain-independent problem solving. This generality comes at a cost: scalability is a long-standing issue. A recent trend addresses it by using machine learning to automatically specialize planners for a given domain, typically by learning search guidance such as heuristics or ranking functions. In this paper, we propose a framework that instead learns…

## 97. Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Pradyumna YM, Yuxuan Xue, Xianghui Xie, István Sárándi, Gerard Pons-Moll
- 链接：[arXiv](https://arxiv.org/abs/2612.17158) · [PDF](https://arxiv.org/pdf/2612.17158) · [HF](https://huggingface.co/papers/2612.17158)

Humans constantly interact with the scene, and their bodies occlude the surfaces they touch. Reconstructing human-scene interaction from monocular video therefore requires scene geometry that is often invisible in the current frame, such as the chair under a seated human. Current video methods carry temporal context in latent states but do not reason explicitly about the geometry between body and scene, so their…

## 98. Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Miyeon Kim, Yoonseo Chung, Richeng Xuan, Soo Kyung Kim, Hyunsoo Cho
- 链接：[arXiv](https://arxiv.org/abs/2612.17189) · [PDF](https://arxiv.org/pdf/2612.17189) · [HF](https://huggingface.co/papers/2612.17189)

Layer pruning provides direct wall-clock acceleration for Large Language Models (LLMs), but existing methods typically rely on a single evaluation metric---such as loss sensitivity, cosine similarity, or perplexity---to select pruning layers. Our preliminary analysis reveals that these metrics capture complementary structural properties, and their integration is most effective under a conservative veto strategy,…

## 99. Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, spec, retrieval
- 作者：Nasser Alkhulaifi
- 链接：[arXiv](https://arxiv.org/abs/2612.17191) · [PDF](https://arxiv.org/pdf/2612.17191) · [HF](https://huggingface.co/papers/2612.17191)

We describe our solution to the IEEE CIS challenge on domain-specific question answering, where every team uses the same 32-billion-parameter language model on one GPU within one hour. Once retrieval placed the deciding passage in the context, the remaining errors were judgement errors: confusing look-alike papers, answering from the gist instead of the sentence that answers, and slipping in arithmetic. We address…

## 100. Interpretable Informal Settlement Detection via 2D/3D Building Morphology and Unsupervised Machine Learning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Srivatsa Kulkarni, Abhijit Sen, Kamlesh Kumar, Debarag Banerjee
- 链接：[arXiv](https://arxiv.org/abs/2612.17192) · [PDF](https://arxiv.org/pdf/2612.17192) · [HF](https://huggingface.co/papers/2612.17192)

We propose a generalizable, interpretable and unsupervised framework for informal settlement detection and boundary delineation using 2D and 3D building morphology that is transferable across developing cities worldwide. We introduce a Grid Score based on building count and median footprint area, extend it into an Entropic Grid Score (EGS) incorporating Shannon entropy, and further extend the framework into the…

## 101. Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, planning
- 作者：Akshat Pandey, Aryan Jain, Sarwari Mallela, Mohith Kotiya
- 链接：[arXiv](https://arxiv.org/abs/2612.17231) · [PDF](https://arxiv.org/pdf/2612.17231) · [HF](https://huggingface.co/papers/2612.17231)

Tool-calling agents let language models act through external APIs and are now used in many assistants and automation pipelines. Existing works improve tool planning by adding a large reviewer model that checks every provisional call, or by structuring the problem with graphs and search-based methods. These approaches have two problems. They are costly, because they run a heavy model on every call, even for simple…

## 102. Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec, planning
- 作者：Augusto Camargo
- 链接：[arXiv](https://arxiv.org/abs/2612.17306) · [PDF](https://arxiv.org/pdf/2612.17306) · [HF](https://huggingface.co/papers/2612.17306)

AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselves, establish the legitimacy of those choices or the accountability of the institutions making them. This perspective examines alignment through seven representational shifts drawing on sociology, industrial history,…

## 103. Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, spec
- 作者：Deheng Zhang, Letian Shi, Sayan Deb Sarkar, Runyi Yang, Yuqian Fu, Lei Sun, Kanzhi Wu, Luc Van Gool, Ajad Chhatkuli, Danda Pani Paudel
- 链接：[arXiv](https://arxiv.org/abs/2612.17323) · [PDF](https://arxiv.org/pdf/2612.17323) · [HF](https://huggingface.co/papers/2612.17323)

Video spatial reasoning requires models to integrate visual information across frames to understand spatial relationships. Models trained with final-answer-only supervision can exploit biases in the training distribution without learning to identify the visual evidence that supports their predictions. This motivates explicit supervision of both what spatial evidence a model should extract and how it should reason…

## 104. Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo, Pattie Maes
- 链接：[arXiv](https://arxiv.org/abs/2612.17326) · [PDF](https://arxiv.org/pdf/2612.17326) · [HF](https://huggingface.co/papers/2612.17326)

Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forget. We built tools to help ourselves with all types of cognitive tasks, from students who are…

## 105. SoundingBoxes: What, When, and Where Sounds Occur in Videos

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, spec
- 作者：Mengyu Yang, Oriol Nieto, Johannes Imort, Anqi Yang, Zhiwen Cao, Naji Khosravan, James Hays, Justin Salamon, Bryan Russell, Prem Seetharaman
- 链接：[arXiv](https://arxiv.org/abs/2612.17343) · [PDF](https://arxiv.org/pdf/2612.17343) · [HF](https://huggingface.co/papers/2612.17343)

Understanding the sounds in a video requires knowing what each sound is, when it occurs, and where it is coming from. Existing works address these questions through separate tasks, such as sound source localization, diarization, sound event detection, and captioning, leading to specialized models and disconnected outputs. We instead unify these into one task called dense audio-visual grounding and train a single…

## 106. Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning
- 作者：Zihang Ma, Yudong Pan, Da Chen, Yufeng Yang, Zhi Zhang, Qingliang Zhang, Xunhao Lai, Yunan Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.16864) · [PDF](https://arxiv.org/pdf/2612.16864) · [HF](https://huggingface.co/papers/2612.16864)

In agentic reinforcement learning (agent RL), multi-turn trajectories frequently branch from shared interaction histories rather than strictly extending prior turns, forcing training updates to recompute common prefixes. Organizing shared prefixes into a tree avoids this redundancy, but flattening trees into training batches breaks the contiguous causal structure assumed by context parallelism (CP) and block-sparse…

## 107. Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, spec
- 作者：Baichen Fan, Chongxi Meng, Zhipeng Wang, Bin He
- 链接：[arXiv](https://arxiv.org/abs/2612.16873) · [PDF](https://arxiv.org/pdf/2612.16873) · [HF](https://huggingface.co/papers/2612.16873)

Open-vocabulary object detection (OVOD) recognizes objects beyond a fixed training vocabulary, a capability valuable for embodied agents, mobile robots, and other edge perception systems, where computational resources are often limited. Binary quantization can reduce arithmetic cost. In dense prediction, the head still processes every feature location, and quantization can perturb the region-text rankings needed for…

## 108. How much EEG is in an EEG foundation model? A first-principles measure of what pretraining learns

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Jeet Bandhu Lahiri, Siddharth Panwar
- 链接：[arXiv](https://arxiv.org/abs/2612.16910) · [PDF](https://arxiv.org/pdf/2612.16910) · [HF](https://huggingface.co/papers/2612.16910)

Pretraining is what makes an EEG foundation model, yet nothing measures what it learns. Pretext losses say how well a model fills in masked signal. Benchmarks score the encoder together with fine-tuning, heads and datasets, and disagree. We define $η$, an ABX discriminability index computed on the frozen pretrained encoder with real EEG. Two independent windows of one patient in one state are compared with a third…

## 109. Budgeted Memory Updates and Selective High-Resolution Refinement for Few-Shot Industrial Anomaly Detection

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, spec
- 作者：Zicong Chen, Siyuan Yu
- 链接：[arXiv](https://arxiv.org/abs/2612.16943) · [PDF](https://arxiv.org/pdf/2612.16943) · [HF](https://huggingface.co/papers/2612.16943)

Few-shot industrial inspection must rank an image for rejection and localize defects using only a few normal references. We compare nearest-template difference, official AnomalyDINO, and a resolution-routed variant on six VisA categories. All three methods share the same support filenames at 1, 2, 4, and 8 shots for three seeds. Our variant scores every image at 448 pixels, screens low-score candidates at 224 before…

## 110. Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：coding, spec
- 作者：Jiayi Zhou, Zuntao Liu, Xiuying Wang, Sifeng Shang, Chenyu Lin, Kaiyang Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.16972) · [PDF](https://arxiv.org/pdf/2612.16972) · [HF](https://huggingface.co/papers/2612.16972)

World-action models (WAMs), which predict futures to guide robot control, mostly rely on extensive action supervision and condition action prediction on a single sampled future that is vulnerable to errors. We introduce MIRAI, a latent WAM that marginalizes over multiple latent futures for action prediction and is pretrained in a self-supervised way on about 1,400 hours of video without using action labels.…

## 111. I've Seen Noise You People Wouldn't Believe: A Training-Free Quadtree-based Approach for Detecting AI-Generated Images

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Erik Nielsen, Carlotta Giacchetta, Marcus Vukojevic, Giovanni Iacca
- 链接：[arXiv](https://arxiv.org/abs/2612.16992) · [PDF](https://arxiv.org/pdf/2612.16992) · [HF](https://huggingface.co/papers/2612.16992)

Advances in generative models have made synthetic images increasingly difficult to recognise by their appearance alone. Detecting generated images reliably entails keeping pace with evolving generators, which can require frequent detector updates. In this regard, training-free methods offer a promising alternative, but often depend on large pretrained networks. We argue that detection can instead rely directly on…

## 112. CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, planning
- 作者：Xinyi Zhang, Lei Li, Angela Dai
- 链接：[arXiv](https://arxiv.org/abs/2612.17010) · [PDF](https://arxiv.org/pdf/2612.17010) · [HF](https://huggingface.co/papers/2612.17010)

Human-scene interaction synthesis involves both higher-level semantic action planning while also coordinating finer-grained body motion within the 3D scene. We present CoAct, an agent-guided approach that couples high-level interaction planning with geometric motion refinement through explicit, revisable 3D contact plans. An agent uses action semantics and scene context to propose initial 3D contact plans, which…

## 113. Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, retrieval
- 作者：Sai Yashwant, Siddhartha Jain, Lori Srivastava, Samaroha Chatterjee,  Shubham
- 链接：[arXiv](https://arxiv.org/abs/2612.17026) · [PDF](https://arxiv.org/pdf/2612.17026) · [HF](https://huggingface.co/papers/2612.17026)

We compare ESCO-augmented Cached-MNRL fine-tuning with the Source encoder from our companion study on semantic candidate-job matching. Source is that study's iteration-3 MNRL EmbeddingGemma checkpoint, trained on 110,483 North American applicant-tracking positives. We append 100,000 synthetic job-resume positives generated by GPT-5-mini (temperature $0$) from sampled ESCO occupation and skill attributes and filtered…

## 114. LLM-Human Agreement in AES: A Meta-Analysis of Studies Using TOEFL11

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language
- 作者：Hongli Li, Che-Han Chen, Chiho Young-Johnson, Soyoung Lim, Yali Feng, Kevin Fan
- 链接：[arXiv](https://arxiv.org/abs/2612.17029) · [PDF](https://arxiv.org/pdf/2612.17029) · [HF](https://huggingface.co/papers/2612.17029)

Reported agreement between large language model (LLM) scores and human ratings in automated essay scoring (AES) varies substantially across studies, which differ in educational contexts, writing tasks, datasets, scoring rubrics, prompting strategies, model types, and agreement metrics, etc. To improve comparability, this meta-analysis focused on studies using the TOEFL11 corpus and reporting quadratic weighted kappa…

## 115. From Contrastive Embeddings to Generative Manifolds: Vocabulary-Free Output Heads for Small Language Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, coding
- 作者：Nihal Gazi
- 链接：[arXiv](https://arxiv.org/abs/2612.17062) · [PDF](https://arxiv.org/pdf/2612.17062) · [HF](https://huggingface.co/papers/2612.17062)

Small Language Models (SLMs) with large word vocabularies spend 50%-94% of parameters on learned embedding and unembedding matrices (V x d), inflating footprints and starving rare tail words. We introduce IsoLM (Isotropic Language Model), replacing free lexical lookup tables with a frozen semantic manifold extracted from a contrastive encoder (google/embeddinggemma-2). Because raw contrastive vectors collapse into a…

## 116. CurlScore: Non-Conservative Geometry for OOD Detection in Diffusion Models

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Chi Zhang, Wei Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.17065) · [PDF](https://arxiv.org/pdf/2612.17065) · [HF](https://huggingface.co/papers/2612.17065)

Out-of-distribution (OOD) detection with the pre-trained diffusion model is attractive since it requires neither data labels nor OOD data. However, how to extract a reliable OOD signal from such models remains an open question. Existing methods construct OOD scores from likelihoods, reconstruction errors, or the spectrum of the score Jacobian, reading the learned log-density through its value, gradient, or…

## 117. Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, spec
- 作者：Karuna Grewal, P. Brighten Godfrey, Justin Hsu, Umang Mathur
- 链接：[arXiv](https://arxiv.org/abs/2612.17087) · [PDF](https://arxiv.org/pdf/2612.17087) · [HF](https://huggingface.co/papers/2612.17087)

The execution of a complex agentic task can be viewed as a tree of nested calls to agents and tools. Safety policies for such executions may impose constraints on the relative positions of calls in the tree and the data communicated between them. An agent may successfully complete a task while violating these constraints. Safety policies that constrain nested control flow and scoped data flow in agent executions…

## 118. Managing AI risk: an insurance perspective

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, spec
- 作者：Ofelia Bonesini, Alessandro Doldi, Beatrice Ongarato
- 链接：[arXiv](https://arxiv.org/abs/2612.17089) · [PDF](https://arxiv.org/pdf/2612.17089) · [HF](https://huggingface.co/papers/2612.17089)

As artificial intelligence systems are increasingly being deployed in high-stakes settings, understanding how the risks associated with their use can be managed and transferred has become a key challenge. In this paper, we propose an insurance-theoretic framework for addressing AI risk through a Stackelberg game between an insurer and an insured agent. Both agents assess the risk carried by AI-dependent losses…

## 119. Predictive Dual Ascent for Safe Reinforcement Learning

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark
- 作者：Ayoub Belouadah, Sylvain Kubler, Yves Le Traon
- 链接：[arXiv](https://arxiv.org/abs/2612.17100) · [PDF](https://arxiv.org/pdf/2612.17100) · [HF](https://huggingface.co/papers/2612.17100)

Primal-dual methods are widely used for safe reinforcement learning (RL), but their reactive multiplier updates respond to constraint violations only after they occur, producing oscillatory dynamics and poor safety-reward trade-offs. In this paper, we revisit primal-dual safe RL through the lens of Variational Inequalities (VI) and trace this behavior to a structural degeneracy, where the symmetric part of the…

## 120. Simulation-Free Schrödinger Bridges on Riemannian Manifolds

- 分数：5.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec
- 作者：Jianzhe Li, Yuhao Sun, Zhenyi Zhang, Zihan Wang, Peijie Zhou
- 链接：[arXiv](https://arxiv.org/abs/2612.17103) · [PDF](https://arxiv.org/pdf/2612.17103) · [HF](https://huggingface.co/papers/2612.17103)

Schrödinger bridges provide a principled framework for stochastic transport between distributions. Extending simulation-free Schrödinger bridge learning to Riemannian manifolds is challenging because neither Brownian transition kernels nor conditional bridge distributions are generally available in closed form. We introduce SSR-FM, a simulation-free framework for approximating Schrödinger bridges on Riemannian…
