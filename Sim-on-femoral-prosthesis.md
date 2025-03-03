## 股骨柄置入物理模拟

建立股骨柄假体和股骨髓腔的三维实体模型，确定股骨颈截骨后的碰撞接触边界，对股骨柄持续施加沿髓腔置入方向的作用力，模拟计算股骨柄逐渐稳定的过程，分析碰撞接触点

#### 关键技术：股骨柄实体建模

1. 根据AI生成的股骨柄CAD模型，均匀四面体网格化

> 图1 股骨柄实体

![image](https://github.com/user-attachments/assets/edd35a82-030c-4de0-b623-b6ed892d1492)

#### 关键技术：股骨髓腔实体建模

1. 根据AI识别的股骨颈口解剖标志，模拟术中股骨颈截骨
2. 基于皮质骨CT值计算CT图像与截骨面距离场（SDF）的布尔交集
3. 基于[神经体积场](https://arxiv.org/abs/2305.17134)提取等值面，生成水密封闭、法向一致的高质量流形网格

> 图2 股骨髓腔实体

![image](https://github.com/user-attachments/assets/d159f2d6-4197-4b8a-b20b-01fce561f371)
![image](https://github.com/user-attachments/assets/e5b99e55-3024-4403-b260-fd12cc45b58a)
![image](https://github.com/user-attachments/assets/432f1c78-1d3f-45ba-8e80-1cdfda133444)
![image](https://github.com/user-attachments/assets/47a82b79-949f-4034-ac3d-2cc06b62e536)

#### 关键技术：实时仿真和渲染

1. 定制专用的物理模拟求解器，刚体动力学计算采用[`XPBD`积分器](https://doi.org/10.1111/cgf.14105)
2. 设置股骨柄假体和股骨髓腔的刚体属性，包括
    1. 运动学属性：密度、质量、质心、惯性转矩等
    2. 动力学属性：接触弹性刚度、接触阻尼刚度、接触摩擦刚度、接触粘附距离、摩擦系数、恢复系数等
3. 设置初始工况，股骨柄末端位于股骨小粗隆附近髓腔中心，沿髓腔置入方向受力
4. 开始模拟，模拟过程中每帧渲染
    1. 正位透视CT股骨近端区域，按骨窗渲染灰度图像
    2. 光线投射物理渲染（PBR）股骨柄
    3. 标示碰撞接触点

> 图3 股骨柄置入物理模拟（蓝色表示股骨柄，红色碰撞接触点，暗红色表示股骨柄后方被遮挡的碰撞接触点）

https://github.com/user-attachments/assets/40aa753e-0690-4689-aa65-68873c357d55

![0](https://github.com/user-attachments/assets/465a2700-b8d4-4185-90ff-f35abdb97a90)
![1](https://github.com/user-attachments/assets/3a9829a1-2c5a-4845-93db-c235dd33c735)
![2](https://github.com/user-attachments/assets/f8800527-d4f1-4e6b-9648-f8d5ba43cb9e)
![3](https://github.com/user-attachments/assets/d4b15002-3a35-44d9-98f6-4c84c7403025)
![4](https://github.com/user-attachments/assets/0d624a07-d5da-4b69-a784-ed51d0b980eb)
![5](https://github.com/user-attachments/assets/480da720-0b05-43ac-91f7-848b3ddb8363)
![6](https://github.com/user-attachments/assets/1d5d5861-24ff-40b2-824f-cf2f7a156c82)
![7](https://github.com/user-attachments/assets/c639e622-e818-4fc4-8ddd-0d2f79882a11)
![8](https://github.com/user-attachments/assets/6adb7e00-3c9f-4eb7-97ea-506aea72d61b)
![9](https://github.com/user-attachments/assets/1451f21d-6787-496b-aad2-6dc43d3b32e3)
![10](https://github.com/user-attachments/assets/41764ae2-7b65-4e41-9f4a-14bb5cc008c6)
![11](https://github.com/user-attachments/assets/7650dcc7-94c6-47b3-8bfa-bb073ea87893)
![12](https://github.com/user-attachments/assets/eec0ba99-c9aa-4958-bda3-3e8a012009e8)
![13](https://github.com/user-attachments/assets/0a012975-e819-468a-be12-e1922bcb3aa0)
![14](https://github.com/user-attachments/assets/0e9c25ab-1dee-475c-b50a-51224fc043c0)
![15](https://github.com/user-attachments/assets/8b9e3b77-1351-44ae-a3d6-defa44507907)
![16](https://github.com/user-attachments/assets/9e9e9afc-cf9c-4a5a-8bf5-aa91b706ea6d)
![17](https://github.com/user-attachments/assets/19d1cf09-83d2-43b2-80bc-c8b9042b7058)

