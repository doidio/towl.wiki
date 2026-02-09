# THA 生成式训练

## 准备数据集

经过术前术后 CT 配对配准，变换提取像素级对应的术区图像：

1. 根据术后 CT 的 TotalSegmentator 的分割结果中的股骨标签，以及其中金属假体的位置大小，确定术区包围盒
2. 重采样术后 CT 提取术区图像，同时根据配准变换，重采样术前 CT 提取术区图像
3. 共生成训练集 1838 例，验证集 200 例
4. 重采样分辨率为 0.5 mm 各向同性，最大尺寸`[576, 256, 384]`，整图加载通常会显存溢出

> 数据集快照（正位术前、正位术后、侧位术前、侧位术后）

<img width="240" alt="1004333_L" src="https://github.com/user-attachments/assets/e9a6fd9d-1536-431a-9f7a-1c3439247198" />
<img width="240" alt="1203526_R" src="https://github.com/user-attachments/assets/54f99581-4b4e-4fe0-b3a7-dbe7c2e2d319" />
<img width="240" alt="1722174_L" src="https://github.com/user-attachments/assets/8b5bfb93-6ba3-4003-a63e-d3c1cb3ae086" />

## 第一阶段：训练变分自编码器（VAE）

在生成式 AI (Generative AI) 领域，目前主要有两种最强的 VAE 变体：

- AutoencoderKL
  - 正则化手段：KL 散度（Divergence）
  - 潜空间特点：连续的高斯分布
  - 代表作：Stable Diffusion, Meta
- VQVAE
  - 正则化手段：向量量化码本（Vector Quantization）
  - 潜空间特点：离散的 Token 序列
  - 代表作：DALL-E, OpenAI

为了连续的 KL 正则化分布更有利于扩散模型训练，采用 AutoencoderKL 变分自编码器，选择 4 个 lantent 潜通道 4 倍下采样，压缩图像尺寸到最大`[144, 64, 96, 4]`。
同时采用分块训练（Patch-based Training）策略以优化显存消耗，编码器只学习尺寸`[128, 128, 128]`的小块图像特征，重建时采用高斯加权滑动窗口（Sliding Window）拼接缝合。

注意，由于注意力机制捕捉全局上下文，与分块训练策略天然矛盾，必须禁用一切注意力机制，仅训练纯卷积编码器。

利用纯卷积的平移不变性，在像素空间分块拼接和潜空间分块拼接之间保持一致性。VAE 训练时验证阶段的滑动窗口推理在像素空间分块拼接，而后续扩散模型生成的潜空间图像需要在潜空间分块拼接，此过程必须采用分块解码（Tiled Decoding）方法，也是一种特殊设计的滑动窗口推理。

注意，不可以采用整图推理，因为 VAE 是分块训练的，只能理解小块图像，整图推理会导致误差较大，同时整图推理也需要非常大的显存容量。

