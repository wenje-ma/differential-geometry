# week1

> **定义 1.2.1 (弧长)**
> 
> 设 $C\subset{}E^{n}$ 是一条简单的 $C^{k}$ 曲线, 即存在参数化 $\bs{r}:[a,b]\to{}C$, $\bs{r}\in{}C^{k}$ 且 $\bs{r}$ 是单射. 则 $\bs{r}$ 在参数区间 $[t_{1},t_{2}]$ 上对应那段曲线的弧长为 $\rm{len}(\left.\bs{r}\right|_{[t_{1},t_{2}]})=\int_{t_{1}}^{t_{2}}\lv\bs{r}'(t)\rv\,\rm{d}t$.

> **定义 1.2.5 (弧长参数化)**
> 
> 设 $\bs{r}$ 是正则 $C^{k}$ 曲线, 取 $s(t):=\int_{a}^{t}\lv\bs{r}'(u)\rv\,\rm{d}u=\rm{len}(\left.\bs{r}\right|_{[a,t]})$, $s$ 称为从起点 $a$ 量起的弧长. 若 $s$ 可反解出 $t=t(s)$, 则 $s$ 可作为新的参数, 得到弧长参数化 $\bs{r}(s):=\bs{r}(t(s))$.

> **命题 1.2.7 (弧长参数的判别)**
> 
> 设 $\bs{r}=\bs{r}(t)$ 是正则 $C^{k}$ 曲线, 则 $t$ 是弧长参数当且仅当 $\lv\fr{\rm{d}\bs{r}}{\rm{d}t}\rv\equiv1$.

> **定义 1.3.1 (Frenet 标架)**
> 
> 设 $\bs{r}:[0,L]\to{}E^{2}$ 是以弧长为参数的平面正则曲线. 切向量 $\bs{t}(s):=\dot{\bs{r}}(s)=\fr{\rm{d}\bs{r}}{\rm{d}s}$ 是单位向量. 在 $E^{2}$ 中垂直于 $\bs{t}$ 的方向有两个, 取其中使 $\{\bs{t},\bs{n}\}$ 与 $\{\bs{e}_{1},\bs{e}_{2}\}$ 定向相同的那个单位向量为 $\bs{n}(s)$, 即把 $\bs{t}$ 逆时针转 $\fr{\pi}{2}$. 于是 $\{\bs{t},\bs{n}\}(s)$ 是 $E^{2}$ 的一组标准正交右手基, 称为曲线在 $\bs{r}(s)$ 处的 Frenet 标架.

> **定义 1.3.2 (二维 Frenet 方程)**
> 
> Frenet 标架随弧长 $s$ 的变化满足 $\fr{\rm{d}}{\rm{d}s}\begin{bmatrix}\bs{t}\\\bs{n}\end{bmatrix}=\begin{bmatrix}0&\kappa\\-\kappa&0\end{bmatrix}\begin{bmatrix}\bs{t}\\\bs{n}\end{bmatrix}$, $\dot{\bs{r}}=\bs{t}$, 称为二维情形的 Frenet 方程.

> **定义 1.3.4 (曲率)**
> 
> Frenet 方程中的标量函数 $\kappa(s)=\lang\dot{\bs{t}},\bs{n}\rang$ 称为平面曲线 $\bs{r}$ 的曲率. 由 $\bs{n}$ 的取法, $\kappa>0$ 表示曲线向 $\bs{n}$ 一侧弯曲, $\kappa<0$ 表示向另一侧弯曲.

> **定理 1.4.2 (平面曲线基本定理)**
> 
> (1) 设 $\bs{r}_{1},\bs{r}_{2}:[0,L]\to{}E^{2}$ 均以弧长为参数, 且 $\bs{r}_{2}=\bs{A}\bs{r}_{1}+\bs{b}_{0}$, 其中 $\bs{A}^{\top}\bs{A}=I_{2}$, $\bs{b}_{0}\in{}E^{2}$ 为常向量, $\det\bs{A}=1$, 则 $\kappa_{1}(s)=\kappa_{2}(s)$. (2) 给定 $\bar{\kappa}\in{}C^{1}([0,L])$, 在 $E^{2}$ 上保向等距变换的意义下, 存在唯一正则曲线 $\bs{r}:[0,L]\to{}E^{2}$ 以 $\bar{\kappa}$ 为曲率.

