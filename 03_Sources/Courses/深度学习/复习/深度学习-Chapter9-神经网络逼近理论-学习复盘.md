---
title: 神经网络逼近理论｜第一轮学习复盘
course: 深度学习
chapter: 9
status: 首轮学习完成，待独立证明验收
tags:
  - 深度学习
  - 神经网络逼近理论
  - 期末复习
---

# Chapter 9 神经网络逼近理论｜学习复盘

> [!abstract] 本章核心
> 研究浅层神经网络能够逼近哪些函数、怎样构造逼近网络，以及如何控制误差。
> **考试重点：定理条件与结论、构造方法、误差估计、Homework05 Exercise 1、2、3、7。**

## 1. 知识结构与复习优先级

```mermaid
flowchart TD
    A[函数逼近：范数与稠密性] --> B[Stone–Weierstrass 定理 9.1]
    A --> C[一维构造逼近]
    C --> D[Heaviside：分片常数 9.2]
    D --> E[Sigmoid：光滑化 9.3]
    C --> F[ReLU：分片线性 9.4]
    F --> G[Softplus：光滑化 9.5]
    E --> H[多维逼近 9.6–9.8]
    H --> I[Barron 误差界 9.9]
    B --> J[Exercise 1]
    D --> K[Exercise 2]
    F --> L[Exercise 3]
    G --> M[Exercise 7：借助 Sigmoid 逼近导数]
    E --> M
    classDef focus fill:#fff0d6,stroke:#c77b16,color:#553300
    classDef core fill:#e6efff,stroke:#4477bb,color:#173966
    class J,K,L,M focus
    class A,B,C,D,E,F,G,H,I core
```

| 内容                   | 本次表现         | 下一轮重点        |
| -------------------- | ------------ | ------------ |
| 定理9.1、Exercise 1     | 独立证明基本通过     | 乘法封闭性、分离点    |
| Heaviside、Exercise 2 | 补救后理解        | 权重量化及误差求和    |
| Sigmoid              | 理解近处、远处误差    | 独立组织证明       |
| ReLU、Exercise 3      | 误差推导通过，构造曾卡住 | 斜率差与插值的联系    |
| Softplus、Exercise 7  | 在引导下完成       | 初始值与积分构造     |
| 多维逼近                 | 范数计算最终通过     | 区分维数、函数空间与定理 |
| Barron 误差界           | 基本计算通过       | 严格不等式、常数依赖   |

> [!warning] 掌握度说明
> 看懂完整证明不代表能够独立写出。下一轮优先无提示重做 Exercise 2、3、7，再检查定理判别。本次不涉及第10章及 Homework05 Exercise 4–6。

## 2. 基础：范数、稠密性与 Stone–Weierstrass

浅层网络（一个隐藏层、标量输出）：

$$\phi(x)=a_0+\sum_{m=1}^M a_m\sigma(w_m^\top x+b_m).$$

$x,w_m\in\mathbb R^d$；$M$ 为隐藏层宽度；$a_m,b_m,a_0$ 为标量。$d=1$ 时 $w_m^\top x=w_mx$。

在紧集 $K$ 上，连续函数空间记作 $C(K)$，一致范数为 $\|f\|_\infty=\max_{x\in K}|f(x)|$。对不连续的逼近函数使用上确界 sup。

**稠密**：对任意 $g\in C(K)$ 与 $\varepsilon>0$，存在 $\phi\in\mathcal A$，使 $\|\phi-g\|_\infty<\varepsilon$；等价于 $\inf_{\phi\in\mathcal A}\|\phi-g\|_\infty=0$。

- **inf（下确界）**：所有可能误差的最大下界，不要求某个网络实际达到它。
- **sup（上确界）**：所有误差的最小上界，不要求最大值能够取到。

### 定理9.1

> [!important] Stone–Weierstrass
> 若 $K$ 是紧集，$\mathcal A\subset C(K)$ 是子代数且含非零常数函数，则 $\mathcal A$ 在 $C(K)$ 中稠密，当且仅当它能分离 $K$ 中的点。

证明某函数族满足定理，检查：加法、数乘、乘法封闭；含非零常数；对任意不同的 $x,y$，存在 $h\in\mathcal A$ 使 $h(x)\ne h(y)$。

**Exercise 1**：$\mathcal A=\{\sum_{i=1}^n\alpha_i e^{m_ix}:m_i\in\mathbb Z_{\ge0}\}$。

