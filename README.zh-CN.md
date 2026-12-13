<img src="./assets/cover.jpg" width="100%" alt="贾相宇（Xiangyu Jia）· 北京林业大学博士研究生 · 对地观测">

[学术主页](https://jxy0413.github.io/) &nbsp;·&nbsp; [ORCID](https://orcid.org/0009-0009-0328-6319) &nbsp;·&nbsp; [jia_xiangyu@bjfu.edu.cn](mailto:jia_xiangyu@bjfu.edu.cn) &nbsp;·&nbsp; **[English](./README.md)**

我是北京林业大学博士研究生**贾相宇**，主要研究**语言引导的遥感变化检测**。在上面的例子中，[Change-LISA](https://doi.org/10.1109/TGRS.2026.3684817) 对比同一地点的两期影像，按“找出新建的建筑物”这条指令，用红色标出预测区域（论文图 5a）。

> **最新进展** · 我们关于森林激光雷达点云单木分割的论文 [TreeSegFormer3D](https://doi.org/10.1109/JSTARS.2026.3758102) 已获 **IEEE JSTARS** 录用。

## 代表性论文

<a href="./assets/csganet-fig2.jpg"><img align="right" width="30%" src="./assets/csganet-fig2.jpg" alt="CSGANet 总体架构 · 图 2"></a>

### CSGANet: Lightweight Channel-Split Group Attention for High-Resolution Remote Sensing Change Detection

**Jia Xiangyu**, Chen Zhibo, Zhang Shengyi<br>
*IEEE JSTARS* · 2026 · 19, 6907–6921

用轻量孪生网络对比两期高分辨率影像，结合局部边界、方向信息与全局上下文，定位地表变化。

[论文](https://doi.org/10.1109/JSTARS.2026.3659056) &nbsp;·&nbsp; [代码](https://github.com/jxy0413/csganet) &nbsp;·&nbsp; [图 2](./assets/csganet-fig2.jpg) &nbsp;·&nbsp; [BibTeX](./citations/csganet.bib)

<a href="./assets/change-lisa-fig2.jpg"><img align="right" width="30%" src="./assets/change-lisa-fig2.jpg" alt="Change-LISA 总体架构 · 图 2"></a>

### Change-LISA: Language-Guided Reasoning for Remote Sensing Change Detection

**Jia Xiangyu**, Chen Zhibo, Zhang Shengyi, Xue Xiaojing<br>
*IEEE TGRS* · 2026 · 64, 1–15 · Art. 3001415

模型只标出指令中指定的变化。配套基准 ReasonRS-110K 还包含目标变化并未发生的样本，检验模型能否给出空掩膜。

[论文](https://doi.org/10.1109/TGRS.2026.3684817) &nbsp;·&nbsp; [代码](https://github.com/jxy0413/changeLisa) &nbsp;·&nbsp; [基准说明](https://github.com/jxy0413/changeLisa#reasonrs-110k) &nbsp;·&nbsp; [图 2](./assets/change-lisa-fig2.jpg) &nbsp;·&nbsp; [BibTeX](./citations/change-lisa.bib)

<a href="./assets/hazegroupnet-fig1.png"><img align="right" width="30%" src="./assets/hazegroupnet-fig1.png" alt="HazeGroupNet 总体架构 · 图 1"></a>

### HazeGroupNet: Dual-cue residual calibration for native receptive-field groups in remote sensing image dehazing

**Jia Xiangyu**, Chen Zhibo, Mu Liping, Zhao Yongjun, Zhang Xinpeng, Ji Shaoxiang, Zhang Shengyi<br>
*Expert Systems with Applications* · 2027 · 334, 134438 · 2026 年 9 月 17 日在线发表

根据雾霾线索和解码器反馈，分别校正三个空间尺度的特征，恢复遥感影像中的细节。

[论文](https://doi.org/10.1016/j.eswa.2026.134438) &nbsp;·&nbsp; [代码](https://github.com/jxy0413/HazeGroupNet) &nbsp;·&nbsp; [模型权重](https://github.com/jxy0413/HazeGroupNet/tree/main/checkpoints) &nbsp;·&nbsp; [图 1](./assets/hazegroupnet-fig1.png) &nbsp;·&nbsp; [BibTeX](./citations/hazegroupnet.bib)

<a href="./assets/treesegformer3d-fig5.png"><img align="right" width="30%" src="./assets/treesegformer3d-fig5.png" alt="TreeSegFormer3D 总体架构 · 图 5"></a>

### TreeSegFormer3D: Query-Based Transformer Decoding for Individual Tree Instance Segmentation in Forest LiDAR Point Clouds

Xue Xiaojing, Yang Li, Chen Zhibo, **Jia Xiangyu**<br>
*IEEE JSTARS* · 2026 · 1–13 · 已录用

利用查询式 Transformer 解码器，在森林激光雷达点云中区分每一棵树。

[论文](https://doi.org/10.1109/JSTARS.2026.3758102) &nbsp;·&nbsp; [图 5](./assets/treesegformer3d-fig5.png) &nbsp;·&nbsp; [BibTeX](./citations/treesegformer3d.bib)

<a href="./assets/forest-fig1.jpg"><img align="right" width="30%" src="./assets/forest-fig1.jpg" alt="森林生态站 总体架构 · 图 1"></a>

### 森林生态站大数据快速存储与索引方法

王新阳，**贾相宇**，陈志泊，崔晓晖，许福<br>
*农业机械学报* · 2021 · 52(8), 195–204, 212

按站点和时间合并小图像，利用 Elasticsearch 为 HBase 建立二级索引，加快生态站多条件查询。

[论文](https://nyjxxb.ijournals.cn/jcsamen/article/abstract/20210819) &nbsp;·&nbsp; [全文 PDF](https://nyjxxb.ijournals.cn/jcsamen/article/pdf/20210819) &nbsp;·&nbsp; [图 1](./assets/forest-fig1.jpg) &nbsp;·&nbsp; [BibTeX](./citations/forest.bib)

## 教育与工作经历

我于 2019 年和 2022 年在**北京林业大学**获得学士和硕士学位，2025 年开始在该校攻读博士学位。目前在**美团**从事人工智能应用与大规模数据系统相关工作，曾在**蚂蚁集团**从事数据系统研发。

<details>
<summary>详细经历与联系方式</summary>

- **2025–至今** &nbsp; 北京林业大学 · 博士研究生
- **2025–至今** &nbsp; 美团 · 人工智能应用与数据系统
- **2024–2025** &nbsp; 蚂蚁集团 · 数据系统
- **2022–2024** &nbsp; 美团 · 大数据工程
- **2019–2022** &nbsp; 北京林业大学 · 硕士
- **2015–2019** &nbsp; 北京林业大学 · 学士

[学校邮箱](mailto:jia_xiangyu@bjfu.edu.cn) &nbsp;·&nbsp; [工作邮箱](mailto:jiaxiangyu@meituan.com) &nbsp;·&nbsp; [微信](https://github.com/jxy0413/jxy0413/blob/master/image/wechat.jpg)

</details>
