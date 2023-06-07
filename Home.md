Welcome to the network-Structure wiki!

RNN network Structure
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

LSTM netwrok Structure
<img width="1226" alt="截屏2023-06-07 14 21 27" src="https://github.com/Evan-HKU/network-Structure/assets/129251142/f5ccf003-9f71-44d4-80ad-064efa06ae43">