损失函数包含 L1 重建损失、感知损失、KL 正则化损失，以及预热阶段之后再开启的对抗损失，权重比例约为 5:1:1:1。其中感知损失采用原生 3D 的 [MedicalNet-ResNet50](https://huggingface.co/TencentMedicalNet/MedicalNet-Resnet50)，对医学图像的理解优于自然图像普遍采用的 2D VGG-ImageNet。

训练时的前处理管线，采用了基于线性分段函数的 CT 值归一化，将原始 CT 值按`[150, 650, 1500, 3000]`分别映射到归一化值域`[-1.0, 0.0, 0.5, 1.0]`，以突出骨质从松质到皮质的连续密度变化，以及金属假体的边缘伪影效应。因为只关注骨与假体的形态学填充匹配，忽略 CT 图像中的软组织、空气等信号，但仍存在少量高密度的干扰物例如钥匙、床板、骨钉、钢丝等，考虑到最终使用场景也可能遇到，视为正常环境因素不予处理。

前处理管线可以采用基于阈值的随机裁剪以减少学习到纯背景小块的概率，不可采用 90° 旋转、上下翻转、前后翻转等违反正常 CT 成像规律的数据增强变换，否则将混淆图像特征规律，增加不必要的训练困难。

验证阶段采用 L1 重建损失、PSNR 峰值信噪比、SSIM 结构相似性系数共同评价模型重建效果，保存 SSIM 最高的模型权重文件。

VAE 训练完成之后，必须计算缩放系数（Scale Factor），确保压缩后的潜空间能够对齐到标准正态分布，适应后续扩散模型训练。一般 3D 医学图像的缩放系数在 0.5 到 4.0 之间较为健康，模型没有发生坍塌。

#### 训练日志

```bash
Train: 1838, Val: 200
Train limited: 1838, Val limited: 50
Epoch 0/499: 100%|██████████| 460/460 [39:13<00:00,  5.12s/it, L1=0.3950, Per.=0.0108, KL=0.0036]
Val:   0%|          | 0/50 [00:00<?, ?it/s]Using a non-tuple sequence for multidimensional indexing is deprecated and will be changed in pytorch 2.9; use x[tuple(seq)] instead of x[seq]. In pytorch 2.9 this will be interpreted as tensor index, x[torch.tensor(seq)], which will result either in an error or a different result (Triggered internally at C:\actions-runner\_work\pytorch\pytorch\pytorch\torch\csrc\autograd\python_variable_indexing.cpp:351.)
Using a non-tuple sequence for multidimensional indexing is deprecated and will be changed in pytorch 2.9; use x[tuple(seq)] instead of x[seq]. In pytorch 2.9 this will be interpreted as tensor index, x[torch.tensor(seq)], which will result either in an error or a different result (Triggered internally at C:\actions-runner\_work\pytorch\pytorch\pytorch\torch\csrc\autograd\python_variable_indexing.cpp:351.)
Val Epoch 0: L1=0.43900 | PSNR=12.7691 | SSIM=0.4969
Epoch 1/499:   0%|          | 0/460 [00:00<?, ?it/s]New best model saved!
Epoch 1/499: 100%|██████████| 460/460 [39:11<00:00,  5.11s/it, L1=0.2389, Per.=0.0013, KL=0.0068]
Epoch 2/499: 100%|██████████| 460/460 [38:50<00:00,  5.07s/it, L1=0.0894, Per.=0.0044, KL=0.0044]
Epoch 3/499: 100%|██████████| 460/460 [39:17<00:00,  5.13s/it, L1=0.0834, Per.=0.0003, KL=0.0083]
Epoch 4/499: 100%|██████████| 460/460 [39:19<00:00,  5.13s/it, L1=0.0847, Per.=0.0001, KL=0.0129]
Epoch 5/499: 100%|██████████| 460/460 [39:18<00:00,  5.13s/it, L1=0.0199, Per.=0.0053, KL=0.0022]
Val Epoch 5: L1=0.03306 | PSNR=29.0763 | SSIM=0.8994
Epoch 6/499:   0%|          | 0/460 [00:00<?, ?it/s]New best model saved!
Epoch 6/499: 100%|██████████| 460/460 [39:22<00:00,  5.14s/it, L1=0.0502, Per.=0.0014, KL=0.0056]
Epoch 7/499: 100%|██████████| 460/460 [39:23<00:00,  5.14s/it, L1=0.0600, Per.=0.0001, KL=0.0112]
Epoch 8/499: 100%|██████████| 460/460 [39:19<00:00,  5.13s/it, L1=0.0442, Per.=0.0011, KL=0.0055]
Epoch 9/499: 100%|██████████| 460/460 [39:24<00:00,  5.14s/it, L1=0.0446, Per.=0.0012, KL=0.0061]
Epoch 10/499: 100%|██████████| 460/460 [50:45<00:00,  6.62s/it, L1=0.0626, Per.=0.0001, KL=0.0123, Adv.=0.0099]
Val Epoch 10: L1=0.03078 | PSNR=31.1935 | SSIM=0.9390
Epoch 11/499:   0%|          | 0/460 [00:00<?, ?it/s]New best model saved!
Epoch 11/499: 100%|██████████| 460/460 [51:51<00:00,  6.76s/it, L1=0.0377, Per.=0.0019, KL=0.0058, Adv.=0.0100]
Epoch 12/499: 100%|██████████| 460/460 [52:12<00:00,  6.81s/it, L1=0.0146, Per.=0.0165, KL=0.0018, Adv.=0.0106]
Epoch 13/499: 100%|██████████| 460/460 [52:00<00:00,  6.78s/it, L1=0.0301, Per.=0.0006, KL=0.0049, Adv.=0.0093]
Epoch 14/499: 100%|██████████| 460/460 [52:16<00:00,  6.82s/it, L1=0.0208, Per.=0.0000, KL=0.0040, Adv.=0.0097]
Epoch 15/499: 100%|██████████| 460/460 [42:52<00:00,  5.59s/it, L1=0.0379, Per.=0.0001, KL=0.0078, Adv.=0.0106]
Val Epoch 15: L1=0.01535 | PSNR=34.7417 | SSIM=0.9599
New best model saved!
Epoch 16/499: 100%|██████████| 460/460 [38:05<00:00,  4.97s/it, L1=0.0169, Per.=0.0008, KL=0.0028, Adv.=0.0098]
Epoch 17/499: 100%|██████████| 460/460 [38:07<00:00,  4.97s/it, L1=0.0527, Per.=0.0001, KL=0.0090, Adv.=0.0095]
Epoch 18/499: 100%|██████████| 460/460 [38:07<00:00,  4.97s/it, L1=0.0170, Per.=0.0000, KL=0.0024, Adv.=0.0109]
Epoch 19/499: 100%|██████████| 460/460 [38:07<00:00,  4.97s/it, L1=0.0220, Per.=0.0003, KL=0.0039, Adv.=0.0107]
Epoch 20/499: 100%|██████████| 460/460 [38:08<00:00,  4.97s/it, L1=0.0428, Per.=0.0002, KL=0.0083, Adv.=0.0106]
Val Epoch 20: L1=0.01453 | PSNR=35.7386 | SSIM=0.9649
Epoch 21/499:   0%|          | 0/460 [00:00<?, ?it/s]New best model saved!
Epoch 21/499: 100%|██████████| 460/460 [38:05<00:00,  4.97s/it, L1=0.0341, Per.=0.0002, KL=0.0061, Adv.=0.0118]
Epoch 22/499: 100%|██████████| 460/460 [38:06<00:00,  4.97s/it, L1=0.0473, Per.=0.0001, KL=0.0082, Adv.=0.0095]
Epoch 23/499: 100%|██████████| 460/460 [38:05<00:00,  4.97s/it, L1=0.0552, Per.=0.0000, KL=0.0095, Adv.=0.0090]
Epoch 24/499: 100%|██████████| 460/460 [38:05<00:00,  4.97s/it, L1=0.0307, Per.=0.0015, KL=0.0060, Adv.=0.0107]
Epoch 25/499: 100%|██████████| 460/460 [38:05<00:00,  4.97s/it, L1=0.0192, Per.=0.0030, KL=0.0033, Adv.=0.0105]
Val Epoch 25: L1=0.01382 | PSNR=35.8421 | SSIM=0.9604
Epoch 26/499: 100%|██████████| 460/460 [38:06<00:00,  4.97s/it, L1=0.0448, Per.=0.0001, KL=0.0080, Adv.=0.0085]
Epoch 27/499: 100%|██████████| 460/460 [38:06<00:00,  4.97s/it, L1=0.0416, Per.=0.0004, KL=0.0054, Adv.=0.0106]
Epoch 28/499: 100%|██████████| 460/460 [38:07<00:00,  4.97s/it, L1=0.0386, Per.=0.0002, KL=0.0086, Adv.=0.0097]
Epoch 29/499: 100%|██████████| 460/460 [38:07<00:00,  4.97s/it, L1=0.0166, Per.=0.0009, KL=0.0034, Adv.=0.0110]
Epoch 30/499: 100%|██████████| 460/460 [38:08<00:00,  4.97s/it, L1=0.0391, Per.=0.0001, KL=0.0091, Adv.=0.0125]
Val Epoch 30: L1=0.01028 | PSNR=37.4310 | SSIM=0.9664
New best model saved!
Epoch 31/499: 100%|██████████| 460/460 [38:48<00:00,  5.06s/it, L1=0.0266, Per.=0.0016, KL=0.0058, Adv.=0.0112]
Epoch 32/499: 100%|██████████| 460/460 [38:11<00:00,  4.98s/it, L1=0.0170, Per.=0.0006, KL=0.0026, Adv.=0.0093]
Epoch 33/499: 100%|██████████| 460/460 [38:12<00:00,  4.98s/it, L1=0.0309, Per.=0.0001, KL=0.0077, Adv.=0.0090]
Epoch 34/499: 100%|██████████| 460/460 [38:12<00:00,  4.98s/it, L1=0.0122, Per.=0.0000, KL=0.0025, Adv.=0.0119]
Epoch 35/499: 100%|██████████| 460/460 [40:35<00:00,  5.29s/it, L1=0.0164, Per.=0.0011, KL=0.0035, Adv.=0.0093]
Val Epoch 35: L1=0.01056 | PSNR=37.4992 | SSIM=0.9626
```

> 原图（金标准）

<img width="240" alt="image" src="https://github.com/user-attachments/assets/b8065fae-788b-4bed-a55e-d854487796a3" />

> 重建图（原图编码压缩到潜空间，再解码重建回原图空间）

<img width="240" alt="image" src="https://github.com/user-attachments/assets/58331790-8091-4020-9c6f-fda006a23a9b" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/332d0a10-221c-45ec-99f3-ddfb7985d877" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/bcd099d6-efb5-44ca-9f80-48e610450fd1" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/69da4986-fdab-43b3-8846-1bba96dfb8b0" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/4caff32d-f09a-4e7c-8c8f-08ca732c4d13" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/eed711c7-c1aa-4782-b607-3b1720c6b84c" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/411a0cbe-b507-43ee-aaa7-87c40d525de4" />
<img width="240" alt="image" src="https://github.com/user-attachments/assets/2b0dabb4-644d-4a8c-9bce-e89a02aac7f6" />

> 验证指标（Epoch 35）L1=0.01098 | PSNR=37.6569 | SSIM=0.9718 | Scale Factor=2.1348

## 第二阶段：训练条件潜在扩散模型（cLDM）
