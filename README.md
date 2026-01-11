# 图像分类ResNet实战：Cifar100双层分类任务

### 图像分类：
1. PaddlePaddle原生提供的Cifar100数据集
2. 一级分类：Coarse Label 20类，0-19
3. 二级分类：Fine Label 100类，0-99

### 模型训练：
选择resNet-50神经网络，使用ImageNet预训练权重版本进行数据集训练，返回（Coarse Label, Fine Label）。
