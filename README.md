# DOBI 乳腺癌良恶性时空分类研究（Graduation Project）

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Target](https://img.shields.io/badge/Target-2027.06-green)
![Modality](https://img.shields.io/badge/Modality-DOBI%20%7C%20DOT%20%7C%20NIR-purple)

本仓库用于记录和归档毕业设计课题 **《基于动态光学乳腺成像（DOBI）的乳腺癌良恶性时空分类方法研究》** 的文献综述、阶段性文档及后续实验代码。

---

## 项目简介

**动态光学乳腺成像（Dynamic Optical Breast Imaging, DOBI）**是一种无痛、无创、无辐射、无需外源性造影剂的近红外功能成像技术。设备通过施加温和的动态压力脉冲（$0 \rightarrow 5 \rightarrow 10 \rightarrow 15\text{ mmHg}$），结合 630 nm / 800 nm 双波段透射光探测与漫射光断层扫描（DOT）重建，捕捉肿瘤新生血管（Tumor Angiogenesis, TA）导致的脱氧血红蛋白动态光吸收变化。

本课题面向多中心临床 DOBI 时序影像数据，拟结合 **DOBI 物理/临床先验（LSTC 规则、滑窗动态连接状态特征）** 与 **时空深度学习模型**，探索高鲁棒、可解释的乳腺良恶性自动分类方法。

---

## 当前内容

- [DOBI乳腺癌良恶性分类_文献综述.md](./DOBI%E4%B9%B3%E8%85%BA%E7%99%8C%E8%89%AF%E6%81%B6%E6%80%A7%E5%88%86%E7%B1%BB_%E6%96%87%E7%8C%AE%E7%BB%BC%E8%BF%B0.md)：DOBI 成像原理、LSTC/NIR 临床先验、动态连接分析思路、主流时空深度学习模型对比、多中心质控与预处理策略及初步技术路线。

> 后续将按阶段逐步补充数据解析与预处理脚本、基线与改进模型代码及实验记录（临床原始 DICOM 影像与含隐私标注文件不上传至公开仓库）。

---

## 拟定技术路线

```mermaid
flowchart LR
    A["多中心 DICOM 数据<br/>解析 DOT / NIR"] --> B["ImageQC 自动质控<br/>剔除移动/漏光/畸变"]
    B --> C["预处理与时空对齐<br/>去噪/归一化/按压力阶段重采样"]
    C --> D1["先验特征分支<br/>LSTC 量化 + 滑窗 dFC 状态特征"]
    C --> D2["深度时空分支<br/>基线: CNN+GRU / R(2+1)D<br/>进阶: CNN+时空 Transformer"]
    D1 --> E["融合分类与评估<br/>患者级 5 折 + 留一中心 LOCO"]
    D2 --> E
```

---

## 进度计划（2026.12 – 2027.06）

- [x] **2026.12**｜完成 DOBI 成像原理、采集时序、ImageQC 质控标准及多中心临床标注摸底
- [x] **2026.12**｜完成动态光学与时空分类文献调研，输出《DOBI 乳腺癌良恶性分类文献综述》并初步拟定实验方案
- [ ] **2027.01 – 2027.02**｜根据导师反馈完善综述与实验细节，搭建本地开发环境并熟悉 DICOM 解析与 ImageQC 预处理流程
- [ ] **2027.03 – 2027.04**｜完成传统先验基线（LightGBM）与深度时空基线（CNN-RNN / R(2+1)D）实验，推进 CNN + 时空 Transformer 融合模型改进
- [ ] **2027.05**｜开展留一中心（LOCO）泛化评估、注意力热力图可解释性分析及典型误诊病例复盘
- [ ] **2027.06**｜完成毕业设计论文撰写、排版与答辩准备

---

## 项目信息

- **作者**：杨杰（[@PrcJie](https://github.com/PrcJie)）
- **指导教师**：李垚垚
- **预计结题时间**：2027 年 6 月
