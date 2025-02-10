> AIG-PSI (AI generated patient specific instrument)

## AI自动识别解剖标志

基于HRNet关键点检测神经网络，自动识别CT图像中的髋关节中心、股骨颈截骨面、股骨近端髓腔等解剖标志

#### 关键技术：两阶段2D识别定位3D坐标

1. 第一阶段，生成CT正位透视图，AI识别X和Z坐标
2. 第二阶段，生成第一阶段每一Z坐标所在的CT轴位断层图，AI识别X和Y坐标，从而得到3D坐标

> 图1 正位透视

![image](https://github.com/user-attachments/assets/77bfa4a9-38b4-4e67-9db1-1181822922ab)

> 图2a 轴位断层（股骨颈口上缘）

![image](https://github.com/user-attachments/assets/5263c66d-d764-4e7c-9a2a-83000cc6d7dc)

> 图2b 轴位断层（股骨颈口下缘）

![image](https://github.com/user-attachments/assets/4a8ee3c9-ae9e-4d8c-b95d-be7aff55ae2a)

> 图2c 轴位断层（股骨小粗隆髓腔中心）

![image](https://github.com/user-attachments/assets/8be1a8a3-75d8-43ab-958e-f359cd556315)

> 图2d 轴位断层（股骨柄末端髓腔中心）

![image](https://github.com/user-attachments/assets/a3badb71-710a-412f-aaf2-38aba34c26dd)

## AI自动生成股骨柄

根据股骨颈、股骨髓腔解剖标志，结合CT图像体素识别皮质骨边界，通过样条和放样曲面造型算法生成匹配髓腔的股骨柄外形

#### 关键技术：应力经线构造光滑匹配假体表面

1. 从股骨小粗隆髓腔中心，到股骨柄末端髓腔中心，构造中心基线
2. 根据中心基线和髓腔皮质骨边界，生成两条关键经线
    1. 靠近股骨颈口下缘生成前内（AM）经线
    2. 靠近股骨颈口上缘生成后外（PL）经线
3. 根据中心基线和髓腔皮质骨边界，靠近AM-PL的正交方向，生成两条辅助经线
4. 补充必要的样条控制点以优化经线形态，并生成放样曲面，形成股骨柄中段实体

> 图3 股骨柄透视模拟

![image](https://github.com/user-attachments/assets/2e20f7ad-c54b-49bb-a7e9-6be6d26c96de)
![image](https://github.com/user-attachments/assets/3bbefd87-0639-4f67-9fa5-55bb24dd386d)

> 图4a 股骨柄断层模拟

![image](https://github.com/user-attachments/assets/93e17913-297b-47fa-b1ec-a9171d5cf358)
![image](https://github.com/user-attachments/assets/8a380b4d-48c0-4587-bab9-8b57cb82fc63)
![image](https://github.com/user-attachments/assets/ef7a9fe1-9286-453f-95c3-ec91afe6a14f)
![image](https://github.com/user-attachments/assets/10461599-149f-4e5f-bdfa-c7ab10167ddf)
![image](https://github.com/user-attachments/assets/a4c83854-8587-4a29-adad-e669b278c87c)
![image](https://github.com/user-attachments/assets/5cde67e5-06a5-4f7f-a366-fefd0e55e2fb)
![image](https://github.com/user-attachments/assets/a38ebbea-248b-4733-8833-314cea25b80c)
![image](https://github.com/user-attachments/assets/b5d281c5-f999-4f4c-b3ba-5c395519db46)

> 图5 经线放样曲面CAD造型

![image](https://github.com/user-attachments/assets/d98fc816-4f44-4ca5-bb34-381bf9e160d7)
![image](https://github.com/user-attachments/assets/fab31e84-a3d1-465a-b9c0-8636fa9cd2f0)
![image](https://github.com/user-attachments/assets/e3122ca1-6a2d-481e-8612-3959fd3668e4)
![image](https://github.com/user-attachments/assets/14c12036-2fa3-40a5-bd62-b252ec6d36cb)