- 乘法：$e^{m_ix}e^{k_jx}=e^{(m_i+k_j)x}$，两个有限和相乘仍是有限和。
- 常数：$e^{0x}=1$；分离点：$e^x$ 严格递增。
- 加法、数乘封闭，故由定理9.1得稠密。

> [!caution] 反例与错因
> 有限傅里叶级数（整数频率）在 $[0,2\pi]$ 上无法分离两个端点，故不稠密；不等于允许任意频率的 sin/cos 网络。两个分别含 $n$、$k$ 项的和相乘，展开有 $nk$ 项（合并前），不是 $n+k$ 项。

## 3. Heaviside：用跳跃值构造分片常数（9.2）

$$H(t)=\begin{cases}0&t<0,\\1&t\ge0.\end{cases}$$

定理9.2：任意 $g\in C([a,b])$ 和 $\varepsilon>0$，存在 $\psi=a_0+\sum_{m=1}^M a_m H(x-b_m)$，使 $|\psi-g|<\varepsilon$（全区间），且 $|a_m|<\varepsilon/4$。

### 构造与证明

等距划分 $a=x_0<\cdots<x_{M+1}=b$，令 $h=(b-a)/(M+1)$。由一致连续性选足够小的 $h$，保证距离不超过 $h$ 时函数值之差小于 $\varepsilon/4$。

$$a_0=g(x_1),\quad a_m=g(x_{m+1})-g(x_m),\quad b_m=x_m.$$

若 $x\in[x_k,x_{k+1})$，前 $k$ 个阶跃开启，故

$$\psi(x)=g(x_1)+\sum_{m=1}^k[g(x_{m+1})-g(x_m)]=g(x_{k+1}).$$

末端 $\psi(b)=g(b)$。由一致连续性，误差及每个跳跃值均小于 $\varepsilon/4$。

> [!tip] 参数含义
> $a_0$ 是初始高度；$a_m$ 是高度的变化量，不是每一段的高度；$b_m$ 是跳跃位置（这里使用 $H(x-b_m)$）。

### Exercise 2：统一绝对权重

要求网络输出权重均为 $\alpha\gamma_n$，其中 $\gamma_n\in\{1,-1\}$。

1. 先用定理9.2构造 $M$ 个阶跃的 $\psi$，使 $\|\psi-g\|_\infty<\varepsilon/2$。
2. 选 $\alpha=\varepsilon/M>0$，令 $k_m$ 为最接近 $a_m/\alpha$ 的整数，则 $|a_m-\alpha k_m|\le\alpha/2$。
3. 将第 $m$ 个阶跃复制 $|k_m|$ 次，符号取 $\operatorname{sgn}(k_m)$；若 $k_m=0$ 则不添加。若所有项均为零，可添加一对相消神经元满足正宽度要求。作业形式 $H(x+b_n)$ 中偏置应为 $-b_m$。
4. 量化网络记为 $\phi$，利用 $|H|\le1$：

$$\|\phi-\psi\|_\infty\le\sum_{m=1}^M|\alpha k_m-a_m|\le\frac{M\alpha}{2}=\frac\varepsilon2.$$

三角不等式得 $\|\phi-g\|_\infty<\varepsilon$。

> [!danger] 本次错误
> 不能只估计单个量化误差，必须乘以原阶跃数 $M$。四舍五入误差是 $\le\alpha/2$，不一定严格小于。

## 4. Sigmoid：小跳跃 + 远处误差衰减（9.3）

定理9.3 的 S 型激活条件：递增、$\sigma(+\infty)-\sigma(-\infty)=1$、可导且导数有界。对任意连续目标函数与正误差容限，存在共同输入权重 $w$ 的网络 $a_0+\sum a_m\sigma(wx+b_m)$，实现一致逼近。

**本次采用的简化证明路线**（讲义 §2.1.4 使用卷积；以下直接估计单元误差）：

先由9.2构造 $\psi$，满足 $\|g-\psi\|_\infty<\varepsilon/2$、$\max_m|a_m|<\varepsilon/4$。以 $\alpha>0$ 为缩放参数，将每个阶跃替换为 $\sigma((x-b_m)/\alpha)$；若 $\lambda=\sigma(-\infty)\ne0$，需减去 $\lambda$，即输出偏置改为 $a_0-\lambda\sum a_m$。

