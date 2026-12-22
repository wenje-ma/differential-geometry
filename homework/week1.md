# week1

## 1 (向量值函数的模长与方向判据)

设 $\boldsymbol{a}(t)$ 是向量值函数, 证明:

(1) $|\boldsymbol{a}|$ 为常数当且仅当 $\lang\boldsymbol{a}(t),\boldsymbol{a}'(t)\rang=0$;

(2) $\boldsymbol{a}(t)$ 的方向不变当且仅当 $\boldsymbol{a}(t)\wedge\boldsymbol{a}'(t)=\boldsymbol0$.

## 思路

(1) 对 $|\boldsymbol{a}|^{2}=\lang\boldsymbol{a},\boldsymbol{a}\rang$ 求导, 得 $2\lang\boldsymbol{a},\boldsymbol{a}'\rang$; $|\boldsymbol{a}|$ 为常数等价于导数为零, 内积即为零.

(2) 方向不变即 $\boldsymbol{a}(t)=\lambda(t)\boldsymbol{u}$, 其中 $\boldsymbol{u}$ 为固定单位向量; 求导后 $\boldsymbol{a}\wedge\boldsymbol{a}'=\lambda\lambda'(\boldsymbol{u}\wedge\boldsymbol{u})=\boldsymbol0$. 反之, 外积为零说明 $\boldsymbol{a}$ 与 $\boldsymbol{a}'$ 共线, 单位向量 $\boldsymbol{u}=\boldsymbol{a}/|\boldsymbol{a}|$ 的导数沿 $\boldsymbol{a}$ 方向, 故 $\boldsymbol{u}'$ 与 $\boldsymbol{u}$ 正交又共线, 从而 $\boldsymbol{u}'=\boldsymbol0$, 方向固定.

## 2 (光滑曲线弧长的积分公式与直线最短性)

(1) 设 $\boldsymbol\alpha:I\to{}E^{3}$ 是连续曲线, 以及 $[a,b]$ 是包含在 $I$ 中的闭区间. 对于 $[a,b]$ 的任意划分 $P:a=t_0<{}t_1<\dots<{}t_n=b$, 定义 $L(\boldsymbol\alpha,P):=\sum_{i=1}^n|\boldsymbol\alpha(t_i)-\boldsymbol\alpha(t_{i-1})|$. 定义曲线 $\boldsymbol\alpha$ 从 $a$ 到 $b$ 的弧长 $L(\boldsymbol\alpha,[a,b])$ 为对所有划分 $P$ 的上确界, 即 $L(\boldsymbol\alpha,[a,b]):=\sup_PL(\boldsymbol\alpha,P)$. 证明: 若 $\boldsymbol\alpha:I\to{}E^{3}$ 是光滑曲线, 则 $L(\boldsymbol\alpha,[a,b])=\int_a^b|\boldsymbol\alpha'(t)|dt$.

(2) 证明 $E^{3}$ 中任何两点之间直线最短.

## 思路

(1) 对每段差商用微分中值定理写成 $\boldsymbol{\alpha}(t_i)-\boldsymbol{\alpha}(t_{i-1})=\boldsymbol{\alpha}'(\xi_i)\Delta t_i+o(\Delta t_i)$, 代入折线和得 Riemann 和; 光滑条件下余项一致趋于零, 划分加细后上确界收敛到 $\int_a^b|\boldsymbol{\alpha}'(t)|dt$. 反向不等式由 $|\boldsymbol{\alpha}(t_i)-\boldsymbol{\alpha}(t_{i-1})|\le\int_{t_{i-1}}^{t_i}|\boldsymbol{\alpha}'(t)|dt$ 对任意划分求和得到.

(2) 任取连接两端点的曲线, 其弧长 $\int_a^b|\boldsymbol{\alpha}'|dt\ge\left|\int_a^b\boldsymbol{\alpha}'dt\right|=|\boldsymbol{\alpha}(b)-\boldsymbol{\alpha}(a)|$, 等号在 $\boldsymbol{\alpha}'$ 与端点差向量同向时取得, 即直线段.

## 4 (曲率与挠率的计算)

曲率和挠率的计算. 求下列曲线的曲率和挠率:

(1) $\boldsymbol{r}(t)=(a\cosh{}t,a\sinh{}t,bt)$ ($a>0$).

(3) $\boldsymbol{r}(t)=(a(1-\sin{}t),a(1-\cos{}t),bt)$ ($a>0$).

## 思路

