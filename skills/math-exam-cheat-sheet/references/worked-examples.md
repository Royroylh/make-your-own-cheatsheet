# 分步例题示范

这些片段示范同一条取舍原则：保留学生读懂下一步所需的信息。

## 同一句话可以怎样呈现

- **符号接上含义。** 题目说两个整数 “have the same remainder modulo $n$”，纸面可写成 $a\equiv b\pmod n \Rightarrow n\mid(a-b)$，旁注「余数相同，相减后整除」。同一个事实在整除证明里可直接成为下一行。
- **用一道小算式分清单位。** 100 个字符用 224 bits 编码，纸面写作「224 bits ÷ 100 characters = 2.24 bits/character」。如果题目只求平均值，这一行已经能解释答案。若问每个字符怎样编码，则给一棵标好边的树，在其中一条路径上示范读码。
- **给图加上能读出结论的标签。** 当题目让人从多个分支选择时，在节点上标谁做决定，用边标选择，终点旁直接写其含义；需要回推时再标出回推方向。若另一题只问一个已知分数代表什么，在分数旁写一句判定即可。

## 计算机系统中的状态追踪

自拟例：缓存初始为空，容量为三页，访问顺序为 A、B、C、A、D、B。题目问 FIFO 与 LRU 第一次会选掉不同的哪一页，以及这会怎样影响最后一次访问。先标出队列方向，左端为下一次淘汰的页。

| 已处理的访问 | FIFO（按装入先后） | LRU（按上次使用先后） |
|---|---|---|
| A、B、C | A B C | A B C |
| 再访问 A | A B C，命中 | B C A，A 刚被使用 |
| 访问 D | B C D，淘汰 A | C A D，淘汰 B |
| 再访问 B | B C D，命中 | A D B，缺页并淘汰 C |

这道题最值得保留「再访问 A」一行。两边都命中，却只有 LRU 更新了顺序，后面不同的结果由此产生。相同的写法也可用于程序变量、协议状态和其他替换策略。

## 统计推导 · Gamma 转卡方，再构造 F 区间

备稿来源为 AMA3640 Assignment 3 第 4 题。

**什么时候用？** 题干同时给出 **two independent samples**、Gamma 的已知形状，以及两个率参数之比的置信区间。目标是构造一个含参数比且分布已知的量。两个独立卡方变量各除以自由度后相除服从 $F$ 分布，因此先把每组样本和写成卡方。

**例题。** 两组分别由 $n$ 个和 $m$ 个独立同分布观测组成，两组相互独立。每个观测的 Gamma 形状均为 $2$，两组的率分别为 $\theta_X,\theta_Y$。求 $\theta_X\bar X/(\theta_Y\bar Y)$ 的分布和 $\theta_X/\theta_Y$ 的置信区间。

**① 先写手上有什么。** 同组独立 Gamma 变量具有相同的率，求和时形状相加，率保持不变。

$$
S_X=\sum_{i=1}^{n}X_i=n\bar X
\sim\operatorname{Gamma}(2n,\mathrm{rate}=\theta_X).
$$

**② 把目标分布写出来。** 自由度为 $\nu$ 的卡方可以写成 $\operatorname{Gamma}(\nu/2,\mathrm{rate}=1/2)$。现在有形状 $2n$、率 $\theta_X$。要认出卡方，先把率调到 $\tfrac12$，再对照形状读出自由度。

**③ 用乘常数的变换选乘数。** 若 $S\sim\operatorname{Gamma}(k,\mathrm{rate}=\lambda)$ 且 $Y=cS$，其中 $c>0$，反解得 $s=y/c$。代入密度，

$$
f_Y(y)=\frac{1}{c}f_S\!\left(\frac{y}{c}\right)
=\frac{(\lambda/c)^k}{\Gamma(k)}\,y^{k-1}e^{-(\lambda/c)y},
\qquad y>0.
$$

$y$ 的幂次仍是 $k-1$，所以形状仍是 $k$；从指数项读出新率 $\lambda/c$。本题要使 $\theta_X/c=\tfrac12$，因此取 $c=2\theta_X$。若题中给的是尺度 $b$，先用 $\lambda=1/b$ 换成率，乘数相应为 $2/b$。

**④ 用形状读自由度。** 解 $\nu/2=2n$，得到 $\nu=4n$。于是

$$
U=2\theta_X S_X\sim\chi^2_{4n},\qquad
V=2\theta_Y(m\bar Y)\sim\chi^2_{4m}.
$$

**⑤ 构造比值，反解区间。** 两组独立，故 $U,V$ 独立。将各自的自由度放在对应分母上，

$$
W=\frac{U/(4n)}{V/(4m)}
=\frac{\theta_X}{\theta_Y}\frac{\bar X}{\bar Y}
\sim F_{4n,4m}.
$$

沿用上尾记号 $f(p)$，定义为 $\Pr(F_{4n,4m}>f(p))=p$。上尾概率越小，临界值越大，故等尾区间的左端取 $f(1-\alpha/2)$。把 $W$ 夹在两个临界值之间，三边同乘正数 $\bar Y/\bar X$，得到率参数比的 $1-\alpha$ 置信区间

$$
\left[
\frac{\bar Y}{\bar X}\,f\!\left(1-\frac{\alpha}{2}\right),\quad
\frac{\bar Y}{\bar X}\,f\!\left(\frac{\alpha}{2}\right)
\right].
$$