对于 Logistic $s(t)=1/(1+e^{-t})$：

$$|s((x-b_m)/\alpha)-H(x-b_m)|=\frac{1}{1+e^{|x-b_m|/\alpha}}.$$

设 $\delta>0$ 不超过相邻跳跃位置最小间距的一半（只有一个跳跃时任选正数）。每个 $x$ 至多有一个满足 $|x-b_m|<\delta$ 的近处跳跃。

- 近处：误差贡献不超过 $\max_m|a_m|<\varepsilon/4$。
- 远处：总贡献不超过 $\displaystyle\frac{\sum|a_m|}{1+e^{\delta/\alpha}}$，随 $\alpha\downarrow0$ 趋于0。

一般 S 型函数同理：归一化后单元误差不超过1，远处误差由两个无穷远极限统一控制。先固定阶跃网络，再选足够小的 $\alpha$，使远处误差小于 $\varepsilon/4$。于是 $\|\phi-\psi\|_\infty<\varepsilon/2$，再用三角不等式得到结论。

> [!danger] 不能把点态逼近当成一致逼近
> Logistic 在跳点的值恒为 $1/2$，不能一致逼近单个 Heaviside。之所以能够逼近连续目标，是因为先构造了**每个跳跃幅度都足够小**的阶跃网络。
> 讲义卷积中的积分变量是平移量，不是在目标区间上取平均误差；最终仍要控制每个 $x$ 的误差。

## 5. ReLU：斜率变化量与插值（9.4）

$R(t)=\max(0,t)$。定理9.4：输入权重全部固定为1的浅层 ReLU 网络可一致逼近任意区间连续函数。

### 构造公式（Exercise 3 同用）

划分 $x_0<\cdots<x_N$，定义各段斜率

$$s_k=\frac{g(x_k)-g(x_{k-1})}{x_k-x_{k-1}},\quad k=1,\ldots,N.$$

取

$$\boxed{\phi(x)=g(x_0)+s_1R(x-x_0)+\sum_{k=2}^N(s_k-s_{k-1})R(x-x_{k-1})}.$$

一共 $N$ 个神经元。第 $k$ 段内部的导数为 $s_1+\sum_{j=2}^k(s_j-s_{j-1})=s_k$；网络连续且初值等于 $g(x_0)$，故所有节点均插值。

令 $x\in[x_{k-1},x_k]$，$t=(x-x_{k-1})/(x_k-x_{k-1})\in[0,1]$，点斜式给出

$$\begin{aligned}\phi(x)&=g(x_{k-1})+s_k(x-x_{k-1})\\&=(1-t)g(x_{k-1})+tg(x_k).\end{aligned}$$

### Exercise 3：Lipschitz 误差界

条件：$g$ 在 $[0,1]$ 上满足 $|g(x)-g(y)|\le c_L|x-y|$。令 $x_k=k/N$，使用上述恰好 $N$ 个神经元的构造。对 $x\in[x_{k-1},x_k]$：

$$\begin{aligned}|\phi(x)-g(x)|&\le(1-t)|g(x_{k-1})-g(x)|+t|g(x_k)-g(x)|\\&\le (1-t)c_L/N+tc_L/N=c_L/N.\end{aligned}$$

取全区间上确界即得所求。普通连续函数则用一致连续性替代 Lipschitz 界，证明定理9.4。

> [!example] 本次例题：$g(x)=x^2$，四等分 $[0,1]$
> 分段斜率 $1/4,3/4,5/4,7/4$；网络权重为 $1/4,1/2,1/2,1/2$，输出偏置为0。
> **权重是斜率差，不是斜率本身，也不是二阶导数。**

## 6. Softplus：两条证明路线（9.5、Exercise 7）

$$\operatorname{sp}(t)=\ln(1+e^t),\qquad \operatorname{sp}'(t)=s(t).$$

定理9.5：共享输入权重 $w$ 的浅层 Softplus 网络可一致逼近任意区间连续函数。

### 路线 A：用 Softplus 逼近 ReLU（定理9.5）

本次直接计算误差（讲义 §2.1.6 使用卷积及 Dini 定理）：

$$0\le\alpha\operatorname{sp}(u/\alpha)-R(u)=\alpha\ln(1+e^{-|u|/\alpha})\le\alpha\ln2.$$

