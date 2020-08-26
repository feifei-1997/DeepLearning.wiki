# NN
## 1.激活函数
### 1.1什么是激活函数
> 神经网络需要引入非线性元素，通过加入激活函数完成非线性运算。
### 1.2几个常用的激活函数
- 1.1.1 Relu函数
![image](https://github.com/feifei-1997/NN/blob/master/relu.png)
ReLU（rectified linear unit）即修正线性单元。特点是没有饱和区，不存在梯度消失问题。实际收敛速度较快，因为Relu没有函数斜率接近0时，减慢学习速度的效应。

- 1.1.2 Sigmoid函数
![image](https://github.com/feifei-1997/NN/blob/master/Sigmoid.png)
Sigmoid函数，函数值输出是0到1之间，通常用在二元分类的输出层中。当输入X接近无穷时，函数斜率接近0，这样会使学习速度减慢，不利于学习过程的进行。

- 1.1.3 tanh函数
![image](https://github.com/feifei-1997/NN/blob/master/tanh.png)
tanh函数，将一个实数输入映射到[-1,1]范围内，激活函数平均值更接近0，可以使下一层学习更加方便。

- 1.1.4 sgn函数（阶跃函数）
![image](https://github.com/feifei-1997/NN/blob/master/sgn.png)
阶跃函数，将输入值映射为输出值“0”或“1”。
## 2.参数初始化
## 3.反向传播过程
## 4.正则化
## 5.dropout

