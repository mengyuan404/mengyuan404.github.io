---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# About Me

I am an Assitant Professor at the Department of Computer Science and Technology, Tsinghua University, China, working together with [Prof. Wenwu Zhu](https://www.cs.tsinghua.edu.cn/info/1116/3529.htm). 
I was a postdoc Scholar at CS Department of Tsinghua University, advised by [Prof. Peng Cui](https://pengcui.thumedialab.com/) and [Prof. Wenwu Zhu](https://www.cs.tsinghua.edu.cn/info/1116/3529.htm).
I obtained my Ph.D. degree from CS Department of Tsinghua University, supervised by [Prof. Dan Pei](https://netman.aiops.org/~peidan/) in 2016.

My research interests lie in Multimedia Edge Intelligence, especially in model compression, model quantization, and lightweight model generalization with causal methods. 






# Recent Work

Figures are shown where available. Full citations and links are listed below.

<style>.recent-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:1rem}.recent-card{border:1px solid #e4eaea;border-radius:10px;overflow:hidden;background:#fff}.recent-media{aspect-ratio:16/9;background:#f6f8f8;display:flex;align-items:center;justify-content:center}.recent-media img{width:100%;height:100%;object-fit:contain}.recent-label{padding:.7rem .8rem;font-size:.9rem;line-height:1.35}.recent-label a{font-size:.8rem}</style>

## 2027

<div class="recent-grid"><article class="recent-card"><div class="recent-media"><img src="/images/realtimewam-method.png" alt="RealtimeWAM method overview"></div><div class="recent-label">RealtimeWAM: How Fast Can I Run My World Action Model?<br><a href="https://anonymous.4open.science/w/realtimewam/">Method / Project</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/s3-vla-overview.png" alt="S3-VLA method overview" loading="lazy"></div><div class="recent-label">S³-VLA: Visual Self-Grounding for Vision-Language-Action Policies<br>Figure 3 · OpenReview paper below · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/calibration-framework.png" alt="Joint and factorized calibration for VLM weight pruning"></div><div class="recent-label">Rethinking Calibration for Vision-Language Model Weight Pruning<br><a href="https://arxiv.org/html/2612.15336v1">Figure 3 / Paper</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/wm4vla-overview.png" alt="WM4VLA overview"></div><div class="recent-label">Real-Time VLAs with World Model Foresight<br><a href="https://arxiv.org/html/2612.17132v1">Figure 1 / Paper (CC BY 4.0)</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/sciif-overview.png" alt="SciIF benchmark overview" loading="lazy"></div><div class="recent-label">SciIF: Benchmarking Scientific Instruction Following Towards Rigorous Scientific Intelligence<br><a href="https://arxiv.org/html/2601.04770v3">Figure 1 / Paper (CC BY 4.0)</a></div></article></div>
<h2>2026</h2><div class="recent-grid"><article class="recent-card"><div class="recent-media"><img src="/images/elegantvla-framework.png" alt="ElegantVLA method overview" loading="lazy"></div><div class="recent-label">ElegantVLA<br><a href="https://arxiv.org/abs/2605.29438">Figure 2 · CC BY 4.0</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/mm-dygraph-framework.png" alt="MM-DyGraph TST-MF framework" loading="lazy"></div><div class="recent-label">MM-DyGraph<br><a href="https://arxiv.org/abs/2611.09240">Figure 4 · Paper</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/ts-dp-framework.png" alt="TS-DP framework" loading="lazy"></div><div class="recent-label">TS-DP</div></article><article class="recent-card"><div class="recent-media"><img src="https://raw.githubusercontent.com/ky-ji/SAG/main/figure/method.png" alt="Sparse ActionGen architecture" loading="lazy"></div><div class="recent-label">Sparse ActionGen</div></article><article class="recent-card"><div class="recent-media"><img src="/images/test-time-sparsity-overview.png" alt="Test-time Sparsity method overview" loading="lazy"></div><div class="recent-label">Test-time Sparsity<br><a href="https://github.com/ky-ji/Test-time-Sparsity">Overview · Code</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/bac-overview.png" alt="Block-wise Adaptive Caching overview" loading="lazy"></div><div class="recent-label">Block-wise Adaptive Caching<br><a href="https://github.com/ky-ji/BAC">Code</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/sp-vla-overview.png" alt="SP-VLA architecture" loading="lazy"></div><div class="recent-label">SP-VLA</div></article><article class="recent-card"><div class="recent-media"><img src="/images/adamix-overview.png" alt="AdaMix method overview" loading="lazy"></div><div class="recent-label">Adaptive Mixture of Disentangled Experts for Dynamic Graph OOD<br>Figure 3 · <a href="https://github.com/haibo12/AdaMix">Code</a></div></article><article class="recent-card"><div class="recent-media"><img src="/images/mofe-overview.png" alt="MoFE method overview" loading="lazy"></div><div class="recent-label">Disentangled Graph LLM for Molecule Graph Editing<br><a href="https://mn.cs.tsinghua.edu.cn/xinwang/PDF/papers/2026_Disentangled%20Graph%20LLM%20for%20Molecule%20Graph%20Editing%20under%20Distribution%20Shifts.pdf">Figure 1 · Paper</a></div></article></div><h2>Demo</h2><p>RealtimeWAM: real-robot task demonstration. <a href="https://anonymous.4open.science/w/realtimewam/">Project demos</a></p><video controls preload="metadata" style="width:640px;max-width:100%"><source src="https://anonymous.4open.science/w/realtimewam/assets/task-a.mp4" type="video/mp4"></video><p>Sparse ActionGen: real-robot task demonstration (90% pruning). <a href="https://sparse-actiongen.github.io/#demos">Project demos</a></p><video controls preload="none" style="width:100%;max-width:620px" src="https://sparse-actiongen.github.io/demos/SAG%2090%20-%2001.mp4">Video: Sparse ActionGen real-robot task demo</video><p>Block-wise Adaptive Caching: real-robot Pick-and-Release (BAC S=5). <a href="https://block-wise-adaptive-caching.github.io/#setup">Project demos</a></p><video controls preload="none" style="width:100%;max-width:620px" src="https://block-wise-adaptive-caching.github.io/videos/BAC5-s.mp4">Video: BAC real-robot demo</video><p>WM4VLA: overview film. <a href="https://wm4vla.github.io/#film">Project film</a></p><video controls preload="none" style="width:100%;max-width:620px" src="https://wm4vla.github.io/assets/video/overview.mp4">WM4VLA overview film</video>

# 📝 Publications 

## 2027

* [RealtimeWAM: How Fast Can I Run My World Action Model?](https://openreview.net/forum?id=1HoCW1Oag2&noteId=hfvs2g20VW)<br>Huanan Liu, Ye Li, Kangye Ji, Xiaoyu Chen, Hanyun Cui, Yutian Shen, **Yuan Meng**, Chenglei Wu, Jingyan Jiang, Bo Li, Zhi Wang<br>*The Fifteenth International Conference on Learning Representations (ICLR) 2027*

* [S³-VLA: Visual Self-Grounding for Vision-Language-Action Policies](https://openreview.net/forum?id=KvnInP7Vy6&noteId=8CcAiA3IgA)



  Kangye Ji, Lei Bai, Zhibo WANG, Hanyun Cui, Boxue Yang, Ye Li, Chenglei Wu, **Yuan Meng**, Zhi Wang



    *The Fifteenth International Conference on Learning Representations (ICLR) 2027*



* [Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity](https://arxiv.org/abs/2612.15336) [Code](https://github.com/ZzzzzzHhhhhhh/Rethinking-VLM-Calibration)

  Hanyun Cui, Fansen Meng, **Yuan Meng**, Yufeng Yao, Kangye Ji, Zhi Wang

  *The Forty-First AAAI Conference on Artificial Intelligence (AAAI) 2027* 

* [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132) [Code](https://github.com/ky-ji/WM4VLA)

  Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang, **Yuan Meng**, Zhi Wang

  *The Forty-First AAAI Conference on Artificial Intelligence (AAAI) 2027* 

* [SciIF: Benchmarking Scientific Instruction Following Towards Rigorous Scientific Intelligence](https://arxiv.org/abs/2601.04770) [Code](https://github.com/suencgo/SciIF)

  Encheng Su, Jianyu Wu, Lintao Wang, Pengze Li, Aoran Wang, Jinouwen Zhang, Yizhou Wang, **Yuan Meng**, Xinzhu Ma, Chen Tang, Houqiang Li, SHIXIANG TANG

  *The Forty-First AAAI Conference on Artificial Intelligence (AAAI) 2027* 

## 2026

* [ElegantVLA: Learning When to Think for Efficient Vision-Language-Action Models](https://arxiv.org/abs/2605.29438)
  
  Ye Li, Huanan Liu, Kangye Ji, **Yuan Meng**, Jiajun Fan, Yuansong Wang, Shiyu Qin, Chenglei Wu, Shu-Tao Xia, Zhi Wang
  
  *The Annual Conference on Neural Information Processing Systems (NeurIPS) 2026*

* [MM-DyGraph: A Dataset, Benchmark, and Model for Multimodal Dynamic Graphs]() [Code](https://github.com/LeslieWu999/mm-dygraph)
  
  Zongyuan Wu, Pengjie Wang, Lingshan Chen, Tianhang Wan, **Yuan Meng**, Xin Wang, Ling Feng, Wenwu Zhu
  
  *The Annual Conference on Neural Information Processing Systems (NeurIPS) 2026*

* [TS-DP: Reinforcement Speculative Decoding For Temporal Adaptive Diffusion Policy Acceleration](https://arxiv.org/abs/2512.15773) [Code](https://github.com/ChildTang/TS-DP)
  
  Ye Li, Jiahe Feng, **Yuan Meng**, Kangye Ji, Chen Tang, Jiajun Fan, Xinwan Wen, Jiawei Li, Wenwu Zhu, Shu-Tao Xia, Xin Wang, Zhi Wang
  
  *IEEE Transactions on Multimedia (TMM) 2026*

* [Sparse ActionGen: Accelerating Diffusion Policy with Real-time Pruning](https://arxiv.org/pdf/2601.12894) [Code](https://github.com/ky-ji/SAG)
  
  Kangye Ji, Jianbo Zhou, **Yuan Meng**, Ye Li, Hanyun Cui, Zhi Wang
  
  *International Conference on Machine Learning (ICML) 2026*

* [Test-time Sparsity for Extreme Fast Action Diffusion](https://arxiv.org/abs/2605.13316) [Code](https://github.com/ky-ji/Test-time-Sparsity)
  
  Kangye Ji, **Yuan Meng**, Jianbo Zhou, Ye Li, Chen Tang, Zhi Wang
  
  *IEEE Conference on Computer Vision and Pattern Recognition (CVPR) 2026*

* [Block-wise adaptive caching for accelerating diffusion policy](https://arxiv.org/pdf/2506.13456) [Code](https://github.com/ky-ji/BAC)
  
  Kangye Ji, **Yuan Meng**, Hanyun Cui, Ye Li, Shengjia Hua, Lei Chen, Zhi Wang
  
  *International Conference on Learning Representations (ICLR) 2026*

* [Sp-vla: A joint model scheduling and token pruning approach for vla model acceleration](https://arxiv.org/pdf/2506.12723) [Code](https://github.com/ChildTang/SP-VLA)
  
  Ye Li, **Yuan Meng**, Zewen Sun, Kangye Ji, Chen Tang, Jiajun Fan, Xinzhu Ma, Shutao Xia, Zhi Wang, Wenwu Zhu

  *International Conference on Learning Representations (ICLR) 2026*

* [Adaptive Mixture of Disentangled Experts for Dynamic Graph Out-of-Distribution Generalization]() [Code](https://github.com/haibo12/AdaMix)
  
  Haibo Chen, Xin Wang, Guanheng Chen, **Yuan Meng**, Haoyang Li, Yang Yao, Zeyang Zhang, Zhiqiang Zhang, Jun Zhou, Ling Feng, Wenwu Zhu

  *International Conference on Learning Representations (ICLR) 2026*

* [Disentangled Graph LLM for Molecule Graph Editing under Distribution Shifts](https://mn.cs.tsinghua.edu.cn/xinwang/PDF/papers/2026_Disentangled%20Graph%20LLM%20for%20Molecule%20Graph%20Editing%20under%20Distribution%20Shifts.pdf)
  
  Yang Yao, Xin Wang, **Yuan Meng**, Zeyang Zhang, Hong Mei, Wenwu Zhu

  *The Web Conference (WWW) 2026*

## 2025 and earlier

* [PRANCE: Joint Token-Optimization and Structural Channel-Pruning for Adaptive ViT Inference](https://arxiv.org/pdf/2407.05010) [Code](https://github.com/ChildTang/PRANCE)
  
  Ye Li, Chen Tang, **Yuan Meng**, Jiajun Fan, Zenghao Chai, Xinzhu Ma, Zhi Wang, Wenwu Zhu

  *Transactions on Pattern Analysis and Machine Intelligence (T-PAMI) 2025*

* [CPRet: A Dataset, Benchmark, and Model for Retrieval in Competitive Programmin](https://arxiv.org/pdf/2505.12925) [Code](https://github.com/coldchair/CPRet)
  
  Han Deng, **Yuan Meng**, Shixiang Tang, Wanli Ouyang, Xinzhu Ma

  *The Thirty-ninth Annual Conference on Neural Information Processing Systems (NeurIPS) 2025*

* [Q-dit: Accurate post-training quantization for diffusion transformers](https://arxiv.org/pdf/2406.17343) [Code](https://github.com/Juanerx/Q-DiT)
  
  Lei Chen, **Yuan Meng**, Chen Tang, Xinzhu Ma, Jingyan Jiang, Xin Wang, Zhi Wang, Wenwu Zhu

  *IEEE Conference on Computer Vision and Pattern Recognition (CVPR) 2025*


* [CATP-LLM: Empowering Large Language Models for Cost-Aware Tool Planning](https://arxiv.org/pdf/2411.16313?) [Code](https://github.com/duowuyms/OpenCATP-LLM)
  
  Duo Wu, Jinghe Wang, **Yuan Meng**, Yanning Zhang, Le Sun, Zhi Wang

  *International Conference on Computer Vision (ICCV) 2025*


* [JAQ: Joint Efficient Architecture Design and Low-Bit Quantization with Hardware-Software Co-Exploration](https://arxiv.org/pdf/2501.05339?) [Code](https://github.com/wmz-max/JAQ)
  
  Mingzi Wang, **Yuan Meng**, Chen Tang, Weixiang Zhang, Yijian Qin, Yang Yao, Yingxin Li, Tongtong Feng, Xin Wang, Xun Guan, Zhi Wang, Wenwu Zhu

  *The 39th Annual AAAI Conference on Artificial Intelligence (AAAI) 2025*


* [Quantization Meets OOD: Generalizable Quantization-aware Training from a Flatness Perspective]()
  
  Jiacheng Jiang, **Yuan Meng**, Chen Tang, Han Yu, Qun Li, Zhi Wang, Wenwu Zhu

  *ACM Multimedia (MM) 2025*.


* [One QuantLLM for ALL: Fine-tuning Quantized LLMs Once for Efficient Deployments](https://arxiv.org/pdf/2405.20202?)
  
  Ke Yi, Yuhui Xu, Heng Chang, **Yuan Meng**, Tong Zhang, Jia Li

  *The 63rd Annual Meeting of the Association for Computational Linguistics (ACL) 2025*

* [3DAxisPrompt: Promoting the 3D Grounding and Reasoning in GPT-4o](https://arxiv.org/pdf/2503.13185)
  
  Dingning Liu, Cheng Wang, Peng Gao, Renrui Zhang, Xinzhu Ma, **Yuan Meng**, Zhihui Wang

  *Neurocomputing 2025*

* [Dynamic Model Fusion for Multi-Source Test-Time Adaptation](https://journals.sagepub.com/doi/pdf/10.3233/FAIA251064)
  
  Yuan Xue, Qinting Jiang, **Yuan Meng**, Xingxuan Zhang, Chen Tang, Jingyan Jiang, Zhi Wang

  *European Conference on Artificial Intelligence (ECAI) 2025*

* [Towards Lightweight Graph Neural Network Search with Curriculum Graph Sparsification](https://dl.acm.org/doi/pdf/10.1145/3637528.3671706)
  
  Beini Xie, Heng Chang, Ziwei Zhang, Zeyang Zhang, Simin Wu, Xin Wang, **Yuan Meng**, Wenwu Zhu

  *Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD), 2024*


* [Retraining-free Model Quantization via One-Shot Weight-Coupling Learning](https://arxiv.org/pdf/2401.01543.pdf) [Code](https://github.com/1hunters/retraining-free-quantization)
  
  Chen Tang, **Yuan Meng**, Jiacheng Jiang, Shuzhao Xie, Rongwei Lu, Xinzhu Ma, Zhi Wang, Wenwu Zhu

  *IEEE Conference on Computer Vision and Pattern Recognition (CVPR) 2024*
  
* [Investigating the Impact of Quantization on Adversarial Robustness](https://arxiv.org/pdf/2404.05639.pdf)
  
  Qun Li, **Yuan Meng**, Chen Tang, Jiacheng Jiang, Zhi Wang

  *Workshop on Practical Machine Learning for Developing Countries (PML4DC), (ICLR) 2024*

<!--
* [TMPQ-DM: Joint Timestep Reduction and Quantization Precision Selection for Efficient Diffusion Models](https://arxiv.org/pdf/2404.09532.pdf)
  
  Haojun Sun, Chen Tang, Zhi Wang, **Yuan Meng**, Jingyan jiang, Xinzhu Ma, Wenwu Zhu

  *2024*.


* [Evaluating the Generalization Ability of Quantized LLMs: Benchmark, Analysis, and Toolbox](https://arxiv.org/pdf/2406.12928)
  
  Yijun Liu, **Yuan Meng**, Fang Wu, Shenhao Peng, Hang Yao, Chaoyu Guan, Chen Tang, Xinzhu Ma, Zhi Wang, Wenwu Zhu

  *2024*.
-->

* [RealTCD: Temporal Causal Discovery from Interventional Data with Large Language Model](https://dl.acm.org/doi/pdf/10.1145/3627673.3680042)
  
  Peiwen Li, Xin Wang, Zeyang Zhang, **Yuan Meng**, Fang Shen, Yue Li, Jialong Wang, Yang Li, Wenwu Zhu

  *Proceedings of the 33rd ACM International Conference on Information and Knowledge Management (CIKM) 2024*

* [PDEC: A Framework for Improving Knowledge Graph Reasoning Performance through Predicate Decomposition](https://www.mdpi.com/1999-4893/17/3/129)
  
  Xin Tian, **Yuan Meng**
 
  *Algorithms 2024*

* [SEAM: Searching Transferable Mixed-Precision Quantization Policy through Large Margin Regularization](https://dl.acm.org/doi/pdf/10.1145/3581783.3611975)
  
  Chen Tang, Kai Ouyang, Zenghao Chai, Yunpeng Bai, **Yuan Meng**, Zhi Wang, Wenwu Zhu

  *Proceedings of the 31st ACM International Conference on Multimedia (ACM MM) 2023*

* [Towards Fair and Comprehensive Comparisons for Image-Based 3D Object Detection](https://openaccess.thecvf.com/content/ICCV2023/papers/Ma_Towards_Fair_and_Comprehensive_Comparisons_for_Image-Based_3D_Object_Detection_ICCV_2023_paper.pdf)

  Xinzhu Ma, Yongtao Wang, Yinmin Zhang, Zhiyi Xia, **Yuan Meng**, Zhihui Wang, Haojie Li, Wanli Ouyang
  
  *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV) 2023*

* [TIVA-KG: A multimodal knowledge graph with text, image, video and audio](https://dl.acm.org/doi/pdf/10.1145/3581783.3612266) [Code](https://github.com/Darkbblue/tiva-kg)

  Xin Wang, Benyuan Meng, Hong Chen, **Yuan Meng**, Ke Lv, Wenwu Zhu
  
  *Proceedings of the 31st ACM International Conference on Multimedia (ACM MM) 2023*

* [Causal Discovery in Temporal Domain from Interventional Data](https://dl.acm.org/doi/pdf/10.1145/3583780.3615177) [Code](https://github.com/lpwpower/TECDI)

  Peiwen Li, **Yuan Meng**, Xin Wang, Fang Shen, Yue Li, Jialong Wang, Wenwu Zhu
  
  *Proceedings of the 32nd ACM International Conference on Information and Knowledge Management (CIKM) 2023*

* [Distilling Causal Metaknowledge from Knowledge Graphs](http://sites.computer.org/debull/A22dec/A22DEC-CD.pdf#page=5)

  **Yuan Meng**, Yancheng Dong, Shixuan Liu, Chaohao Yuan, Yue He, Jian Pei, Peng Cui
  
  *IEEE Data Eng. Bull. 2022*

<!--

* [An empirical study of pseudo-labeling for image-based 3d object detection](https://arxiv.org/pdf/2208.07137.pdf)

  Xinzhu Ma, **Yuan Meng**, Yinmin Zhang, Lei Bai, Jun Hou, Shuai Yi, Wanli Ouyang
  
  *2022*
-->

* [Localizing failure root causes in a microservice through causality inference](https://nkcs.iops.ai/wp-content/uploads/2020/07/paper-IWQOS2020-MicroCause.pdf)

  **Yuan Meng**, Shenglin Zhang, Yongqian Sun, Ruru Zhang, Zhilong Hu, Yiyin Zhang, Chenyang Jia, Zhaogang Wang, Dan Pei
  
  *IEEE/ACM International Symposium on Quality of Service (IWQoS) 2020*

* [Fluxinfer: Automatic diagnosis of performance anomaly for online database system](https://d1wqtxts1xzle7.cloudfront.net/100422731/paper-IPCCC20-FluxInfer-libre.pdf?1680141994=&response-content-disposition=inline%3B+filename%3DFluxInfer_Automatic_Diagnosis_of_Perform.pdf&Expires=1713786110&Signature=hP2HOURvDX5oDIRjtlELLwt5jnGmb43y0M0n9yf0Psl9Gow0ic6btQmFsy3nyNUGNMosDoQJ3nWkHqVuETZ4uklC4SVp~GVBZh4v70TYW3U5DlPXujzhUxTFQuKME8JJFxXUqIh0pEFTLSPL1a0rcjo80UigPsvQ-5i2HChmzWgKuUdjPPee3VurSf~galvnMWNHUwFi~yvY587C0tpM9bAjTWFw6IggqnMaLIwS4j9GRPaOrOB~ctYfRYn4WN20ODoTZZoDgN~rgzRBXfpzTbrvx53TbWpSmYNFmta7Hq3u~keHRumDOaarfV2Y8aIP3xJaY0X6M-zb8Ajz7jD6pQ__&Key-Pair-Id=APKAJLOHF5GGSLRBV4ZA)

  Ping Liu, Shenglin Zhang, Yongqian Sun, **Yuan Meng**, Jiahai Yang, Dan Pei
  
  *IEEE International Performance Computing and Communications Conference (IPCCC) 2020*

* [Causal analysis of the unsatisfying experience in realtime mobile multiplayer games in the wild](https://netman.aiops.org/wp-content/uploads/2019/12/Causal_Analysis_of_the_Unsatisfying_Experience_in_Realtime_Mobile_Multiplayer_Games_in_the_Wild.pdf)

  **Yuan Meng**, Shenglin Zhang, Zijie Ye, Benliang Wang, Zhi Wang, Yongqian Sun, Qitong Liu, Shuai Yang, Dan Pei
  
  *IEEE International Conference on Multimedia and Expo (ICME) 2019*

* [FUSO: Fast Multi-Path Loss Recovery for Data Center Networks](https://ieeexplore.ieee.org/document/8358067/) [Code](https://github.com/1989chenguo/FUSO)

  Guo Chen, Yuanwei Lu, **Yuan Meng**, Bojie Li, Kun Tan, Dan Pei, Peng Cheng, Layong Luo, Yongqiang Xiong, Xiaoliang Wang, Youjian Zhao
  
  *IEEE/ACM Transactions on Networking (ToN) 2018*

* [Hotspot: Anomaly localization for additive kpis with multi-dimensional attributes](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8288614)

  Yongqian Sun, Youjian Zhao, Ya Su, Dapeng Liu, Xiaohui Nie, **Yuan Meng**, Shiwen Cheng, Dan Pei, Shenglin Zhang, Xianping Qu, Xuanyou Guo
  
  *IEEE Access 2018*

* [Latency-based WiFi congestion control in the air for dense WiFi networks](https://netman.aiops.org/wp-content/uploads/2017/05/iwqos2017-pch.pdf)

  Changhua Pei, Youjian Zhao, Yunxin Liu, Kun Tan, Jiansong Zhang, **Yuan Meng**, Dan Pei
  
  *IEEE/ACM 25th International Symposium on Quality of Service (IWQoS) 2017*

* [Why it takes so long to connect to a WiFi access point](https://arxiv.org/pdf/1701.02528.pdf)

  Changhua Pei, Zhi Wang, Youjian Zhao, Zihan Wang, **Yuan Meng**, Dan Pei, Yuanquan Peng, Wenliang Tang, Xiaodong Qu
  
  *IEEE International Conference on Computer Communications (INFOCOM) 2017*

* [How much are your neighbors interfering with your wifi delay?](https://1989chenguo.github.io/Publications/WING-ICCCN17.pdf)

  Changhua Pei, Youjian Zhao, Guo Chen, **Yuan Meng**, Yang Liu, Ya Su, Yaodong Zhang, Ruming Tang, Dan Pei
  
  *International Conference on Computer Communication and Networks (ICCCN) 2017*

* [WiFi can be the weakest link of round trip network latency in the wild](https://netman.aiops.org/wp-content/uploads/2016/04/main.pdf)

  Changhua Pei, Youjian Zhao, Guo Chen, Ruming Tang, **Yuan Meng**, Minghua Ma, Ken Ling, Dan Pei
  
  *IEEE International Conference on Computer Communications (INFOCOM) 2016*

* [Fast and cautious: Leveraging multi-path diversity for transport loss recovery in data centers](https://www.usenix.org/system/files/conference/atc16/atc16_paper_chen.pdf) [Code](https://github.com/1989chenguo/FUSO)

  Guo Chen, Yuanwei Lu, **Yuan Meng**, Bojie Li, Kun Tan, Dan Pei, Peng Cheng, Layong Larry Luo, Yongqiang Xiong, Xiaoliang Wang, Youjian Zhao
  
  *USENIX Annual Technical Conference (USENIX ATC) 2016*


 