> **命题 1.5.1 (直线段刻画)**
> 
> 设 $\bs{r}:[0,L]\to{}E^{3}$ 是 $C^{k}$ 正则曲线 ($k\ge1$), $s$ 为弧长, $\bs{t}=\dot{\bs{r}}$. 则在一段区间 $[a,b]\subset[0,L]$ 上, $\left.\dot{\bs{t}}\right|_{[a,b]}\equiv\bs0$ 当且仅当 $\left.\bs{t}\right|_{[a,b]}\equiv\bs{v}$ 是常向量, 当且仅当 $\bs{r}(s)=\bs{v}(s-a)+\bs{r}(a)$, $s\in[a,b]$, 即 $\bs{r}$ 在该段上是直线段.

> **定义 1.5.3 (曲率与主法向量)**
> 
> 若 $\dot{\bs{t}}$ 在一段上处处非零, 定义主法向量与曲率 $\bs{n}(s):=\fr{\dot{\bs{t}}(s)}{\lv\dot{\bs{t}}(s)\rv}$, $\kappa(s):=\lv\dot{\bs{t}}(s)\rv$, 则 $\dot{\bs{t}}(s)=\kappa(s)\bs{n}(s)$.

> **定义 1.5.6 (空间 Frenet 方程)**
> 
> $\fr{\rm{d}}{\rm{d}s}\begin{bmatrix}\bs{t}\\\bs{n}\\\bs{b}\end{bmatrix}=\begin{bmatrix}0&\kappa&0\\-\kappa&0&\tau\\0&-\tau&0\end{bmatrix}\begin{bmatrix}\bs{t}\\\bs{n}\\\bs{b}\end{bmatrix}$, 即 $\dot{\bs{t}}=\kappa\bs{n}$, $\dot{\bs{n}}=-\kappa\bs{t}+\tau\bs{b}$, $\dot{\bs{b}}=-\tau\bs{n}$.

> **定理 1.5.9 (空间曲线基本定理)**
> 
> 在 $E^{3}$ 上相差一个保向等距变换 (刚体运动) 的意义下, 给定 $\kappa\in{}C^{1}$ ($\kappa>0$) 与 $\tau\in{}C^{1}$, 存在唯一弧长参数曲线 $\bs{r}(s)$ 以 $\kappa$, $\tau$ 为曲率与挠率.

> **命题 1.5.10 (一般参数下的曲率与挠率公式)**
> 
> 设 $\bs{r}=\bs{r}(t)$ 是一般参数 (非弧长) 的正则 $C^{3}$ 曲线, 记 $v:=\lv\bs{r}'\rv$, $w:=\lv\bs{r}'\wedge\bs{r}''\rv$, 则 $\kappa=\fr{w}{v^{3}}$, $\tau=\fr{(\bs{r}',\bs{r}'',\bs{r}''')}{w^{2}}$, 其中 $(\bs{a},\bs{b},\bs{c}):=\lang\bs{a}\wedge\bs{b},\bs{c}\rang=\det(\bs{a},\bs{b},\bs{c})$ 为混合积.

> **命题 1.6.3 (挠率衡量曲线是否为平面曲线)**
> 
> 设 $\kappa>0$, 则 $\tau\equiv0$ 当且仅当 $\bs{r}$ 是平面曲线.

> **命题 1.7.3 (曲率与挠率均为常数的曲线分类)**
> 
> 空间曲线 $\bs{r}$ 的曲率 $\kappa$ 与挠率 $\tau$ 均为常数时: (1) $\kappa=0$: $\bs{r}$ 是直线; (2) $\kappa>0$, $\tau=0$: $\bs{r}$ 是平面曲线, 且曲率为常数, 故 $\bs{r}$ 是半径 $\fr{1}{\kappa}$ 的圆 (或其一部分); (3) $\kappa>0$, $\tau\ne0$: 在相差一个保向等距变换的意义下, $\bs{r}$ 必为圆柱螺线.

