> 之前我在[这篇博文](https://www.cnblogs.com/litecdows/p/16500123.html)中介绍了解决MTSP问题的相关思路，并附上了GitHub上的相关源码。在这篇文章中，我将详细介绍如何使用SA智能优化算法进行编程

## SA算法的核心思路：
SA（Simulated Annealing）——模拟退火算法。

SA快速入门视频推荐：https://www.bilibili.com/video/BV1j64y1Y7FB

SA算法的核心是要理解 ```T``` 在优化过程的作用。
- T越大，越包容，可以接受看似不那么优的结果，从而跳出局部最优情况；
- T越小，越局限，只能接受比自己更优的结果，从而更快达到最优解。

在SA算法进行的过程中 ```T``` 会逐渐变小(例如以这种形式```T = 0.95 * T```)。可以理解为：SA算法进行的过程是：从“跳出局部最优解”优先；到“求解最优解”优先。

## 是否接收不那么优的解？
```python
#（伪代码）
p_accept = math.exp(-(new - current) / T) //接受概率
p = random.random()  //生成随机值
if p < p_accept:
    solution = new
```
以上代码实现了，对较差解的一个选择评估。其依赖的函数如下，对应上方代码的第一句：

![image](https://user-images.githubusercontent.com/70866844/183421784-f2c6d929-8e51-4842-a2e2-8face0c03324.png)

## 使用SA求解MTSP问题的代码实现

