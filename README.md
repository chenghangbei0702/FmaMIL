##  Official Implementation of [FMaMIL] / 论文代码官方实现

This repository contains the official implementation of the paper:

**[FMaMIL: Frequency-Driven Mamba Multi-Instance Learning for Weakly Supervised Lesion Segmentation in Whole Slide Images]**



**Authors:** Hangbei Cheng, Xiaorong Dong, Jia Shen, Guangze Shi, Xueyu Liu, Jianan Zhang, Xuetao Ma, Mingqiang Wei, Liansheng Wang, Junxin Chen, Yongfei Wu 

our work is submitted by [[Pattern Recognition](https://www.sciencedirect.com/journal/pattern-recognition)].

我们坚信透明的研究是医学影像 AI 进步的阶梯。本项目的公开不仅是为了验证 FMaMIL 的 SOTA 性能，更是为了向社区提供一个高效处理长序列病理图像的通用时频建模工具。



### 📋 Code & Model Availability / 代码与模型公开计划

目前本项目的相关研究论文正在评审中。 本着学术开放与可复现的原则，**一旦论文被录用**，我们将全面公开以下内容：

- **完整源代码**：包括本框架核心的基于 Mamba 的 MIL 编码器、**可学习频域编码 （LFDE）** 模块 、双向空间扫描策略 以及 **Cam-Seg** 二阶段分割与细化模型。 
- **预训练权重**：我们将公开在 **CAMELYON16** 公开数据集上训练得到的完整模型权重 ，以便同行进行一键复现。 
- **预处理脚本**：提供针对高分辨率全切片图像 （WSIs） 的标准化处理脚本 ，包括自动切片 （Patching）、数据增强以及归一化工具。 
- **评估工具包**：包含计算 Dice、mIoU、Accuracy 和 AUC 等核心指标的评估代码，确保测试结果与论文报告数据完全对齐。 

我们诚挚地邀请同行在论文正式发表后下载使用并提出宝贵建议。



---

## *The overall framework* / 主体框架

To address the challenges of costly pixel-level annotations and high computational overhead in Whole Slide Images (WSIs), we propose **FMaMIL**, a novel two-stage framework for weakly supervised lesion segmentation based solely on image-level labels.

The framework consists of two core stages:

1. **First Stage (Classification & CAM Generation):** A lightweight Mamba-based encoder captures long-range dependencies across image patches with $O(N)$ linear complexity. This is enhanced by a **Learnable Frequency-domain Encoding (LFDE)** module that supplements spatial features with structural texture information.
2. **Second Stage (Segmentation & Refinement):** The initial Class Activation Maps (CAMs) guide the training of a segmentation model. We employ a **Staged Training Strategy (STS)** and a **Pseudo-label Refinement (PLR)** mechanism with self-correction to ensure robust performance even under label noise.



- ## Highlights / 亮点

  - **First Mamba-based WSS Framework:** We introduce the first weakly supervised lesion segmentation framework that combines Mamba’s long-range modeling with frequency-domain awareness under the MIL paradigm.
  - **Learnable Frequency-domain Encoding (LFDE):** A novel module designed to adaptively capture fine texture details and global structural patterns, significantly improving feature discriminability.
  - **Bidirectional Spatial Scanning:** A strategy introduced to effectively model contextual structures and spatial consistency in 2D pathology images.
  - **CAM-guided Pseudo-label Refinement:** A robust training strategy featuring soft supervision and self-correction to mitigate the impact of noisy labels.
  - **State-of-the-Art Performance:** Our method achieves superior results on both public (CAMELYON16) and private histopathology datasets without pixel-level supervision.

---

## Code Overview / 代码概览

### Repository Structure / 仓库结构

```
├── data/                 # Dataset loading and preprocessing scripts [cite: 475]
├── models/               # FMaMIL, Mamba-MIL, and LFDE definitions [cite: 297]
├── stages/               # Scripts for Stage 1 (Classification) and Stage 2 (Segmentation) [cite: 203]
├── utils/                # Frequency transforms (FFT/IFFT) and metrics [cite: 272]
├── checkpoints/          # Pre-trained models and saved weights [cite: 491]
├── requirements.txt      # Python dependencies [cite: 480]
└── README.md             # Project documentation
```

### Requirements / 环境要求

Experiments were conducted on **NVIDIA V100** and **A6000** GPUs using **CUDA 11.8**.

安装依赖环境：

```bash
# Recommendation: Use Python 3.9+ and PyTorch 2.0+
pip install -r requirements.txt
```

### Datasets / 数据集

The model is evaluated on two primary datasets:

1. **CAMELYON16**: Public dataset for breast cancer metastasis detection.
2. **Glomerular Lesion (GLO)**: Private dataset focused on K-W nodules

---

## Getting Started / 快速开始

1. Clone the repository（克隆代码仓库）：

   ```bash
   git clone https://github.com/chenghangbei0702/FmaMIL.git
   cd FmaMIL
   ```

2. Stage 1: Train Classification & Generate CAMs

   ```bash
   python train_mil.py --dataset camelyon16 --patch_size 100 --batch_size 12
   ```

3. Stage 2: Train Segmentation with Refinement

   ```bash
   python train_seg.py --alpha 0.3 --threshold 0.5 --epochs 150
   ```

---

## **Acknowledgment/项目支持**

This work was supported by the **National Natural Science Foundation of China** (Grant No. 61901292), the **Natural Science Foundation of Shanxi Province** (Grant No. 202303021211082), and the **Graduate Scientific Research and Innovation Project of Shanxi Province** (Grant No. RC2400005593).

## Citation / 引用

如果您觉得该工作有帮助，请引用：

```bibtex
@article{FMaMIL2026,
  title={FMaMIL: Frequency-Driven Mamba Multi-Instance Learning for Weakly Supervised Lesion Segmentation in Whole Slide Images},
  author={Hangbei Cheng, Xiaorong Dong, Jia Shen, Guangze Shi, Xueyu Liu, Jianan Zhang, Xuetao Ma, Mingqiang Wei, Liansheng Wang, Junxin Chen, Yongfei Wu},
  journal={arXiv preprint},
  year={2026}
}
```

---

## License / 许可

本项目基于 [License Name] 许可协议发布。详细信息请参阅 `LICENSE` 文件。

---

## Contact / 联系方式

如有问题或反馈，请联系 [chenghangbei0702@163.com或 GitHub 主页]。