先取 ReLU 网络 $\psi=c_0+\sum c_m R(x-x_m)$，使 $\|g-\psi\|_\infty<\varepsilon/2$。用

$$\phi_\alpha=c_0+\sum_{m=1}^M c_m\alpha\operatorname{sp}((x-x_m)/\alpha)$$

替换各单元。参数为 $a_m=\alpha c_m,\ w=1/\alpha,\ b_m=-x_m/\alpha$。整个网络误差满足

$$\|\phi_\alpha-\psi\|_\infty\le\alpha\ln2\sum_m|c_m|.$$

若 $\sum|c_m|>0$，取 $0<\alpha<\varepsilon/(2\ln2\sum|c_m|)$；若为0，任意正 $\alpha$ 均可。再用三角不等式。

### 路线 B：逼近导数，再积分（Exercise 7）

条件：$g\in C^1([0,1])$，要求 $|f(x)-g(x)|\le\varepsilon x$。$C^1$ 表示函数一阶连续可导。

关键观察：$x=0$ 时右边为0，所以必须 $f(0)=g(0)$。

由于 $g'$ 连续，由9.3取共享非零权重 $w$ 的 Logistic 网络

$$q(x)=A_0+\sum_{n=1}^N A_n s(wx+B_n),\qquad |q(x)-g'(x)|<\varepsilon.$$

若得到 $w=0$ 的常数网络，可直接用线性项表示其积分（或改用非零权重、输出权重全零的网络）。构造

$$\begin{aligned}f(x)&=g(0)+\int_0^x q(t)\,dt\\&=\sum_{n=1}^N\frac{A_n}{w}\operatorname{sp}(wx+B_n)+A_0x+c_0,\\c_0&=g(0)-\sum_{n=1}^N\frac{A_n}{w}\operatorname{sp}(B_n).\end{aligned}$$

这样 $f'(x)=q(x)$ 且 $f(0)=g(0)$。由微积分基本定理，

