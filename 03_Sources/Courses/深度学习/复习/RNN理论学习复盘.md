---
title: RNN 理论学习复盘
topics:
  - '[[02_Maps/MOC-深度学习]]'
tags:
  - 深度学习
  - RNN
  - 期末复习
---

# RNN 理论学习复盘

> [!abstract] 本轮结论
> 已完成 RNN、共享参数求导、BPTT、梯度消失与爆炸、GRU、LSTM 的第一轮理论学习。**最需要回忆的是向量共享参数求导和反向传播的链式法则**，而不是重新学习所有定义。本笔记为复习入口，不替代已有知识卡片；尚未检验间隔复习后的独立掌握程度。

## 1. 知识结构与掌握情况

```mermaid
flowchart TD
    A[时间展开与参数共享] --> B[前向传播与序列损失]
    B --> C[前向参数敏感度]
    B --> D[BPTT 反向传播]
    C --> E[共享参数梯度]
    D --> E
    D --> F[梯度消失与爆炸]
    F --> G[GRU 门控]
    F --> H[LSTM 记忆通路]
    G --> I[参数量与状态计算]
    H --> I
    classDef focus fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef passed fill:#dcfce7,stroke:#16a34a,color:#14532d
    class C,D focus
    class A,B,E,F,G,H,I passed
```

| 知识点 | 本轮表现 | 复习优先级 |
|---|---|---|
| 基本结构、前向传播、维度 | 独立计算正确 | 常规回忆 |
| 移位标签与损失 | 纠正预测值与真实标签混淆 | 常规回忆 |
| 标量共享参数求导 | 能独立计算 | 常规回忆 |
| 向量共享参数求导 | 曾漏历史项、错取索引和激活导数；提示后完成局部计算 | 🔴 高 |
| BPTT | 标量和向量题均正确；曾不理解转置及误差项来源 | 🟠 高 |
| 梯度消失与爆炸 | 恒定标量乘子判断正确 | 常规回忆 |
| GRU、LSTM | 门控极限判断与 GRU 混合计算正确；完整门控前向未独立检验 | 🟠 中 |
| 参数量 | 曾重复乘输出层参数；新题已修正 | 🟠 中 |

## 2. 基础模型与维度

$$
\boxed{q_t=Wh_{t-1}+Ux_t+b,\quad h_t=\sigma(q_t),\quad y_t=Vh_t+c}
$$

$t$ 为时间步，$T$ 为总步数；$d,m,p$ 分别为输入、隐藏、输出维度。所有向量均按列向量处理。

| 符号 | 含义 | 形状 |
|---|---|---|
| $x_t$ | 输入 | $d\times1$ |
| $q_t,h_t$ | 激活前变量、隐藏状态 | $m\times1$ |
| $W,U,b$ | 循环权重、输入权重、隐藏偏置 | $m\times m,\ m\times d,\ m\times1$ |
| $V,c$ | 输出权重、输出偏置 | $p\times m,\ p\times1$ |
| $y_t,z_t$ | 预测输出、真实标签 | $p\times1$ |

**时间展开增加计算深度，不增加共享参数数量。** 固定初态 $h_0$ 不计为训练参数。

下一步预测：原序列 $(1,3,5,7)$，输入 $X=(1,3,5)$，标签 $Z=(3,5,7)$。若预测 $Y=(2,5,9)$，半平方误差和为 $L=\frac12(1+0+4)=\frac52$。

> [!note] 损失约定
> 本笔记后续推导统一使用单序列的 $L=\frac12\sum_{t=1}^T\|y_t-z_t\|^2$。若题目要求均方误差、按样本平均或按有效时间步平均，必须保留对应的系数。

关联：[[01_Knowledge/RNN时间展开与参数共享]]、[[01_Knowledge/序列预测移位标签与损失归一化]]。

## 3. 🔴 共享参数的前向求导

目标：计算某个共享标量参数 $\theta$（如 $W_{ij}$）对各时间步隐藏状态、输出和损失的导数。

