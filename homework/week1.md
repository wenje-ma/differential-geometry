# week1

> **定义 1.2.1 (弧长)**
> 
> 设 $C\subset{}E^{n}$ 是一条简单的 $C^{k}$ 曲线, 即存在参数化 $\boldsymbol{r}:[a,b]\to{}C$, $\boldsymbol{r}\in{}C^{k}$ 且 $\boldsymbol{r}$ 是单射. 则 $\boldsymbol{r}$ 在参数区间 $[t_{1},t_{2}]$ 上对应那段曲线的弧长为 $\mathrm{len}(\left.\boldsymbol{r}\right|_{[t_{1},t_{2}]})=\int_{t_{1}}^{t_{2}}\left|\boldsymbol{r}'(t)\right|\,\mathrm{d}t$.

> **定义 1.2.5 (弧长参数化)**
> 
> 设 $\boldsymbol{r}$ 是正则 $C^{k}$ 曲线, 取 $s(t):=\int_{a}^{t}\left|\boldsymbol{r}'(u)\right|\,\mathrm{d}u=\mathrm{len}(\left.\boldsymbol{r}\right|_{[a,t]})$, $s$ 称为从起点 $a$ 量起的弧长. 若 $s$ 可反解出 $t=t(s)$, 则 $s$ 可作为新的参数, 得到弧长参数化 $\boldsymbol{r}(s):=\boldsymbol{r}(t(s))$.

> **命题 1.2.7 (弧长参数的判别)**
> 
> 设 $\boldsymbol{r}=\boldsymbol{r}(t)$ 是正则 $C^{k}$ 曲线, 则 $t$ 是弧长参数当且仅当 $\left|\frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}t}\right|\equiv1$.

> **定义 1.3.1 (Frenet 标架)**
> 
> 设 $\boldsymbol{r}:[0,L]\to{}E^{2}$ 是以弧长为参数的平面正则曲线. 切向量 $\boldsymbol{t}(s):=\dot{\boldsymbol{r}}(s)=\frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}s}$ 是单位向量. 在 $E^{2}$ 中垂直于 $\boldsymbol{t}$ 的方向有两个, 取其中使 $\{\boldsymbol{t},\boldsymbol{n}\}$ 与 $\{\boldsymbol{e}_{1},\boldsymbol{e}_{2}\}$ 定向相同的那个单位向量为 $\boldsymbol{n}(s)$, 即把 $\boldsymbol{t}$ 逆时针转 $\frac{\pi}{2}$. 于是 $\{\boldsymbol{t},\boldsymbol{n}\}(s)$ 是 $E^{2}$ 的一组标准正交右手基, 称为曲线在 $\boldsymbol{r}(s)$ 处的 Frenet 标架.

> **定义 1.3.2 (二维 Frenet 方程)**
> 
> Frenet 标架随弧长 $s$ 的变化满足 $\frac{\mathrm{d}}{\mathrm{d}s}\begin{bmatrix}\boldsymbol{t}\\\boldsymbol{n}\end{bmatrix}=\begin{bmatrix}0&\kappa\\-\kappa&0\end{bmatrix}\begin{bmatrix}\boldsymbol{t}\\\boldsymbol{n}\end{bmatrix}$, $\dot{\boldsymbol{r}}=\boldsymbol{t}$, 称为二维情形的 Frenet 方程.

> **定义 1.3.4 (曲率)**
> 
> Frenet 方程中的标量函数 $\kappa(s)=\lang\dot{\boldsymbol{t}},\boldsymbol{n}\rang$ 称为平面曲线 $\boldsymbol{r}$ 的曲率. 由 $\boldsymbol{n}$ 的取法, $\kappa>0$ 表示曲线向 $\boldsymbol{n}$ 一侧弯曲, $\kappa<0$ 表示向另一侧弯曲.

