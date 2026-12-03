# week11

> **命题 3.3.3 (Euler 公式)**
> 
> 设 $\boldsymbol{e}_{1},\boldsymbol{e}_{2}$ 是 $S$ 在 $\boldsymbol{r}(u_{0})$ 的单位正交主方向, $k_{1},k_{2}$ 是对应主曲率. 对任意单位切向量 $\boldsymbol{v}\in{}T_{\boldsymbol{r}(u_{0})}S$, 设 $\theta$ 为 $\boldsymbol{v}$ 与 $\boldsymbol{e}_{1}$ 的夹角, 则沿 $\boldsymbol{v}$ 的法曲率为 $k_{n}(\boldsymbol{v})=k_{1}\cos^{2}\theta+k_{2}\sin^{2}\theta$.

> **定义 3.5.2 (脐点)**
> 
> 使 $k_{1}(u)=k_{2}(u)$ 的点 $\boldsymbol{r}(u)$ 称为 $S$ 的脐点; 脐点处公共主曲率 $k\ne0$ 时称圆点, $k=0$ (即 $b_{\alpha\beta}=0$) 时称平点.

> **定理 3.5.7 (曲率线网参数)**
> 
> 在 $S$ 的非脐点附近, 存在参数 $(u^{1},u^{2})$ 使 $\frac{\partial\boldsymbol{r}}{\partial{}u^{\alpha}}$ 是第 $\alpha$ 个主方向, 即坐标曲线是曲率线. 在此参数下 $\mathrm{I}=g_{11}(u)(\mathrm{d}u^{1})^{2}+g_{22}(u)(\mathrm{d}u^{2})^{2}$, $\mathrm{II}=k_{1}(u)g_{11}(u)(\mathrm{d}u^{1})^{2}+k_{2}(u)g_{22}(u)(\mathrm{d}u^{2})^{2}$, 即 $g_{12}=0$, $b_{12}=0$, $b_{\alpha\alpha}=k_{\alpha}g_{\alpha\alpha}$ ($\alpha$ 不求和). 这样的参数称为曲率线网参数.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_{1},k_{2}$. 称 $H:=\frac{k_{1}+k_{2}}{2}$ 为该点的平均曲率, 称 $K:=k_{1}k_{2}$ 为该点的总曲率 (Gauss 曲率).

> **定义 3.8.2 (椭圆点, 双曲点, 抛物点与平点)**
> 
> 设 $\boldsymbol{r}(u_{0})\in{}S$, 主曲率 $k_{1}(u_{0})\le{}k_{2}(u_{0})$. 若 $k_{1}k_{2}>0$ (即 $K>0$), 称 $\boldsymbol{r}(u_{0})$ 为椭圆点; 若 $k_{1}k_{2}<0$ (即 $K<0$), 称它为双曲点; 若 $k_{1}k_{2}=0$ (即 $K=0$), 称它为抛物点, 若更有 $k_{1}=k_{2}=0$ (即 $b_{\alpha\beta}(u_{0})=0$), 称它为平点.

> **推导 4.1.2 (Gauss 方程与 Codazzi 方程)**
> 
> 把运动方程代入 $\partial_{\gamma}\partial_{\beta}\boldsymbol{r}_{\alpha}=\partial_{\beta}\partial_{\gamma}\boldsymbol{r}_{\alpha}$ 并比较系数, 切向部分给出 Gauss 方程 $\partial_{\gamma}\Gamma^{\delta}{}_{\alpha\beta}-\partial_{\beta}\Gamma^{\delta}{}_{\alpha\gamma}+\Gamma^{\varepsilon}{}_{\alpha\beta}\Gamma^{\delta}{}_{\varepsilon\gamma}-\Gamma^{\varepsilon}{}_{\alpha\gamma}\Gamma^{\delta}{}_{\varepsilon\beta}-b_{\alpha\beta}b^{\delta}{}_{\gamma}+b_{\alpha\gamma}b^{\delta}{}_{\beta}=0$, 法向部分给出 Codazzi 方程 $\partial_{\gamma}b_{\alpha\beta}-\partial_{\beta}b_{\alpha\gamma}+\Gamma^{\varepsilon}{}_{\alpha\beta}b_{\varepsilon\gamma}-\Gamma^{\varepsilon}{}_{\alpha\gamma}b_{\varepsilon\beta}=0$.