设 $s_t^{(\theta)}=\partial h_t/\partial\theta$，它是 $m$ 维列向量；$D_t=\operatorname{diag}(\sigma'(q_t))$ 是逐元素激活的 $m\times m$ Jacobian 矩阵。固定初态下 $s_0^{(\theta)}=0$。

$$
\boxed{s_t^{(\theta)}=D_t\left(\underbrace{d_t}_{\text{直接项}}+\underbrace{Ws_{t-1}^{(\theta)}}_{\text{历史项}}\right)}
$$

其中 $d_t$ 是暂时固定 $h_{t-1}$ 后，$q_t$ 对参数的直接导数。$e_i$ 表示第 $i$ 个分量为 1、其余分量为 0 的 $m$ 维标准基向量。

| 参数 $\theta$ | 直接项 $d_t$ |
|---|---|
| $W_{ij}$ | $e_i h_{t-1,j}$ |
| $U_{ij}$ | $e_i x_{t,j}$ |
| $b_i$ | $e_i$ |

对隐藏层参数，继续求输出及损失导数：

$$
\frac{\partial y_t}{\partial\theta}=Vs_t^{(\theta)},\qquad
\frac{\partial L}{\partial\theta}=\sum_t(y_t-z_t)^TVs_t^{(\theta)}.
$$

> [!important] 本轮真实错因
> 1. $\sigma'$ 的输入应为激活前的 $q_t$，不是 $h_t$。
> 2. $W_{ij}$ 取旧状态第 $j$ 个分量，将结果放到第 $i$ 个位置。
> 3. 第二步及以后不能遗漏 $Ws_{t-1}^{(\theta)}$。
> 4. ReLU 必须先计算 $q_t$，再得到 $h_t,D_t$；负分量的局部导数为 0。

### 典型错题复现：ReLU 向量求导

$$
W=\begin{pmatrix}1&1\\-1&2\end{pmatrix},\quad U=\begin{pmatrix}1\\-1\end{pmatrix},\quad h_0=\begin{pmatrix}1\\1\end{pmatrix},\quad (x_1,x_2)=(2,1).
$$

无偏置。前向结果为 $q_1=(4,-1)^T,h_1=(4,0)^T$，$q_2=(5,-5)^T,h_2=(5,0)^T$，所以 $D_1=D_2=\operatorname{diag}(1,0)$。

对 $\theta=W_{11}$：

$$
s_1=D_1\binom10=\binom10,\qquad
s_2=D_2\left[\binom40+\binom{1}{-1}\right]=\boxed{\binom50}.
$$

本轮曾误答第二步为 $(1,0)^T$。记住第二步直接项取 $h_{1,1}=4$，再叠加历史项。

关联：[[01_Knowledge/RNN共享参数的多路径求导]]。

## 4. 🔴 BPTT：从全连接反向传播迁移到 RNN

### 4.1 转置为什么出现？

对于映射 $y=f(x)$，采用 Jacobian 的行对应输出、列对应输入的约定，即 $J_{ij}=\partial y_i/\partial x_j$。标量损失的梯度取列向量：

$$\boxed{\nabla_x L=J_f(x)^T\nabla_y L}$$

例如 $y=Vh+c$，$V$ 为 $p\times m$ 矩阵，$\nabla_yL$ 为 $p\times1$，所以 $V^T\nabla_yL$ 为 $m\times1$，恰好是隐藏状态梯度。

若先使用行向量导数，链式法则为 $\frac{\partial L}{\partial h}=\frac{\partial L}{\partial y}V$；转为列梯度时利用 $(AB)^T=B^TA^T$。**不是为了凑维度随意转置，而是链式法则与排列约定决定的。**

### 4.2 误差项递推

定义 $\delta_t=\nabla_{q_t}L$（激活前变量的损失梯度，$m\times1$），$D_t=\operatorname{diag}(\sigma'(q_t))$。

```mermaid
flowchart LR
    Q[q_t] --> H[h_t]
    H --> Y[y_t] --> L[当前损失 L_t]
    H --> N[q_t+1] --> F[未来损失]
    classDef current fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef future fill:#fef3c7,stroke:#d97706,color:#78350f
    class Y,L current
    class N,F future
```

当前损失经 $V^T$ 回传，未来损失经 $W^T$ 回传。两条路径相加，再经过本步激活的导数：

$$
\boxed{\delta_t=D_t\left[\underbrace{V^T(y_t-z_t)}_{\text{当前输出损失}}+\underbrace{W^T\delta_{t+1}}_{\text{未来时间步}}\right]}
$$

末步之后没有未来损失，故 $\delta_{T+1}=0$，$\delta_T=D_TV^T(y_T-z_T)$。

| 网络（约定平方误差） | 末层/末步 | 中间层/步 |
|---|---|---|
| 全连接，只有末层损失 | $D_T(h_T-z)$ | $D_t W_{t+1}^T\delta_{t+1}$ |
| RNN，每步有线性输出与损失 | $D_TV^T(y_T-z_T)$ | $D_t[V^T(y_t-z_t)+W^T\delta_{t+1}]$ |

全连接末层输出为 $h_T$；若 RNN 只有末步损失，则中间步也没有当前输出损失项。

### 4.3 参数梯度：时间共享意味着累加

$$
\boxed{\nabla_W L=\sum_t\delta_t h_{t-1}^T,\quad\nabla_U L=\sum_t\delta_t x_t^T,\quad\nabla_b L=\sum_t\delta_t}
$$

$$\nabla_V L=\sum_t(y_t-z_t)h_t^T,\qquad\nabla_c L=\sum_t(y_t-z_t).$$

外积所得矩阵与对应参数形状相同。计算顺序：前向缓存 → 从末步倒推 $\delta_t$ → 累加各步参数梯度。

### 4.4 本轮已独立答对的向量题

$W=\begin{pmatrix}1&2\\0&1\end{pmatrix}, U=(1,1)^T,V=(1,-1),h_0=(0,0)^T$，ReLU，无偏置，$X=(1,2),Z=(1,1)$。

前向：$h_1=(1,1)^T,h_2=(5,3)^T$，$Y=(0,2)$，两步 $D_t=I$。

$$
\delta_2=\binom{1}{-1},\qquad
\delta_1=\binom{-1}{1}+\begin{pmatrix}1&0\\2&1\end{pmatrix}\binom{1}{-1}=\binom02.
$$

$$
\nabla_W L=\begin{pmatrix}1&1\\-1&-1\end{pmatrix},\qquad \nabla_U L=\binom20.
$$

> [!tip] 两种求导方法不要混淆
> 前向敏感度从 $s_0^{(\theta)}=0$ 开始，计算某个参数对状态的影响；BPTT 从末步误差开始，计算状态对总损失的影响，再汇总所有参数梯度。相同模型和损失下，两者求出的同一参数损失梯度一致。

关联：[[01_Knowledge/前馈网络反向传播]]、[[01_Knowledge/标量损失梯度与完整Jacobian的区别]]。BPTT 的完整递推为本轮扩展推导，并非已确认的独立考试要求。

## 5. 梯度消失与梯度爆炸

只有末步损失时，$\delta_t=D_tW^T\delta_{t+1}$，长时间反传会产生局部 Jacobian 的连乘。

标量恒定乘子 $k=W\sigma'(q_t)$ 下，传播 $n$ 次后梯度幅度为原来的 $|k|^n$：

- $|k|<1$：梯度消失，长距离依赖难学习。
- $|k|>1$：梯度爆炸，更新不稳定；可用梯度裁剪缓解。
- $|k|=1$：该理想标量模型的梯度幅度不变。

本轮答对：$W=2,\sigma'=0.1$，10 次传播为 $0.2^{10}=1.024\times10^{-7}$，梯度消失。

向量情形需分析矩阵连乘及其作用方向，不能只看 $W$ 的单个元素。GRU/LSTM 的门控可缓解梯度消失，但不保证彻底解决。

关联：[[01_Knowledge/梯度消失与梯度爆炸]]。

## 6. GRU 与 LSTM

### GRU：两个门，一个状态

$$
\begin{aligned}
r_t&=\operatorname{sigmoid}(W_rh_{t-1}+U_rx_t+b_r)\\
z_t&=\operatorname{sigmoid}(W_zh_{t-1}+U_zx_t+b_z)\\
\widetilde h_t&=\tanh(W_h(r_t\odot h_{t-1})+U_hx_t+b_h)\\
h_t&=\boxed{z_t\odot h_{t-1}+(1-z_t)\odot\widetilde h_t}
\end{aligned}
$$

$\odot$ 为逐元素乘法，$r_t$ 为复位门，$z_t$ 为更新门（本节与真实标签 $z_t$ 同名，此处专指门），$\widetilde h_t$ 为候选状态。采用知识库的更新门约定：$z_t\to1$ 保留旧状态；$r_t\to0$ 使候选状态不再直接利用旧状态，但最终状态仍可保留历史。

### LSTM：三个门，两个状态

遗忘门 $f_t$、输入门 $i_t$、输出门 $o_t$ 均由 $\operatorname{sigmoid}(W_ah_{t-1}+U_ax_t+b_a)$ 得到，其中 $a=f,i,o$，各自参数独立。候选记忆 $g_t=\tanh(W_gh_{t-1}+U_gx_t+b_g)$。

$$
\boxed{s_t=\underbrace{f_t\odot s_{t-1}}_{\text{保留}}+\underbrace{i_t\odot g_t}_{\text{写入}}},\qquad
\boxed{h_t=o_t\odot\tanh(s_t)}
$$

这里 $s_t$ 是细胞状态（亦记作 $c_t$），与第 3 节的参数敏感度不是同一对象。

| 门 | 控制内容 | 接近 0 的作用 |
|---|---|---|
| $f_t$ | 旧记忆保留 | 直接旧记忆通路关闭 |
| $i_t$ | 新记忆写入 | 不写入新候选记忆 |
| $o_t$ | 隐藏状态输出 | 隐藏状态趋近 0，不等于记忆清空 |

本轮答对：$f_t\to1,i_t\to0,o_t\to0$ 时，$s_t\to s_{t-1},h_t\to0$。

直接记忆通路局部 Jacobian 为 $\operatorname{diag}(f_t)$；遗忘门接近 1 有助于保持梯度。**这只是直接通路，不是包括门控间接依赖的完整 Jacobian。**

关联：[[01_Knowledge/GRU与LSTM门控状态]]。

## 7. 🟠 参数量：只对循环部分乘组数

$$\boxed{P=k\underbrace{(m^2+md+m)}_{\text{一组循环仿射变换}}+\underbrace{pm+p}_{\text{单独输出层}}}$$

| 网络 | $k$ | 循环部分 |
|---|---:|---|
| RNN | 1 | 普通状态更新 |
| GRU | 3 | 复位门、更新门、候选状态 |
| LSTM | 4 | 遗忘门、输入门、输出门、候选记忆 |

> [!warning] 易错点
> 输出层 $V,c$ 只计算一次，时间步数 $T$ 不乘入参数量。本式采用单层、单向、单偏置、固定初态模型。PyTorch 默认每组有两套偏置，若题目问实际 `nn.RNN/GRU/LSTM` 参数量，则应按实现改为 $k(m^2+md+2m)+pm+p$（仍假设单层单向、额外线性输出层有偏置）。

本轮纠错后的新题：$d=3,m=5,p=4,T=20$，三类网络分别为 $69,159,204$，均答对。

## 8. 间隔复习自检（先闭卷，再查上文）

- [ ] 能从 $q_t,h_t,y_t$ 写出所有参数维度和下一步预测标签。
- [ ] 能不看公式，写出共享参数前向敏感度的直接项、历史项及激活导数，并独立完成一道两步 ReLU 向量题。
- [ ] 能解释 $V^T,W^T$ 的来源，从普通全连接反向传播推出 BPTT，再求共享矩阵梯度。
- [ ] 能写出 GRU/LSTM 门控公式，判断极限行为并完成一次完整状态更新。
- [ ] 能区分单偏置数学模型与双偏置实现，正确计算三种网络参数量。

优先解决第 2、3 项；已熟练内容不重复刷题。下一轮用新题检查保留程度，不把本轮提示后做对视为永久掌握。

## 知识库关系与归档说明

入口：[[02_Maps/MOC-深度学习]]。课堂来源：[[03_Sources/Courses/深度学习/课堂笔记/2026-11-02-第18节-深度学习理论与RNN原理授课]]、[[03_Sources/Courses/深度学习/课堂笔记/2026-11-09-第20节-循环神经网络编程与考试安排宣讲]]。

本文件保留关键公式以支持考前独立复习，新增内容重点是个人错因、BPTT 推导联系及实际答题证据。已有知识卡片不再逐篇复制；不修改知识库原有文件，不将补充推导冒称为已核实考试范围。本轮不包含新的编程训练。
