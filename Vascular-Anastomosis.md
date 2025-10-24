# 肾移植手术血管吻合模拟

## 背景和目标

血管狭窄源于血管内壁低剪切力区内膜增生形成斑块，狭窄反过来再重塑局部剪切力使其升高，高剪切力促使斑块破裂造成危害。

肾移植手术，两段管径不同的血管吻合后易发生狭窄。为了探索吻合的方式技巧对于狭窄发生的影响，从不同人血管造影（CTA）影像中分别提取髂内动脉和肾动脉，模拟肾移植手术中供体肾动脉始端连接到受体髂内动脉末端，模拟血管吻合后的血流对血管内壁的剪切作用。

## 分割血管

使用 [nnInteractive](https://huggingface.co/nnInteractive/nnInteractive) 的 [ITK-SNAP](https://www.itksnap.org/pmwiki/pmwiki.php) 扩展，
分割髂内动脉、肾动脉，以及相邻血管分支，保存DICOM原始图像和分割图像为NIFTI文件。

<img width="463" alt="image" src="https://github.com/user-attachments/assets/83a2ae29-aab6-423e-bcf1-1a187a79e064" />

> 髂内动脉

<img width="463" alt="image" src="https://github.com/user-attachments/assets/b4b8cebf-c876-48f8-b844-cdf821becf66" />

> 肾动脉

## 提取血管中心线

使用 [3D Slicer](https://www.slicer.org/) 平台的 [VMTK](https://github.com/[vmtk/SlicerExtension-VMTK](https://github.com/vmtk/SlicerExtension-VMTK)) 模块自动提取血管中心线。

加载原始图像和分割图像，分别作为`Volume`和`Segmentation`。

切换到`Vascular Modeling Toolkit/Extract Centerline`模块，选择`Inputs/Surface`为导入的分割图像，选择`Endpoints/Create new Point List`，点击`Auto-detect`，等待自动识别血管端点。

<img width="960" alt="image" src="https://github.com/user-attachments/assets/59b2541b-06a5-4fe5-905b-8a1a45172c0e" />

选择`Outputs/Tree/Centerline model/Create new Model`，选择`Outputs/Tree/Centerline curve/Create new Curve`，选择`Outputs/Tree/Centerline properties/Create new Table`，点击`Apply`，等待自动识别血管中心线。

<img width="960" alt="image" src="https://github.com/user-attachments/assets/de4b7904-8d9d-46fb-a8fa-fa31ef2759b1" />

切换到`Data`模块，选中根分支`Centerline curve (0)`，右键选择`Export to file`，选择导出目录`Directory`，选择导出格式`Export format`为`(.json)`，点击`Export`导出。

<img width="290" alt="image" src="https://github.com/user-attachments/assets/bb78db4f-2b78-4652-a65f-d3abf1745b3d" />

<img width="225" alt="image" src="https://github.com/user-attachments/assets/9253e8ba-0c32-4a78-ae6d-5c609ffe7093" />

## 模拟血管吻合

开始模拟之前，准备配置文件`config.toml`格式如下，其中：

```toml
["髂内动脉"]
"原始图像" = "../.fs/M.nii.gz"                   # 受体和供体原始DICOM转换的NIFTI文件
"分割图像" = "../.fs/M_iliac_artery.nii.gz"      # `ITK-SNAP`导出的血管分割NIFTI文件
"中心线" = "../.fs/M_iliac_artery"               # `SlicerVMTK`模块导出的血管中心线树目录的根路径
"吻合分支" = "Centerline curve (6).json"         # 中心线树目录中的某一子分支
"吻合段落" = [0.1, 0.9]                          # 吻合分支的截取比例
"吻合半径" = 3.9237080753188325                  # （自动生成）吻合处的血管内径

["肾动脉"]
"原始图像" = "../.fs/F.nii.gz"                   # 同上
"分割图像" = "../.fs/F_kidney_artery.nii.gz"     # 同上
"中心线" = "../.fs/F_kidney_artery"              # 同上
"吻合分支" = "Centerline curve (5).json"         # 同上
"吻合段落" = [0.4, 1.0]                          # 同上
"吻合半径" = 2.3387887999368844                  # 同上
"圆周长差" = 9.958341504145572                   # （自动生成）吻合两段血管的圆周长差
"侧切长度" = 10.053985449966012                  # （自动生成）较细血管侧面切开的长度
```

通常受体的髂内动脉较粗，供体的肾动脉较细，血管吻合存在管径差异。吻合时，侧面切开较细的血管，展开修剪呈水滴状，使得 **较细血管周长 + 切开长度 ≈ 较粗血管周长**

#### 定制算法

```bash
python vascular/anastomosis.py config.toml
```

1. 读取血管中心线的坐标和半径，提取吻合分支和段落，作为模拟段
2. 变换肾动脉，使其模拟段的始端与髂内动脉重合，且切线方向一致，符合血流连续性要求
3. 根据模拟段的半径差异计算侧切长度，修正过渡段半径使其均匀变化
4. 重采样模拟段的距离场，提取等值面重建吻合后的血管模型

<img width="735" alt="image" src="https://github.com/user-attachments/assets/b7ab7c49-66ef-4015-b05a-ba66d783150f" />

> 髂内动脉（左深灰）模拟段（左深红），肾动脉（左浅灰）模拟段（左浅红），吻合后的血管模型（右黄）

## 模拟血流

使用 [newton-physics](https://github.com/newton-physics/newton) 模拟血流经过血管模拟段。

物理建模：

1. 静态距离场（SDF）隐函数表示血管内壁
   - 相比面网格（Mesh）表示，距离场更适应大碰撞穿透
   - 摩擦系数 = 0.0
2. 粒子（Particle）表示血流
   - 初始随机分布于血管始端
   - 数量 = 血管容积 / 单位采样体积
   - 碰撞半径 = 0.0
   - 摩擦系数 = 0.0

求解器：

1. 基于位置的刚体动力学（XPBD）求解器，处理血流粒子与血管内壁的碰撞、反弹、摩擦等
2. 平滑粒子流体动力学（SPH）求解器，处理血流粒子间密度压力、粘性力、流速阻尼等

其它条件：

1. 忽略重力对于动脉血流的影响
2. 施加沿中心线切向的血压力以推动血流，血压力大小与血管截面积成反比
3. 施加指向中心线的弱引力以避免血流黏附于血管内壁
4. 在血流粒子达到模拟段末时跳出

https://github.com/user-attachments/assets/1ad8671a-1a40-4841-8e69-ee8430e027fc

https://github.com/user-attachments/assets/d9605103-6328-4590-9d61-0f50f8c9bbf3

## 统计分析

