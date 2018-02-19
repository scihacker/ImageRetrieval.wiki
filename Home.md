### 关于此项目

利用深度网络提取图像特征，建立深度图像特征数据库，构建检索系统。

### 计划目标

- 数据集
    * 图像数量：1342911张
    * 类别标签：560个（[标签说明与各类图像数量](https://github.com/scihacker/ImageRetrieval/blob/master/data/synset.txt)）
    * 文件结构：560个类别文件夹，每个文件夹下只包含图像，文件名为1～N的JPEG图像
- 图像特征要求
    * 来自全连接层（需测试不同全连接层特征的检索效果）
    * 向量的每个元素均为二值0/1（维数需阶梯测试），即Binary Feature
- 神经网络
    * VGG16/ResNet测试
    * Pretrained/Finetuned测试
    * MXNet
- 评估标准
    * mAP，匹配度由类别标签指定，同类为1，异类为0

### 文档

    实验流程是一个完整的步骤说明页面，而实验列表只按时间顺序列举了页面。

- [实验流程](https://github.com/scihacker/ImageRetrieval/wiki/实验流程)
- 实验列表
    * [数据处理](https://github.com/scihacker/ImageRetrieval/wiki/数据处理)
    * Pretrained网络实验
    * [Finetune实验](https://github.com/scihacker/ImageRetrieval/wiki/Finetune实验)