按一般参数公式直接代入: $\kappa=|\boldsymbol{r}'\wedge\boldsymbol{r}''|/|\boldsymbol{r}'|^{3}$, $\tau=(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')/|\boldsymbol{r}'\wedge\boldsymbol{r}''|^{2}$. 先算一阶、二阶、三阶导, 求外积模长与混合积; 两题均为圆柱螺线型 (第三分量线性, 前两分量为平面曲线), 可先估计 $\tau$ 为常数.

## 5 (球面曲线的刻画与曲率下界)

球面曲线为像集落在 $E^{3}$ 中某个球面上的曲线.

(1) 球面曲线的曲率一定大于等于 $\frac{1}{R}$, 其中 $R$ 为曲线所在球面的半径.

(2) 球面曲线的刻画. 证明: 满足条件 $(\frac{1}{\kappa})^{2}+[\frac{1}{\tau}\frac{d}{ds}(\frac{1}{\kappa})]^{2}=$ 常数的曲线, 或者是球面曲线, 或者 $\kappa$ 是常数.

## 思路

(1) 设球心为 $\boldsymbol{c}$, 半径 $R$, 则 $|\boldsymbol{\alpha}(s)-\boldsymbol{c}|^{2}=R^{2}$; 两次求导后, 一次给出 $\lang\boldsymbol{\alpha}-\boldsymbol{c},\boldsymbol{t}\rang=0$, 二次给出 $1=\kappa\lang\boldsymbol{\alpha}-\boldsymbol{c},\boldsymbol{n}\rang$, 故 $1=\kappa\langle\boldsymbol{\alpha}-\boldsymbol{c},\boldsymbol{n}\rangle\le\kappa|\boldsymbol{\alpha}-\boldsymbol{c}|=\kappa R$, 即 $\kappa\ge1/R$.

(2) 球面曲线存在常向量 $\boldsymbol{c}$ 与常数 $R$, 使 $\boldsymbol{\alpha}-\boldsymbol{c}=R\boldsymbol{n}+\lambda\boldsymbol{b}$; 对该式求导并代入 Frenet 方程, 比较 $\boldsymbol{t},\boldsymbol{n},\boldsymbol{b}$ 三方向分量, 得 $R=-1/\kappa$, $\lambda=-\frac{1}{\tau}\frac{d}{ds}(1/\kappa)$; 常数条件 $|\boldsymbol{\alpha}-\boldsymbol{c}|^{2}=R^{2}+\lambda^{2}$ 即题中等式. 反之, 若该平方和为常数, 反推上式各分量满足 Frenet 方程, 构造出球心; 当 $\kappa$ 为常数时退化为圆柱螺线情形, 不属于球面曲线.

## 6.8 (曲线到定点最近点的切向垂直性)

设平面正则曲线 $C:\boldsymbol{r}=\boldsymbol{r}(t)$ 不过 $P_0$ 点, $\boldsymbol{r}(t_0)$ 是 $C$ 与 $P_0$ 距离最近的点, 证明: 向量 $\boldsymbol{r}(t_0)-P_0$ 与 $\boldsymbol{r}'(t_0)$ 垂直.

## 思路

距离平方 $f(t)=|\boldsymbol{r}(t)-P_0|^{2}$ 在 $t_0$ 取局部极小, 故 $f'(t_0)=2\lang\boldsymbol{r}(t_0)-P_0,\boldsymbol{r}'(t_0)\rang=0$, 即两向量垂直; 正则性保证 $\boldsymbol{r}'(t_0)\ne\boldsymbol0$.

## 6.9 (切线或主法线过定点的曲线)

(1) 设 $E^{3}$ 的曲线 $C$ 的所有切线过一个定点, 证明: $C$ 是直线;

(2) 证明: 所有主法线过定点的曲线是圆.

## 思路

(1) 设定点为 $\boldsymbol{p}$, 切线过 $\boldsymbol{p}$ 即存在 $\lambda(s)$ 使 $\boldsymbol{\alpha}(s)-\boldsymbol{p}=\lambda(s)\boldsymbol{t}(s)$; 对 $s$ 求导, 左边为 $\boldsymbol{t}$, 右边为 $\lambda'\boldsymbol{t}+\lambda\kappa\boldsymbol{n}$, 比较 $\boldsymbol{n}$ 方向得 $\lambda\kappa=0$, 正则性下 $\lambda\ne0$, 故 $\kappa=0$, 曲线为直线.

(2) 主法线过定点即存在 $\lambda(s)$ 使 $\boldsymbol{\alpha}(s)-\boldsymbol{p}=\lambda(s)\boldsymbol{n}(s)$; 求导后代入 Frenet 方程, 比较 $\boldsymbol{t},\boldsymbol{b}$ 方向: $\boldsymbol{t}$ 方向给出 $1=-\lambda\kappa$, $\boldsymbol{b}$ 方向给出 $0=\lambda\tau$, 故 $\tau=0$ 为平面曲线, 且 $\lambda=-1/\kappa$ 为常数关系; 再由 $\boldsymbol{n}$ 方向分量得 $\lambda'=0$, 从而 $\kappa$ 为常数, 平面常曲率曲线为圆.

## 6.10 (反向等距变换下曲线几何量的变化)

设 $T(\boldsymbol{X})=\boldsymbol{X}\boldsymbol{T}+P$ 是 $E^{3}$ 的一个合同 (等距) 变换, $\det{}T=-1$: $T$ 为变换, $\boldsymbol{T}\in{}O(3)$ 为正交矩阵. $\boldsymbol{r}(t)$ 是 $E^{3}$ 的正则曲线, 求曲线 $\tilde{\boldsymbol{r}}=T\circ\boldsymbol{r}$ 与曲线 $\boldsymbol{r}$ 的弧长参数, 曲率, 挠率间的关系.

## 思路

正交矩阵保持内积与模长: $\tilde{\boldsymbol{r}}'=\boldsymbol{r}'\boldsymbol{T}$, $|\tilde{\boldsymbol{r}}'|=|\boldsymbol{r}'|$, 故弧长参数不变. 曲率只依赖外积模长与一阶导模长, 正交变换下外积满足 $\tilde{\boldsymbol{a}}\wedge\tilde{\boldsymbol{b}}=(\boldsymbol{a}\wedge\boldsymbol{b})\boldsymbol{T}\det\boldsymbol{T}$, 模长不变, 故 $\tilde{\kappa}=\kappa$. 挠率由混合积给出, 混合积在 $\det\boldsymbol{T}=-1$ 的反向正交变换下变号, 故 $\tilde{\tau}=-\tau$; 弧长、曲率在正向与反向等距下均不变.