> **命题 1.10.1 (球面曲线判定)**
> 
> 设 $\bs{r}=\bs{r}(s)$ 以弧长为参数, 且 $\kappa(s)\ne0$, $\tau(s)\ne0$ 对一切 $s$ 成立. 则 $\bs{r}$ 是球面曲线, 当且仅当 $(\fr{1}{\kappa})^{2}+(\fr{1}{\tau}\fr{\rm{d}}{\rm{d}s}\fr{1}{\kappa})^{2}$ 恒等于一个正常数.

## 1 (向量值函数的模长与方向判据)

设 $\bs{a}(t)$ 是向量值函数, 证明:

(1) $\lv\bs{a}\rv$ 为常数当且仅当 $\lang\bs{a}(t),\bs{a}'(t)\rang=0$;

(2) $\bs{a}(t)$ 的方向不变当且仅当 $\bs{a}(t)\wedge\bs{a}'(t)=\bs0$.

### 解答 1

(1) 记 $f(t):=\lv\bs{a}(t)\rv^{2}=\lang\bs{a}(t),\bs{a}(t)\rang$. 由内积的双线性与求导法则, $f'(t)=\lang\bs{a}',\bs{a}\rang+\lang\bs{a},\bs{a}'\rang=2\lang\bs{a}(t),\bs{a}'(t)\rang$. 则 $\lv\bs{a}\rv^2$ 为常数当且仅当 $\lang\bs{a}(t),\bs{a}'(t)\rang=0$. $\bq$

