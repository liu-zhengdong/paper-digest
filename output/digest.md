# 每日 AI 论文

生成时间：2026-12-04 01:06 UTC  ·  共 120 篇（已按 arXiv ID 去重）

来源：Hugging Face Daily Papers + arXiv（cs.AI / cs.LG / cs.CL / cs.CV）。
排序：HF 上榜、点赞、多源命中、兴趣词。兴趣词可在 `config.json` 改。

## 1. DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory

- 分数：40.0  ·  HF 赞：40  ·  来源：huggingface + arxiv
- 兴趣命中：agent, memory, coding, spec
- 作者：Min-Seop Kwak, Hyelin Nam, Yunhao Luo, Praveen Abbaraju, Subrata Kumar Kundu, Seungryong Kim, Jeong Joon Park
- 链接：[arXiv](https://arxiv.org/abs/2612.04169) · [PDF](https://arxiv.org/pdf/2612.04169) · [HF](https://huggingface.co/papers/2612.04169)

Video generative models promise driving simulators that can render arbitrary traffic scenarios, but this requires both precise control over the scene and consistency across long rollouts. Existing driving generators condition only on traffic participants and road layout, leaving the static world, and with it the ego motion, underspecified, while frame-level memories grow quickly and cannot tell which cached tokens…

## 2. Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding

- 分数：38.0  ·  HF 赞：59  ·  来源：huggingface + arxiv
- 兴趣命中：language model, large language, spec
- 作者：Woojeong Jin, Ho-Deok Jang, Inwoong Lee, Taeoh Kim, Dongyoon Wee, Minho Shim, Seungryong Kim
- 链接：[arXiv](https://arxiv.org/abs/2612.04349) · [PDF](https://arxiv.org/pdf/2612.04349) · [HF](https://huggingface.co/papers/2612.04349)

Understanding motion and evolving spatial relationships in 3D remains challenging for multimodal large language models (MLLMs). 3D trajectories provide explicit motion evidence for such 4D understanding, but from whose motion and which perspective should MLLMs see? Our controlled study shows that providing world coordinate trajectories yields only limited gains in 4D question answering (QA). Expressing the same…

## 3. DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models

- 分数：36.0  ·  HF 赞：62  ·  来源：huggingface + arxiv
- 兴趣命中：reinforcement learning, evaluation
- 作者：Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin
- 链接：[arXiv](https://arxiv.org/abs/2612.03900) · [PDF](https://arxiv.org/pdf/2612.03900) · [HF](https://huggingface.co/papers/2612.03900)

Reinforcement learning (RL) directly on few-step generators reduces rollout cost and avoids the reward degradation incurred when multi-step RL is followed by distillation. However, existing few-step RL methods still rely on pretrained teachers, composite training objectives, reward gradients or learned proxies, or explicit policy likelihoods. To eliminate these dependencies, we introduce DiffusionPOND, an online RL…

## 4. 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities

- 分数：36.0  ·  HF 赞：55  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language
- 作者：Yifan Yang, Bohan Zeng, Kaixin Zhu, Tianqi Xiao, Yuanyi Yan, Jinhang Liu, Dongge Yu, Zhou Liu, Chengyu Shen, Zeli Su, Mingkun Chang, Daili Hua, Zihao Wu, Yifan Dai, Yuran Wang, Chengzhuo Tong, Hao Liang, Xiaochen Ma, Ruichuan An, Zhen Hao Wong, Mingrui Chen, Yang Shi, Hongcheng Gao, Heng Chang, jinhaozhang, Tianyi Bai, Zeno Zeng, Penghao Zhao, Yuanbo Peng, Key Zhang, Qihui Zhao, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.01413) · [PDF](https://arxiv.org/pdf/2612.01413) · [HF](https://huggingface.co/papers/2612.01413)

Recent advances in large language models (LLMs) and multimodal generative models have made automated game creation increasingly promising. However, whether current systems can build a complete, complex game remains unclear, as the long production pipeline makes end-to-end evaluation difficult and existing benchmarks cover only short or narrowly scoped game-generation tasks. We present 3AGameFactory-GameBench, a…

## 5. WAMderer: Spatially Grounded World-Action Model for Coherent Traversals

- 分数：36.0  ·  HF 赞：40  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark, coding
- 作者：Siyoon Jin, Dahyun Chung, Deokhwa Kim, Kwonyoung Kim, Seungryong Kim, Somi Jeong
- 链接：[arXiv](https://arxiv.org/abs/2612.04359) · [PDF](https://arxiv.org/pdf/2612.04359) · [HF](https://huggingface.co/papers/2612.04359)

Imagining traversals from sparse egocentric observations and a goal image requires predicting where to move and what to see. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the video. We introduce WAMderer, a spatially grounded world-action generation framework that jointly models camera motion and visual observations using image-aligned camera-ray tokens and shared…

## 6. Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning

- 分数：34.0  ·  HF 赞：45  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, spec
- 作者：Kehan Li, Kun Xiang, Zesen Cheng, Pengchong Qiao, Minghao Zhu, Bohan Hou, Xin Li, Minghua Zeng, Siteng Huang, Yaxi Zhao, Xu Wang, Siheng Li, Chengju Liu, Jianfei Yang, Deli Zhao, Mingxiu Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.02557) · [PDF](https://arxiv.org/pdf/2612.02557) · [HF](https://huggingface.co/papers/2612.02557)

We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. Both models issue end-effector commands directly from task instructions, visual observa- tions, and robot state. We train Neso-27B through simulated interaction on LIBERO-Spatial tasks, without expert demonstrations or external action policies. To facilitate efficient reinforcement learning…

## 7. MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution

- 分数：32.5  ·  HF 赞：33  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, evaluation, benchmark
- 作者：Litong Liu, Tianxin Wei, Yuanchen Bei, Sikai Cheng, Xuying Ning, Zihao Li, Zhining Liu, Jiaru Zou, Haonan Wang, Zhenrui Yue, Dongqi Fu, Jianhui Sun, Haixu Ma, Yao Zhang, Qifei Wang, Ruiyi Li, Serena Li, Xiangjun Fan, Bo Peng, Weiwei Li, Lizhu Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.36706) · [PDF](https://arxiv.org/pdf/2611.36706) · [HF](https://huggingface.co/papers/2611.36706)

Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have opened new opportunities for learning memory management policies. However, memory policy learning typically relies on a harness designed in advance. As the policy improves, its remaining failure modes and learning needs change, while a fixed…

## 8. WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation

- 分数：32.0  ·  HF 赞：66  ·  来源：huggingface
- 兴趣命中：benchmark, spec
- 作者：Shaobin Zhuang, Zhipeng Huang, Canmiao Fu, Xiaoqiang Zhou, Hao Lu, Ying Zhang, Chen Li, Jing Lyu, Yali Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.01618) · [PDF](https://arxiv.org/pdf/2612.01618) · [HF](https://huggingface.co/papers/2612.01618)

We present WeGen2, a native unified foundation model for multimodal creation with text, images, and their involving context. To address complex creation scenarios in practice, we systematically design WeGen2 with flexible model structure and concise training paradigm. First, we develop an Asymmetrical Mixture-of-Transformer (A-MoT), which unifies understanding and generation in a native pixel-space architecture. For…

## 9. PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization

- 分数：31.0  ·  HF 赞：34  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Chenxing Jiang, Zihao Yang, Zhaohai Li, Xinyu Fang, Shifeng Liu, Songtao Jiang, Shuming Liu, Xin Zhou, Zongchuang Zhao, Zichao Nie, Sibo Song, Sirui Zhao, Bang Zhang, Yawen Zeng, Shaofeng Zhang, Dayiheng Liu, Fei Huang, Yu Cheng, Bo Zheng, Xiaoyong Zhu, Houwen Peng, Zhibo Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.02018) · [PDF](https://arxiv.org/pdf/2612.02018) · [HF](https://huggingface.co/papers/2612.02018)

Modern video generators produce photorealistic imagery, but often struggle to maintain physical plausibility or follow precise directorial instructions for scene layout, trajectories, interactions, and camera staging. Agentic 3D previsualization bridges this gap by using code agents to construct executable Blender scenes and render proxy animations that guide downstream omni-reference video models. However, current…

## 10. EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments

- 分数：30.0  ·  HF 赞：183  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Chengyang Li, Bai Xu, Chi Su, Anqi Li, Haowen Sun, Kui Wu, Li Lin, Yiming Shi, Jinshan Ren, Fengrui Tian, Chenhao Li, Maximilian Schmitz, Zhiyang Dou, Zhen Wu, Zihan Wang, Shuangyu Xie, Kaiyuan Chen, Yuxin Chen, Thomas Tian, Boris Ivanovic, Yi Ru Wang, Kolento Hou, Yuxuan Kuang, Xiangtong Yao, Yi Xie, Jiahui Lei, Wentao Zhu, Yizhou Wang, Yueqi Duan, Mingsheng Long, Mingyu Ding, Alois Knoll, Jan Peters, Danica Kragic, Aude Billard, Robert Katzschmann, Dhruv Shah, Wojciech Matusik, Marco Pavone, Abhishek Gupta, Dieter Fox, Masayoshi Tomizuka, Ken Goldberg, Jitendra Malik, Zhaoshuo Li, C. Karen Liu, Jiajun Wu, Jianfei Yang, Shuran Song, Linxi "Jim" Fan, Ming-Yu Liu, Pieter Abbeel, Jialong Wu, Fangfu Liu, Jiangran Lyu
- 链接：[arXiv](https://arxiv.org/abs/2612.04362) · [PDF](https://arxiv.org/pdf/2612.04362) · [HF](https://huggingface.co/papers/2612.04362)

Existing benchmarks for physical AI remain concentrated on a narrow range of robotic platforms and activities, limiting their ability to assess unfamiliar embodiment use in unexpected conditions. We introduce EmbodiVerse, the first large-scale benchmark focused on open-world embodiments and task scenarios. It comprises 1,000 tasks spanning 143 embodiments, derived from real-world scenarios and constructed through a…

## 11. Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model

- 分数：30.0  ·  HF 赞：91  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Yiqian Zhang, Xiangzhao Hao, Yi Song, Yichen Zhang, Zhenyu Zhang, Shijie Wang, Jiaxu Miao, Shuohuan Wang, Jun Yu, Junchi Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.03216) · [PDF](https://arxiv.org/pdf/2612.03216) · [HF](https://huggingface.co/papers/2612.03216)

Pretrained Vision-Language Models (VLMs) have demonstrated remarkable capabilities in visual understanding, yet extending these established foundations to image generation within Unified Multimodal Models (UMMs) remains challenging. Rather than relying on independent diffusion backbones or auxiliary VAE representations, we introduce Beers, an end-to-end UMM that directly preserves the native visual encoder and…

## 12. JeVLM: System 1.5 Made Easy for VLMs

- 分数：30.0  ·  HF 赞：20  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, benchmark, language model, spec
- 作者：Shihua Zhang, Haiquan Lu, Xinchao Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.04177) · [PDF](https://arxiv.org/pdf/2612.04177) · [HF](https://huggingface.co/papers/2612.04177)

Recent System 1 models offer fast, intuitive judgments without extended deliberation, while System 2 models rely on autoregressive reasoning in vision-language models (VLMs) to tackle complex problems. Rather than treating these two systems separately, we explore whether a single VLM can leverage its own rapid decisions to steer the reasoning process, combining strong performance and high efficiency within a System…

## 13. fwDiT: Boosting Diffusion Transformers with Cross-Step Feature Forwarding

- 分数：24.0  ·  HF 赞：28  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Daniel Gilo, Noam Rotstein, Or Litany
- 链接：[arXiv](https://arxiv.org/abs/2612.02632) · [PDF](https://arxiv.org/pdf/2612.02632) · [HF](https://huggingface.co/papers/2612.02632)

Diffusion transformers (DiTs) dominate visual generation, yet they still rely on guidance to produce high-quality samples, which comes with its own drawbacks. We identify an overlooked bottleneck in the sampling process: each step computes rich internal features, yet consecutive steps communicate only through the much lower-dimensional sample space. We propose fwDiT, which forwards late-layer features from one…

## 14. Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research

- 分数：23.5  ·  HF 赞：15  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark, language model, large language, spec
- 作者：Bohan Lyu, Hengyu Fu, Zhifei Li, Siqiao Huang, Jiaru Zhang, Fang Wu, Wenduo Cheng, Wenkun He, Zichen Wang, Ji Xie, Shuaike Shen, Bingda Tang, Qixin Xu, Haozhe Jiang, Zixuan Wang, Xingyu Dang, Jingxu Xie, Zhining Zhang, Yucheng Yang, Haixu Wu, Kazusato Oko, Gan Luo, Ruogu Chen, Ming Liu, Jayden Teoh, Kunjun Li, Zirui Wang, Zeyun Deng, Benhao Huang, Sumanth Varambally, Salva Rühling Cachay, Kun Wang, Hantao Lou, Yihan Geng, Hermann Kumbong, Yichuan Wang, Wenhao Chai, Xingyang Li, Runhan Huang, Xiangcheng Zhang, Yanay Rosen, Xinyue Ai, Zeyuan Hu, Evan Trop, Fan Nie, Haotian Ye, Yiran Zhang, Rushi Qiang, Yunjia He, Xinghan Li, Yuetai Li, Xinyang Han, Chengshuai Shi, Yadi Cao, Ruqi Zhang, Ziran Wang, Chao Beyond Zhou, Rose Yu, Serina Chang, Max Simchowitz, Louis-Philippe Morency, Jian Ma, Yilun Du, Kannan Ramchandran, Trevor Darrell, Pieter Abbeel, Jason D. Lee, Jose Blanchet, Jure Leskovec, Ravi Netravali, Tri Dao, Danqi Chen, Jiantao Jiao, Ion Stoica, Dawn Song
- 链接：[arXiv](https://arxiv.org/abs/2612.03329) · [PDF](https://arxiv.org/pdf/2612.03329) · [HF](https://huggingface.co/papers/2612.03329)

Large language models (LLMs) now make superhuman progress in fields with reliable verification, like mathematics and theoretical computer science. In empirical machine learning (ML), LLMs have not yet made such a breakthrough, because the field lacks trustworthy verification of progress. Benchmarks for AI-driven ML research have proliferated, but many are built automatically or by crowdsourcing, with limited…

## 15. WASP: Continual Weight Adaptation for Streaming LLM Personalization

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Linxi Xie, Chonghua Liao, Mengxuan Wu, Guandao Yang, Zhangyang Wang, Kai Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.30134) · [PDF](https://arxiv.org/pdf/2611.30134) · [HF](https://huggingface.co/papers/2611.30134)

Personalized large language models (LLMs) should continually adapt to users' evolving preferences. Yet extracting preference changes from noisy interaction histories while supporting inexpensive updates remains challenging. We introduce WASP (Weight Adaptation for Streaming Personalization), a recurrent framework that captures fine-grained preferences directly from raw user interactions and generates personalized…

## 16. Rover: Interaction-Preserving Video Reshooting

- 分数：22.0  ·  HF 赞：12  ·  来源：huggingface + arxiv
- 兴趣命中：evaluation, spec
- 作者：Chaoyue Song, Tianshi Cao, Kangxue Yin, Shengyu Huang, Tianchang Shen, Zan Gojcic, Fayao Liu, Guosheng Lin, Jiawei Ren
- 链接：[arXiv](https://arxiv.org/abs/2612.04354) · [PDF](https://arxiv.org/pdf/2612.04354) · [HF](https://huggingface.co/papers/2612.04354)

Extending video reshooting from general scenes to object interactions requires preserving contact, motion, and object state across viewpoints. However, existing synchronized multi-view datasets offer limited coverage of interaction dynamics under diverse camera trajectories. We present Rover for interaction-preserving video reshooting. Our approach distills interaction and dynamics priors from a pretrained video…

## 17. EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation

- 分数：21.5  ·  HF 赞：11  ·  来源：huggingface
- 兴趣命中：agent, memory, reinforcement learning, planning, retrieval
- 作者：Yifei Jia, Pengjun Fang, Yazhou Xing, Jingyi Fa, Junhong Ruan, Runtao Liu, Yingqing He, Yaguang Wu, Xiangjun Huang, Qifeng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.00098) · [PDF](https://arxiv.org/pdf/2612.00098) · [HF](https://huggingface.co/papers/2612.00098)

Consistent long video generation requires preserving entity identity while tracking evolving states. Existing planning-based methods typically predefine entity-state trajectories and visual references, which can diverge from the actual content of generated clips and continuing user inputs. We introduce EvoMA, an Evolving Entity Memory Agent that treats memory management as an online decision-making process. EvoMA…

## 18. Synchro: Learning a Unified Video World Model with View-Time Autoregression

- 分数：21.0  ·  HF 赞：10  ·  来源：huggingface + arxiv
- 兴趣命中：memory, retrieval
- 作者：Zun Wang, Yicong Hong, Chongjian Ge, Jialu Li, Sihui Ji, Yidong Huang, Hao Tan, Yang Zhou, Mohit Bansal
- 链接：[arXiv](https://arxiv.org/abs/2612.04228) · [PDF](https://arxiv.org/pdf/2612.04228) · [HF](https://huggingface.co/papers/2612.04228)

Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time. We introduce Synchro, a video world model that unifies these settings through view-time autoregression. Synchro generates one video chunk of any view at a time, conditioned on a shared memory of all given and generated observations. This formulation…

## 19. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation

- 分数：21.0  ·  HF 赞：6  ·  来源：huggingface + arxiv
- 兴趣命中：language model, large language, spec
- 作者：Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze, Louis Serrano, Maria Marchenko, Bernhard Stadlbauer, Quercus Hernández, Nathan Simpson, Léo Cotteleer, Colin Bonatti, Iván Cuevas Salazar, Aaron Abentheuer, Dennis Just, Félix Chrétien, Gabriel Mitchell, Hugo Puflett, Miks Mikelsons, Nikolay Nikolov, Sophia Escheu, Vedant Gurav, Abdelaziz Bounhar, Abhijeet Somani, Aditi Kabra, Adrian Valente, Adrien Petralia, Adrien Sadé, Alan Jeffares, Albert Jiang, Alberto Bietti, Aleksandr Timashov, Alexandre Cahill, Alexandre Gavaudan, Alexandre Laval, Alexandre Sablayrolles, Alexandros Sanchez Vassopoulos, Amelie Heliou, Amos You, André Jonasson, Andreas Fürst, Andrew Bai, Andrew Zhao, Andy Ehrenberg, Andy Lo, Angele Lenglemetz, Anmol Agarwal, Antonia Calvi, Antonio Tirone, Anupriya Singh, Arata Suzuki, Arjun Majumdar, Arthur Fournier, Artjom Joosen, Ash Kumar, Augustin Lombard, Avi Sooriyarachchi, Aylin Guliz Akkus, Aysenur Karaduman Utkur, Bachir Djermani, Baptiste Bout, Baptiste Rozière, Barna Pásztor, Baudouin De Monicault, Benjamin Tibi, Benno Stein, Bhargavi Bhaskar, Binbing Hou, Błażej Osiński, Boris van Breugel, Brennan Sprinkle, Camille Le Scao, Chaoran Yu, Charlotte Cronjäger, Chen-Yo Sun, Chris Bamford, Christian Wallenwein, Christophe Renaudin, Clémence Lanfranchi, Corentin Barreau, Corentin Sautier, Cyprien Courtot, Daniel Lopes, Daniel Marczak, Darius Dabert, David Pohl, Diba Hashemi, Dylan Rubini, Dzmitry Soupel, Elizaveta Demyanenko, Elliot Chane-Sane, Emilien Fugier, Emma Bou Hanna, Emmanuel Gottlob, Erik Aas, Etienne Duchesne, Etienne Goffinet, Fabian Paischer, Fabian Schlager, Faruk Ahmed, Federico Baldassarre, Félix Rosseeuw, Filip Szatkowski, Filippo Vicentini, Florian Wiesner, Gabrielle Berrada, Gaëtan Ecrepont, Gaspard Blanchet, Gaspard Donada Vidal, Gaurav Mahajan, Gauthier Guinet, Genevieve Hayes, George Christoglou, Georgii Novikov, Giada Pistilli, Gonzague de Carpentier, Graeme Nail, Guillaume Breton, Guillaume Kunsch, Guillaume Lample, Guillaume Martin, Guillaume Raille, Guillaume Richard, Guillem Simeon Miquel, Gunjan Dhanuka, Gunshi Gupta, Hamza Senhaji Rhazi, Han Zhou, Hédi Hadiji, Himanshu Jaju, Hope McGovern, Hubert de Parseval, Hugo Cisneros, Hugo Germain, Hugo Thimonier, Hugo Venturini, Iliass Lasri, Ilyas Oulkadda, Jacques Sun, Jade Hardouin, Jan Den Uijl, Jan Ludziejewski, Jason Rute, Jean de Becdelièvre, Jean-Malo Delignon, Jean Quentin, Jessica Chudnovsky, Jianchao Li, Jie Zhang, Joachim Studnia, Joep Barmentlo, John Harvill, Jonas Amar, Jonas Schweizer, Jonathan Roberts, Joséphine Delas, Josselin Somerville Roberts, Jules Depersin, Julia Jankowska, Julien Denize, Julien Tauran, Julien Verlaguet, Kartik Khandelwal, Kathleen Butler, Kelvin Ou, Keming Yi, Khyathi Chandu, Kilian Tep, Konstantin Mishchenko, Kriz Chan, Kush Jain, Larissa Laich, Laura Calem, Laurence Aitchison, Laurent Callot, Laurent Direr, Laurent Fainsin, Léonard Blier, Loic Chadoutaud, Loïck Chambon, Lorenzo Proietti, Louis Faucon, Louis Martin, Lu Li, Luc Boudier, Lucas Fernandes Martins, Lucas Mebille, Lucile Saulnier, Ludovic Ho Fuh, Luis Montero, Łukasz Borchmann, Maarten Buyl, Malik Hassan Raza, Manon Chossegros, Marcin Możejko, Margaret Jennings, Maria Cuder Vera, Martin Alexandre, Mathieu Poirée, Mathieu Schmitt, Mathilde Guillaumin, Mathis Felardos Saint Jean, Matthieu André, Matthieu Dinot, Matthieu Futeral, Mauro Comi, Max Mynter, Maxim Hugo Berman, Maxime Darrin, Maxime Louis, Maximilian Augustin, Maximilian Müller, Mehdi Bouaziz, Melina Jingting binti Laimon, Mert Unsal, Mia Chiquier, Michael Pilcer, Michał Pietruszka, Michał Zając, Mickaël Seznec, Mikhail Biriuchinskii, Minh-Quang Pham, Minwoo Kang, Mircea Lica, Morgane Rivière, Namit Katariya, Nathan Bout, Nathan Grinsztajn, Neeraj Aggarwal, Neil Mallinar, Nick Bührer, Nicolas Moreau, Nicolas Schuhl, Nicolò Lucchesi, Ola Mysiak, Oliver Leicht, Olivier Bousquet, Olivier Koch, Parag Jain, Patricia Wang, Patrick von Platen, Patryk Saffer, Paul Jacob, Paul Teiletche, Paul Wambergue, Paula Kurylowicz, Pavankumar Reddy Muddireddy, Philippe Formont, Philippe Pinel, Philomène Chagniot, Pierre-André Savalle, Pierre Stock, Piotr Miłoś, Poojan Shah, Prateek Gupta, Pravesh Agrawal, Quentin Desreumaux, Quentin Selle, Quentin Torroba, Quentin Wargnier, Ram Ramrakhya, Randall Isenhour, Ranjit Parva, Raphaël Balouka, Raphael Rialland, Raul Perez Pelaez, Rémi Delacourt, Rishi Shah, Rob Romijnders, Rohan Shah, Rohin Arora, Romain Sauvestre, Roman Soletskyi, Ronan Riochet, Rosalie Millner, Ruben Ohlsson, Rupert Menneer, Sagar Vaze, Samira Zahidi, Samuel Barry, Samuel Belkadi, Samuel Humeau, Samuele Papa, Sanchit Gandhi, Sandeep Subramanian, Sandeep Suresh Cranganore, Sarthak Mittal, Saskia Marie Adaime, Sean Cha, Sebastian Kaltenbach, Shashwat Verma, Sherif Waly, Shrimai Prabhumoye, Siddhant Ramesh Waghjale, Siddharth Gandhi, Simon Lepage, Siva Reddy Goli, Soham Ghosh, Sophie Marbach, Srijan Mishra, Stanislas Lange, Steve Hong, Sumukh Aithal, Szymon Antoniak, Tarun Kumar Vangani, Teddy Turquet, Teven Le Scao, Théo Cachet, Thibaut Lavril, Thomas Chabal, Thomas Coste, Thomas Defard, Thomas Foubert, Thomas Loux, Thomas Robert, Thomas Wang, Tim Dockhorn, Tim Lawson, Tim Wallis, Tobias Kronlachner, Tom Bewley, Tom Edwards, Tomas Hodan, Triantafyllos Afouras, Tuhin Das, Tyler Wang, Udit Saxena, Ulrick Blé, Umar Jamil, Umberto Tomasini, Valentin Macé, Van Phung, Vibha Masti, Victor Jouault, Victor Letzelter, Victor Paltz, Victor Poucheret, Vincent Maladière, Vincent Pfister, Virgile Richard, Vladislav Bataev, Wassim Bouaziz, Wen Ding Li, Will Flanagan, William Havard, William Marshall, Witold Jędrzejewski, Xing Han Lu, Xinghui Li, Xingran Guo, Xinyu Yang, Xuanyu Zhang, Yann Viegas, Yannic Neuhaus, Yassine El Ouahidi, Yassine Turki, Yassir Bendou, Yeajin Ahn, Yessin Moakher, Yi He, Yihan Wang, Yimu Pan, Yuying Zhu, Yves Martin, Zaccharie Ramzi, Zhenlin Xu, Zsófia Csákány, Neil Ashton, Dominik Nuss, Johannes Brandstetter
- 链接：[arXiv](https://arxiv.org/abs/2612.04257) · [PDF](https://arxiv.org/pdf/2612.04257) · [HF](https://huggingface.co/papers/2612.04257)

Explicit finite-element analysis is the main tool for assessing crash safety in vehicle development. Simulations reduce the need for physical crash tests, but they remain expensive. A single full-vehicle run takes hours or days on hundreds to thousands of CPU cores, and tens of thousands of virtual crash tests are needed before a new vehicle reaches production. AI models that approximate the solver output in seconds…

## 20. KEEP: Dynamic Expert Sparsification for Mixture-of-Experts Models

- 分数：20.5  ·  HF 赞：13  ·  来源：huggingface
- 兴趣命中：memory, coding, spec
- 作者：Maximilian Kleinegger, Dan Alistarh
- 链接：[arXiv](https://arxiv.org/abs/2611.36547) · [PDF](https://arxiv.org/pdf/2611.36547) · [HF](https://huggingface.co/papers/2611.36547)

Expert pruning, the process of removing a subset of routed experts from a Mixture-of-Experts (MoE) model, is a popular way to reduce the size of MoE models. However, currently, state-of-the-art methods fail to push beyond the 50% sparsity mark without significant accuracy degradation. Specifically, past this mark, models usually become task-specific or collapse in accuracy. In this paper, we show that this accuracy…

## 21. VERVE: Verified Visual Search

- 分数：20.0  ·  HF 赞：20  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Rui Xiao, Yiran Huang, Stephan Alaniz, Zeynep Akata
- 链接：[arXiv](https://arxiv.org/abs/2612.00589) · [PDF](https://arxiv.org/pdf/2612.00589) · [HF](https://huggingface.co/papers/2612.00589)

Recent visual search methods improve perception in high-resolution images, but these gains can come at a cost: reduced ability to recognize when no target satisfies the query (hallucination). We introduce Verified Visual Search (VERVE), a framework for measuring and mitigating this perception-hallucination trade-off. Our VERVE-MCQ benchmark pairs positive visual search queries with minimally edited negative…

## 22. RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video

- 分数：20.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：memory, benchmark, language model, spec
- 作者：Wenqi Jia, Junho Kim, James Matthew Rehg
- 链接：[arXiv](https://arxiv.org/abs/2612.01173) · [PDF](https://arxiv.org/pdf/2612.01173) · [HF](https://huggingface.co/papers/2612.01173)

We introduce RePin, a benchmark for interaction-grounded object memory in egocentric video. Its three connected tasks (Instance Identification, Place Tracking, and Direction Estimation) link a past use event to a specific instance among similar objects, its latest resting place, and that place's direction from the current view. The target object is out of view for place and direction queries. Matched questions about…

## 23. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing

- 分数：19.5  ·  HF 赞：11  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Cheng Cui, Zhichao Liu, Yubo Zhang, Mengjie Wang, Jiyu Zhuang, Yizhan Huang, Changda Zhou, Yannian Fu, Qunyi Xie, Xiaolong Ma, Hongbin Zhang, Yi Yang, Lei Jia
- 链接：[arXiv](https://arxiv.org/abs/2612.04209) · [PDF](https://arxiv.org/pdf/2612.04209) · [HF](https://huggingface.co/papers/2612.04209)

PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: layout mistakes on photographed and deformed pages, and long-tail content the recognizer rarely sees. Its new layout model, PP-DocLayoutV4, predicts quadrilateral boxes, estimates page geometry for rectification and orders elements by jointly modeling successor and precedence…

## 24. UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory

- 分数：19.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：agent, memory, evaluation, benchmark
- 作者：Xiyao Deng, Zhiyang Deng, Xingyi Yang, Yeying Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.02942) · [PDF](https://arxiv.org/pdf/2612.02942) · [HF](https://huggingface.co/papers/2612.02942)

Playable generative worlds must preserve the appearance of previously rendered surfaces across long-horizon revisits during real-time exploration -- a capability we call interactive appearance persistence. Evaluating this capability under real-time interaction requires trajectories that combine rapid, controllable actions with nonlinear motion and long intervals between visits. Benchmarks based on passive video,…

## 25. CORO-V: Consistent Orientations of Multiple Objects in Video

- 分数：19.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：reasoning, language model, coding
- 作者：Taha Koleilat, Alborz Rezazadeh Sereshkeh, Srinivas Parthasarathy, Sowndarya Sundar, Bryan A. Plummer, Kah Kuen Fu, Jim Thomas, Ahmed Abdelreheem
- 链接：[arXiv](https://arxiv.org/abs/2612.04204) · [PDF](https://arxiv.org/pdf/2612.04204) · [HF](https://huggingface.co/papers/2612.04204)

The orientations of objects in a video are not independent: the surrounding scene and the other objects provide cues about an object's orientation, and the way it changes over time provides another. Current orientation foundation models use neither cue: they estimate each object from a crop and relate at most two of its views. We introduce CORO-V (Consistent ORientations of Objects in Video), a model for…

## 26. Fast and Adaptive Visual Memory for Video and World Models

- 分数：18.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：memory, benchmark, retrieval
- 作者：Liyuan Zhu, Chao Liu, Julius Berner, Tao Sun, Ying Shen, Shengyu Huang, Tianye Li, Amrita Mazumdar, Rafał Karp, Enting Liu, Haithem Turki, Gordon Wetzstein, Iro Armeni, Shalini De Mello, Alex Trevithick
- 链接：[arXiv](https://arxiv.org/abs/2612.04174) · [PDF](https://arxiv.org/pdf/2612.04174) · [HF](https://huggingface.co/papers/2612.04174)

We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models. We introduce the first motion-compensated tubelet codec designed for generative video models: to encode an observation, it warps its own reconstruction of the previous frame with estimated flow and stores additional multi-scale tubelets only where this warping fails. We condition video models on this codec memory,…

## 27. Open-OmniCoach: Evidence-Enhanced Trajectory Learning for Omni Video Agents

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Weisong Liu, Xiangtai Li, Haochen Wang, Haiquan Wen, Zhaoxiang Zhang
- 链接：[arXiv](https://arxiv.org/abs/2611.31891) · [PDF](https://arxiv.org/pdf/2611.31891) · [HF](https://huggingface.co/papers/2611.31891)

Training capable omni video agents requires more than diverse question-answer pairs: agents must learn to reliably find, connect, and correct task-relevant evidence in omni-setting. However, we argue that existing data pipelines provide limited control over task-relevant evidence and weak supervision for these capabilities. In this work, we present Open OmniCoach, a new framework for evidence-seeking omni video…

## 28. AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs

- 分数：18.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, coding
- 作者：Zechao Chen, Sijie Wang, Zheng Bian, Xiang Li, Runping Chen, Dabiao Huang, Zeyong Cai, Jianshe Zhang, Zhe Liu, Jiayu Pan, Yonghan Dong, Yaoyuan Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.03065) · [PDF](https://arxiv.org/pdf/2612.03065) · [HF](https://huggingface.co/papers/2612.03065)

We introduce a task construction method for evaluating coding agents on full-lifecycle LLM infrastructure engineering. Each task fixes the model workload, required computation, state transitions, and performance objectives while leaving implementation choices open. Using this method, we construct AscendInfraBench: 24 tasks on Ascend NPUs across Pre-Training, Reinforcement Learning (RL) Training, and Serving,…

## 29. GameSWE: Evaluating Coding Agents in Live Game Runtimes

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, benchmark, coding
- 作者：Hui Shen, Zhihan Liu, Xingzhi Li, Sihan Xu, Yifei Zuo, Wenhao Chai, Jisen Li, Zhuoran Yin, Changyi Yang, Chenyang Zhao, Wenjie Qu, Xianbang Wang, Xuesong Ye, Yunta Hsieh, Jiaxuan Luo, Zhuhan Bao, Zhengshen He, Yunge Wen, Jianing Ma, Guobin Zhang, Xin Wang, Zhongwei Wan, Hangrui Cao, Yuqing Jian, Shatong Zhu, Yifeng Liu, Xueshen Liu, Minkyoung Cho, Boyuan Zheng, Hei Ting, Chan, Zesen Zhao, Jingxuan Zhang, Hengyuan Zhang, Zunhai Su, Jing Xiong, Chaofan Tao, Ziheng Zhang, Kejing Xia, Xing Wei, Yuchen Jiang, Rui Hu, Xutao Ma, Zhen Qi, Zhen Zhang, Ping Zhang, Yichi Chen, Simo Zhang, Mengyao Wen, Xin Xu, Jiawei Lu, Yifan Zhang, Deyang Luorong, Ziyu Liu, Jirong Yang, Ruoke Zhang, Chenwei Wu, Minchen Luo, Yuanshuo Lu, Xiaoyin Qu, Qiao Xiao, Xinyuan Dai, Sangyu Pan, Muhammad Khaquan, Haizhong Zheng, Rui Sun, Zhongzhu Zhou, Yuwei Fang, Tianfu Fu, Kai Zhang, Ngai Wong, Mi Zhang, Zhaoran Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.39516) · [PDF](https://arxiv.org/pdf/2611.39516) · [HF](https://huggingface.co/papers/2611.39516)

Coding agents are increasingly evaluated on repository-level tasks, where a change is judged by the repository's own tests. Yet much software runs inside a live host program, where correctness depends on runtime state, lifecycle events, and third-party components loaded alongside it. We introduce GameSWE, a benchmark of 150 repair and construction tasks built from open-source mods for 12 popular games across five…

## 30. World Turing Machine: Learning Read-Write Memory for 3D Worlds

- 分数：17.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, memory, spec
- 作者：Mingrui Wu, Zhaozhi Wang, Shiping Fu, Kaicheng Yu, Qixiang Ye, Tong Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.00140) · [PDF](https://arxiv.org/pdf/2612.00140) · [HF](https://huggingface.co/papers/2612.00140)

Spatial world modeling requires collecting evidence across viewpoints and maintaining it in a persistent state for predictions at unobserved views. However, organizing and accessing such accumulated information over time remains a central challenge. In this study, we introduce the World Turing Machine (WTM), which addresses this through learned read-write computation over an Address-Content memory. This memory…

## 31. Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation

- 分数：17.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, reinforcement learning, benchmark, language model, spec, retrieval
- 作者：Yuan Gao, Chen Li, Lim Yung Loon, Finn Rasmus Schäfer, Felix Jahncke, Mattia Piccinini, Qunying Song, Sebastian Schmidt, Johannes Betz
- 链接：[arXiv](https://arxiv.org/abs/2612.02878) · [PDF](https://arxiv.org/pdf/2612.02878) · [HF](https://huggingface.co/papers/2612.02878)

Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to generate programs in Scenic, a human- and machine-readable domain-specific language for representing driving scenarios. However, generating diverse, executable scenarios that faithfully reflect the…

## 32. DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation

- 分数：17.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：reasoning, reinforcement learning, evaluation, benchmark, spec
- 作者：Zhongjin Luo, Haiyang Sun, Naiyu Fang, Zhenwei Wu, Shuhan Fang, Zhoujian Li, Siyuan Huang, Jianbo Liu, Hongsheng Li
- 链接：[arXiv](https://arxiv.org/abs/2612.03165) · [PDF](https://arxiv.org/pdf/2612.03165) · [HF](https://huggingface.co/papers/2612.03165)

Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and…

## 33. PVGT: Pixel-Aware Visual Geometry Transformer for Feed-Forward 3D Reconstruction

- 分数：16.5  ·  HF 赞：5  ·  来源：huggingface + arxiv
- 兴趣命中：benchmark
- 作者：Yijing Guo, Yujiao Shi, Xuying Zhang, Modi Jin, Haoran Li, Yanwen Ma, Ming-Ming Cheng, Haoyang Huang, Nan Duan
- 链接：[arXiv](https://arxiv.org/abs/2612.03790) · [PDF](https://arxiv.org/pdf/2612.03790) · [HF](https://huggingface.co/papers/2612.03790)

Feed-forward 3D reconstruction models have made remarkable progress in recovering camera poses and dense geometry from unposed images. However, achieving fine-grained geometric consistency across views remains challenging because multi-view interactions predominantly operate on patch-level representations. We find that simply enlarging the same images by bicubic interpolation reduces depth errors near geometric…

## 34. Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context

- 分数：16.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, long context, reasoning, benchmark, language model, large language, coding
- 作者：Ben Krause
- 链接：[arXiv](https://arxiv.org/abs/2611.41874) · [PDF](https://arxiv.org/pdf/2611.41874) · [HF](https://huggingface.co/papers/2611.41874)

Millie 2 runs a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM. At that length, its compressed weights and attention data occupy 69.5 GB. On an iPhone 18 Pro, it generates 14.1 tokens/s at short context and 9.9 tokens/s when answering a question about a million-token document. Millie 2 streams model weights by predicting which experts a layer will use and favoring…

## 35. Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds

- 分数：16.0  ·  HF 赞：8  ·  来源：huggingface
- 兴趣命中：agent, reasoning
- 作者：Jing Wang, Modi Jin, Shichao Chen
- 链接：[arXiv](https://arxiv.org/abs/2611.35460) · [PDF](https://arxiv.org/pdf/2611.35460) · [HF](https://huggingface.co/papers/2611.35460)

Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides…

## 36. VideoBanana: Agentic Multi-Turn Conversational Video Editing

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Jiayi Zhang, Xiangbo Gao, Vardhan Dongre, Franck Dernoncourt, Ryan A. Rossi, Zhengzhong Tu
- 链接：[arXiv](https://arxiv.org/abs/2611.35928) · [PDF](https://arxiv.org/pdf/2611.35928) · [HF](https://huggingface.co/papers/2611.35928)

Video editing is often multi-turn and conversational. Within one session, a user gives instruction after instruction, and each result should reflect all of them so far. Each instruction depends on the conversation history, so it can revise or undo an earlier edit. Instruction-guided video editors, however, are built for a single request on the source video, and existing video editing benchmarks score each request on…

## 37. Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics

- 分数：16.0  ·  HF 赞：4  ·  来源：huggingface
- 兴趣命中：agent, language model, spec
- 作者：Xin Li, Yuchen Xie, Hao Jiang, Wei Chow, Jia-Wang Bian, Chau Yuen
- 链接：[arXiv](https://arxiv.org/abs/2612.03471) · [PDF](https://arxiv.org/pdf/2612.03471) · [HF](https://huggingface.co/papers/2612.03471)

Video generators can render a convincing bouncing ball, but its motion rarely follows the prompt. Recent agents simulate the motion first and have a generator render it, but none checks the delivered video against its simulation, and the generator can drift from it. We introduce PhysVideo, an agent that also measures acceleration, period and rebound ratio in each generated video and reconciles them with its own…

## 38. AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly

- 分数：15.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：agent, benchmark
- 作者：Lian Fu, Fengbi Lan, Ruihan Yu, Kaipeng Zhang, Zhixiang Wang
- 链接：[arXiv](https://arxiv.org/abs/2611.40798) · [PDF](https://arxiv.org/pdf/2611.40798) · [HF](https://huggingface.co/papers/2611.40798)

Articulated 3D assets, doors, drawers, faucets, appliances, are essential ingredients for physical simulation, embodied AI training, and interactive content, yet authoring them remains expensive, because every part must be placed at the right pose and scale and every joint must be given the right pivot and axis. Feed-forward models are trained on a fixed set of categories and struggle with out-of-distribution…

## 39. SAVERA: Bridging Frozen Vision and Language Models via Sparse Alignment and Visual Evidence Reuse

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：language model, coding, spec
- 作者：Jiajun Shen, Chuancheng Shi, Jiayi Lyu, Yanpeng Sun, Fei Shen, Tat-Seng Chua
- 链接：[arXiv](https://arxiv.org/abs/2611.32828) · [PDF](https://arxiv.org/pdf/2611.32828) · [HF](https://huggingface.co/papers/2611.32828)

Independently pretrained vision and language models may learn shared structures of the same underlying world, providing a foundation for combining them to build multimodal capabilities. However, a key challenge remains in aligning cross-modal feature representations while preserving access to visual information before and after language adaptation. To this end, we propose sparse alignment with visual evidence-guided…

## 40. SWGDN: Improving Gated Delta Networks with Sliding-Window Attention

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：memory, benchmark, spec
- 作者：Yuchen Song
- 链接：[arXiv](https://arxiv.org/abs/2611.33257) · [PDF](https://arxiv.org/pdf/2611.33257) · [HF](https://huggingface.co/papers/2611.33257)

Linear attention compresses historical context into a fixed-size recurrent state, reducing the computational and memory costs of long-sequence modeling. From the perspective of test-time regression (TTR), the state matrix can be viewed as an online-learned regression model, where keys and values serve as inputs and targets respectively, and queries are used to read from the model. From this perspective, the…

## 41. What Survives Preregistered Testing in Multi-Agent Handoffs?

- 分数：15.0  ·  HF 赞：2  ·  来源：huggingface + arxiv
- 兴趣命中：agent
- 作者：Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.04274) · [PDF](https://arxiv.org/pdf/2612.04274) · [HF](https://huggingface.co/papers/2612.04274)

A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested which handoff designs keep such requirements in seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no…

## 42. Characterizing Latent Reasoning Dynamics in LLMs

- 分数：14.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：reasoning, spec
- 作者：Prateek Humane, Supriyo Chakraborty, Atharv Naphade, Sabmit Sahu, Irina Rish
- 链接：[arXiv](https://arxiv.org/abs/2612.02425) · [PDF](https://arxiv.org/pdf/2612.02425) · [HF](https://huggingface.co/papers/2612.02425)

Reasoning in LLMs is typically explained through two distinct mechanisms: the autoregressive generation of discrete tokens, and the looped refinement of a continuous latent state. Both improve performance by increasing inference-time computation, yet the continuous computational dynamics underlying an off-the-shelf, token-based model's reasoning have not been directly observed. We bridge this gap by formalizing…

## 43. PROPS: Can Visual Generators Keep the Current Look of a Prop?

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：agent, evaluation, benchmark
- 作者：Xiangzhao Hao, Dianyi Wang, Keyan Zhou, Yiqian Zhang, Zefeng Zhang, Bailin Li, Kun Zhan, Junchi Yan
- 链接：[arXiv](https://arxiv.org/abs/2611.29665) · [PDF](https://arxiv.org/pdf/2611.29665) · [HF](https://huggingface.co/papers/2611.29665)

Many generation tasks draw the next image from a visual history, such as storyboards, illustrated stories and multi-turn editing. A new request often states what happens next without restating how earlier objects look. Instead of recovering an object's current look from the history, generators often redraw it from the request alone or bring back an outdated look, and the error can carry into later steps. We call…

## 44. GovernRAG: Governance of Retrieval and Response Generation

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model, spec, retrieval
- 作者：Madhav Sunil, Tasneem AS
- 链接：[arXiv](https://arxiv.org/abs/2612.02208) · [PDF](https://arxiv.org/pdf/2612.02208) · [HF](https://huggingface.co/papers/2612.02208)

Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieval, document versioning, evidence tracking, grounding checks, and abstention address individual failure modes, but do not jointly preserve the scope of a human deployment approval as sources and their…

## 45. Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface + arxiv
- 兴趣命中：spec
- 作者：Zihao Wu, Bohan Zeng, Kuo Wang, Yifan Dai, Yuran Wang, Daili Hua, Chengzhuo Tong, Yuanxing Zhang, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.03722) · [PDF](https://arxiv.org/pdf/2612.03722) · [HF](https://huggingface.co/papers/2612.03722)

Occlusions in monocular video leave 3D human motion underconstrained, even when pretrained diffusion models provide plausible completions. A limb hidden in one interval may be reliably visible elsewhere in the same video. We propose a test-time training (TTT) framework for motion diffusion that turns these observations into a self-supervised recovery objective. We mask the limb in RGB frames where it is reliably…

## 46. Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor

- 分数：14.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark, spec
- 作者：Xin Li, Yiyang Zhu, Chau Yuen
- 链接：[arXiv](https://arxiv.org/abs/2612.03464) · [PDF](https://arxiv.org/pdf/2612.03464) · [HF](https://huggingface.co/papers/2612.03464)

Mapping the buildings of a city from radio measurements is a long-standing goal in wireless sensing. A receiver driven along a few streets records the power of a transmitter, but recovering 3D geometry from such sparse readings is ill-posed, since many different cities fit the same measurements. Most existing methods reduce this ambiguity by relying on known building footprints, small areas or binary layouts. This…

## 47. Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs

- 分数：14.0  ·  HF 赞：0  ·  来源：huggingface
- 兴趣命中：reasoning, benchmark, spec
- 作者：Xavier Thomas, Shraman Pramanick, Hoang Nguyen, Subhashini Venugopalan, Makarand Tapaswi, Deepti Ghadiyaram
- 链接：[arXiv](https://arxiv.org/abs/2612.03034) · [PDF](https://arxiv.org/pdf/2612.03034) · [HF](https://huggingface.co/papers/2612.03034)

Shown two videos with the same content but different temporal structure, Multimodal LLMs (MLLMs) struggle to tell them apart. Motivated by the Platonic Representation Hypothesis, we ask: is the temporal information captured by the vision encoder preserved throughout all layers of the language decoder? To this end, we measure the alignment between the visual representations from the MLLM's vision encoder and its…

## 48. STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification

- 分数：13.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh
- 链接：[arXiv](https://arxiv.org/abs/2612.03230) · [PDF](https://arxiv.org/pdf/2612.03230) · [HF](https://huggingface.co/papers/2612.03230)

4D Gaussian Splatting (4DGS) synthesizes novel views of dynamic scenes in real time, but the Level-of-Detail (LoD) of its renderings is fixed to the spatio-temporal resolution of the training videos. In practice, however, users demand more than novel view synthesis, such as zooming into regions of interest or slowing playback down, which requires rendering views at spatio-temporal resolutions beyond those observed…

## 49. Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, spec
- 作者：Keisuke Watanabe, Kazuki Nakayashiki
- 链接：[arXiv](https://arxiv.org/abs/2611.41860) · [PDF](https://arxiv.org/pdf/2611.41860) · [HF](https://huggingface.co/papers/2611.41860)

When a person asks an AI assistant a question, the assistant may fetch a web page for that person and may then send the person to it. Site owners see both events in their logs, but to our knowledge prior studies count either crawler requests or referral traffic, not both on the same pages. We report an observational log study on glasp.co, a site of YouTube summary pages, covering tens of thousands of pages that…

## 50. Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：agent, coding
- 作者：Xiaobo Chen, Yan Mo, Sihong He
- 链接：[arXiv](https://arxiv.org/abs/2612.02421) · [PDF](https://arxiv.org/pdf/2612.02421) · [HF](https://huggingface.co/papers/2612.02421)

Coding agents are asked to make continuous integration (CI) pass, and many pipelines accept a repair once the static-analysis warning is gone and the build is green. We ask whether a green build means the bug is fixed. We study one trap: a flagged exception handler in a function whose docstring says the exception must propagate. Hidden tests check the documented behavior. In two synthetic-code studies, one…

## 51. AnyH: One Action-Chunking Policy for Any Execution Horizon

- 分数：13.5  ·  HF 赞：3  ·  来源：huggingface
- 兴趣命中：spec, planning
- 作者：Guian Fang, Hai Ci, Mike Zheng Shou
- 链接：[arXiv](https://arxiv.org/abs/2612.04360) · [PDF](https://arxiv.org/pdf/2612.04360) · [HF](https://huggingface.co/papers/2612.04360)

Modern robot manipulation policies predict action chunks and execute a prefix before replanning. The execution horizon governs a fundamental deployment trade-off: short horizons exhaust their action queue when inference is delayed, whereas long horizons commit to outdated observations as the scene evolves. Existing chunking policies nevertheless fix the execution horizon during training, leaving one model unable to…

## 52. Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Liang Dong, Haowen Xu, Tieyue Yin, Yunfeng Wu, Jun Sun, Songhua Liu, Yingtian Zou
- 链接：[arXiv](https://arxiv.org/abs/2611.37479) · [PDF](https://arxiv.org/pdf/2611.37479) · [HF](https://huggingface.co/papers/2611.37479)

Generating physically coherent videos from a first frame, a scene description, and an action instruction requires coordinating subject motion with scene geometry and visibility over time. Existing methods commonly use image-plane motion, trajectories, geometry, or rendered outputs as control conditions. Three-dimensional spatial information plays a crucial role in guiding physically plausible video generation, as it…

## 53. Exceeding Structural Pruning for Diffusion Transformers without Training

- 分数：13.0  ·  HF 赞：6  ·  来源：huggingface
- 兴趣命中：benchmark
- 作者：Peizhen Zhang, Ziang Wu, Yang Li, Shuai Shao, Miles Yang, Zhao Zhong
- 链接：[arXiv](https://arxiv.org/abs/2611.40797) · [PDF](https://arxiv.org/pdf/2611.40797) · [HF](https://huggingface.co/papers/2611.40797)

Modern generative models are getting better, which is normally accompanied by parameter up-scaling that gradually increases the deployment difficulty. Structural pruning is an effective solution to mitigate this issue but it often requires costly post-pruning recovery training (distillation or even further fine-tuning). To this end, we present XSP, a very efficient diffusion transformer-based structural compression…

## 54. Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs

- 分数：13.0  ·  HF 赞：2  ·  来源：huggingface
- 兴趣命中：benchmark, language model
- 作者：Finn Rasmus Schäfer, Kaan Becker, Yuan Gao, Dingrui Wang, Mattia Piccinini, Stephan Günnemann, Sebastian Schmidt, Johannes Betz
- 链接：[arXiv](https://arxiv.org/abs/2612.01612) · [PDF](https://arxiv.org/pdf/2612.01612) · [HF](https://huggingface.co/papers/2612.01612)

When poor lighting or blur hides camera detail, LiDAR and radar can still give driving vision-language models (VLMs) distance and motion measurements. Their benefit depends on how accurately the model reports them, but altering or removing an input shows only that it is used, not that it is read. We ask whether VLMs report these measurements accurately and how representation, training, and degraded or missing inputs…

## 55. MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision

- 分数：12.5  ·  HF 赞：5  ·  来源：huggingface
- 兴趣命中：memory
- 作者：Mingxin Wang, Enyi Wang, Yikun Wang, Haoning Wu, Chuxi Xu, Bowen Jing, Bin Qian, Yingdong Hu, Yan Wang, Houde Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.03426) · [PDF](https://arxiv.org/pdf/2612.03426) · [HF](https://huggingface.co/papers/2612.03426)

World action models (WAMs) have demonstrated promising capabilities in robotic manipulation, yet their limited access to historical observations hinders performance on memory-dependent tasks. Retaining extensive history incurs substantial computational costs, while aggressive compression risks discarding crucial temporal dynamics and fine-grained spatial details. To address these challenges, we propose MemE-WAM, a…

## 56. Rethinking Cross-View Geo-Localization: A Probabilistic Motivation

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：evaluation, benchmark
- 作者：Zonglin Lyu, Xiaohan Zhang, Yancheng Zhang, Guangyu Sun, Safwan Wshah, Chen Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.02623) · [PDF](https://arxiv.org/pdf/2612.02623) · [HF](https://huggingface.co/papers/2612.02623)

Cross-view geo-localization (CVGL) matches a street-view query, typically a panorama, to a geo-tagged satellite reference image of the same location. Existing methods primarily address the severe viewpoint gap between the two modalities, but pay much less attention to appearance variation caused by weather and daylight. We model a CVGL image as x=Φ(z,v,a,ξ), where Φ is an image formation function and z denotes…

## 57. SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models

- 分数：12.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：memory, benchmark
- 作者：Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, Chi-Pin Huang, Fu-En Yang, Yu-Chiang Frank Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.03522) · [PDF](https://arxiv.org/pdf/2612.03522) · [HF](https://huggingface.co/papers/2612.03522)

Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions. While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual history alone does not record what the robot has done. In this…

## 58. GRAVITY: Physically Grounded Audio-Visual Object Removal

- 分数：11.5  ·  HF 赞：7  ·  来源：huggingface
- 兴趣命中：-
- 作者：Zijun Cui, Weiguo Pian, Kai Wang, Saksham Singh Kushwaha, Sayan Nag, Qi Chen, Kuldeep Kulkarni, Yapeng Tian
- 链接：[arXiv](https://arxiv.org/abs/2612.00215) · [PDF](https://arxiv.org/pdf/2612.00215) · [HF](https://huggingface.co/papers/2612.00215)

Removing an object from interactions changes the state of the world, and a different state leads to a different future: other objects could take new paths, contact new objects of different materials, and make new sounds. Recent video object removal methods begin to delete an object together with some of its effects: if a hand were deleted, the balloon it held would float up. However, these models fail when the…

## 59. Born Attention is Linear: Exact Sub-Quadratic Attention and Constant-State Inference from Quantum Measurement

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：coding
- 作者：Marcel Crasmaru
- 链接：[arXiv](https://arxiv.org/abs/2612.02459) · [PDF](https://arxiv.org/pdf/2612.02459) · [HF](https://huggingface.co/papers/2612.02459)

Softmax attention costs O(T^2) in sequence length because the exponential kernel has no finite feature map, so linear-time variants approximate it. We observe that Born-rule attention, whose weights are quantum-measurement probabilities |<Q_k,K_j>|^2 over complex queries and keys, is an exact finite kernel with the rank-one density-matrix feature map rho_x = x x^dagger, since |<Q_k,K_j>|^2 = tr(rho_Q rho_K). As the…

## 60. EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：spec
- 作者：Buddhi Wijenayake, Rohita Mocharla, Dhananjaya Jayasundara, Vishal M. Patel
- 链接：[arXiv](https://arxiv.org/abs/2611.39279) · [PDF](https://arxiv.org/pdf/2611.39279) · [HF](https://huggingface.co/papers/2611.39279)

Earth observation sensors measure different properties of a scene, but their availability varies across locations and dates. Reconstructing missing observations requires combining the available evidence while accounting for information that remains uncertain. We introduce Evidence-Aware Generative LatEnts (EAGLE) for generation and scene understanding from incomplete observations. EAGLE models encoded optical, SAR…

## 61. Supervise Relations, Not Answers: Relational State Identification for Spatial World Models

- 分数：10.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：language model
- 作者：Yihao Hu, Pan Wang, Yitong Lin, Xianglong Zeng, Deyuan Liu, Mingda Wan, Hang Wang, Yongqi Tong, Wei Wu, Zhihao Wen
- 链接：[arXiv](https://arxiv.org/abs/2611.41228) · [PDF](https://arxiv.org/pdf/2611.41228) · [HF](https://huggingface.co/papers/2611.41228)

Spatial answers do not uniquely determine the world they describe: two visual histories can agree on when a sink and a plant appeared together but not on which way the observer turned. Trained on one answer at a time, a model can therefore merge histories that other questions must tell apart, which we call query-induced state aliasing. We instead cast spatial representation learning as relational state…

## 62. Far, Not Just Long: What Limits Long-Context Speculative Decoding

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, coding, spec
- 作者：Xiaolin Lin, Kai-Chiang Wu, Freddy Gabbay, Shaoyi Huang, Bing Li, Grace Li Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.03576) · [PDF](https://arxiv.org/pdf/2612.03576) · [HF](https://huggingface.co/papers/2612.03576)

Speculative decoding speeds up large language models: a small drafter proposes several tokens, and the target model verifies them in one step. However, the acceptance of widely used drafters drops sharply on long inputs that the target handles well. We find that this drop comes mainly from distance: a drafter keeps its acceptance while the text it needs lies well within its effective range, the farthest distance it…

## 63. Fine-Tuning Large Models on Smaller GPUs: Does Streaming the Model One Layer at a Time (Layer-Streamed QLoRA) Match Standard QLoRA?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, language model, large language, spec
- 作者：Ashwini Mandal, Kashish Bataju, Projan Shakya, Supriya Adhikari, Shreya Shrestha, Kristina Ghimire, Vaghawan Ojha
- 链接：[arXiv](https://arxiv.org/abs/2612.03585) · [PDF](https://arxiv.org/pdf/2612.03585) · [HF](https://huggingface.co/papers/2612.03585)

Fine-tuning adapts pretrained large language models (LLMs) to specific tasks and domains, but full-parameter fine-tuning requires substantial GPU memory and computational resources. Low-Rank Adaptation (LoRA) addresses this limitation by freezing pretrained weights and learning lightweight low-rank matrices. QLoRA further reduces memory requirements by quantizing the frozen model weights to 4-bit precision while…

## 64. Exploratory Decoding: Navigating Continuous Behavioral Spaces for Diverse Open-Ended LLM Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, large language, coding
- 作者：Kaihua Tang, Ziqing Xia, Ruijie Rao, Jinggang Zhuo, Xindong Ding, Ling Fan, Xian-Sheng Hua
- 链接：[arXiv](https://arxiv.org/abs/2612.03587) · [PDF](https://arxiv.org/pdf/2612.03587) · [HF](https://huggingface.co/papers/2612.03587)

Large Language Models (LLMs) often generate homogeneous outputs for open-ended tasks, limiting their ability to support idea exploration. In this paper, we observe that simply increasing model scale fails to improve the diversity of LLM outputs, suggesting that creativity represents a distinct capability dimension beyond the traditional LLM scaling laws. Existing approaches either introduce unstructured randomness…

## 65. PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model, large language, spec, retrieval
- 作者：Kun Wang, Yongkang Wong, Zongyao Li, Satoshi Yamazaki, Jianquan Liu, Mohan Kankanhalli
- 链接：[arXiv](https://arxiv.org/abs/2612.03618) · [PDF](https://arxiv.org/pdf/2612.03618) · [HF](https://huggingface.co/papers/2612.03618)

Video moment retrieval aims to localize the specific temporal segment in an untrimmed video described by a natural-language query. While recent multimodal large language models (MLLMs) generate intermediate reasoning steps prior to answering, their training objectives primarily reward the final predicted moment, leaving the reasoning indirectly supervised, hard to control, and weakly coupled to the prediction. To…

## 66. Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, language model, retrieval
- 作者：Thu-Huong Vu, Christian Bizer
- 链接：[arXiv](https://arxiv.org/abs/2612.03623) · [PDF](https://arxiv.org/pdf/2612.03623) · [HF](https://huggingface.co/papers/2612.03623)

Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency and reliability. Retrieval-augmented generation (RAG) can fill table cells from the live web and link every value to the evidence that supports it, yet it is unclear how retrieval for this task is best…

## 67. AutoCache: Agentic Search for LLM Prefix Cache Compression

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, benchmark, coding, spec
- 作者：Chi-Chih Chang, Chien-Yu Lin, Yahya Emara, Ziang Song, Zihao Lin, Xilai Dai, Xuan Kelvin Zou, Kai-Chiang Wu, Carole-Jean Wu, Yang Song, Qifan Wang, Ziheng Jiang, Mohamed S. Abdelfattah
- 链接：[arXiv](https://arxiv.org/abs/2612.03651) · [PDF](https://arxiv.org/pdf/2612.03651) · [HF](https://huggingface.co/papers/2612.03651)

Storing and reusing computed states allows LLM serving systems to avoid redundant prefill computation for shared prefixes, reducing time to first token. As context lengths and the number of reusable prefixes grow, however, limited cache capacity forces evictions and expensive recomputation, making storage efficiency critical. This challenge is further complicated by modern hybrid architectures that maintain…

## 68. LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, evaluation, language model, large language, spec, retrieval
- 作者：Seungyoon Lee, Seongtae Hong, Sungbin Han, Jungseob Lee, Chanjun Park, Heuiseok Lim
- 链接：[arXiv](https://arxiv.org/abs/2612.03679) · [PDF](https://arxiv.org/pdf/2612.03679) · [HF](https://huggingface.co/papers/2612.03679)

Effective context compression for Retrieval-Augmented Generation (RAG) requires a careful balance among three competing objectives: preserving evidence for accurate answer generation, achieving substantial context reduction, and minimizing latency introduced by the compression process. However, existing approaches struggle to harmonize these aspects, relying either on heuristic supervision or on large language…

## 69. Who's Asking? A Role-Conditioned Benchmark for Operational Reasoning in Enterprise Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, spec
- 作者：Trishala Jayesh Ahalpara, Jesica Bauer
- 链接：[arXiv](https://arxiv.org/abs/2612.03696) · [PDF](https://arxiv.org/pdf/2612.03696) · [HF](https://huggingface.co/papers/2612.03696)

Enterprise agent benchmarks test whether a model can execute the work by opening an incident, routing it, closing it, but delegating judgment raises a harder question: can a model read the state of an operation and decide what to do, the way the person in a specific seat would? We show this question has no role-neutral answer. The same incident and audit data, read by an Incident Manager, Operations Manager, or…

## 70. KnowinBrain-1.5: Building an Embodied Vision-Language Model through Supervision and Capability Integration

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark, language model, spec
- 作者：Tan Su, HaoXiang Yang, Binghui Xie, Yangkai Wei, Ruxin Wang, Bingjie Wang, Xinyi Li, Jinghao Li, Peiran Dong, Tianyi Zhang, Zexi Li, Ruize Gao, Weilin Ruan, Yingjie Xu, Han Yang, Shiyuan Deng, Haojian Huang, Jianghan Wang, Hongli Shen, Kaiwen Zhou, James Cheng, Yinchuan Li
- 链接：[arXiv](https://arxiv.org/abs/2612.03702) · [PDF](https://arxiv.org/pdf/2612.03702) · [HF](https://huggingface.co/papers/2612.03702)

Embodied vision-language tasks require scene question answering, visual reasoning, and spatial grounding. We present KnowinBrain-1.5, built on Qwen3-VL-8B-Instruct, along with its training and evaluation recipe. We first train a shared foundation on approximately 1.05 million examples of multisource embodied supervision and then train a reasoning expert on 10,000 multiple-choice examples spanning eight capability…

## 71. PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Riccardo D'Ercole, Kaushik Pillalamarri, Eva Gmelich Meijling, Chiara Maria Cocchiara, Ranga Raju Vatsavai, Nicolas Longépé
- 链接：[arXiv](https://arxiv.org/abs/2612.03735) · [PDF](https://arxiv.org/pdf/2612.03735) · [HF](https://huggingface.co/papers/2612.03735)

Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interpret scientific outputs. Yet existing benchmarks often rely on static environments or evaluate execution trajectories and final answers separately, limiting their ability to assess the reliability of agents operating on real-world EO resources. We introduce PhiLiveBench,…

## 72. Inverse VFX: Recovering Executable Effect Trees from Text and Video

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language, coding, retrieval
- 作者：Dongge Yu, Yuran Wang, Bohan Zeng, Kaixin Zhu, Sheng Zhang, Yifan Yang, Zhou Liu, Daili Hua, Yifan Dai, Bozhou Li, Zihao Wu, Chengzhuo Tong, Kai Zeng, Ruichuan An, Xinlong Chen, Yang Shi, Yue Ding, Yiyan Ji, Heng Chang, Yuanxing Zhang, Wentao Zhang
- 链接：[arXiv](https://arxiv.org/abs/2612.03822) · [PDF](https://arxiv.org/pdf/2612.03822) · [HF](https://huggingface.co/papers/2612.03822)

Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film remain challenging. Video generators output pixels that cannot be edited, and large language models (LLMs) that write engine code face a vast interface in which errors often pass silently. To make effect generation executable and learnable, we cast it as an inverse problem: given…

## 73. AutoCache: Agent-Designed Caching for Image and Video Generation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, language model, large language
- 作者：Canyu Shen, Yang Chen, Gezhi Zhu, Xuemei Zhou, Teng Long, Vincent Tao Hu
- 链接：[arXiv](https://arxiv.org/abs/2612.03856) · [PDF](https://arxiv.org/pdf/2612.03856) · [HF](https://huggingface.co/papers/2612.03856)

Diffusion sampling is expensive because it repeatedly evaluates a large backbone. Caching accelerates it by reusing computations across steps. Existing methods use hand-designed signals and decision rules to determine when reuse is appropriate. These choices require expertise to develop. We introduce AutoCache, a training-free framework that uses a large language model (LLM) search agent to automatically discover…

## 74. SURE: Dual-Source Uncertainty-Aware Historical Memory for Aerial Vision-Language Navigation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Heyu Sun, Hao Zhu, Wenbin Liao, Xingzhou Zhang, Wei Li, Taoying Liu
- 链接：[arXiv](https://arxiv.org/abs/2612.03878) · [PDF](https://arxiv.org/pdf/2612.03878) · [HF](https://huggingface.co/papers/2612.03878)

Aerial vision-and-language navigation (AVLN) relies on historical observations to maintain scene context over long trajectories. However, relevance to an instruction does not guarantee the reliability of an observation. Ambiguous visual correspondences and uncertain geometric evidence can accumulate in historical memory and repeatedly interfere with subsequent target predictions. This paper presents SURE, a…

## 75. Recurloop Transformer: Superposition Across Depth and Tokens

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, coding
- 作者：Wenjun Feng, Yifei Shen, Hao Liu, Jinbo Sun, Haoxiang Guan, Guang Liang, Xiaoqian Cheng, Zhouchen Lin, Bin Shao, Jiyan He
- 链接：[arXiv](https://arxiv.org/abs/2612.03907) · [PDF](https://arxiv.org/pdf/2612.03907) · [HF](https://huggingface.co/papers/2612.03907)

Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at fixed parameter count, in both finite-data and fresh-data regimes. A natural route is superposition, reusing shared weights for multiple computation steps along the two orthogonal dimensions of autoregressive modeling. Vertical depth loops iterate shared layers within each…

## 76. Agentic program search for primordial black hole models in single-field inflation

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language, spec
- 作者：Ze-Yu Peng, Qing-Yu Lan, Zhan-He Wang, Gen Ye, Jun Zhang, Yun-Song Piao
- 链接：[arXiv](https://arxiv.org/abs/2612.03968) · [PDF](https://arxiv.org/pdf/2612.03968) · [HF](https://huggingface.co/papers/2612.03968)

A single-field model of inflation responsible for primordial black hole (PBH) dark matter while remaining consistent with the cosmic microwave background (CMB) is difficult to construct. In this paper, we automate this construction with AgenticEvolve (arXiv:2610.31326), our evolutionary program search framework driven by large language model (LLM) agents. Each run consists of several parallel searches, called…

## 77. MergePipe: A Budget-Aware Data Management System for Scalable LLM Merging

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec, planning
- 作者：Yuanyi Wang, Guanghao Zhu, Yanggan Gu, Su Lu, Yifan Yang, Xijun Xiang, Xuhuan Li, Kunxi Li, Zihao Wang, Zhaoyi Yan, Congkai Xie, Jianmin Wu, Hongxia Yang
- 链接：[arXiv](https://arxiv.org/abs/2612.04074) · [PDF](https://arxiv.org/pdf/2612.04074) · [HF](https://huggingface.co/papers/2612.04074)

Large language model (LLM) merging has become a key technique in modern LLM development pipelines, enabling the integration of multiple task- or domain-specific expert models without retraining. However, as the number of experts grows, existing merging implementations treat model parameters as unstructured files and execute merges in a stateless, one-shot manner, leading to excessive I/O, redundant parameter scans,…

## 78. Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, language model, large language, spec
- 作者：Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, Xiuying Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.04093) · [PDF](https://arxiv.org/pdf/2612.04093) · [HF](https://huggingface.co/papers/2612.04093)

Domain-specific models often make repeated prediction errors on certain inputs -- mistakes that are hard to fix when data and technical support are limited. Can large language models (LLMs) repair these models by editing their weights directly? To test this, we introduce Bench-DoReMi, a benchmark of 65 faulty models across seven domains and three modalities. By varying tool access and information disclosure, we…

## 79. Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, evaluation, language model, large language
- 作者：Fuyuan Zhang, Xiaodong Zhong, Huabi Liang, Ping Lu, Guirong Xu, Hengyuan Cao, Hui Zhang, Haidong Wang, Xiaohua Luo
- 链接：[arXiv](https://arxiv.org/abs/2612.04106) · [PDF](https://arxiv.org/pdf/2612.04106) · [HF](https://huggingface.co/papers/2612.04106)

Job-person matching is a core component of recruitment platforms. Large language models (LLMs) judge semantics better, yet deploying them here is difficult: online pipelines bound latency and concurrency, API and self-hosted inference costs scale with volume, and long chain-of-thought (CoT) tightens both. We study two scenarios and a low-cost path: resume screening must return a verdict in one minute, replacing a…

## 80. JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language, planning
- 作者：Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo
- 链接：[arXiv](https://arxiv.org/abs/2612.04116) · [PDF](https://arxiv.org/pdf/2612.04116) · [HF](https://huggingface.co/papers/2612.04116)

Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and…

## 81. Reinforcement Learning of Active Weights for Portfolio Optimization

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, spec
- 作者：Joshua Rosaler, Keiko Kimura, Hanyi Chen, Guanchao Feng, Dan Mbanga
- 链接：[arXiv](https://arxiv.org/abs/2612.04137) · [PDF](https://arxiv.org/pdf/2612.04137) · [HF](https://huggingface.co/papers/2612.04137)

While most work on reinforcement learning for portfolio optimization assumes an action space of next-timestep portfolio weights, this study explores a novel approach in which the action space consists of recommended active weights with respect to a given benchmark. By asking the RL agent to learn only tilts with respect to a given set of benchmark weights rather than full portfolio weights, this approach reduces the…

## 82. CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, benchmark, spec
- 作者：Beiduo Chen, Muxi Chen, Chenchen Zhao, Cheng Yang, Hexuan Deng, Geyuan Zhu, Sa Zhu, Haolin Yang, Zhaohua Zhang, Yutao Huang, Tianwen Jiang, Jianhuan Zhuo, Qiuyong Xiao, Jihong Zhang, Barbara Plank
- 链接：[arXiv](https://arxiv.org/abs/2612.04148) · [PDF](https://arxiv.org/pdf/2612.04148) · [HF](https://huggingface.co/papers/2612.04148)

The rapid growth of agent benchmarks has produced increasingly fragmented leaderboards, raising a central measurement question: which benchmark signals reflect only task-specific competence, and which remain informative across evaluation regimes? We introduce CrossIRT, an Item Response Theory (IRT) framework that evaluates benchmark signals through two complementary criteria: local criterion validity and…

## 83. DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, language model, large language, spec
- 作者：Sam Mady, Mohak Bhardwaj, Asif Rana, Nicholas Blauch, Jessica Yin, Jayjun Lee, Patrick Yin, Karl Van Wyk, Ankur Handa, Nathan Ratliff
- 链接：[arXiv](https://arxiv.org/abs/2612.04162) · [PDF](https://arxiv.org/pdf/2612.04162) · [HF](https://huggingface.co/papers/2612.04162)

Training a single high-frequency motor control policy that captures many skills with reinforcement learning (RL) increasingly requires many GPUs working together. Yet today's pipelines run simulation, data storage, and policy optimization as one tightly coupled job, making training at this scale both fragile and rigid: a single failed GPU or process brings down the entire job; every environment must be designed and…

## 84. StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, benchmark, coding
- 作者：Qihong Lin, Xinyu Xie, Huabing Yan
- 链接：[arXiv](https://arxiv.org/abs/2612.04220) · [PDF](https://arxiv.org/pdf/2612.04220) · [HF](https://huggingface.co/papers/2612.04220)

Long chain-of-thought reasoning models suffer from severe overthinking, which inflates latency and causes repeated self-doubt that triggers looping truncations and self-overturns. Existing decoding truncation and early-exit probes fail to reshape the underlying reasoning rhythm, while online length-penalized reinforcement learning (RL) requires costly verifiers and unstable training. We introduce StratEdit, an…

## 85. Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model, large language, spec
- 作者：Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon, Alaena Jayden Flores, Mark Tehranipoor, Farimah Farahmandi
- 链接：[arXiv](https://arxiv.org/abs/2612.04309) · [PDF](https://arxiv.org/pdf/2612.04309) · [HF](https://huggingface.co/papers/2612.04309)

Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These studies generally bind each malicious prompt to a fixed attack surface. In this paper, we systematically study how the attack surface affects…

## 86. AfterMath: Predicting 3D World Motion from Human and Robot Actions

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, evaluation, benchmark, spec
- 作者：Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj
- 链接：[arXiv](https://arxiv.org/abs/2612.04328) · [PDF](https://arxiv.org/pdf/2612.04328) · [HF](https://huggingface.co/papers/2612.04328)

Anticipating how the world will respond to our actions is a central aspect of physical intelligence. We study this problem through action-conditioned 3D point trajectory prediction: given an initial image, its 3D pointmap, and a sequence of intended human or robot motions, we predict how points in the scene will move. We present AfterMath, which repurposes a pretrained video diffusion backbone to forecast these…

## 87. SpatialDarwin: Harness Evolution for Spatial Reasoning

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, benchmark, language model, coding
- 作者：Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani
- 链接：[arXiv](https://arxiv.org/abs/2612.04338) · [PDF](https://arxiv.org/pdf/2612.04338) · [HF](https://huggingface.co/papers/2612.04338)

Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly. We study whether autonomous harness evolution, which has improved other reasoning-heavy tasks, can close this gap, and what it discovers…

## 88. Grounded Policy Learning for Computer Use Agents

- 分数：9.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reinforcement learning, benchmark, language model, large language, spec
- 作者：Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin
- 链接：[arXiv](https://arxiv.org/abs/2612.04357) · [PDF](https://arxiv.org/pdf/2612.04357) · [HF](https://huggingface.co/papers/2612.04357)

Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given screen. We attribute this behavior to imitation learning on human demonstrations, in which nearly every action has its intended effect. The…

## 89. Werracle v2.0: Constant-Storage EVM Procedural Oracles, Multi-Chain OEV Surveillance, and Formally Verified Liquidation Models

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Volkan Dagli, Zerrin Dagli, Daghan Dagli, Volkan Dağlı
- 链接：[arXiv](https://arxiv.org/abs/2609.30719) · [PDF](https://arxiv.org/pdf/2609.30719) · [HF](https://huggingface.co/papers/2609.30719)

Decentralized finance (DeFi) protocols face a severe storage and latency barrier when embedding adaptive risk scoring directly inside Ethereum Virtual Machine (EVM) smart contracts: storing 100,000 FP32 neural weights on-chain demands ~250M SSTORE gas (or ~80M gas via bytecode storage), while Zero-Knowledge Machine Learning (ZK-ML) incurs 10--300 s off-chain proving latency and ~380k verification gas. We present…

## 90. Pattern Recognition of Battery Material Dynamics in Global Trade Data

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Muhammad Sukri Bin Ramli
- 链接：[arXiv](https://arxiv.org/abs/2612.02530) · [PDF](https://arxiv.org/pdf/2612.02530) · [HF](https://huggingface.co/papers/2612.02530)

Rapid industrial electrification has reorganized global trade in lithium, cobalt, nickel, graphite, manganese, and finished lithium-ion accumulators into a tightly coupled, multi-tier network. Integrating 157,608 annual bilateral trade flows (2017-2025) across 17 six-digit Harmonized System (HS) codes with 452,298 monthly customs records (2021-2025), import-dependency flags, statutory tariff schedules, and mineral…

## 91. Critical Sequence Length: A Note on How Document Structure Bounds Gradient-Noise Reduction

- 分数：8.5  ·  HF 赞：1  ·  来源：huggingface
- 兴趣命中：-
- 作者：Sunny Guha
- 链接：[arXiv](https://arxiv.org/abs/2612.03183) · [PDF](https://arxiv.org/pdf/2612.03183) · [HF](https://huggingface.co/papers/2612.03183)

LLM pre-training commonly treats every token in a training sequence as an independent sample of the gradient. Under this assumption, gradient noise scales as 1/(BS) for batch size B and sequence length S, so B is halved whenever S is doubled. We show that this rule breaks down beyond a certain length, and that the point where it breaks down can be measured. Guided by a simple model of how gradient noise arises in…

## 92. Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, spec
- 作者：Ridwan Amure, Precious Sanni
- 链接：[arXiv](https://arxiv.org/abs/2612.03586) · [PDF](https://arxiv.org/pdf/2612.03586) · [HF](https://huggingface.co/papers/2612.03586)

An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. Model Context Protocol (MCP) authorization does not prevent this, because it decides at token issuance which tools a client may call and never sees the task the user asked for. We bind each call to that task. A trusted issuer signs a per-task passport listing the permitted tools and resources; SemFW, an MCP…

## 93. WatchWeave: Concurrent Proactive Perception and Transactional Action over Streaming Video

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, evaluation, spec
- 作者：Chao Yuan, Hewen Pan, Jiyang Qi, Daoxin Zhang, Cheng Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.03640) · [PDF](https://arxiv.org/pdf/2612.03640) · [HF](https://huggingface.co/papers/2612.03640)

Streaming video assistants must sustain user requests across ongoing observations, intervening questions, and instruction changes. Timely responses require tracking both visual events and the changing requests and reminder histories associated with them. We introduce WatchWeave, a runtime for concurrent proactive perception over a shared video stream. It maintains independently editable, versioned per-request…

## 94. How Far Should Unlearning Go? Reference-Calibrated LLM Unlearning with Retain-Only Proxies

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Ran Chen, Xinyang Deng, Qianli Zhou, Wen Jiang, Yubo Huang
- 链接：[arXiv](https://arxiv.org/abs/2612.03711) · [PDF](https://arxiv.org/pdf/2612.03711) · [HF](https://huggingface.co/papers/2612.03711)

Large language model unlearning aims to remove the influence of specific training data while preserving model utility, yet continued optimization can drive target preferences below the retain-only model's level, causing distributional overshoot. We propose Reference-Calibrated Unlearning, decoupling target-behavior estimation from training regulation. Specifically, LoRA Reference Construction (LRC) fine-tunes the…

## 95. DUNE: Keeping Derived Memories Consistent with Changing Facts

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, memory, spec
- 作者：Kexin Ma, Meng Zhang, Shenglin Chen, Changwu Zhang, Shixuan Liu, Ruochun Jin
- 链接：[arXiv](https://arxiv.org/abs/2612.03740) · [PDF](https://arxiv.org/pdf/2612.03740) · [HF](https://huggingface.co/papers/2612.03740)

Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value. However, this overlooks a deeper problem, that is, updating a single stored fact can invalidate downstream conclusions, answers, or plans derived from it, even when their revised values are never explicitly stated. Drawing an analogy to materialized views and incremental view maintenance in databases,…

## 96. ALPS: Admissible Locality and Payload Semantics for Region-Based Parallel Mining

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec, retrieval
- 作者：M Mohaiminul Islam, Taukir Ahmed
- 链接：[arXiv](https://arxiv.org/abs/2612.03741) · [PDF](https://arxiv.org/pdf/2612.03741) · [HF](https://huggingface.co/papers/2612.03741)

Region-based parallel mining assigns transactions to independently validating regions. When regions read the same starting state and merge accepted updates, payload-based placement can split debits of one balance and produce a negative balance. This paper characterises balance-safe placement in that execution model and evaluates whether a sender-local allocator can improve token retrieval. It proves that guarded-key…

## 97. Cross-Phase-Stable Prefix Anchoring with Compensatory Suffix Diffusion for Time-Conditioned DCE-MRI Synthesis

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, coding, spec
- 作者：Jiacheng Zhong, Yifan Xue, Congyu Zhang, Yahui Liu, Jiasong Wu, Huazhong Shu, Lotfi Senhadji
- 链接：[arXiv](https://arxiv.org/abs/2612.03773) · [PDF](https://arxiv.org/pdf/2612.03773) · [HF](https://huggingface.co/papers/2612.03773)

Multi-phase dynamic contrast-enhanced magnetic resonance imaging (DCE-MRI) repeatedly observes the same patient before and after contrast-agent administration, resulting in comparatively stable patient-specific information alongside time-varying enhancement. Existing full-target, dense-residual, and learned-factorization approaches account for this asymmetry in different ways, but do not empirically determine which…

## 98. StreamDriveBench: One Event, Three Tests, One Blind Spot

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Yanghong Liu, Dongming Wu, Peiwen Sun, Shiyun Xiong, Zhengyu Wang, Haoling Xie, Runwei Guan, Zirui Li, Xiangyu Yue, Xingping Dong
- 链接：[arXiv](https://arxiv.org/abs/2612.03793) · [PDF](https://arxiv.org/pdf/2612.03793) · [HF](https://huggingface.co/papers/2612.03793)

Reliable understanding of driving video streams requires MLLMs to interpret continuously evolving driving events, which is critical for safe driving assistance. Such understanding involves three complementary temporal perspectives: interpreting the past, recognizing the present, and anticipating the future. However, existing driving and streaming benchmarks largely evaluate these capabilities separately, leaving it…

## 99. Reconstruct to Retain: Reinforced Visual Token Compression via Semantics-Preserving Rewards

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reinforcement learning, benchmark, language model
- 作者：Xinwei Long, Jiankang Chen, Bin Wen, Kaiyu Jiang, Changyi Liu, Tianke Zhang, Haonan Fan, Yingxin Li, Haoyu Zhang, Hongyi Fu, Jianxiong Wang, Xu Wang, Xuanyu Zheng, Muxi Diao, Lele Yang, Tingting Gao
- 链接：[arXiv](https://arxiv.org/abs/2612.03818) · [PDF](https://arxiv.org/pdf/2612.03818) · [HF](https://huggingface.co/papers/2612.03818)

Long-video understanding incurs high inference costs due to visual token redundancy. Visual token compression mitigates these costs by retaining a representative subset of tokens, typically employing attention or similarity as heuristics for importance. Ideally, the retained subset should preserve the visual information contained in the discarded tokens; however, such heuristic scores often fail to align with this…

## 100. Data-Usage Protocols in Industrial Anomaly Detection: A Critical Review of Comparison Boundaries and Deployment Requirements

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, spec
- 作者：Jinshan Zhang, Weiyou Zhang, Foo Wah Low, Hou Kit Mun, Panlong Tan, Yan Chai Hum
- 链接：[arXiv](https://arxiv.org/abs/2612.03819) · [PDF](https://arxiv.org/pdf/2612.03819) · [HF](https://huggingface.co/papers/2612.03819)

Few-shot, zero-shot and training-free industrial anomaly detectors can use different information before and during scoring. This critical review defines a twelve-field data-usage protocol covering target sample roles, source supervision, model priors, adaptation, reference construction, test access and alarm provenance. Source-linked evidence from 33 settings in 30 papers supports rules for assessing whether results…

## 101. Whose Risk Is It? Session-Level Risk Control for Selective Answering When Users Rephrase After a Refusal

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：memory, benchmark, language model
- 作者：Zhongliang Guo, Yan Lin, Yifei Qian, Chun Tong Lei, Shuai Zhao, Chun Pong Lau
- 链接：[arXiv](https://arxiv.org/abs/2612.03821) · [PDF](https://arxiv.org/pdf/2612.03821) · [HF](https://huggingface.co/papers/2612.03821)

Selective answering lets a question-answering system abstain at low confidence, and conformal risk control certifies that the mass of accepted wrong answers stays below a target level for each query. Users, however, reword a refused question and submit it again, and they keep the first answer the system shows. This ordinary behavior breaks the per-query certificate. A refusal selects which intents are asked again,…

## 102. Action from a Reference Image

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, spec, planning
- 作者：Yuhan Qi, Chiacheng Chang, Shijie Zhang, Ruoxi Du, Kairui Zhou, Haoze Jiang, Fei Gao, Yifan Zhang, Qiang Cheng, Qigong Sun, Lanjun Wang
- 链接：[arXiv](https://arxiv.org/abs/2612.03827) · [PDF](https://arxiv.org/pdf/2612.03827) · [HF](https://huggingface.co/papers/2612.03827)

Natural language alone is often insufficient to precisely specify embodied tasks, especially operations such as excavation that lack well-defined target objects. To address this limitation, we employ reference images as a versatile prompting modality for specifying spatial regions, objects, and semantic categories. We present RefWAM, a WAMbased framework that translates reference images into executable actions.…

## 103. The Change You Want To Talk About: Spatial and narrative Change Detection in Earth Observation with a single VLM architecture

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, spec
- 作者：Yanis Benidir, Elliot Vincent, Clément Mallet, Nicolas Gonthier
- 链接：[arXiv](https://arxiv.org/abs/2612.03848) · [PDF](https://arxiv.org/pdf/2612.03848) · [HF](https://huggingface.co/papers/2612.03848)

Bi-temporal change detection (CD) of Earth Observation images is fragmented into disconnected spatial and textual prediction tasks. While recent vision language models (VLM) explore open-vocabulary and query-driven challenges, their semantic flexibility is often constrained by decoupled, post-hoc matching pipelines. Besides, they often struggle to capture fine-grained temporal dynamics and remain restricted to…

## 104. EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, language model, large language
- 作者：Riasad Alvi, Md. Ahashan Habib, Md. Faiyaz Abdullah Sayeedi
- 链接：[arXiv](https://arxiv.org/abs/2612.03867) · [PDF](https://arxiv.org/pdf/2612.03867) · [HF](https://huggingface.co/papers/2612.03867)

Large language models have shown promise in automating research ideation, yet their quality is fundamentally constrained by the frozen parametric knowledge encoded during pre-training. We introduce EGAL (Evidence-Grounded Adversarial Learning), an inference-time multi-agent framework that addresses this limitation by grounding every adversarial optimisation step in dynamically retrieved external evidence. An…

## 105. GeoSeek: Are We Ready for Planetary-Scale Earth Observation?

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, benchmark, language model
- 作者：Stefan Maria Ailuro, Mario Markov, Aman Verma, Luc Van Gool, Danda Pani Paudel
- 链接：[arXiv](https://arxiv.org/abs/2612.03873) · [PDF](https://arxiv.org/pdf/2612.03873) · [HF](https://huggingface.co/papers/2612.03873)

The Earth is a connected system: what is observed in one place is often shaped by events far away, days, months or years before. Satellites have recorded the planet for decades, but tracing these long-range links through their archives is still done by experts searching them manually, one incident at a time. We call this \emph{planetary search}: answering questions about events on Earth by searching its observation…

## 106. When Does Preference Optimization Transfer to Reasoning? A Preference-Signal Ablation on Llama-3.2-3B-Instruct

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, spec
- 作者：Abbas Sani
- 链接：[arXiv](https://arxiv.org/abs/2612.03912) · [PDF](https://arxiv.org/pdf/2612.03912) · [HF](https://huggingface.co/papers/2612.03912)

Direct Preference Optimization (DPO) is a default post-training recipe, but its effect on mathematical reasoning is unclear, and reports of an "alignment tax" rarely separate the optimization method from the preference data. We run a controlled ablation on Llama-3.2-3B-Instruct (4-bit QLoRA) that holds the model, LoRA configuration, DPO hyperparameters, preference-set size (500 pairs) and evaluation fixed, and…

## 107. CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, spec, planning
- 作者：Hengjie Xie, Qiang Chen, Hui Liu, Yi Xu, Hao Guo, Xiu Su, Yi Chen
- 链接：[arXiv](https://arxiv.org/abs/2612.03945) · [PDF](https://arxiv.org/pdf/2612.03945) · [HF](https://huggingface.co/papers/2612.03945)

The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these models through point predictions makes the planner overconfident. Point predictions ignore the residual errors that remain even between…

## 108. RLVR Makes Old Answers More Common on MATH-Perturb but Not on New Problems

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, reinforcement learning, language model
- 作者：Mao Li
- 链接：[arXiv](https://arxiv.org/abs/2612.03956) · [PDF](https://arxiv.org/pdf/2612.03956) · [HF](https://huggingface.co/papers/2612.03956)

Reinforcement learning with verifiable rewards (RLVR) improves the mathematical reasoning of language models, but may not remove all errors equally. This paper studies one error: giving the answer of a well-known original problem (the old answer) after a modification has changed the correct answer. On MATH-Perturb, which has two modified versions of each of 279 hard MATH problems, we compare six public pairs of a…

## 109. Chain-of-Thought Breaks at Small Output Vocabularies While Direct Answers Survive

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, coding
- 作者：Tairan Fu, Carlos Arriaga, Javier Conde, Thomas Hikaru Clark, Pedro Reviriego
- 链接：[arXiv](https://arxiv.org/abs/2612.03969) · [PDF](https://arxiv.org/pdf/2612.03969) · [HF](https://huggingface.co/papers/2612.03969)

Vocabulary pruning makes language models smaller and faster, but it is tested with direct-answer metrics. We ask what a small output vocabulary does to chain-of-thought (CoT) reasoning. The intervention acts at decoding time only: the model reads the prompt normally, but a logit mask lets it generate from only the lowest-index token identifier fraction α of its ordinary tokens, plus the few tokens needed to write…

## 110. Financial News and Next-Day Equity Returns: A Controlled Study of Text Representations, Automatic News Selection, and LLM Forecasts

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, language model, large language
- 作者：Oleg Kharitonov, Aleksandr Algazinov
- 链接：[arXiv](https://arxiv.org/abs/2612.03979) · [PDF](https://arxiv.org/pdf/2612.03979) · [HF](https://huggingface.co/papers/2612.03979)

We develop and evaluate an end-to-end pipeline for measuring the contribution of financial news to next-day equity forecasts. Using 86,048 article-stock observations for 43 US companies, we compare four text representations under a common chronological protocol. We also build an automatic news-selection system that combines two large language models (LLMs) with local classifiers, and compare direct LLM forecasts on…

## 111. A probabilistic operator framework for epistemological control in large language models

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Christian Soize
- 链接：[arXiv](https://arxiv.org/abs/2612.03993) · [PDF](https://arxiv.org/pdf/2612.03993) · [HF](https://huggingface.co/papers/2612.03993)

Large language models generate linguistic representations conditional on their input. Their design, however, does not by itself ensure that the resulting conditional probability measures are epistemologically admissible. Probabilistic calibration addresses predictive uncertainty, but even a calibrated distribution may fail to meet a physical, structural, or domain-specific constraint. We propose a framework based on…

## 112. OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：language model, large language, spec
- 作者：Henri Fröhlich, Marinus Holitschke, Matej-David Minar, Paula Wimmer, Tibah Hussein
- 链接：[arXiv](https://arxiv.org/abs/2612.04010) · [PDF](https://arxiv.org/pdf/2612.04010) · [HF](https://huggingface.co/papers/2612.04010)

Detecting harmful content in social media is crucial for maintaining safe online spaces but remains challenging due to the nuanced nature of abusive language. This paper describes our submission to the GermEval 2026 Shared Task on Harmful Content Detection in Social Media, addressing all four subtasks. We explore and compare three approaches: classical machine learning classifiers, the modern transformer-based model…

## 113. ImpliCue: A Benchmark for Implicit Personal Attribute Inference from Conversational Cues

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, evaluation, benchmark
- 作者：Chaerin Lee, Sohee Park, Minseo Park, Wonho Lee, Seunghee Ryu, Daeseon Choi
- 链接：[arXiv](https://arxiv.org/abs/2612.04019) · [PDF](https://arxiv.org/pdf/2612.04019) · [HF](https://huggingface.co/papers/2612.04019)

LLM-based assistants can infer personal attributes from indirect conversational cues, even when users do not explicitly disclose them. Evaluating this privacy risk requires distinguishing correct predictions from those supported by conversational evidence. We introduce ImpliCue, a controlled benchmark for implicit personal attribute inference comprising 1,036 synthetic conversations across three conversational…

## 114. Sequential Stopping Rules for LLM Reasoning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, language model, large language
- 作者：Terence D. Agbeyegbe, Toneukarin G. Agbeyegbe
- 链接：[arXiv](https://arxiv.org/abs/2612.04034) · [PDF](https://arxiv.org/pdf/2612.04034) · [HF](https://huggingface.co/papers/2612.04034)

Long-context reasoning in large language models (LLMs) is sequential evidence accumulation: each added sample, token, or step contributes information, and when computation is costly, deciding when to stop is a statistical problem. Existing heuristics (fixed budgets, confidence thresholds, entropy-based early exit) lack formal guarantees. We develop a framework grounded in classical sequential analysis, testing…

## 115. U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：reasoning, coding, spec
- 作者：Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park
- 链接：[arXiv](https://arxiv.org/abs/2612.04098) · [PDF](https://arxiv.org/pdf/2612.04098) · [HF](https://huggingface.co/papers/2612.04098)

Multi-view transformers for feed-forward 3D reconstruction must jointly solve two tasks. They need to extract precise per-view features and reason about cross-view geometric correspondences. Existing architectures distribute cross-view attention across the network without distinguishing the roles of individual layers, leaving each layer to handle both objectives together. We revisit this design through a layer-wise…

## 116. Reward Optimization Favors Undetected Violations and Motivated Reasoning

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, reasoning, spec
- 作者：Yoshua Bengio, Tony Metger, Kevin Baum
- 链接：[arXiv](https://arxiv.org/abs/2612.04113) · [PDF](https://arxiv.org/pdf/2612.04113) · [HF](https://huggingface.co/papers/2612.04113)

In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be capable enough to execute such an attack yet act against safety instructions that it appears to understand. We argue that this is a consequence of a training pipeline focusing on reward optimization. Using an incentive analysis, we study…

## 117. Trace Comparison for Actionable Diagnostics and Improvement of Agentic Systems

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：agent, benchmark, language model
- 作者：Sergey Zeltyn, Iftach Shoham, Dany Moshkovich, Ido Levy, Inna Skarbovsky, Roy Abitbol, Segev Shlomov
- 链接：[arXiv](https://arxiv.org/abs/2612.04118) · [PDF](https://arxiv.org/pdf/2612.04118) · [HF](https://huggingface.co/papers/2612.04118)

Teams build agentic systems on a frontier language model, then move to a smaller and cheaper one for production. Performance drops, and neither benchmark scores nor raw execution traces tell a developer which part of the system broke. We present comparison analytics, a capability deployed in IBM AgMentor that treats a successful run as a demonstration and finds where a failed run of the same task first departs from…

## 118. Variable-size Discovery and Representation of Atomic Propositions

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：benchmark, spec, retrieval
- 作者：Francesco Ortame, Roberto Navigli
- 链接：[arXiv](https://arxiv.org/abs/2612.04123) · [PDF](https://arxiv.org/pdf/2612.04123) · [HF](https://huggingface.co/papers/2612.04123)

Sentence embeddings represent meaning as a single fixed-size vector, regardless of the complexity of the input sentence. This design compresses all propositional structure into a single point, losing part of the internal structure of the sentence in the process. To address this, we introduce Atomic Proposition Embeddings (APE) to dynamically discover and encode atomic propositions in sentences as variable-size bags…

## 119. MU-FIQA: Verification-Margin Supervision and Dual-Stream Fusion for Face Image Quality Assessment

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Mahesh Rajarapu, Praveen Kumar Chandaliya, Vishnu Chalavadi, Kiran Raja
- 链接：[arXiv](https://arxiv.org/abs/2612.04166) · [PDF](https://arxiv.org/pdf/2612.04166) · [HF](https://huggingface.co/papers/2612.04166)

Face image quality assessment (FIQA) should predict the utility of a biometric sample rather than only its visual fidelity. We present MU-FIQA, a no-reference FIQA model trained without manual quality labels. Its supervision is a calibrated verification margin: frozen AdaFace IR-101 and ArcFace R50 teachers compare a degraded observation with a leave-one-out prototype of its identity and with its five most similar…

## 120. Stepwise Benchmarking on Real-World, Data-Scarce Groundwater Problems

- 分数：7.0  ·  HF 赞：0  ·  来源：arxiv
- 兴趣命中：evaluation, benchmark, spec
- 作者：Julia Pelzer, Serge Kotchourko, Amin Totounferoush, Miriam Schulte
- 链接：[arXiv](https://arxiv.org/abs/2612.04178) · [PDF](https://arxiv.org/pdf/2612.04178) · [HF](https://huggingface.co/papers/2612.04178)

In scientific machine learning, we use benchmarks to compare models across a variety of physical systems, but we lack methods to reliably assess their scalability to real-world applications. We present a stepwise benchmark that keeps the underlying physics fixed while increasing complexity and spatial extent under realistic, increasing constraints of data scarcity. We apply this concept to 2D subsurface heat…