> **定理 4.2.2 (Gauss 绝妙定理)**
> 
> 曲面的总曲率 $K(u)=k_{1}k_{2}=\frac{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=-\frac{R_{1212}}{\det(g_{\alpha\beta})}$, 只依赖第一基本形式的系数 $(g_{\alpha\beta})$, 与第二基本形式无关; 即总曲率是内蕴量.

> **定义 5.1.1 (全脐曲面)**
> 
> 若曲面 $S$ 上每一点都是脐点 (即 $k_{1}=k_{2}$ 处处成立), 则称 $S$ 为全脐曲面.

> **定理 5.1.2 (全脐曲面必为平面或球面)**
> 
> 全脐曲面一定是平面的一部分或球面的一部分.

> **例 5.7.2 (悬链面 catenoid)**
> 
> 把悬链线 $x^{3}=\ln(x^{2}+\sqrt{(x^{2})^{2}-1})$ $(x^{2}>1)$ 绕 $Ox^{3}$ 轴旋转, 得曲面 $\boldsymbol{r}(t,\theta)=(t\cos\theta,t\sin\theta,\ln(t+\sqrt{t^{2}-1}))$, 称为悬链面; 它在每点平均曲率为零, 是极小曲面 (minimal surface).

> **推导 6.1.1 (曲面上曲线的二阶分解)**
> 
> 设 $S:\boldsymbol{r}=\boldsymbol{r}(u)$ 是参数曲面, 曲线 $\boldsymbol{c}=\boldsymbol{r}(u(s))\subset{}S$ 以弧长 $s$ 参数化, $\boldsymbol{n}$ 为曲面沿 $\boldsymbol{c}$ 的单位法向. 则 $\ddot{\boldsymbol{c}}=(\ddot{u}^{\alpha}+\Gamma^{\alpha}{}_{\varepsilon\tau}\dot{u}^{\varepsilon}\dot{u}^{\tau})\boldsymbol{r}_{\alpha}+b_{\varepsilon\tau}\dot{u}^{\varepsilon}\dot{u}^{\tau}\boldsymbol{n}$, 前一括号为测地曲率向量 $k_{g}\boldsymbol{t}_{g}$, 后一项为法曲率向量 $k_{n}\boldsymbol{n}$; 两部分正交, 故 $\kappa^{2}=k_{g}^{2}+k_{n}^{2}$.

> **推导 6.5.3 (正交网下由 Gauss 方程直接算出 $K$)**
> 
> 在正交网 $g_{12}=0$ 下, 由 Gauss 方程把总曲率写成只含 $g_{\alpha\beta}$ 及其偏导的形式: $K=-\frac{1}{\sqrt{g_{11}g_{22}}}(\partial_2\frac{\partial_2\sqrt{g_{11}}}{\sqrt{g_{22}}}+\partial_1\frac{\partial_1\sqrt{g_{22}}}{\sqrt{g_{11}}})$, 其中 $\partial_\alpha=\partial/\partial{}u^\alpha$.

> **定义 10.4.1 (紧致曲面)**
> 
> 曲面 $\Sigma$ 称为紧致的, 是指 $\Sigma$ 是 $E^3$ 中无边的有界闭集.

> **定理 10.5.1 (紧致曲面上 Gauss 曲率取正的点)**
> 
> 设 $\Sigma$ 是 $E^3$ 中的紧致曲面, 则在 $\Sigma$ 上必有一点 $P_0$, 它的 Gauss 曲率 $K(P_0)>0$.

> **说明 10.7.1 (Euler 示性数)**
> 
> 设 $\Sigma$ 上给定有限三角剖分, 记 $f$ 为三角形的个数, $e$ 为边的个数, $v$ 为顶点的个数, 称 $\chi=f-e+v$ 为 Euler 示性数; 它是拓扑不变量, 与剖分的选取无关.

> **推论 10.8.1 (紧致曲面的 Gauss-Bonnet 公式)**
> 
> 设 $\Sigma$ 是 $E^3$ 的紧致曲面, 则 $\int_\Sigma{}K\,\mathrm{d}A=2\pi\chi(\Sigma)$.

> **说明 10.8.3 (Euler 示性数与亏格)**
> 
> 紧致可定向曲面的 Euler 示性数 $\chi$ 与亏格 $g$ 有关系 $\chi=2(1-g)$; 紧致可定向曲面可按亏格 $g$ 分类, 其中球面的亏格为 $0$.

## 1 (不存在紧致的极小正则曲面)

证明: $\mathbf{R}^{3}$ 中不存在紧致极小正则曲面.

### 解答 1

由**例 5.7.2 (悬链面 catenoid)**, 极小曲面指平均曲率恒为零的曲面, 即 $H\equiv0$. 反设 $\mathbf{R}^{3}$ 中存在紧致的极小正则曲面 $S$. 由**定义 10.4.1 (紧致曲面)**, $S$ 是 $\mathbf{R}^{3}$ 中无边的有界闭集, 因而是 $\mathbf{R}^{3}$ 中的紧致曲面, 由**定理 10.5.1 (紧致曲面上 Gauss 曲率取正的点)**, 存在 $P_0\in{}S$ 使 $K(P_0)>0$.

另一方面, 由**定义 3.6.1 (平均曲率与总曲率)**, 在 $P_0$ 处 $H(P_0)=\frac{k_{1}+k_{2}}{2}=0$, 故 $k_{2}=-k_{1}$, 于是

$$
K(P_0)=k_{1}k_{2}=-k_{1}^{2}\le0,
$$

与 $K(P_0)>0$ 矛盾. 故这样的曲面不存在.

$\blacksquare$

## 2 (距离函数的最大值点是椭圆点)

设 $S\subset\mathbf{R}^{3}$ 是紧致无边界的正则曲面, 固定 $p_{0}\in\mathbf{R}^{3}\setminus{}S$, 定义光滑函数

$$
d(q)=\frac12\|q-p_{0}\|^{2},\quad{}q\in{}S.
$$

由 $S$ 的紧致性, 存在 $q_{0}\in{}S$, 使对任意 $q\in{}S$ 都有 $d(q_{0})\ge{}d(q)$. 证明: $q_{0}$ 是 $S$ 的椭圆点, 即 $S$ 在 $q_{0}$ 处的 Gauss 曲率满足 $K(q_{0})>0$.

### 解答 2

$S$ 紧致而 $d$ 连续, 最大值点 $q_{0}$ 存在. 记 $f:=d$, 它在 $q_{0}$ 处取到 $S$ 上的最大值.

先证 $q_{0}-p_{0}$ 是 $S$ 在 $q_{0}$ 处的法向量. 取 $S$ 在 $q_{0}$ 附近的参数 $\boldsymbol{r}(u)$, $\boldsymbol{r}(u_{0})=q_{0}$. 由 $u_{0}$ 是 $f\circ\boldsymbol{r}$ 的极大值点,

$$
\mathrm{d}(f\circ\boldsymbol{r})(u_{0})=\lang{}q_{0}-p_{0},\boldsymbol{r}_{\alpha}(u_{0})\rang\mathrm{d}u^{\alpha}=0,
$$

即 $q_{0}-p_{0}$ 与 $T_{q_{0}}S$ 的两个基向量正交, 故垂直于切平面. 因 $p_{0}\notin{}S$, 有 $q_{0}-p_{0}\ne\boldsymbol{0}$, 于是 $q_{0}-p_{0}$ 与 $S$ 在 $q_{0}$ 处的单位法向 $\boldsymbol{n}(q_{0})$ 平行: 存在 $\lambda\ne0$ 使

$$
q_{0}-p_{0}=\lambda\boldsymbol{n}(q_{0}).
$$

再证每个切方向的法曲率都与 $\lambda$ 反号. 取 $S$ 上过 $q_{0}$ 的弧长参数曲线 $\gamma(s)$, $\gamma(0)=q_{0}$, 记 $\boldsymbol{v}:=\dot\gamma(0)$. 因 $0$ 是 $s\mapsto{}f(\gamma(s))$ 的极大值点, 而

$$
\frac{\mathrm{d}^{2}}{\mathrm{d}s^{2}}f(\gamma(s))(0)=\lang\ddot\gamma(0),q_{0}-p_{0}\rang+|\dot\gamma(0)|^{2}=\lambda{}k_{n}(\boldsymbol{v})+1,
$$

其中中间一步由 $f(\gamma(s))=\frac12|\gamma(s)-p_{0}|^{2}$ 与 $|\dot\gamma|=1$ 得, 末一步由**推导 6.1.1 (曲面上曲线的二阶分解)** 的法向部分 $k_{n}\boldsymbol{n}$ 得 $k_{n}(\boldsymbol{v})=\lang\ddot\gamma(0),\boldsymbol{n}(q_{0})\rang$. 故

$$
0\ge\lambda{}k_{n}(\boldsymbol{v})+1,\quad\text{即}\quad\lambda{}k_{n}(\boldsymbol{v})\le-1
$$

对 $q_{0}$ 处的每个单位切向量 $\boldsymbol{v}$ 成立.

取 $\boldsymbol{v}$ 为 $q_{0}$ 处的两个单位主方向, 由**命题 3.3.3 (Euler 公式)** ($\theta=0$ 与 $\theta=\frac{\pi}{2}$), 相应的法曲率就是主曲率 $k_{1},k_{2}$, 故 $\lambda{}k_{1}\le-1$, $\lambda{}k_{2}\le-1$. 这两式说明 $k_{1},k_{2}$ 都与 $\lambda$ 反号, 从而互相同号, 并且 $|k_{\alpha}|\ge\frac{1}{|\lambda|}$ ($\alpha=1,2$). 由**定义 3.6.1 (平均曲率与总曲率)**,

$$
K(q_{0})=k_{1}k_{2}=|k_{1}k_{2}|\ge\frac{1}{\lambda^{2}}>0.
$$

由**定义 3.8.2 (椭圆点, 双曲点, 抛物点与平点)**, $q_{0}$ 是 $S$ 的椭圆点.

$\blacksquare$

## 3 (紧致连通全脐正则曲面是圆球面)

证明紧致连通全脐正则曲面一定是圆球面.

### 解答 3

由**定义 5.1.1 (全脐曲面)**, $S$ 上每点 $k_{1}=k_{2}$, 记公共主曲率为 $k$. 由**定义 3.6.1 (平均曲率与总曲率)**, $K=k^{2}\ge0$.

先看每一片坐标邻域的形状. 每片都是全脐曲面, 由**定理 5.1.2 (全脐曲面必为平面或球面)**, 它是平面的一部分或球面的一部分; 其证明同时给出该片上的单位法向 $\boldsymbol{n}$, 常数 $k$ 与常向量 $\boldsymbol{c}$, 使 $\boldsymbol{n}+k\boldsymbol{r}=\boldsymbol{c}$: $k=0$ 时该片落在平面 $\lang\boldsymbol{x},\boldsymbol{n}\rang=\lang\boldsymbol{c},\boldsymbol{n}\rang$ 内, $k\ne0$ 时该片落在球面 $|\boldsymbol{x}-\frac{\boldsymbol{c}}{k}|=\frac{1}{|k|}$ 上.

再证所有这些片落在同一张平面或同一个球面上. 再由**定理 4.2.2 (Gauss 绝妙定理)**, $K$ 由 $(g_{\alpha\beta})$ 光滑地给出, 特别地连续; 它在每片上恒等于常数 $k^{2}$, 即局部为常值, 而 $S$ 连通, 故 $K$ 在 $S$ 上是同一个常数 $c^{2}$ ($c\ge0$). 于是所有片或是平面片, 或是以 $\frac{1}{c}$ 为半径的球面片.

相邻两片的公共部分是 $S$ 的非空开子集. 若它们是平面片, 两个平面都含这个开子集, 故是同一张平面; 若它们是球面片, 两个半径同为 $\frac{1}{c}$ 的球面都含这个开子集, 故是同一个球面. 沿 $S$ 的连通性逐片传递, 知全部片落在同一张平面 $P$ 内或同一个球面 $\Sigma$ 上.

最后定出 $S$ 本身. 无论何种情形, $S$ 的每点都有一个落在 $S$ 内的邻域是 $P$ 或 $\Sigma$ 上的曲面片, 故 $S$ 是 $P$ 或 $\Sigma$ 的开子集; 又 $S$ 紧致, 由**定义 10.4.1 (紧致曲面)** 它是有界闭集, 故 $S$ 是 $P$ 或 $\Sigma$ 的闭子集. $P$ 与 $\Sigma$ 都连通, 于是 $S$ 等于 $P$ 或等于 $\Sigma$.

$S$ 有界, 不能等于无界的平面 $P$, 故 $S=\Sigma$, 即 $S$ 是以 $\frac{1}{c}$ 为半径的圆球面.

$\blacksquare$

## 4 (非球面的紧致可定向曲面上 Gauss 曲率变号)

设 $S$ 是 $\mathbf{R}^{3}$ 中紧致连通可定向的正则曲面, 且不同胚于球面. 证明 $S$ 上存在 Gauss 曲率分别为正, 负和零的点.

### 解答 4

记 $\chi(S)$ 为 $S$ 的 Euler 示性数 (**说明 10.7.1 (Euler 示性数)**), $g$ 为 $S$ 的亏格. 由**说明 10.8.3 (Euler 示性数与亏格)**, 紧致可定向曲面的 $\chi$ 与亏格满足 $\chi=2(1-g)$, 且这类曲面按亏格分类, 球面的亏格为 $0$; 因 $S$ 不同胚于球面, $g\ge1$, 故

$$
\chi(S)=2(1-g)\le0.
$$

先看 $K>0$ 的点. $S$ 紧致, 由**定理 10.5.1 (紧致曲面上 Gauss 曲率取正的点)**, 存在 $P_{1}\in{}S$ 使 $K(P_{1})>0$.

$\blacksquare$

再看 $K=0$ 的点. 反设 $K$ 在 $S$ 上处处不为零. 由**定理 4.2.2 (Gauss 绝妙定理)**, $K$ 是 $(g_{\alpha\beta})$ 的光滑函数, 特别地连续; 又 $S$ 连通, 故 $K$ 在 $S$ 上不变号. 上面已有一点使 $K>0$, 故 $K>0$ 处处成立. 于是被积函数 $K\,\mathrm{d}A$ 在 $S$ 上处处为正, 由**推论 10.8.1 (紧致曲面的 Gauss-Bonnet 公式)**,

$$
\int_{S}K\,\mathrm{d}A=2\pi\chi(S)\le0,
$$

而左端是正函数在正测度集上的积分, 必为正, 矛盾. 故存在 $P_{2}\in{}S$ 使 $K(P_{2})=0$.

$\blacksquare$

最后看 $K<0$ 的点. 反设 $K\ge0$ 在 $S$ 上处处成立. 若 $\chi(S)<0$, 由**推论 10.8.1 (紧致曲面的 Gauss-Bonnet 公式)** 得 $\int_{S}K\,\mathrm{d}A=2\pi\chi(S)<0$, 与 $K\ge0$ 矛盾. 若 $\chi(S)=0$, 则 $\int_{S}K\,\mathrm{d}A=0$; 而 $K$ 连续非负, 故 $K\equiv0$, 与上一段 $K(P_{1})>0$ 矛盾. 两种情形都不可能, 故存在 $P_{3}\in{}S$ 使 $K(P_{3})<0$.

$\blacksquare$

## 5 (平均曲率最大与 Gauss 曲率最小不能同时取得)

设 $S\subset\mathbf{R}^{3}$ 是正则曲面, 其 Gauss 曲率 $K$ 处处为正, 且 $S$ 上没有脐点. 选取单位法向, 使平均曲率 $H=\frac{k_{1}+k_{2}}{2}>0$, 其中 $k_{1},k_{2}$ 为主曲率. 证明: 不存在一点 $p\in{}S$, 使得平均曲率 $H$ 在 $p$ 处取得最大值, 同时 Gauss 曲率 $K$ 在 $p$ 处取得最小值.

### 解答 5

反设存在这样的 $p$. 由**定义 3.5.2 (脐点)**, $S$ 上没有脐点即 $k_{1}\ne{}k_{2}$ 处处成立; 由 $K=k_{1}k_{2}>0$ 知二者同号, 再由 $H>0$ 知二者同为正, 以下约定 $k_{1}<{}k_{2}$.

先证 $p$ 处两个主曲率的梯度都为零. 由**定义 3.6.1 (平均曲率与总曲率)**, $H=\frac{k_{1}+k_{2}}{2}$, $K=k_{1}k_{2}$. $H$ 在 $p$ 取最大值, $K$ 在 $p$ 取最小值, 故对每个切向量 $\boldsymbol{X}$,

$$
\mathrm{d}K(\boldsymbol{X})=k_{2}\,\mathrm{d}k_{1}(\boldsymbol{X})+k_{1}\,\mathrm{d}k_{2}(\boldsymbol{X})=0,\quad\mathrm{d}H(\boldsymbol{X})=\frac{\mathrm{d}k_{1}(\boldsymbol{X})+\mathrm{d}k_{2}(\boldsymbol{X})}{2}=0.
$$

第二式给 $\mathrm{d}k_{2}(\boldsymbol{X})=-\mathrm{d}k_{1}(\boldsymbol{X})$, 代入第一式得 $(k_{2}-k_{1})\mathrm{d}k_{1}(\boldsymbol{X})=0$; 因 $k_{2}\ne{}k_{1}$, 得 $\mathrm{d}k_{1}(\boldsymbol{X})=0$, 从而 $\mathrm{d}k_{2}(\boldsymbol{X})=0$. 由 $\boldsymbol{X}$ 的任意性, $\nabla{}k_{1}(p)=\nabla{}k_{2}(p)=0$.

再取 $p$ 邻域上的曲率线网参数. 由**定理 3.5.7 (曲率线网参数)**, 可设

$$
\mathrm{I}=E(\mathrm{d}u^{1})^{2}+G(\mathrm{d}u^{2})^{2},\quad\mathrm{II}=k_{1}E(\mathrm{d}u^{1})^{2}+k_{2}G(\mathrm{d}u^{2})^{2},
$$

即 $g_{12}=0$, $b_{12}=0$, $b_{11}=k_{1}E$, $b_{22}=k_{2}G$. 记 $\partial_{\alpha}=\partial/\partial{}u^{\alpha}$. 在**推导 4.1.2 (Gauss 方程与 Codazzi 方程)** 的 Codazzi 方程中取 $(\alpha,\beta,\gamma)=(1,1,2)$, 并用正交网下的 Christoffel 符号 $\Gamma^{2}{}_{11}=-\frac{\partial_{2}E}{2G}$, $\Gamma^{1}{}_{12}=\frac{\partial_{2}E}{2E}$:

$$
\partial_{2}b_{11}+\Gamma^{2}{}_{11}b_{22}-\Gamma^{1}{}_{12}b_{11}=\partial_{2}(k_{1}E)-\frac{\partial_{2}E}{2G}\cdot{}k_{2}G-\frac{\partial_{2}E}{2E}\cdot{}k_{1}E
=(\partial_{2}k_{1})E+\frac{k_{1}-k_{2}}{2}\partial_{2}E=0,
$$

即

$$
(\partial_{2}k_{1})E=\frac{k_{2}-k_{1}}{2}\partial_{2}E.\tag{A}
$$

同法取 $(\alpha,\beta,\gamma)=(2,2,1)$, 用 $\Gamma^{1}{}_{22}=-\frac{\partial_{1}G}{2E}$, $\Gamma^{2}{}_{21}=\frac{\partial_{1}G}{2G}$, 得

$$
\partial_{1}b_{22}+\Gamma^{1}{}_{22}b_{11}-\Gamma^{2}{}_{21}b_{22}=(\partial_{1}k_{2})G+\frac{k_{2}-k_{1}}{2}\partial_{1}G=0,
$$

即

$$
(\partial_{1}k_{2})G=\frac{k_{1}-k_{2}}{2}\partial_{1}G.\tag{B}
$$

由 $\nabla{}k_{1}(p)=\nabla{}k_{2}(p)=0$ 与 (A)(B), 在 $p$ 处 $\partial_{2}E=\partial_{1}G=0$. $u^{1}$ 与 $u^{2}$ 可分别作单变量重参数化, 曲率线网与正交性不变, 故不妨设 $p$ 处 $E=G=1$ 且 $\partial_{1}E=\partial_{1}G=\partial_{2}E=\partial_{2}G=0$, 于是 $p$ 处 $g_{\alpha\beta}=\delta_{\alpha\beta}$.

把 (A) 关于 $u^{2}$ 再求导, (B) 关于 $u^{1}$ 再求导, 在 $p$ 处用 $\partial_{2}E=\partial_{1}G=0$ 与 $E=G=1$:

$$
\partial_{2}^{2}k_{1}=\frac{k_{2}-k_{1}}{2}\partial_{2}^{2}E,\tag{C}
$$

$$
\partial_{1}^{2}k_{2}=\frac{k_{1}-k_{2}}{2}\partial_{1}^{2}G.\tag{D}
$$

由**推导 6.5.3 (正交网下由 Gauss 方程直接算出 $K$)** 并在 $p$ 处取 $\sqrt{g_{11}g_{22}}=1$, $\partial_{2}\sqrt{g_{11}}=\partial_{1}\sqrt{g_{22}}=0$, 得

$$
K=-(\partial_{2}^{2}\sqrt{g_{11}}+\partial_{1}^{2}\sqrt{g_{22}})=-\frac{\partial_{2}^{2}E+\partial_{1}^{2}G}{2},
$$

即 $\partial_{1}^{2}G=-2K-\partial_{2}^{2}E$. 代入 (D) 并与 (C) 比较:

$$
\partial_{1}^{2}k_{2}=\frac{k_{2}-k_{1}}{2}(2K+\partial_{2}^{2}E)=\partial_{2}^{2}k_{1}+(k_{2}-k_{1})K.\tag{E}
$$

最后比较两个 Hessian. 记 $\boldsymbol{A}:=(\partial_{\alpha}\partial_{\beta}k_{1})(p)$, $\boldsymbol{B}:=(\partial_{\alpha}\partial_{\beta}k_{2})(p)$; 因 $p$ 处梯度为零且 $g_{\alpha\beta}=\delta_{\alpha\beta}$, 协变 Hessian 与该二阶偏导矩阵相同. $H$ 在 $p$ 取最大值, 故 Hessian 半负定; $K$ 在 $p$ 取最小值, 故 Hessian 半正定. 由 $\partial_{\alpha}\partial_{\beta}K=k_{2}\partial_{\alpha}\partial_{\beta}k_{1}+k_{1}\partial_{\alpha}\partial_{\beta}k_{2}$ (一次项为零), 即得

$$
\boldsymbol{S}:=\boldsymbol{A}+\boldsymbol{B}\preceq0,\quad\boldsymbol{T}:=k_{2}\boldsymbol{A}+k_{1}\boldsymbol{B}\succeq0,
$$

其中 $\preceq0$ 表半负定, $\succeq0$ 表半正定.

(E) 的 $(1,1)$ 元就是 $\boldsymbol{B}_{11}=\boldsymbol{A}_{22}+(k_{2}-k_{1})K$. 令 $\boldsymbol{D}:=\boldsymbol{B}-\boldsymbol{A}$, $D_{0}:=\frac{k_{2}-k_{1}}{2}>0$, 则 $\boldsymbol{A}=\frac{\boldsymbol{S}-\boldsymbol{D}}{2}$, $\boldsymbol{B}=\frac{\boldsymbol{S}+\boldsymbol{D}}{2}$, 从而

$$
\boldsymbol{T}=k_{2}\frac{\boldsymbol{S}-\boldsymbol{D}}{2}+k_{1}\frac{\boldsymbol{S}+\boldsymbol{D}}{2}=H\boldsymbol{S}-D_{0}\boldsymbol{D}.
$$

由 $\boldsymbol{T}\succeq0$ 得 $D_{0}\boldsymbol{D}\preceq{}H\boldsymbol{S}$; 由 $\boldsymbol{S}\preceq0$ 得 $\boldsymbol{S}_{11}\le0$, $\boldsymbol{S}_{22}\le0$; 于是

$$
\boldsymbol{D}_{11}\le\frac{H}{D_{0}}\boldsymbol{S}_{11},\quad\boldsymbol{D}_{22}\le\frac{H}{D_{0}}\boldsymbol{S}_{22}.
$$

把 $\boldsymbol{B}_{11}=\boldsymbol{A}_{22}+(k_{2}-k_{1})K$ 用 $\boldsymbol{S},\boldsymbol{D}$ 写出:

$$
\boldsymbol{S}_{11}+\boldsymbol{D}_{11}=\boldsymbol{S}_{22}-\boldsymbol{D}_{22}+2(k_{2}-k_{1})K.\tag{F}
$$

左端

$$
\boldsymbol{S}_{11}+\boldsymbol{D}_{11}\le(1+\frac{H}{D_{0}})\boldsymbol{S}_{11}=\frac{2k_{2}}{k_{2}-k_{1}}\boldsymbol{S}_{11}\le0,
$$

右端

$$
\boldsymbol{S}_{22}-\boldsymbol{D}_{22}+2(k_{2}-k_{1})K\ge(1-\frac{H}{D_{0}})\boldsymbol{S}_{22}+2(k_{2}-k_{1})K=-\frac{2k_{1}}{k_{2}-k_{1}}\boldsymbol{S}_{22}+2(k_{2}-k_{1})K>0,
$$

其中第一式用了 $\boldsymbol{S}_{11}\le0$ 与 $\frac{2k_{2}}{k_{2}-k_{1}}>0$, 第二式用了 $\boldsymbol{S}_{22}\le0$, $\frac{2k_{1}}{k_{2}-k_{1}}>0$ 与 $K>0$. 两式与 (F) 矛盾, 故不存在这样的 $p$.

$\blacksquare$
