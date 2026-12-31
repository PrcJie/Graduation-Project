# DOBI 乳腺癌良恶性时空分类研究（毕业设计）

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Target](https://img.shields.io/badge/Target-2027.06-green)
![Modality](https://img.shields.io/badge/Modality-DOBI%20%7C%20DOT%20%7C%20NIR-purple)

本仓库用于记录和归档毕业设计课题 **《基于动态光学乳腺成像（DOBI）的乳腺癌良恶性时空分类方法研究》** 的文献调研、周报进展、实验方案及后续代码实现。

---

## 项目简介

**动态光学乳腺成像（Dynamic Optical Breast Imaging, DOBI）**是一种无痛、无创、无辐射、无需外源性造影剂的近红外功能成像技术。设备通过施加温和的动态压力脉冲（$0 \rightarrow 5 \rightarrow 10 \rightarrow 15\text{ mmHg}$），结合 630 nm / 800 nm 双波段透射光探测与漫射光断层扫描（DOT）重建，捕捉肿瘤新生血管（Tumor Angiogenesis, TA）导致的脱氧血红蛋白动态光吸收变化。

本课题聚焦多中心临床 DOBI 时序影像数据，旨在结合 **DOBI 物理/临床先验（LSTC 规则、动态连接状态特征）** 与 **时空深度学习模型**，探索高鲁棒、可解释的乳腺良恶性自动分类方法。

---

## 仓库目录结构

```text
.
├── README.md                                          # 项目说明文档
├── output/                                            # 阶段性成果输出（综述与周报）
│   ├── DOBI乳腺癌良恶性分类_文献综述.md
│   ├── DOBI乳腺癌良恶性分类_文献综述.pdf
│   ├── DOBI乳腺癌良恶性分类_毕业设计工作周报_20261229.xlsx
│   └── DOBI乳腺癌良恶性分类_毕业设计工作周报_20261229.pdf
└── 项目背景/                                           # 课题调研资料与核心文献（建议仅本地/私有库保存）
    ├── Tracking Whole-Brain Connectivity Dynamics in the Resting State.pdf
    ├── DOBI 产品 介绍.docx
    ├── DOBI成像原理及图像特征简介 - 20220620-brief.pptx
    ├── DOBI成像说明_v1 - 20220426Final.pptx
    ├── DOBI靶向功能成像技术.pptx
    ├── 关于DOBI ComfortClusterII 新增波段的说明 - 20220711(1).doc
    ├── 小LED灯板概述.pptx
    ├── 光强时序+存储结构(1).pdf
    ├── 20211227_图像质量ImageQuality标准研究953(简化)_v2_CaoCS.pptx
    ├── NIR乳腺疾病诊断.pdf
    └── NIR增强良恶性整理_20221021_乔子昂(1).xlsx
```

> 后续开发阶段将按需新增 `src/`（数据解析、ImageQC 质控、模型与训练脚本）、`configs/`（实验配置）与 `docs/`（实验记录与论文草稿）。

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

## 进度与里程碑（2026.12 – 2027.06）

- [x] **2026.12**｜完成 DOBI 成像原理、硬件时序、DICOM 存储规范、ImageQC 质控标准及多中心临床标注摸底
- [x] **2026.12**｜完成动态光学与时空影像分类文献调研，输出《DOBI 乳腺癌良恶性分类文献综述》（Markdown & PDF）并初步拟定实验方案
- [ ] **2027.01 – 2027.02**｜根据导师反馈打磨综述与实验细节，搭建本地开发环境并完成 DICOM 解析与 ImageQC 自动化预处理管线
- [ ] **2027.03 – 2027.04**｜完成传统先验基线（LightGBM）与深度时空基线（CNN-RNN / R(2+1)D）实验，推进 CNN + 时空 Transformer 融合模型改进与消融实验
- [ ] **2027.05**｜开展留一中心（LOCO）泛化评估、注意力热力图可解释性分析及典型误诊病例复盘
- [ ] **2027.06**｜完成毕业设计论文撰写、排版与答辩准备

---

## 数据安全与隐私提示

本项目涉及多中心临床影像与内部技术文档。**若将本仓库推送至公开 GitHub 仓库，请务必在 `.gitignore` 中排除 `项目背景/`、`项目背景.zip` 以及任何原始 DICOM 影像与患者标注表格**，仅公开脱敏后的代码、实验脚本与非涉密文档。

---

## 项目信息

- **作者**：杨杰
- **指导教师**：李垚垚
- **预计结题时间**：2027 年 6 月
