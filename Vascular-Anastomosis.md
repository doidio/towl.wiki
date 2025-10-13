# 肾移植手术血管吻合模拟

## 目标

从不同人血管造影（CTA）影像中分别提取髂内动脉和肾动脉，模拟肾移植手术中供体肾动脉始端连接到受体髂内动脉末端，模拟血管吻合后的血流对血管内壁的剪切作用，分析不同吻合方式对于血管狭窄的影响。

## 分割血管

使用 [nnInteractive](https://huggingface.co/nnInteractive/nnInteractive) 的 [ITK-SNAP](https://www.itksnap.org/pmwiki/pmwiki.php) 扩展，
分割髂内动脉、肾动脉，以及相邻血管分支，保存DICOM原始图像和分割图像为NIFTI文件。

<img width="463" alt="image" src="https://github.com/user-attachments/assets/83a2ae29-aab6-423e-bcf1-1a187a79e064" />

<img width="463" alt="image" src="https://github.com/user-attachments/assets/b4b8cebf-c876-48f8-b844-cdf821becf66" />

> 髂内动脉（左）肾动脉（右）

## 提取血管中心线

使用 [3D Slicer](https://www.slicer.org/) 平台的 [VMTK](https://github.com/[vmtk/SlicerExtension-VMTK](https://github.com/vmtk/SlicerExtension-VMTK)) 模块自动提取血管中心线。

加载原始图像和分割图像，分别作为`Volume`和`Segmentation`。

切换到`Vascular Modeling Toolkit/Extract Centerline`模块，选择`Inputs/Surface`为导入的分割图像，选择`Endpoints/Create new Point List`，点击`Auto-detect`，等待自动识别血管端点。

<img width="960" alt="image" src="https://github.com/user-attachments/assets/59b2541b-06a5-4fe5-905b-8a1a45172c0e" />

选择`Outputs/Tree/Centerline model/Create new Model`，选择`Outputs/Tree/Centerline curve/Create new Curve`，选择`Outputs/Tree/Centerline properties/Create new Table`，点击`Apply`，等待自动识别血管中心线。

<img width="960" alt="image" src="https://github.com/user-attachments/assets/de4b7904-8d9d-46fb-a8fa-fa31ef2759b1" />

切换到`Data`模块，选中根分支`Centerline curve (0)`，右键选择`Export to file`，选择导出目录`Directory`，选择导出格式`Export format`为`(.json)`，点击`Export`导出。

<img width="580" height="384" alt="image" src="https://github.com/user-attachments/assets/bb78db4f-2b78-4652-a65f-d3abf1745b3d" />

<img width="450" height="217" alt="image" src="https://github.com/user-attachments/assets/9253e8ba-0c32-4a78-ae6d-5c609ffe7093" />


## 模拟血管吻合

## 模拟血流