$$|f(x)-g(x)|=\left|\int_0^x(q(t)-g'(t))dt\right|\le\int_0^x|q(t)-g'(t)|dt\le\varepsilon x.$$

> [!danger] 本次错误
> - $c_0$ 不能直接取0：必须抵消各 Softplus 单元在0处的值，再加上 $g(0)$。
> - 不要先对 $|f-g|$ 求导；绝对值在零点可能不可导。先积分差值，再取绝对值放缩。
> - 路线 A 控制全区间一致误差；路线 B 控制随 $x$ 变化、在0处为零的误差。不能直接混用。

## 7. 多维通用逼近：先判断目标空间（9.6–9.8）

$I_d=[0,1]^d$ 为 $d$ 维单位立方体。课件这三条定理使用无输出偏置网络 $\phi(x)=\sum_{m=1}^M a_m\sigma(w_m^\top x+b_m)$。

| 定理 | 激活函数 | 目标空间 | 误差 |
|---|---|---|---|
| 9.6 | 连续 S 型 | $C(I_d)$ | $\|\phi-g\|_\infty<\varepsilon$ |
| 9.7 | Heaviside 或 Logistic | $L^2(I_d)$ | $\|\phi-g\|_2<\varepsilon$ |
| 9.8 | Logistic | $L^1(I_d)$ | $\|\phi-g\|_1<\varepsilon$ |

$$\|r\|_1=\int_{I_d}|r(x)|dx,\qquad \|r\|_2=\left(\int_{I_d}|r(x)|^2dx\right)^{1/2}.$$

$L^1$ 表示绝对可积，$L^2$ 表示平方可积。在单位立方体上（按几乎处处相等的自然识别）$C\subsetneq L^2\subsetneq L^1$，且 $\|r\|_1\le\|r\|_2\le\|r\|_\infty$（最后一项对一般函数用本质上确界）。

| $I_2=[0,1]^2$ 上的例子 | 判断 | Logistic 可用定理 |
|---|---|---|
| $r=x_1+x_2$ | 连续；$\|r\|_1=1,\ \|r\|_2=\sqrt{7/6},\ \|r\|_\infty=2$ | 9.6、9.7、9.8 |
| $g=\mathbf1_{x_1+x_2\ge1}$ | 不连续，$L^2$、$L^1$ 均满足 | 9.7、9.8 |
| $g=x_1^{-1/2}$ | $\|g\|_1=2$；平方积分发散 | 9.8 |
| $g=x_1^{-1/4}$ | $\|g\|_1=4/3$；$\|g\|_2=\sqrt2$ | 9.7、9.8 |

后两个例子在 $x_1=0$ 处定义为0，不改变积分。

> [!danger] 本次错误
> $d$ 是输入向量维数，$L^p$ 中的 $p$ 是积分幂次，两者没有绑定关系。平方积分前先展开，$\int_{I_2}2x_1x_2\,dx=1/2$；判断奇异函数时使用反常积分，不要凭函数外观猜测空间。

## 8. Barron 误差界与维数灾难（9.9）

课件定义：$f_e$ 是 $f$ 在 $\mathbb R^d$ 上的延拓，即在 $\Omega$ 上与 $f$ 相等；$\mathcal E_{f,\Omega}$ 为可作傅里叶变换的延拓集合。

$$\widehat f_e(\omega)=\int_{\mathbb R^d}e^{-i\omega^\top x}f_e(x)dx,\qquad \|f\|_B=\inf_{f_e\in\mathcal E_{f,\Omega}}\int_{\mathbb R^d}\|\omega\|_2|\widehat f_e(\omega)|d\omega.$$

$\omega$ 为频率向量，$i$ 为虚数单位，$\|\omega\|_2$ 为向量欧氏长度。这里使用 Chapter9 第34页的定义，而非英文讲义中更一般的区域相关频率范数。

> [!important] 定理9.9
> 有界区域 $\Omega\subset\mathbb R^d$、S 型激活函数、$\|f\|_B<\infty$。对任意正整数 $M$，存在宽度为 $M$ 的浅层网络，使
> $$\|\phi-f\|_{2,\Omega}\le\frac{C_\Omega\|f\|_B}{\sqrt M}.$$
> $C_\Omega$ 是区域相关常数；参数总数 $N=M(d+2)+1$。

若要求误差严格小于 $\varepsilon$，一个充分条件是 $M>(C_\Omega\|f\|_B/\varepsilon)^2$。本次例题中 $C_\Omega=2,\|f\|_B=3,\varepsilon=0.01$，最小充分整数宽度为360001，而非360000。

传统逼近误差阶 $O(N^{-\alpha/d})$（$\alpha>0$ 由目标函数决定），固定精度下典型参数规模为 $\varepsilon^{-d/\alpha}$；Barron 界为 $O(M^{-1/2})$，收敛指数与维数无关。在 $C_\Omega\|f\|_B$ 固定时，所需宽度不变，参数数量只随 $d$ 线性增加。

**边界**：并非所有函数具有有限 Barron 范数；常数也可能随维数增加。因此只能说对满足相应条件的目标函数缓解维数灾难，不能无条件消除。$O(M^{-1/2})$ 是最佳逼近误差的上界，不保证训练过程一定达到该界。

## 9. 下次复习：无提示自检

- [ ] Exercise 1：完整验证 Stone–Weierstrass 的条件。
- [ ] Exercise 2：不看笔记，写出取整、复制和误差预算。
- [ ] Exercise 3：从节点直接构造网络，证明其为线性插值并给出 Lipschitz 界。
- [ ] Exercise 7：从导数网络出发，正确积分并确定常数项。
- [ ] 回忆定理9.2–9.9的激活、目标空间和范数，区分各定理的适用边界。
- [ ] 计算误差容限所需宽度，注意严格不等式及总参数数目。

## 参考资料与范围

- Chapter9.pdf，页3–16（基础及9.1）、17–24（一维逼近）、25–30（多维逼近）、31–38（误差界）。
- [自编讲义 Markdown](https://github.com/JunQianNuo/Nuo-s-knowledge-base/blob/main/03_Sources/Courses/深度学习/PPT/deep_learning_handout%20(1)/deep_learning_handout%20(1).md)，§2.1–2.3。
- [Homework05](https://github.com/JunQianNuo/Nuo-s-knowledge-base/blob/main/03_Sources/Courses/深度学习/作业/Homework05/Homework05.md)，Exercise 1、2、3、7。
- 定理编号及条件以课件为准；部分证明采用本次学习中的直接误差估计路线，与讲义卷积路线区别已标注。多维定理及 Barron 定理只整理条件、结论和应用，不展开课件之外的抽象证明。
