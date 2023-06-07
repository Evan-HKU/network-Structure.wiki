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

**参数**

input_size ：输入的维度

hidden_size：h的维度

num_layers：堆叠LSTM的层数，默认值为1

bias：偏置 ，默认值：True

batch_first： 如果是True，则input为(batch, seq, input_size)。默认值为：False（seq_len, batch, input_size）

bidirectional ：是否双向传播，默认值为False

输入
**Inputs: input, (h_0, c_0)**

Input输入维度是(seq_len, batch, input_size)，即（句子中字的数量，批量大小，每个字向量的长度）

h_0 的维度(num_layers * num_directions, batch, hidden_size)，即（层数∗ *∗LSTM方向数量(单向或者双向)，批量大小，隐藏向量维度）

c_0 的维度 (num_layers * num_directions, batch, hidden_size)，即（层数∗ *∗LSTM方向数量，隐藏向量维度）

If (h_0, c_0) is not provided, both h_0 and c_0 default to zero，h_0和c_0的默认参数都是全0.


输出
**Outputs: output, (h_n, c_n)**

output 输出维度 (seq_len, batch, num_directions * hidden_size)，即（句子中字的数量，批量大小，LSTM方向数量∗ *∗隐藏向量维度）

h_n 维度 (num_layers * num_directions, batch, hidden_size)

c_n 维度 (num_layers * num_directions, batch, hidden_size)