> **定理 1.4.2 (平面曲线基本定理)**
> 
> (1) 设 $\boldsymbol{r}_{1},\boldsymbol{r}_{2}:[0,L]\to{}E^{2}$ 均以弧长为参数, 且 $\boldsymbol{r}_{2}=\boldsymbol{A}\boldsymbol{r}_{1}+\boldsymbol{b}_{0}$, 其中 $\boldsymbol{A}^{\top}\boldsymbol{A}=I_{2}$, $\boldsymbol{b}_{0}\in{}E^{2}$ 为常向量, $\det\boldsymbol{A}=1$, 则 $\kappa_{1}(s)=\kappa_{2}(s)$. (2) 给定 $\overline{\kappa}\in{}C^{1}([0,L])$, 在 $E^{2}$ 上保向等距变换的意义下, 存在唯一正则曲线 $\boldsymbol{r}:[0,L]\to{}E^{2}$ 以 $\overline{\kappa}$ 为曲率.

> **命题 1.5.1 (直线段刻画)**
> 
> 设 $\boldsymbol{r}:[0,L]\to{}E^{3}$ 是 $C^{k}$ 正则曲线 ($k\ge1$), $s$ 为弧长, $\boldsymbol{t}=\dot{\boldsymbol{r}}$. 则在一段区间 $[a,b]\subset[0,L]$ 上, $\left.\dot{\boldsymbol{t}}\right|_{[a,b]}\equiv\boldsymbol0$ 当且仅当 $\left.\boldsymbol{t}\right|_{[a,b]}\equiv\boldsymbol{v}$ 是常向量, 当且仅当 $\boldsymbol{r}(s)=\boldsymbol{v}(s-a)+\boldsymbol{r}(a)$, $s\in[a,b]$, 即 $\boldsymbol{r}$ 在该段上是直线段.

> **定义 1.5.3 (曲率与主法向量)**
> 
> 若 $\dot{\boldsymbol{t}}$ 在一段上处处非零, 定义主法向量与曲率 $\boldsymbol{n}(s):=\frac{\dot{\boldsymbol{t}}(s)}{\left|\dot{\boldsymbol{t}}(s)\right|}$, $\kappa(s):=\left|\dot{\boldsymbol{t}}(s)\right|$, 则 $\dot{\boldsymbol{t}}(s)=\kappa(s)\boldsymbol{n}(s)$.

> **定义 1.5.6 (空间 Frenet 方程)**
> 
> $\frac{\mathrm{d}}{\mathrm{d}s}\begin{bmatrix}\boldsymbol{t}\\\boldsymbol{n}\\\boldsymbol{b}\end{bmatrix}=\begin{bmatrix}0&\kappa&0\\-\kappa&0&\tau\\0&-\tau&0\end{bmatrix}\begin{bmatrix}\boldsymbol{t}\\\boldsymbol{n}\\\boldsymbol{b}\end{bmatrix}$, 即 $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $\dot{\boldsymbol{n}}=-\kappa\boldsymbol{t}+\tau\boldsymbol{b}$, $\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$.

> **定理 1.5.9 (空间曲线基本定理)**
> 
> 在 $E^{3}$ 上相差一个保向等距变换 (刚体运动) 的意义下, 给定 $\kappa\in{}C^{1}$ ($\kappa>0$) 与 $\tau\in{}C^{1}$, 存在唯一弧长参数曲线 $\boldsymbol{r}(s)$ 以 $\kappa$, $\tau$ 为曲率与挠率.

