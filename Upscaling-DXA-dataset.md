## 目标

利用 DXA 数据集中的高分辨率的关节局部图，修复低分辨率的全身图，以实现高精度的骨关节运动学测量。

## DXA数据集

双能X射线吸收法（DXA）扫描所得的身体成分与骨密度影像及测量值集合，广泛用于骨质疏松诊断、骨折风险预测及代谢疾病研究。详见规范文件 [DXA_explan_doc.pdf](https://github.com/user-attachments/files/22002114/DXA_explan_doc.pdf)

DXA 影像设备只有一条狭长的 X 射线束，全身扫描使用较大 FOV，图像分辨率被限制在 0.5-1.0mm 左右，而局部扫描使用较小 FOV 且缩短和测器源距，图像分辨率可提高到 0.2-0.3mm 左右，所以全身图始终比局部图模糊。

除了分辨率不同，全身图和局部图还存在很多显著差异：

1. 体位与关节活动差异。全身扫描为仰卧双脚内旋 15°，局部髋扫描常需足尖绑带 20°–25° 并且膝盖屈曲，重力方向与肌肉张力变化，使得受试者下肢存在内外翻、内外旋差异
2. 窗对比度差异。全身扫描使用低 kVp 高 mAs 以保证穿透厚组织，像素值动态范围大，而局部扫描使用高 kVp 低 mAs 突出骨与软组织边界，所以全身图的骨关节局部对比度较差
3. 枕形畸变。局部扫描比全身扫描 FOV 缩小，同一探测器距离缩短，张角增大，出现明显的枕形（pincushion/barrel）畸变

基于直接配准的方法，难以计算准确的像素级对应关系。因此，考虑通过超分辨率取长避短，恢复局部图的高清结构纹理细节，同时避免局部图的缺陷。

<img width="957" height="383" alt="image" src="https://github.com/user-attachments/assets/554f0cf8-a0b0-4e1c-9658-3970c73b09f7" />

> 全身图（左）与局部图（右）存在显著差异

## 超分辨率技术选型

### 架构

[NeoSR](https://github.com/neosr-project/neosr) 支持 Real-ESRGAN、SwinIR、HAT 等前沿超分辨率架构，集成 AdamW、Adan、F-SAM 等 10+ 种优化器与 L1/L2、Perceptual、GAN、MS-SSIM、LDL、DISTS 等 20+ 种损失函数，支持复合损失与自定义组合，支持CUDA 12+，已广泛用于医学影像增强、监控视频还原、动漫与游戏图像重制等领域。

### 模型

- 经典
  - Real-ESRGAN 2021 广泛用于 CT/MRI 4× 超分，PSNR/SSIM 领先
- 轻量
  - SPANPlus 2023 采用局部全局双重注意力机制，同等级 PSNR 参数量少 40%，单卡 8GB 即可训练
- 旗舰
  - HAT 2023 冠军模型，对纹理细节极为敏感，PSNR 天花板，需 12GB 以上

选用了 HAT-L 模型

## 数据集准备

### DICOM 数据转换

根据全身图与髋膝关节局部图的比例关系，选择 8 倍超分采样率。

由于 DXA 数据集是 8 位图，像素值范围 0-255，直接扩展为 RGB 三通道 8 位图。

遍历 DXA 数据集，共约 50000+ series，根据 DICOM 标签 ProtocolName 分别查找：

- 全身图（Total Body）
  - 包含透视与非透视多个实例，全部作为测试集
  - 填补到 16 整数倍尺寸，以符合 NeoSR 推理要求
- 髋膝关节局部图（Left/Right Femur，Left/Right Ortho Knee）
  - 包含双侧实例，拼接双侧为单个实例，其中 100-1000 例作为验证集，其余作为训练集
  - 填补到 8x16 整数倍尺寸，以符合降采样和 NeoSR 推理要求，作为真值（GT）图
  - 经过退化链，作为低质（LQ）图

### 退化链技术要点

GT 图模拟合成 LQ 图的过程，应尽可能还原局部图到全身图的变化，LQ 图应尽可能接近全身图中的局部区域，因此采用：

1. 模糊降采样退化，以接近全身图的模糊度
   1. 高斯模糊
   2. 依次 2x/4x/8x 降采样，随机插值器
2. 线性灰度退化，以接近全身图的对比度
   1. 线性重映射，窗宽（浮动 80-140% 原始窗宽）窗位（浮动 40-60% 原始窗宽）

<img width="960" height="382" alt="image" src="https://github.com/user-attachments/assets/b7b67d75-35f4-4327-ae4a-4bab6431135c" />

> 退化后的 LQ 图（左）与局部 GT 图（右）

## 超分辨率模型训练与评价

### 训练日志

```
------------------------ neosr ------------------------
Pytorch Version: 2.7.0+cu128. Running on gpu NVIDIA RTX A6000, with driver 580.88.
30-08-2025 01:27 PM | INFO: Dataset [paired] is built.
30-08-2025 01:27 PM | INFO: Training informations:
-------- Starting model: train_hat_l
-------- GPUs detected: 1
-------- Patch size: 32
-------- Dataset size: 94488
-------- Batch size per gpu: 20
-------- Accumulated batches: 20
-------- Required iters per epoch: 4725
-------- Total epochs 212 for total iters 1000000.
30-08-2025 01:27 PM | INFO: Dataset [paired] is built.
30-08-2025 01:27 PM | INFO: Number of val images/folders: 187
30-08-2025 01:27 PM | INFO: Using network [hat].
30-08-2025 01:27 PM | INFO: Using network [metagan].
30-08-2025 01:27 PM | INFO: Using exponential-moving average.
30-08-2025 01:27 PM | INFO: Loss [mssim_loss] enabled.
30-08-2025 01:28 PM | INFO: Loss [fdl_loss] enabled.
30-08-2025 01:28 PM | INFO: Loss [consistency_loss] enabled.
30-08-2025 01:28 PM | INFO: Loss [gan_loss] enabled.
30-08-2025 01:28 PM | INFO: Loss [ldl_loss] enabled.
30-08-2025 01:28 PM | INFO: Loss [wavelet-guided] enabled.
30-08-2025 01:28 PM | INFO: Using model [image].
30-08-2025 01:28 PM | INFO: AMP enabled with BF16.
```

```
08-09-2025 10:21 AM | INFO: [ epoch:  71 ] [ iter:353,000 ] [ performance: 0.720 it/s ] [ lr: 2.00e-04 ] [ eta: 13 days, 22:39:35 ] [ l_g_mssim: 8.3748e-02 ] [ l_g_fdl: 7.3091e+00 ] [ l_g_consistency: 2.0742e-02 ] [ l_g_ldl: 2.5238e-03 ] [ l_g_gan: 3.7822e-03 ] [ l_g_total: 7.4199e+00 ] [ l_d_real: 3.3642e-07 ] [ out_d_real: 1.5125e+01 ] [ l_d_fake: 2.3246e-07 ] [ out_d_fake: -1.7000e+01 ] [ l_d_total: 2.8444e-07 ] 
08-09-2025 10:21 AM | INFO: Saving models and training states.
Inferring on 1009259_20158_2_0_OrthoKnee: 100%|===============================================================================================================================================| 187/187 [05:05<00:00,  1.64s/image]
08-09-2025 10:26 AM | INFO: Validation val

         # 髋膝双侧拼接训练
         # psnr: 27.5382........ Best: 27.6691 @ 181000 iter
         # ssim: 0.8318........ Best: 0.8331 @ 299000 iter
         # dists: 0.0605........ Best: 0.0605 @ 353000 iter
         # topiq: 0.7318........ Best: 0.7318 @ 353000 iter

         # 髋膝脊柱双侧独立训练
         # psnr: 27.5184........ Best: 27.5184 @ 74000 iter
         # ssim: 0.7771........ Best: 0.7838 @ 6000 iter
         # dists: 0.2230........ Best: 0.2106 @ 6000 iter
         # topiq: 0.5253........ Best: 0.5316 @ 6000 iter
```

<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_lq" src="https://github.com/user-attachments/assets/9b8320be-086b-4e5e-a1a4-0d66ed8bceee" />

> 模型输入

<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_1000" src="https://github.com/user-attachments/assets/d2463a4b-d7a4-4c5e-8503-fa81063795a8" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_2000" src="https://github.com/user-attachments/assets/316ca1d5-eea9-4993-bc31-3f1b3231ea6c" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_3000" src="https://github.com/user-attachments/assets/863f9e2e-8968-4a9c-a728-ea4716d424b0" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_5000" src="https://github.com/user-attachments/assets/cd6f39be-f991-4e4a-9b02-9e167dfa5a9b" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_8000" src="https://github.com/user-attachments/assets/c23f1d83-67e9-48af-b3dc-a36168d39cea" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_13000" src="https://github.com/user-attachments/assets/1ce92540-e4f7-40e2-8b66-3fb48489b474" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_21000" src="https://github.com/user-attachments/assets/098e9e32-be4e-494c-8ab5-b124ec846325" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_34000" src="https://github.com/user-attachments/assets/c3f142bd-0256-4a4c-a7a2-871a5af58293" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_55000" src="https://github.com/user-attachments/assets/194aa8d1-323b-40de-938d-ffe0e03ac1a2" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_89000" src="https://github.com/user-attachments/assets/7da9531d-6577-4346-9f2b-12a42371129d" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_144000" src="https://github.com/user-attachments/assets/3b64a574-489d-494a-949c-dfa56bd66de0" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_233000" src="https://github.com/user-attachments/assets/042c5a1f-2c15-477a-8345-bfe196e3652f" />
<img width="192" height="128" alt="1000458_20158_2_0_OrthoKnee_353000" src="https://github.com/user-attachments/assets/37bc78fc-f1a4-45b1-8c21-666ec25202dc" />


> 模型输出（学习过程）

### 评价指标

- PSNR（Peak Signal-to-Noise Ratio）
  - 峰值信噪比，重建图像与金标准逐像素差值取均方误差后换算到对数域，单位 dB 越高越好
  - 24-26 dB：可接受
  - 26+ dB：优秀
- SSIM（Structural Similarity Index Measure）
  - 结构相似性指数，范围 0–1 越高越好
  - 0.70-0.75：可接受
  - 0.75+：优秀
- DISTS（Deep Image Structure and Texture Similarity）
  - 结构和纹理相似性，接近 0 越低越好
- TOPIQ（Topology-based Image Quality）
  - 拓扑图像质量，范围 0–1 越高越好
- MOS（Mean Opinion Score）
  - 多位放射科医师或专业阅片人在盲评条件下，对低分辨率图像和重建后的高分辨率图像的诊断可信度、细节保真度及整体临床可用性打分后取平均
  - 5 分：与真实高分辨率图像几乎无差别，可直接用于诊断
  - 4 分：轻微差异，但诊断信心不受影响
  - 3 分：可接受，需额外确认
  - 2 分：明显差异，诊断信心下降
  - 1 分：不可用，需重新扫描

## 配准修复

### 特征匹配估计修复区域

[kornia.LoFTR CVPR 2021](https://kornia.readthedocs.io/en/latest/models/loftr.html) 是一种无检测器局部特征匹配神经网络，跳过传统 SIFT 等关键点检测步骤，基于 Transformer 架构端到端输出两幅图像间的半稠密匹配，具有全局感受野，适用于 SfM、SLAM、图像拼接等需要高质量对应点的任务。

LoFTR 的室外场景预训练模型具有很强的可泛化性，可以直接估计髋膝关节局部图在全身图中的对应子区域，从而仅修复全身图中的髋膝局部区域，而不改变其余图像区域。

为了抵抗目标区外特征干扰，同时提高计算效率，采用了沿高度方向的滑动窗口法，每 16 像素步长快速筛选出特征最优特征匹配区域。同时，综合考虑特征数量、置信度进行分级，过滤全身图中的不透明实例。

<img width="320" height="256" alt="1004728_20158_2_0_TotalBody_12_OrthoKnee_256_128" src="https://github.com/user-attachments/assets/1990fdd9-de80-4779-ac55-268ca2717a8a" />

<img width="320" height="256" alt="2048887_20158_2_0_TotalBody_12_Femur_384_128" src="https://github.com/user-attachments/assets/a71ee272-ac4d-4118-b030-7fcbab14e49f" />

<img width="336" height="256" alt="1119644_20158_2_0_TotalBody_12_OrthoKnee_608_128" src="https://github.com/user-attachments/assets/f461fd0b-000a-464a-ad74-bfe4d0918374" />

> 超低匹配置信度的不透明全身图（左）正常匹配置信度的髋关节局部图（中）超高匹配置信度的膝关节局部图（右）

### 分区修复

完整的修复流程，根据局部图估计全身图中最优的髋膝关节区域图像，使用训练好的 8 倍超分辨率模型推理替换，其余图像使用 Lanczos 插值器 8 倍升采样，获得最终拼接图像。

<img width="176" height="472" alt="2180820_20158_2_0_TotalBody_12" src="https://github.com/user-attachments/assets/1ccb24b4-87cd-46f6-a332-35f3323b2d97" />

<img width="168" height="472" alt="1105532_20158_2_0_TotalBody_12" src="https://github.com/user-attachments/assets/ee27c20b-e1be-4745-9e0a-4f14650b1b86" />

<img width="168" height="472" alt="1241258_20158_2_0_TotalBody_28" src="https://github.com/user-attachments/assets/850585a3-d00b-44ac-b7b1-385e4842a822" />

<img width="160" height="472" alt="1304322_20158_2_0_TotalBody_12" src="https://github.com/user-attachments/assets/9cc0f215-73a7-47df-a501-da07dfa3b6d0" />

<img width="160" height="472" alt="1972768_20158_2_0_TotalBody_12" src="https://github.com/user-attachments/assets/6a4beaee-060d-42a0-80a0-90d6769bdf06" />

> 最终修复图像（查看大图）
