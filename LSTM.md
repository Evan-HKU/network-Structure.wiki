### ### ### LSTM netwrok Structure
<img width="1226" alt="截屏2023-06-07 14 21 27" src="https://github.com/Evan-HKU/network-Structure/assets/129251142/f5ccf003-9f71-44d4-80ad-064efa06ae43">
每张图片形状都是[28*28]
所以，对于整个数据集来说：我们第一步要做的就是将其reshape成[batchsize,high,width]的这种形式；然后第二步就是将其按行分割成28个部分，变成[timestep,batchsize,dim]。以batchsize = 4为例，可以画出如下示意图：（题主请注意，此时的batchsize=4就是指一共有4张图片，而timestep=28则指的是我们将一张图片分割成28个时刻）

![0079](https://github.com/Evan-HKU/network-Structure/assets/129251142/f6394254-7626-49d9-849b-3a5d814086f6)

![0080](https://github.com/Evan-HKU/network-Structure/assets/129251142/635919ce-2cb0-4cbc-9580-1f0a1d7b406d)

温馨提示：4种颜色分别表示4张图片

对于得到的这种形式的数据，我们在喂给展开后的LSTM时是长下面这个样的：

![0081](https://github.com/Evan-HKU/network-Structure/assets/129251142/f245effd-d132-47e0-a437-78f7f3d4b3da)

此时注意，在此强调：上图中batchsize=4表示此时一次喂入网络的有4张图片，timestep=28则指的是我们将每一张图片都分割成28个时刻，分别喂给每一个LSTM单元

PyTorch中使用LSTM处理变长序列

使用LSTM算法处理的序列经常是变长的，这里介绍一下PyTorch框架下使用LSTM模型处理变长序列的方法。需要使用到PyTorch中torch.nn.utils包中的pack_padded_sequence()和pad_packed_sequence()两个函数。pack：压缩；pad：填充。

def pack_padded_sequence(input, lengths, batch_first=False, enforce_sorted=True):

def pad_packed_sequence(sequence, batch_first=False, padding_value=0.0, total_length=None)