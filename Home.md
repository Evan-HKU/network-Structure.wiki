Welcome to the network-Structure wiki!

**********************************************************RNN network Structure**********************************************************
<img width="1226" alt="截屏2023-06-07 14 22 31" src="https://github.com/Evan-HKU/network-Structure/assets/129251142/8cfa84d8-5c32-4154-b5a1-f0ee52413852">
RNN的函数调用方法

在机器学习任务中，RNN可以通过深度学习库方便快捷地调用。以PyTorch为例，使用RNN可以进行序列标注、预测等操作。
在使用PyTorch的RNN函数调用时，需要创建一个nn.RNN对象以及定义输入数据和初始状态，其中输入数据是一个三维张量，第一维代表每个时间步的数据，第二维代表整个序列的样本数，第三维代表每个时间步的特征数。初始状态也是一个张量，表示模型接收输入数据时的初始状态，通常我们会将其初始化为全零张量。下面是一个使用PyTorch调用RNN模型的示例代码：
        import torch.nn as nn
        import torch
# 创建输入数据，共5个样本，每个样本都有句子5个单词的长度，每个单词以3个特征向量表示
        x = torch.randn(5, 5, 3)
# 创建rnn模型，共有2层，每层有一个隐藏层
        rnn = nn.RNN(input_size=3, hidden_size=1, num_layers=2)
# 初始化隐藏状态
        hidden_0 = torch.zeros(2, 5, 1)
# 使用rnn模型进行前向传播
        output, hidden_n = rnn(x, hidden_0)
# output是所有时间步骤的输出，hidden_n是最后一个时间步的隐藏状态
        print("Output shape:", output.shape)
        print("Hidden state shape:", hidden_n.shape)

**********************************************************LSTM netwrok Structure**********************************************************
<img width="1226" alt="截屏2023-06-07 14 21 27" src="https://github.com/Evan-HKU/network-Structure/assets/129251142/f5ccf003-9f71-44d4-80ad-064efa06ae43">
每张图片形状都是[28*28]
所以，对于整个数据集来说：我们第一步要做的就是将其reshape成[batchsize,high,width]的这种形式；然后第二步就是将其按行分割成28个部分，变成[timestep,batchsize,dim]。以batchsize = 4为例，可以画出如下示意图：（题主请注意，此时的batchsize=4就是指一共有4张图片，而timestep=28则指的是我们将一张图片分割成28个时刻）

![0079](https://github.com/Evan-HKU/network-Structure/assets/129251142/f6394254-7626-49d9-849b-3a5d814086f6)

![0080](https://github.com/Evan-HKU/network-Structure/assets/129251142/635919ce-2cb0-4cbc-9580-1f0a1d7b406d)

温馨提示：4种颜色分别表示4张图片

对于得到的这种形式的数据，我们在喂给展开后的LSTM时是长下面这个样的：

![0081](https://github.com/Evan-HKU/network-Structure/assets/129251142/f245effd-d132-47e0-a437-78f7f3d4b3da)

此时注意，在此强调：上图中batchsize=4表示此时一次喂入网络的有4张图片，timestep=28则指的是我们将每一张图片都分割成28个时刻，分别喂给每一个LSTM单元