> **命题 1.5.10 (一般参数下的曲率与挠率公式)**
> 
> 设 $\boldsymbol{r}=\boldsymbol{r}(t)$ 是一般参数 (非弧长) 的正则 $C^{3}$ 曲线, 记 $v:=\left|\boldsymbol{r}'\right|$, $w:=\left|\boldsymbol{r}'\wedge\boldsymbol{r}''\right|$, 则 $\kappa=\frac{w}{v^{3}}$, $\tau=\frac{(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')}{w^{2}}$, 其中 $(\boldsymbol{a},\boldsymbol{b},\boldsymbol{c}):=\lang\boldsymbol{a}\wedge\boldsymbol{b},\boldsymbol{c}\rang=\det(\boldsymbol{a},\boldsymbol{b},\boldsymbol{c})$ 为混合积.

> **命题 1.6.3 (挠率衡量曲线是否为平面曲线)**
> 
> 设 $\kappa>0$, 则 $\tau\equiv0$ 当且仅当 $\boldsymbol{r}$ 是平面曲线.

> **命题 1.7.3 (曲率与挠率均为常数的曲线分类)**
> 
> 空间曲线 $\boldsymbol{r}$ 的曲率 $\kappa$ 与挠率 $\tau$ 均为常数时: (1) $\kappa=0$: $\boldsymbol{r}$ 是直线; (2) $\kappa>0$, $\tau=0$: $\boldsymbol{r}$ 是平面曲线, 且曲率为常数, 故 $\boldsymbol{r}$ 是半径 $\frac{1}{\kappa}$ 的圆 (或其一部分); (3) $\kappa>0$, $\tau\ne0$: 在相差一个保向等距变换的意义下, $\boldsymbol{r}$ 必为圆柱螺线.

> **命题 1.10.1 (球面曲线判定)**
> 
> 设 $\boldsymbol{r}=\boldsymbol{r}(s)$ 以弧长为参数, 且 $\kappa(s)\ne0$, $\tau(s)\ne0$ 对一切 $s$ 成立. 则 $\boldsymbol{r}$ 是球面曲线, 当且仅当 $(\frac{1}{\kappa})^{2}+(\frac{1}{\tau}\frac{\mathrm{d}}{\mathrm{d}s}\frac{1}{\kappa})^{2}$ 恒等于一个正常数.

## 1 (向量值函数的模长与方向判据)

设 $\boldsymbol{a}(t)$ 是向量值函数, 证明:

(1) $\left|\boldsymbol{a}\right|$ 为常数当且仅当 $\lang\boldsymbol{a}(t),\boldsymbol{a}'(t)\rang=0$;

(2) $\boldsymbol{a}(t)$ 的方向不变当且仅当 $\boldsymbol{a}(t)\wedge\boldsymbol{a}'(t)=\boldsymbol0$.

### 解答 1

(1) 记 $f(t):=\left|\boldsymbol{a}(t)\right|^{2}=\lang\boldsymbol{a}(t),\boldsymbol{a}(t)\rang$. 由内积的双线性与求导法则, $f'(t)=\lang\boldsymbol{a}',\boldsymbol{a}\rang+\lang\boldsymbol{a},\boldsymbol{a}'\rang=2\lang\boldsymbol{a}(t),\boldsymbol{a}'(t)\rang$. 则 $\left|\boldsymbol{a}\right|^2$ 为常数当且仅当 $\lang\boldsymbol{a}(t),\boldsymbol{a}'(t)\rang=0$. $\blacksquare$

(2) 令 $\boldsymbol{u}:=\frac{\boldsymbol{a}}{\left|\boldsymbol{a}\right|}$, 则 $\boldsymbol{a}(t)$ 的方向不变当且仅当 $\boldsymbol{u}'=0$, 当且仅当 $\boldsymbol{a}'\left|\boldsymbol{a}\right|=\left|\boldsymbol{a}\right|'\boldsymbol{a}$. 而 $\left|\boldsymbol{a}\right|'=\sqrt{\lang\boldsymbol{a},\boldsymbol{a}\rang}=\frac{\lang\boldsymbol{a},\boldsymbol{a}'\rang}{\left|\boldsymbol{a}\right|}$, 则 $\boldsymbol{a}(t)$ 的方向不变当且仅当

$$
\boldsymbol{a}'\left|\boldsymbol{a}\right|^2=\lang\boldsymbol{a},\boldsymbol{a}'\rang\boldsymbol{a}.\tag{1-1}
$$

由于 $\boldsymbol{a}(t)\wedge\boldsymbol{a}'(t)=\boldsymbol0$ 当且仅当存在一个 $\lambda$ 使得 $\boldsymbol{a}'=\lambda\boldsymbol{a}$, 则带入式 (1.1) 得 $\lambda\boldsymbol{a}\left|\boldsymbol{a}\right|^2=\lambda\left|\boldsymbol{a}\right|^2\boldsymbol{a}$. $\blacksquare$

## 2 (光滑曲线弧长的积分公式与直线最短性)

(1) 设 $\boldsymbol\alpha:I\to{}E^{3}$ 是连续曲线, 以及 $[a,b]$ 是包含在 $I$ 中的闭区间. 对于 $[a,b]$ 的任意划分 $P:a=t_0<{}t_1<\dots<{}t_n=b$, 定义 $L(\boldsymbol\alpha,P):=\sum_{i=1}^n\left|\boldsymbol\alpha(t_i)-\boldsymbol\alpha(t_{i-1})\right|$. 定义曲线 $\boldsymbol\alpha$ 从 $a$ 到 $b$ 的弧长 $L(\boldsymbol\alpha,[a,b])$ 为对所有划分 $P$ 的上确界, 即 $L(\boldsymbol\alpha,[a,b]):=\sup_PL(\boldsymbol\alpha,P)$. 证明: 若 $\boldsymbol\alpha:I\to{}E^{3}$ 是光滑曲线, 则 $L(\boldsymbol\alpha,[a,b])=\int_a^b\left|\boldsymbol\alpha'(t)\right|\mathrm{d}t$.

(2) 证明 $E^{3}$ 中任何两点之间直线最短.

### 解答 2

(1) 记 $\int_a^b\left|\boldsymbol\alpha'\right|\,\mathrm{d}t$ 为 $J$. 上界. 对任意划分 $P$, 由微积分基本定理 $\boldsymbol\alpha(t_i)-\boldsymbol\alpha(t_{i-1})=\int_{t_{i-1}}^{t_i}\boldsymbol\alpha'(t)\mathrm{d}t$, 再由积分三角不等式, $L(\boldsymbol\alpha,P)\le\sum_{i=1}^n\int_{t_{i-1}}^{t_i}\left|\boldsymbol\alpha'\right|\,\mathrm{d}t=J$, 两端取上确界得 $L(\boldsymbol\alpha,[a,b])=\sup_PL(\boldsymbol\alpha,P)\le{}J$. $\blacksquare$ 下界. 由积分三角不等式 $\left|x+y\right|\ge\left|x\right|-\left|y\right|$, $\left|\boldsymbol\alpha(t_i)-\boldsymbol\alpha(t_{i-1})\right|\ge\left|\int_{t_{i-1}}^{t_i}\boldsymbol\alpha'(t_{i-1})\mathrm{d}t\right|-\left|\int_{t_{i-1}}^{t_i}[\boldsymbol\alpha'(t)-\boldsymbol\alpha'(t_{i-1})]\mathrm{d}t\right|\ge\left|\boldsymbol\alpha'(t_{i-1})\right|(t_i-t_{i-1})-\varepsilon(t_i-t_{i-1})$. 对 $i$ 求和得 $L(\boldsymbol\alpha,P)\ge\sum_i\left|\boldsymbol\alpha'(t_{i-1})\right|(t_i-t_{i-1})-\varepsilon(b-a)$, 左右取上确界得 $L(\boldsymbol\alpha,[a,b])\ge\sum_i\left|\boldsymbol\alpha'(t_{i-1})\right|(t_i-t_{i-1})-\varepsilon(b-a)$. 令上述一列划分的步长趋于 $0$, 于是 $L(\boldsymbol\alpha,[a,b])\ge{}J-\varepsilon(b-a)$. 由 $\varepsilon$ 任意得 $L(\boldsymbol\alpha,[a,b])\ge{}J$. $\blacksquare$

(2) 设 $\boldsymbol\alpha:[a,b]\to{}E^{3}$ 是连接 $P=\boldsymbol\alpha(a)$, $Q=\boldsymbol\alpha(b)$ 的任意光滑曲线, $\boldsymbol{r}(t)=P+\frac{t-a}{b-a}(Q-P)$ 为直线段的参数化. 由 $\boldsymbol{r}'=\frac{Q-P}{b-a}$ 与 (1), $L(\boldsymbol\alpha,[a,b])=\int_a^b\left|\boldsymbol\alpha'\right|\,\mathrm{d}t\ge\left|\int_a^b\boldsymbol\alpha'\mathrm{d}t\right|=\left|\boldsymbol\alpha(b)-\boldsymbol\alpha(a)\right|=\left|Q-P\right|=\int_a^b\frac{\left|Q-P\right|}{b-a}\,\mathrm{d}t=L(\boldsymbol{r},[a,b])$. $\blacksquare$

## 4 (曲率与挠率的计算)

曲率和挠率的计算. 求下列曲线的曲率和挠率:

(1) $\boldsymbol{r}(t)=(a\cosh{}t,a\sinh{}t,bt)$ ($a>0$).

(3) $\boldsymbol{r}(t)=(a(1-\sin{}t),a(1-\cos{}t),bt)$ ($a>0$).

### 解答 4

依据**命题 1.5.10 (一般参数下的曲率与挠率公式)**: 记 $v=\left|\boldsymbol{r}'\right|$, $w=\left|\boldsymbol{r}'\wedge\boldsymbol{r}''\right|$, 则 $\kappa=\frac{w}{v^{3}}$, $\tau=\frac{(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')}{w^{2}}$, 其中 $(\boldsymbol{a},\boldsymbol{b},\boldsymbol{c})=\lang\boldsymbol{a}\wedge\boldsymbol{b},\boldsymbol{c}\rang$.

(1) $\boldsymbol{r}(t)=(a\cosh{}t,a\sinh{}t,bt)$. $\boldsymbol{r}'=(a\sinh{}t,a\cosh{}t,b)$, $\boldsymbol{r}''=(a\cosh{}t,a\sinh{}t,0)$, $\boldsymbol{r}'''=(a\sinh{}t,a\cosh{}t,0)$, $v^{2}=a^{2}\sinh^{2}t+a^{2}\cosh^{2}t+b^{2}=a^{2}\cosh2t+b^{2}$, $\boldsymbol{r}'\wedge\boldsymbol{r}''=(-ab\sinh{}t,ab\cosh{}t,-a^{2})$, $w^{2}=a^{2}b^{2}\cosh2t+a^{4}=a^{2}(a^{2}+b^{2}\cosh2t)$, $(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')=\lang\boldsymbol{r}'\wedge\boldsymbol{r}'',\boldsymbol{r}'''\rang=a^{2}b(\cosh^{2}t-\sinh^{2}t)=a^{2}b$. 于是 $\kappa=\frac{a\sqrt{a^{2}+b^{2}\cosh2t}}{(a^{2}\cosh2t+b^{2})^{3/2}}$, $\tau=\frac{b}{a^{2}+b^{2}\cosh2t}$. $\blacksquare$

(3) $\boldsymbol{r}(t)=(a(1-\sin{}t),a(1-\cos{}t),bt)$. $\boldsymbol{r}'=(-a\cos{}t,a\sin{}t,b)$, $\boldsymbol{r}''=(a\sin{}t,a\cos{}t,0)$, $\boldsymbol{r}'''=(a\cos{}t,-a\sin{}t,0)$, $v^{2}=a^{2}\cos^{2}t+a^{2}\sin^{2}t+b^{2}=a^{2}+b^{2}$, $\boldsymbol{r}'\wedge\boldsymbol{r}''=(-ab\cos{}t,ab\sin{}t,-a^{2})$, $w^{2}=a^{2}b^{2}\cos^{2}t+a^{2}b^{2}\sin^{2}t+a^{4}=a^{2}(a^{2}+b^{2})$, $(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')=\lang\boldsymbol{r}'\wedge\boldsymbol{r}'',\boldsymbol{r}'''\rang=-a^{2}b(\cos^{2}t+\sin^{2}t)=-a^{2}b$. 于是 $\kappa=\frac{a\sqrt{a^{2}+b^{2}}}{(a^{2}+b^{2})^{3/2}}=\frac{a}{a^{2}+b^{2}}$, $\tau=\frac{-a^{2}b}{a^{2}(a^{2}+b^{2})}=-\frac{b}{a^{2}+b^{2}}$. $\blacksquare$

## 5 (球面曲线的刻画与曲率下界)

球面曲线为像集落在 $E^{3}$ 中某个球面上的曲线.

(1) 球面曲线的曲率一定大于等于 $\frac{1}{R}$, 其中 $R$ 为曲线所在球面的半径.

(2) 球面曲线的刻画. 证明: 满足条件 $(\frac{1}{\kappa})^{2}+[\frac{1}{\tau}\frac{\mathrm{d}}{\mathrm{d}s}(\frac{1}{\kappa})]^{2}=$ 常数的曲线, 或者是球面曲线, 或者 $\kappa$ 是常数.

### 解答 5

(1) 设 $\boldsymbol{r}=\boldsymbol{r}(s)$ 以弧长为参数. 平移坐标使球心为原点, 则 $\left|\boldsymbol{r}\right|^{2}\equiv{}R^{2}$. 关于 $s$ 求导, 由 $\dot{\boldsymbol{r}}=\boldsymbol{t}$ 与 $\left|\boldsymbol{t}\right|=1$ 得 $\lang\boldsymbol{r},\boldsymbol{t}\rang\equiv0$. 再求导, 依据**定义 1.5.3 (曲率与主法向量)** 中的 $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $0=\lang\dot{\boldsymbol{r}},\boldsymbol{t}\rang+\lang\boldsymbol{r},\dot{\boldsymbol{t}}\rang=1+\kappa\lang\boldsymbol{r},\boldsymbol{n}\rang$, 故 $\lang\boldsymbol{r},\boldsymbol{n}\rang=-\frac{1}{\kappa}$. 由 Cauchy–Schwarz 不等式与 $\left|\boldsymbol{n}\right|=1$, $\left|\boldsymbol{r}\right|=R$, $\frac{1}{\kappa}=\left|\lang\boldsymbol{r},\boldsymbol{n}\rang\right|\le\left|\boldsymbol{r}\right|\left|\boldsymbol{n}\right|=R$, 故 $\kappa\ge\frac{1}{R}$, 即曲率不小于所在球面半径的倒数. $\blacksquare$

(2) 记 $C:=(\frac{1}{\kappa})^{2}+(\frac{1}{\tau}(\frac{1}{\kappa})')^{2}$. 题设 $C$ 为常数. 若 $(\frac{1}{\kappa})'\equiv0$, 则 $\frac{1}{\kappa}$ 为常数, 即 $\kappa$ 为常数, 结论成立. $\blacksquare$ 若 $(\frac{1}{\kappa})'$ 不恒为零, 由**命题 1.10.1 (球面曲线判定)**, 构造辅助向量 $\widetilde{\boldsymbol{r}}:=\boldsymbol{r}+\frac{1}{\kappa}\boldsymbol{n}+\frac{1}{\tau}(\frac{1}{\kappa})'\boldsymbol{b}$. 其导数只剩 $\boldsymbol{b}$ 方向分量 $\frac{\tau}{\kappa}+\frac{\mathrm{d}}{\mathrm{d}s}(\frac{1}{\tau}(\frac{1}{\kappa})')$, 而 $C$ 为常数求导后将其消为零, 故 $\widetilde{\boldsymbol{r}}$ 为常向量, 且 $\left|\boldsymbol{r}-\widetilde{\boldsymbol{r}}\right|^{2}=(\frac{1}{\kappa})^{2}+(\frac{1}{\tau}(\frac{1}{\kappa})')^{2}=C$, 即 $\boldsymbol{r}$ 落在以 $\widetilde{\boldsymbol{r}}$ 为心, 半径 $\sqrt{C}$ 的球面上. $\blacksquare$

## 6.8 (曲线到定点最近点的切向垂直性)

设平面正则曲线 $C:\boldsymbol{r}=\boldsymbol{r}(t)$ 不过 $P_0$ 点, $\boldsymbol{r}(t_0)$ 是 $C$ 与 $P_0$ 距离最近的点, 证明: 向量 $\boldsymbol{r}(t_0)-P_0$ 与 $\boldsymbol{r}'(t_0)$ 垂直.

### 解答 6.8

考虑 $f(t):=\left|\boldsymbol{r}(t)-P_0\right|^{2}=\lang\boldsymbol{r}(t)-P_0,\boldsymbol{r}(t)-P_0\rang$. 由内积求导法则, $f'(t)=2\lang\boldsymbol{r}(t)-P_0,\boldsymbol{r}'(t)\rang$. 因 $C$ 不过 $P_0$, $\boldsymbol{r}(t_0)\ne{}P_{0}$; 又 $\boldsymbol{r}(t_0)$ 是与 $P_0$ 距离最近的点, $f$ 在 $t_0$ 处取极小, 而 $t_0$ 是内点, 故 $f'(t_0)=0$. 于是 $\lang\boldsymbol{r}(t_0)-P_0,\boldsymbol{r}'(t_0)\rang=0$, 即 $\boldsymbol{r}(t_0)-P_0$ 与 $\boldsymbol{r}'(t_0)$ 垂直. $\blacksquare$

## 6.9 (切线或主法线过定点的曲线)

(1) 设 $E^{3}$ 的曲线 $C$ 的所有切线过一个定点, 证明: $C$ 是直线;

(2) 证明: 所有主法线过定点的曲线是圆.

### 解答 6.9

设 $\boldsymbol{r}=\boldsymbol{r}(s)$ 以弧长为参数, 平移坐标使定点为原点.

(1) 对于 $\boldsymbol{r}(s)$, 过点 $\boldsymbol{r}(s)$, 方向 $\boldsymbol{t}(s)$ 的切线方程为 $\boldsymbol{X}(\lambda)=\boldsymbol{r}(s)-\lambda\boldsymbol{t}(s)$. 每点的切线都过原点, 即 $\boldsymbol{r}(s)=\lambda\boldsymbol{t}(s)$. 关于 $s$ 求导, 依据**定义 1.5.6 (空间 Frenet 方程)**, $\boldsymbol{t}=\dot{\boldsymbol{r}}=\lambda'\boldsymbol{t}+\lambda\dot{\boldsymbol{t}}=\lambda'\boldsymbol{t}+\lambda\kappa\boldsymbol{n}$. 比较系数得 $\lambda'=1$ 与 $\lambda\kappa=0$, 故 $\kappa\equiv0$ (否则 $\kappa\ne0$ 得 $\lambda=0$, 与 $\lambda'=1$ 矛盾), 即 $\dot{\boldsymbol{t}}\equiv\boldsymbol0$. $\blacksquare$

(2) 与 (1) 类似, 每点的主法线都过原点, 故存在数量函数 $\lambda(s)$ 使 $\boldsymbol{r}=\lambda\boldsymbol{n}$. 关于 $s$ 求导, 依据**定义 1.5.6 (空间 Frenet 方程)**, $\boldsymbol{t}=\dot{\boldsymbol{r}}=\lambda'\boldsymbol{n}+\lambda\dot{\boldsymbol{n}}=-\lambda\kappa\boldsymbol{t}+\lambda'\boldsymbol{n}+\lambda\tau\boldsymbol{b}$. 比较系数得 $\lambda'=0$, $1=-\lambda\kappa$, $\lambda\tau=0$. 由 $\lambda'=0$ 知 $\lambda$ 为常数, 由 $1=-\lambda\kappa$ 知 $\lambda\ne0$ 且 $\kappa=-\frac1\lambda$, 再由 $\lambda\tau=0$ 得 $\tau\equiv0$. 由**命题 1.6.3 (挠率衡量曲线是否为平面曲线)**, $\boldsymbol{r}$ 是平面曲线; 由**命题 1.7.3 (曲率与挠率均为常数的曲线分类)** (2), 其曲率 $\kappa=\left|\dot{\boldsymbol{t}}\right|=\frac{1}{\left|\lambda\right|}$ 为正常数, 故 $\boldsymbol{r}$ 是半径 $\frac{1}{\kappa}$ 的圆. $\blacksquare$

## 6.10 (反向等距变换下曲线几何量的变化)

设 $T(\boldsymbol{X})=\boldsymbol{X}\boldsymbol{T}+P$ 是 $E^{3}$ 的一个合同 (等距) 变换, $\det{}T=-1$: $T$ 为变换, $\boldsymbol{T}\in{}O(3)$ 为正交矩阵. $\boldsymbol{r}(t)$ 是 $E^{3}$ 的正则曲线, 求曲线 $\widetilde{\boldsymbol{r}}=T\circ\boldsymbol{r}$ 与曲线 $\boldsymbol{r}$ 的弧长参数, 曲率, 挠率间的关系.

### 解答 6.10

由题设 $\widetilde{\boldsymbol{r}}(t)=\boldsymbol{T}\boldsymbol{r}(t)+P$. $\blacksquare$ 弧长参数. 由 $\boldsymbol{T}$ 保内积与长度, $\left|\widetilde{\boldsymbol{r}}'\right|=\left|\boldsymbol{T}\boldsymbol{r}'\right|=\left|\boldsymbol{r}'\right|$, 故 $\left|\frac{\mathrm{d}\widetilde{\boldsymbol{r}}}{\mathrm{d}s}\right|=\left|\frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}s}\right|\equiv1$. 由**命题 1.2.7 (弧长参数的判别)**, $s$ 仍是 $\widetilde{\boldsymbol{r}}$ 的弧长参数, 两曲线用同一弧长参数. $\blacksquare$ 曲率. 记 $\widetilde{\boldsymbol{t}}:=\frac{\mathrm{d}\widetilde{\boldsymbol{r}}}{\mathrm{d}s}=\boldsymbol{T}\boldsymbol{t}$. 由 $\boldsymbol{T}$ 保长度与**定义 1.5.3 (曲率与主法向量)** 中的 $\kappa=\left|\dot{\boldsymbol{t}}\right|$, $\widetilde{\kappa}=\left|\frac{\mathrm{d}\widetilde{\boldsymbol{t}}}{\mathrm{d}s}\right|=\left|\boldsymbol{T}\dot{\boldsymbol{t}}\right|=\left|\dot{\boldsymbol{t}}\right|=\kappa$. $\blacksquare$ 挠率. 由**命题 1.5.10 (一般参数下的曲率与挠率公式)** 中 $\tau=\frac{(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')}{w^{2}}$ 与 $w=\left|\boldsymbol{r}'\wedge\boldsymbol{r}''\right|$: 由 $\widetilde{\boldsymbol{r}}'=\boldsymbol{T}\boldsymbol{r}',\widetilde{\boldsymbol{r}}''=\boldsymbol{T}\boldsymbol{r}'',\widetilde{\boldsymbol{r}}'''=\boldsymbol{T}\boldsymbol{r}'''$ 及 $\boldsymbol{T}$ 保长度得 $\widetilde{w}=w$; 而混合积由行列式对每列的线性性, $(\widetilde{\boldsymbol{r}}',\widetilde{\boldsymbol{r}}'',\widetilde{\boldsymbol{r}}''')=\det(\boldsymbol{T}\boldsymbol{r}',\boldsymbol{T}\boldsymbol{r}'',\boldsymbol{T}\boldsymbol{r}''')=\det\boldsymbol{T}\cdot(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')=-(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')$. 故 $\widetilde{\tau}=-\tau$. $\blacksquare$