(2) 令 $\bs{u}:=\fr{\bs{a}}{\lv\bs{a}\rv}$, 则 $\bs{a}(t)$ 的方向不变当且仅当 $\bs{u}'=0$, 当且仅当 $\bs{a}'\lv\bs{a}\rv=\lv\bs{a}\rv'\bs{a}$. 而 $\lv\bs{a}\rv'=\sqrt{\lang\bs{a},\bs{a}\rang}=\fr{\lang\bs{a},\bs{a}'\rang}{\lv\bs{a}\rv}$, 则 $\bs{a}(t)$ 的方向不变当且仅当

$$
\bs{a}'\lv\bs{a}\rv^2=\lang\bs{a},\bs{a}'\rang\bs{a}.\tag{1-1}
$$

由于 $\bs{a}(t)\wedge\bs{a}'(t)=\bs0$ 当且仅当存在一个 $\lambda$ 使得 $\bs{a}'=\lambda\bs{a}$, 则带入式 (1.1) 得 $\lambda\bs{a}\lv\bs{a}\rv^2=\lambda\lv\bs{a}\rv^2\bs{a}$. $\bq$

## 2 (光滑曲线弧长的积分公式与直线最短性)

(1) 设 $\bs\alpha:I\to{}E^{3}$ 是连续曲线, 以及 $[a,b]$ 是包含在 $I$ 中的闭区间. 对于 $[a,b]$ 的任意划分 $P:a=t_0<{}t_1<\dots<{}t_n=b$, 定义 $L(\bs\alpha,P):=\sum_{i=1}^n\lv\bs\alpha(t_i)-\bs\alpha(t_{i-1})\rv$. 定义曲线 $\bs\alpha$ 从 $a$ 到 $b$ 的弧长 $L(\bs\alpha,[a,b])$ 为对所有划分 $P$ 的上确界, 即 $L(\bs\alpha,[a,b]):=\sup_PL(\bs\alpha,P)$. 证明: 若 $\bs\alpha:I\to{}E^{3}$ 是光滑曲线, 则 $L(\bs\alpha,[a,b])=\int_a^b\lv\bs\alpha'(t)\rv\rm{d}t$.

(2) 证明 $E^{3}$ 中任何两点之间直线最短.

### 解答 2

(1) 记 $\int_a^b\lv\bs\alpha'\rv\,\rm{d}t$ 为 $J$. 上界. 对任意划分 $P$, 由微积分基本定理 $\bs\alpha(t_i)-\bs\alpha(t_{i-1})=\int_{t_{i-1}}^{t_i}\bs\alpha'(t)\rm{d}t$, 再由积分三角不等式, $L(\bs\alpha,P)\le\sum_{i=1}^n\int_{t_{i-1}}^{t_i}\lv\bs\alpha'\rv\,\rm{d}t=J$, 两端取上确界得 $L(\bs\alpha,[a,b])=\sup_PL(\bs\alpha,P)\le{}J$. $\bq$ 下界. 由积分三角不等式 $\lv{}x+y\rv\ge\lv{}x\rv-\lv{}y\rv$, $\lv\bs\alpha(t_i)-\bs\alpha(t_{i-1})\rv\ge\lv\int_{t_{i-1}}^{t_i}\bs\alpha'(t_{i-1})\rm{d}t\rv-\lv\int_{t_{i-1}}^{t_i}[\bs\alpha'(t)-\bs\alpha'(t_{i-1})]\rm{d}t\rv\ge\lv\bs\alpha'(t_{i-1})\rv(t_i-t_{i-1})-\ep(t_i-t_{i-1})$. 对 $i$ 求和得 $L(\bs\alpha,P)\ge\sum_i\lv\bs\alpha'(t_{i-1})\rv(t_i-t_{i-1})-\ep(b-a)$, 左右取上确界得 $L(\bs\alpha,[a,b])\ge\sum_i\lv\bs\alpha'(t_{i-1})\rv(t_i-t_{i-1})-\ep(b-a)$. 令上述一列划分的步长趋于 $0$, 于是 $L(\bs\alpha,[a,b])\ge{}J-\ep(b-a)$. 由 $\ep$ 任意得 $L(\bs\alpha,[a,b])\ge{}J$. $\bq$

(2) 设 $\bs\alpha:[a,b]\to{}E^{3}$ 是连接 $P=\bs\alpha(a)$, $Q=\bs\alpha(b)$ 的任意光滑曲线, $\bs{r}(t)=P+\fr{t-a}{b-a}(Q-P)$ 为直线段的参数化. 由 $\bs{r}'=\fr{Q-P}{b-a}$ 与 (1), $L(\bs\alpha,[a,b])=\int_a^b\lv\bs\alpha'\rv\,\rm{d}t\ge\lv\int_a^b\bs\alpha'\rm{d}t\rv=\lv\bs\alpha(b)-\bs\alpha(a)\rv=\lv{}Q-P\rv=\int_a^b\fr{\lv{}Q-P\rv}{b-a}\,\rm{d}t=L(\bs{r},[a,b])$. $\bq$

## 4 (曲率与挠率的计算)

曲率和挠率的计算. 求下列曲线的曲率和挠率:

(1) $\bs{r}(t)=(a\cosh{}t,a\sinh{}t,bt)$ ($a>0$).

(3) $\bs{r}(t)=(a(1-\sin{}t),a(1-\cos{}t),bt)$ ($a>0$).

### 解答 4

依据**命题 1.5.10 (一般参数下的曲率与挠率公式)**: 记 $v=\lv\bs{r}'\rv$, $w=\lv\bs{r}'\wedge\bs{r}''\rv$, 则 $\kappa=\fr{w}{v^{3}}$, $\tau=\fr{(\bs{r}',\bs{r}'',\bs{r}''')}{w^{2}}$, 其中 $(\bs{a},\bs{b},\bs{c})=\lang\bs{a}\wedge\bs{b},\bs{c}\rang$.

(1) $\bs{r}(t)=(a\cosh{}t,a\sinh{}t,bt)$. $\bs{r}'=(a\sinh{}t,a\cosh{}t,b)$, $\bs{r}''=(a\cosh{}t,a\sinh{}t,0)$, $\bs{r}'''=(a\sinh{}t,a\cosh{}t,0)$, $v^{2}=a^{2}\sinh^{2}t+a^{2}\cosh^{2}t+b^{2}=a^{2}\cosh2t+b^{2}$, $\bs{r}'\wedge\bs{r}''=(-ab\sinh{}t,ab\cosh{}t,-a^{2})$, $w^{2}=a^{2}b^{2}\cosh2t+a^{4}=a^{2}(a^{2}+b^{2}\cosh2t)$, $(\bs{r}',\bs{r}'',\bs{r}''')=\lang\bs{r}'\wedge\bs{r}'',\bs{r}'''\rang=a^{2}b(\cosh^{2}t-\sinh^{2}t)=a^{2}b$. 于是 $\kappa=\fr{a\sqrt{a^{2}+b^{2}\cosh2t}}{(a^{2}\cosh2t+b^{2})^{3/2}}$, $\tau=\fr{b}{a^{2}+b^{2}\cosh2t}$. $\bq$

(3) $\bs{r}(t)=(a(1-\sin{}t),a(1-\cos{}t),bt)$. $\bs{r}'=(-a\cos{}t,a\sin{}t,b)$, $\bs{r}''=(a\sin{}t,a\cos{}t,0)$, $\bs{r}'''=(a\cos{}t,-a\sin{}t,0)$, $v^{2}=a^{2}\cos^{2}t+a^{2}\sin^{2}t+b^{2}=a^{2}+b^{2}$, $\bs{r}'\wedge\bs{r}''=(-ab\cos{}t,ab\sin{}t,-a^{2})$, $w^{2}=a^{2}b^{2}\cos^{2}t+a^{2}b^{2}\sin^{2}t+a^{4}=a^{2}(a^{2}+b^{2})$, $(\bs{r}',\bs{r}'',\bs{r}''')=\lang\bs{r}'\wedge\bs{r}'',\bs{r}'''\rang=-a^{2}b(\cos^{2}t+\sin^{2}t)=-a^{2}b$. 于是 $\kappa=\fr{a\sqrt{a^{2}+b^{2}}}{(a^{2}+b^{2})^{3/2}}=\fr{a}{a^{2}+b^{2}}$, $\tau=\fr{-a^{2}b}{a^{2}(a^{2}+b^{2})}=-\fr{b}{a^{2}+b^{2}}$. $\bq$

## 5 (球面曲线的刻画与曲率下界)

球面曲线为像集落在 $E^{3}$ 中某个球面上的曲线.

(1) 球面曲线的曲率一定大于等于 $\fr{1}{R}$, 其中 $R$ 为曲线所在球面的半径.

(2) 球面曲线的刻画. 证明: 满足条件 $(\fr{1}{\kappa})^{2}+[\fr{1}{\tau}\fr{\rm{d}}{\rm{d}s}(\fr{1}{\kappa})]^{2}=$ 常数的曲线, 或者是球面曲线, 或者 $\kappa$ 是常数.

### 解答 5

(1) 设 $\bs{r}=\bs{r}(s)$ 以弧长为参数. 平移坐标使球心为原点, 则 $\lv\bs{r}\rv^{2}\equiv{}R^{2}$. 关于 $s$ 求导, 由 $\dot{\bs{r}}=\bs{t}$ 与 $\lv\bs{t}\rv=1$ 得 $\lang\bs{r},\bs{t}\rang\equiv0$. 再求导, 依据**定义 1.5.3 (曲率与主法向量)** 中的 $\dot{\bs{t}}=\kappa\bs{n}$, $0=\lang\dot{\bs{r}},\bs{t}\rang+\lang\bs{r},\dot{\bs{t}}\rang=1+\kappa\lang\bs{r},\bs{n}\rang$, 故 $\lang\bs{r},\bs{n}\rang=-\fr{1}{\kappa}$. 由 Cauchy–Schwarz 不等式与 $\lv\bs{n}\rv=1$, $\lv\bs{r}\rv=R$, $\fr{1}{\kappa}=\lv\lang\bs{r},\bs{n}\rang\rv\le\lv\bs{r}\rv\lv\bs{n}\rv=R$, 故 $\kappa\ge\fr{1}{R}$, 即曲率不小于所在球面半径的倒数. $\bq$

(2) 记 $C:=(\fr{1}{\kappa})^{2}+(\fr{1}{\tau}(\fr{1}{\kappa})')^{2}$. 题设 $C$ 为常数. 若 $(\fr{1}{\kappa})'\equiv0$, 则 $\fr{1}{\kappa}$ 为常数, 即 $\kappa$ 为常数, 结论成立. $\bq$ 若 $(\fr{1}{\kappa})'$ 不恒为零, 由**命题 1.10.1 (球面曲线判定)**, 构造辅助向量 $\tilde{\bs{r}}:=\bs{r}+\fr{1}{\kappa}\bs{n}+\fr{1}{\tau}(\fr{1}{\kappa})'\bs{b}$. 其导数只剩 $\bs{b}$ 方向分量 $\fr{\tau}{\kappa}+\fr{\rm{d}}{\rm{d}s}(\fr{1}{\tau}(\fr{1}{\kappa})')$, 而 $C$ 为常数求导后将其消为零, 故 $\tilde{\bs{r}}$ 为常向量, 且 $\lv\bs{r}-\tilde{\bs{r}}\rv^{2}=(\fr{1}{\kappa})^{2}+(\fr{1}{\tau}(\fr{1}{\kappa})')^{2}=C$, 即 $\bs{r}$ 落在以 $\tilde{\bs{r}}$ 为心, 半径 $\sqrt{C}$ 的球面上. $\bq$

## 6.8 (曲线到定点最近点的切向垂直性)

设平面正则曲线 $C:\bs{r}=\bs{r}(t)$ 不过 $P_0$ 点, $\bs{r}(t_0)$ 是 $C$ 与 $P_0$ 距离最近的点, 证明: 向量 $\bs{r}(t_0)-P_0$ 与 $\bs{r}'(t_0)$ 垂直.

### 解答 6.8

考虑 $f(t):=\lv\bs{r}(t)-P_0\rv^{2}=\lang\bs{r}(t)-P_0,\bs{r}(t)-P_0\rang$. 由内积求导法则, $f'(t)=2\lang\bs{r}(t)-P_0,\bs{r}'(t)\rang$. 因 $C$ 不过 $P_0$, $\bs{r}(t_0)\ne{}P_{0}$; 又 $\bs{r}(t_0)$ 是与 $P_0$ 距离最近的点, $f$ 在 $t_0$ 处取极小, 而 $t_0$ 是内点, 故 $f'(t_0)=0$. 于是 $\lang\bs{r}(t_0)-P_0,\bs{r}'(t_0)\rang=0$, 即 $\bs{r}(t_0)-P_0$ 与 $\bs{r}'(t_0)$ 垂直. $\bq$

## 6.9 (切线或主法线过定点的曲线)

(1) 设 $E^{3}$ 的曲线 $C$ 的所有切线过一个定点, 证明: $C$ 是直线;

(2) 证明: 所有主法线过定点的曲线是圆.

### 解答 6.9

设 $\bs{r}=\bs{r}(s)$ 以弧长为参数, 平移坐标使定点为原点.

(1) 对于 $\bs{r}(s)$, 过点 $\bs{r}(s)$, 方向 $\bs{t}(s)$ 的切线方程为 $\bs{X}(\lambda)=\bs{r}(s)-\lambda\bs{t}(s)$. 每点的切线都过原点, 即 $\bs{r}(s)=\lambda\bs{t}(s)$. 关于 $s$ 求导, 依据**定义 1.5.6 (空间 Frenet 方程)**, $\bs{t}=\dot{\bs{r}}=\lambda'\bs{t}+\lambda\dot{\bs{t}}=\lambda'\bs{t}+\lambda\kappa\bs{n}$. 比较系数得 $\lambda'=1$ 与 $\lambda\kappa=0$, 故 $\kappa\equiv0$ (否则 $\kappa\ne0$ 得 $\lambda=0$, 与 $\lambda'=1$ 矛盾), 即 $\dot{\bs{t}}\equiv\bs0$. $\bq$

(2) 与 (1) 类似, 每点的主法线都过原点, 故存在数量函数 $\lambda(s)$ 使 $\bs{r}=\lambda\bs{n}$. 关于 $s$ 求导, 依据**定义 1.5.6 (空间 Frenet 方程)**, $\bs{t}=\dot{\bs{r}}=\lambda'\bs{n}+\lambda\dot{\bs{n}}=-\lambda\kappa\bs{t}+\lambda'\bs{n}+\lambda\tau\bs{b}$. 比较系数得 $\lambda'=0$, $1=-\lambda\kappa$, $\lambda\tau=0$. 由 $\lambda'=0$ 知 $\lambda$ 为常数, 由 $1=-\lambda\kappa$ 知 $\lambda\ne0$ 且 $\kappa=-\fr1\lambda$, 再由 $\lambda\tau=0$ 得 $\tau\equiv0$. 由**命题 1.6.3 (挠率衡量曲线是否为平面曲线)**, $\bs{r}$ 是平面曲线; 由**命题 1.7.3 (曲率与挠率均为常数的曲线分类)** (2), 其曲率 $\kappa=\lv\dot{\bs{t}}\rv=\fr{1}{\lv\lambda\rv}$ 为正常数, 故 $\bs{r}$ 是半径 $\fr{1}{\kappa}$ 的圆. $\bq$

## 6.10 (反向等距变换下曲线几何量的变化)

设 $T(\bs{X})=\bs{X}\bs{T}+P$ 是 $E^{3}$ 的一个合同 (等距) 变换, $\det{}T=-1$: $T$ 为变换, $\bs{T}\in{}O(3)$ 为正交矩阵. $\bs{r}(t)$ 是 $E^{3}$ 的正则曲线, 求曲线 $\tilde{\bs{r}}=T\circ\bs{r}$ 与曲线 $\bs{r}$ 的弧长参数, 曲率, 挠率间的关系.

### 解答 6.10

由题设 $\tilde{\bs{r}}(t)=\bs{T}\bs{r}(t)+P$. $\bq$ 弧长参数. 由 $\bs{T}$ 保内积与长度, $\lv\tilde{\bs{r}}'\rv=\lv\bs{T}\bs{r}'\rv=\lv\bs{r}'\rv$, 故 $\lv\fr{\rm{d}\tilde{\bs{r}}}{\rm{d}s}\rv=\lv\fr{\rm{d}\bs{r}}{\rm{d}s}\rv\equiv1$. 由**命题 1.2.7 (弧长参数的判别)**, $s$ 仍是 $\tilde{\bs{r}}$ 的弧长参数, 两曲线用同一弧长参数. $\bq$ 曲率. 记 $\tilde{\bs{t}}:=\fr{\rm{d}\tilde{\bs{r}}}{\rm{d}s}=\bs{T}\bs{t}$. 由 $\bs{T}$ 保长度与**定义 1.5.3 (曲率与主法向量)** 中的 $\kappa=\lv\dot{\bs{t}}\rv$, $\tilde{\kappa}=\lv\fr{\rm{d}\tilde{\bs{t}}}{\rm{d}s}\rv=\lv\bs{T}\dot{\bs{t}}\rv=\lv\dot{\bs{t}}\rv=\kappa$. $\bq$ 挠率. 由**命题 1.5.10 (一般参数下的曲率与挠率公式)** 中 $\tau=\fr{(\bs{r}',\bs{r}'',\bs{r}''')}{w^{2}}$ 与 $w=\lv\bs{r}'\wedge\bs{r}''\rv$: 由 $\tilde{\bs{r}}'=\bs{T}\bs{r}',\tilde{\bs{r}}''=\bs{T}\bs{r}'',\tilde{\bs{r}}'''=\bs{T}\bs{r}'''$ 及 $\bs{T}$ 保长度得 $\tilde{w}=w$; 而混合积由行列式对每列的线性性, $(\tilde{\bs{r}}',\tilde{\bs{r}}'',\tilde{\bs{r}}''')=\det(\bs{T}\bs{r}',\bs{T}\bs{r}'',\bs{T}\bs{r}''')=\det\bs{T}\cdot(\bs{r}',\bs{r}'',\bs{r}''')=-(\bs{r}',\bs{r}'',\bs{r}''')$. 故 $\tilde{\tau}=-\tau$. $\bq$
