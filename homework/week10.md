# week10

> **定义 2.1.1 (参数曲面)**
> 
> 设 $D\subset{}E^2$ 是平面区域, $\boldsymbol{r}:D\to{}E^3$ 是 $C^k$ 映射, $\boldsymbol{r}_\alpha:=\partial\boldsymbol{r}/\partial{}u^\alpha$; 若处处 $\boldsymbol{r}_1\wedge\boldsymbol{r}_2\ne\boldsymbol0$, 则称 $\boldsymbol{r}(D)\subset{}E^3$ 是一张正则 $C^k$ 参数曲面, $(u^1,u^2)$ 称为曲面的坐标参数.

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\mathrm{I}:=\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{r}\rang=g_{\alpha\beta}\mathrm{d}u^\alpha\mathrm{d}u^\beta$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\boldsymbol{r}_\alpha,\boldsymbol{r}_\beta\rang$; 它给出切向量长度的平方, 特别地 $g_{22}=\lvert\boldsymbol{r}_2\rvert^2>0$.

> **定义 6.2.1 (测地线)**
> 
> 设曲线 $C=\boldsymbol{c}(s)\subset{}S$ 以弧长参数化; 若其测地曲率 $k_g\equiv0$, 则称 $C$ 是曲面 $S$ 上的一条测地线.

> **推导 6.5.3 (正交网下由 Gauss 方程直接算出 $K$)**
> 
> 在正交网 $g_{12}=0$ 下, 由 Gauss 方程把总曲率写成只含 $g_{\alpha\beta}$ 及其偏导的形式: $K=-\frac{1}{\sqrt{g_{11}g_{22}}}(\partial_2\frac{\partial_2\sqrt{g_{11}}}{\sqrt{g_{22}}}+\partial_1\frac{\partial_1\sqrt{g_{22}}}{\sqrt{g_{11}}})$, 其中 $\partial_\alpha=\partial/\partial{}u^\alpha$.

> **说明 6.5.4 ($\int_{\partial{}D}\mathrm{d}\alpha$ 的取值)**
> 
> 设 $D$ 是单连通区域, 沿 $\partial{}D$ 正向前进时 $D$ 在左侧; 若 $\partial{}D=C_1\cup\cdots\cup{}C_n$ 分段光滑, 从 $C_i$ 到 $C_{i+1}$ 的外角 (即沿正向走过该顶点时切向转过的有向角) 为 $\alpha_i$, 则 $\int_{\partial{}D}\mathrm{d}\alpha+\sum_{i=1}^n\alpha_i=2\pi$.

> **定理 6.5.5 (Gauss-Bonnet 定理)**
> 
> 设 $S$ 是参数化曲面, $D\subset{}S$ 是单连通区域, $\partial{}D$ 是分段光滑闭曲线 (沿正向前进时 $D$ 在左侧), $\alpha_i$ 是 $\partial{}D$ 在顶点处的外角, 则 $\int_DK\,\mathrm{d}A+\int_{\partial{}D}k_g\,\mathrm{d}s+\sum_{i=1}^n\alpha_i=2\pi$.

> **定义 10.1.1 (光滑曲面)**
> 
> $\Sigma=\bigcup_{\alpha\in\Lambda}\Sigma_\alpha$ 称为 $E^3$ 中的光滑曲面, 若每片 $\Sigma_\alpha$ 是曲面片 (即有参数区域 $D_\alpha$ 与光滑的一一映射 $\boldsymbol{r}_\alpha:D_\alpha\to{}E^3$ 使 $\Sigma_\alpha=\boldsymbol{r}_\alpha(D_\alpha)$ 且 $\boldsymbol{r}_\alpha$ 的两个坐标切向量外积不为零), 且相邻两片的重叠部分仍是曲面片, 拼接映射 $\boldsymbol{r}_\beta^{-1}\circ\boldsymbol{r}_\alpha$ 可微.

> **例 10.2.2 (圆柱面)**
> 
> 圆柱面 $x^2+y^2=1$ 分成 $\Sigma_1=\{x<1\}$ 与 $\Sigma_2=\{x>-1\}$, 分别用 $\boldsymbol{r}_1(\theta,u)=(\cos\theta,\sin\theta,u)$ $(0<\theta<2\pi)$ 与 $\boldsymbol{r}_2(\varphi,v)=(\cos\varphi,\sin\varphi,v)$ $(-\pi<\varphi<\pi)$ 参数化, 两块重叠处的拼接为 $\varphi=\theta$ 或 $\varphi=\theta-2\pi$.

## 1.16 (第一基本形式中 $G$ 的二阶展开)

设曲面的第一基本形式为

$$
\mathrm{I}=\mathrm{d}u^2+G(u,v)\mathrm{d}v^2,
$$

且 $G(0,v)=1$, $G_u(0,v)=0$. 证明:

$$
G(u,v)=1-u^2K(0,v)+o(u^2)\quad(u\to0),
$$

其中 $K$ 是曲面的 Gauss 曲率.

### 解答 1.16

记 $\varphi(u,v):=\sqrt{G(u,v)}$. 由**定义 2.3.1 (第一基本形式)**, $g_{11}=1$, $g_{12}=0$, $g_{22}=G=\lvert\boldsymbol{r}_2\rvert^2>0$, 故 $\varphi$ 光滑且处处为正.

题设的 $\mathrm{I}$ 是正交网 ($g_{12}=0$), 由**推导 6.5.3 (正交网下由 Gauss 方程直接算出 $K$)**

$$
K=-\frac{1}{\sqrt{g_{11}g_{22}}}(\partial_2\frac{\partial_2\sqrt{g_{11}}}{\sqrt{g_{22}}}+\partial_1\frac{\partial_1\sqrt{g_{22}}}{\sqrt{g_{11}}}).
$$

本题 $\sqrt{g_{11}}=1$ 是常数, 故 $\partial_2\sqrt{g_{11}}=0$; 又 $\sqrt{g_{22}}=\varphi$ 且 $\sqrt{g_{11}}=1$, 故 $\sqrt{g_{11}g_{22}}=\varphi$, 代入上式得

$$
K=-\frac{1}{\varphi}\partial_1(\partial_1\varphi)=-\frac{\varphi_{uu}}{\varphi},
$$

即 $\varphi_{uu}=-K\varphi$.

题设的两个初值条件化为

$$
\varphi(0,v)=\sqrt{G(0,v)}=1,\quad\varphi_u(0,v)=\frac{G_u(0,v)}{2\sqrt{G(0,v)}}=0.
$$

固定 $v$, 对 $\varphi$ 关于 $u$ 用带积分余项的 Taylor 公式 (把 $\varphi_{uu}$ 积两次),

$$
\varphi(u,v)=\varphi(0,v)+u\,\varphi_u(0,v)+\int_0^u(u-t)\varphi_{uu}(t,v)\mathrm{d}t=1-\int_0^u(u-t)K(t,v)\varphi(t,v)\mathrm{d}t.
$$

记 $\varepsilon(t,v):=K(t,v)\varphi(t,v)-K(0,v)$. 因 $K$ 与 $\varphi$ 都光滑, $t\to0$ 时 $\varepsilon(t,v)\to0$, 且

$$
\lvert\int_0^u(u-t)\varepsilon(t,v)\mathrm{d}t\rvert\le\frac{u^2}{2}\sup_{0\le{}t\le\lvert{}u\rvert}\lvert\varepsilon(t,v)\rvert=o(u^2),
$$

末一步因为 $u\to0$ 时右端的上确界趋于 $\lvert\varepsilon(0,v)\rvert=0$. 故

$$
\int_0^u(u-t)K(t,v)\varphi(t,v)\mathrm{d}t=\int_0^u(u-t)K(0,v)\mathrm{d}t+\int_0^u(u-t)\varepsilon(t,v)\mathrm{d}t=\frac{u^2}{2}K(0,v)+o(u^2),
$$

代入上面对 $\varphi$ 的表达式,

$$
\varphi(u,v)=1-\frac{u^2}{2}K(0,v)+o(u^2).
$$

最后平方. 记 $a:=K(0,v)$, 由 $\varphi=1-\frac{a}{2}u^2+o(u^2)$ 得 $1-\varphi=\frac{a}{2}u^2+o(u^2)$, 于是

$$
G=\varphi^2=(1-\frac{a}{2}u^2+o(u^2))^2=1-a{}u^2+o(u^2)=1-u^2K(0,v)+o(u^2).
$$

$\blacksquare$

## 1.21 (负曲率曲面上测地线不再相交)

设 $\boldsymbol{r}:D\to{}E^3$ 是一张曲面, $D$ 是单连通区域, $\boldsymbol{r}$ 的 Gauss 曲率 $K<0$. 证明: 从 $D$ 内一点出发的两条测地线不会相交于 $D$ 内另一点.

### 解答 1.21

反设存在 $P\in{}D$ 与两条测地线 $\gamma_1,\gamma_2$ (以下按 $\boldsymbol{r}$ 把它们看作参数区域 $D$ 中的曲线), 它们都以弧长参数化, 都以 $P$ 为起点

$$
\gamma_1(0)=\gamma_2(0)=\boldsymbol{r}(P),
$$

并且在 $D$ 内另一点 $Q=\boldsymbol{r}(P')$ $(P'\ne{}P)$ 相交,

$$
\gamma_1(s_1)=\gamma_2(s_2)=Q,\quad{}s_1,s_2>0.
$$

把 $\gamma_1\left|{}_{[0,s_1]}\right.$ 与 $\gamma_2\left|{}_{[0,s_2]}\right.$ 首尾相接成一条闭曲线 $C$: 从 $P$ 沿 $\gamma_1$ 到 $Q$, 再沿 $\gamma_2$ 反向回到 $P$. 设 $C$ 以弧长 $t\in[0,L]$ 参数化, 则 $L=s_1+s_2$ 且 $C(0)=C(L)=P$.

先从 $C$ 上取出一段简单闭子曲线. 在所有满足 $C(t')=C(t)$ 的 $(t',t)$ 中 ($0\le{}t'<{}t\le{}L$), 取使 $t-t'$ 最小的一对. 这样的对存在: 该集合是 $[0,L]^2$ 中的有界闭集 (由 $C$ 连续), 且含 $(0,L)$. 于是 $C\left|{}_{[t',t]}\right.$ 是简单闭曲线: 若其内部还有 $t_1<{}t_2$ 使 $C(t_1)=C(t_2)$, 则 $t_2-t_1<{}t-t'$, 与最小性矛盾.

这段 $C\left|{}_{[t',t]}\right.$ 至多由两段测地线弧拼成: $C$ 只在 $Q$ 处由一条 $\gamma_i$ 换到另一条, 而一段连续子弧跨过至多一个这样的接点, 故它要么落在某一条 $\gamma_i$ 上, 要么由 $\gamma_1$ 的一段与 $\gamma_2$ 的一段拼成. 把它的各段记为 $\Gamma_1,\dots,\Gamma_n$ $(n\le2)$, 相邻两段在公共端点处的内角记为 $\beta_1,\dots,\beta_n\in(0,2\pi)$; 若某接点处两段相切 ($\beta_i=\pi$), 就把该点并掉, 不计作顶点, $n$ 随之减少.

由 $D$ 单连通, 简单闭曲线 $C\left|{}_{[t',t]}\right.$ 在 $D$ 内围成一个同胚于圆盘的区域 $A$. 每段 $\Gamma_i$ 都落在某条测地线上, 由**定义 6.2.1 (测地线)** 在其上 $k_g\equiv0$, 故

$$
\int_{\partial{}A}k_g\,\mathrm{d}s=\sum_{i=1}^n\int_{\Gamma_i}k_g\,\mathrm{d}s=0.
$$

对 $A$ 用**定理 6.5.5 (Gauss-Bonnet 定理)**. 由**说明 6.5.4 ($\int_{\partial{}D}\mathrm{d}\alpha$ 的取值)** 对外角的约定, 顶点处的外角是 $\pi-\beta_i$, 故

$$
\int_AK\,\mathrm{d}A+\sum_{i=1}^n(\pi-\beta_i)=2\pi,
$$

即

$$
\int_AK\,\mathrm{d}A=\sum_{i=1}^n\beta_i-(n-2)\pi.
$$

右端当 $n=0$ 时为 $2\pi$, 当 $n=1$ 时为 $\beta_1+\pi$, 当 $n=2$ 时为 $\beta_1+\beta_2$, 三种情形都是正数. 而 $A$ 上处处 $K<0$ 且 $\mathrm{d}A>0$, 故左端 $\int_AK\,\mathrm{d}A<0$, 矛盾.

$\blacksquare$

## 1.22 (四边形的局部 Gauss-Bonnet 公式)

设 $A$ 是曲面 $S$ 上的一个四边形, $P_i$ 是顶点, $\alpha_i$ 是相应的内角 $(i=1,2,3,4)$. 证明:

$$
\int_AK\,\mathrm{d}\sigma+\int_{\partial{}A}k_g\,\mathrm{d}s=\alpha_1+\alpha_2+\alpha_3+\alpha_4-2\pi.
$$

### 解答 1.22

四边形 $A$ 由四段光滑弧围成, 同胚于圆盘, 是单连通区域. 沿 $\partial{}A$ 正向 (使 $A$ 在左侧) 前进, 在顶点 $P_i$ 处切向转过的外角与内角互补 (外角是沿正向走过该点时切向转过的有向角, 见**说明 6.5.4 ($\int_{\partial{}D}\mathrm{d}\alpha$ 的取值)**), 即外角 $\alpha_i^{\mathrm{ext}}=\pi-\alpha_i$.

对 $A$ 用**定理 6.5.5 (Gauss-Bonnet 定理)** ($n=4$, 边界四段光滑弧),

$$
\int_AK\,\mathrm{d}\sigma+\int_{\partial{}A}k_g\,\mathrm{d}s+\sum_{i=1}^4(\pi-\alpha_i)=2\pi.
$$

移项并用 $4\pi-2\pi=2\pi$,

$$
\int_AK\,\mathrm{d}\sigma+\int_{\partial{}A}k_g\,\mathrm{d}s=\sum_{i=1}^4\alpha_i-4\pi+2\pi=\alpha_1+\alpha_2+\alpha_3+\alpha_4-2\pi.
$$

$\blacksquare$

## 2.1 (圆柱面是正则曲面及其参数化)

证明: 柱面 $\{(x,y,z)\in\mathbf{R}^3\mid{}x^2+y^2=1\}$ 是正则曲面, 并求出坐标邻域覆盖它的那些参数化.

### 解答 2.1

记 $S=\{(x,y,z)\in\mathbf{R}^3\mid{}x^2+y^2=1\}$. 按**例 10.2.2 (圆柱面)** 把 $S$ 分成两片

$$
\Sigma_1=\{(x,y,z)\in{}S\mid{}x<1\},\quad\Sigma_2=\{(x,y,z)\in{}S\mid{}x>-1\},
$$

并取

$$
\boldsymbol{r}_1(\theta,u)=(\cos\theta,\sin\theta,u),\quad(\theta,u)\in{}D_1=\{(\theta,u)\mid0<\theta<2\pi,u\in\mathbf{R}\},
$$

$$
\boldsymbol{r}_2(\varphi,v)=(\cos\varphi,\sin\varphi,v),\quad(\varphi,v)\in{}D_2=\{(\varphi,v)\mid-\pi<\varphi<\pi,v\in\mathbf{R}\}.
$$

(1) 两片都是正则曲面片. 直接求导,

$$
\boldsymbol{r}_{1,\theta}=(-\sin\theta,\cos\theta,0),\quad\boldsymbol{r}_{1,u}=(0,0,1),
$$

$$
\boldsymbol{r}_{1,\theta}\wedge\boldsymbol{r}_{1,u}=(\cos\theta,\sin\theta,0),\quad\lvert\boldsymbol{r}_{1,\theta}\wedge\boldsymbol{r}_{1,u}\rvert=1>0,
$$

故 $\boldsymbol{r}_1$ 正则; 它又是一一映射: 由 $\boldsymbol{r}_1(\theta,u)=(x,y,z)$ 可读出 $u=z$ 与 $(\cos\theta,\sin\theta)=(x,y)$, 后者在 $0<\theta<2\pi$ 内唯一确定 $\theta$, 其逆 $\theta$ 就是 $(x,y)$ 的辐角 (取 $(0,2\pi)$ 内那个, 因 $\Sigma_1$ 上 $x\ne1$, 该取值连续). 由**定义 2.1.1 (参数曲面)**, $\Sigma_1$ 是曲面片. 同法

$$
\boldsymbol{r}_{2,\varphi}=(-\sin\varphi,\cos\varphi,0),\quad\boldsymbol{r}_{2,v}=(0,0,1),
$$

$$
\boldsymbol{r}_{2,\varphi}\wedge\boldsymbol{r}_{2,v}=(\cos\varphi,\sin\varphi,0),\quad\lvert\boldsymbol{r}_{2,\varphi}\wedge\boldsymbol{r}_{2,v}\rvert=1>0,
$$

$\boldsymbol{r}_2$ 正则且一一, $\Sigma_2$ 也是曲面片.

(2) 两片覆盖 $S$. 柱面上每点满足 $\lvert{}x\rvert\le1$: 若 $x<1$ 则该点在 $\Sigma_1$ 内; 若 $x=1$ 则因 $x>-1$ 该点在 $\Sigma_2$ 内. 故 $S=\Sigma_1\cup\Sigma_2$, 且每点都落在某一片的内部.

(3) 拼接光滑. 在 $\Sigma_1\cap\Sigma_2=\{(x,y,z)\in{}S\mid{}x^2<1\}$ 上, 由**例 10.2.2 (圆柱面)**

$$
(\varphi,v)=\begin{cases}(\theta,u),&0<\theta<\pi,\\(\theta-2\pi,u),&\pi<\theta<2\pi,\end{cases}
$$

这是 $C^\infty$ 映射.

于是由**定义 10.1.1 (光滑曲面)**, $S$ 是光滑曲面; 每点都落在某一片的内部, 而该片在该点附近给出正则参数化, 故 $S$ 是正则曲面, $\{\boldsymbol{r}_1,\boldsymbol{r}_2\}$ 就是覆盖它的坐标邻域.

$\blacksquare$

## 2.2 (闭圆盘与开圆盘的正则性)

$\{(x,y,z)\in\mathbf{R}^3\mid{}z=0,x^2+y^2\le1\}$ 是正则曲面吗? $\{(x,y,z)\in\mathbf{R}^3\mid{}z=0,x^2+y^2<1\}$ 是正则曲面吗?

### 解答 2.2

先说明后面还要用到的一个事实: 正则曲面片在每点附近是某个坐标平面上的函数图. 设 $\boldsymbol{r}=(X,Y,Z):D\to{}E^3$ 是正则曲面片, $P=\boldsymbol{r}(u_0,v_0)$. 由外积的分量公式

$$
\boldsymbol{r}_u\wedge\boldsymbol{r}_v=(\frac{\partial(Y,Z)}{\partial(u,v)},\frac{\partial(Z,X)}{\partial(u,v)},\frac{\partial(X,Y)}{\partial(u,v)})
$$

与 $\boldsymbol{r}_u\wedge\boldsymbol{r}_v\ne\boldsymbol0$, 右端三个二阶行列式至少有一个在 $(u_0,v_0)$ 处不为零; 不妨 $\partial(X,Y)/\partial(u,v)(u_0,v_0)\ne0$. 由逆映射定理, 存在 $(u_0,v_0)$ 的邻域 $D_0\subset{}D$ 与 $(x_0,y_0)$ 的开邻域 $W$, 使 $(u,v)\mapsto(x,y)$ 是 $D_0\to{}W$ 的微分同胚; 记其逆为 $(u,v)=(\phi(x,y),\psi(x,y))$, 并令

$$
f(x,y):=Z(\phi(x,y),\psi(x,y)),\quad(x,y)\in{}W.
$$

则 $\boldsymbol{r}(D_0)$ 恰是 $f$ 在 $W$ 上的图 $\{(x,y,f(x,y))\mid(x,y)\in{}W\}$. 由逆映射定理, $\boldsymbol{r}$ 把 $D_0$ 映成 $\Sigma$ 中含有 $P$ 的相对开集, 故存在 $P$ 的邻域 $B$ 使 $S\cap{}B\subset\boldsymbol{r}(D_0)$, 即 $S$ 在 $P$ 附近是 $f$ 的图. 其余两种情形 ($\partial(Y,Z)/\partial(u,v)$ 或 $\partial(Z,X)/\partial(u,v)$ 不为零) 分别把该邻域写成 $x=h(y,z)$ 或 $y=g(x,z)$ 形式的图, 论证相同.

(1) 闭圆盘 $S=\{z=0,x^2+y^2\le1\}$ 不是正则曲面. 取边界点 $P=(1,0,0)$, 反设 $S$ 在 $P$ 处正则. 由上面的事实, $S$ 在 $P$ 附近是某个坐标平面上的函数图, 分三种情形.

若 $S$ 在 $P$ 附近是 $z=f(x,y)$ 的图, 其定义域是 $(1,0)$ 在 $(x,y)$ 平面中的开邻域 $W$. 因 $W$ 开而 $(1,0)$ 在单位圆周上, $W$ 中有点使 $x^2+y^2>1$; 图上的点 $(x,y,f(x,y))$ 属于 $S$, 而 $S$ 的点都满足 $x^2+y^2\le1$, 矛盾.

若 $S$ 在 $P$ 附近是 $y=g(x,z)$ 的图, 其定义域是 $(1,0)$ 在 $(x,z)$ 平面中的开邻域, 其中必有点使 $z\ne0$; 图上的点 $(x,g(x,z),z)$ 属于 $S$, 而 $S\subset\{z=0\}$, 矛盾.

若 $S$ 在 $P$ 附近是 $x=h(y,z)$ 的图, 同上一段 (取该邻域中 $z\ne0$ 的点) 得图上的点 $z\ne0$, 亦矛盾.

三种情形都不成立, 故 $S$ 在 $P$ 处不正则, 闭圆盘不是正则曲面.

(2) 开圆盘 $S'=\{z=0,x^2+y^2<1\}$ 是正则曲面. 取

$$
\boldsymbol{r}(u,v)=(u,v,0),\quad(u,v)\in{}D=\{(u,v)\mid{}u^2+v^2<1\}.
$$

$\boldsymbol{r}$ 是 $D\to{}S'$ 的一一映射, 且

$$
\boldsymbol{r}_u=(1,0,0),\quad\boldsymbol{r}_v=(0,1,0),\quad\boldsymbol{r}_u\wedge\boldsymbol{r}_v=(0,0,1)\ne\boldsymbol0,
$$

故由**定义 2.1.1 (参数曲面)**, $S'$ 是正则曲面片, 它本身已是定义在开集 $D$ 上的函数图 $z\equiv0$, 覆盖它只需这一片, 坐标邻域即 $D$. 故 $S'$ 是正则曲面.

$\blacksquare$

## 2.3 (双锥面不是正则曲面)

证明: 以原点为顶点的双叶锥面, 即集合 $\{(x,y,z)\in\mathbf{R}^3\mid{}x^2+y^2-z^2=0\}$, 不是正则曲面.

### 解答 2.3

记 $S=\{(x,y,z)\mid{}x^2+y^2-z^2=0\}$, 其顶点 $O=(0,0,0)\in{}S$. 反设 $S$ 在 $O$ 处正则. 由**习题 2.2** 中证明的事实, $S$ 在 $O$ 附近是某个坐标平面上的函数图, 分三种情形.

若 $S$ 在 $O$ 附近是 $z=f(x,y)$ 的图, 定义域 $W$ 是 $(0,0)$ 的开邻域. 取 $(x,y)\in{}W$ 且 $(x,y)\ne(0,0)$, 则两点

$$
(x,y,\sqrt{x^2+y^2}),\quad(x,y,-\sqrt{x^2+y^2})
$$

都满足 $x^2+y^2-z^2=0$, 即都在 $S$ 中; 当 $(x,y)$ 足够小时它们都在 $O$ 附近, 且 $(x,y)$ 相同而 $z$ 不同, 与"图在每个 $(x,y)$ 上只给一个 $z$"矛盾.

若 $S$ 在 $O$ 附近是 $y=g(x,z)$ 的图, 定义域 $W$ 是 $(0,0)$ 在 $(x,z)$ 平面中的开邻域. 取 $(0,z)\in{}W$ 使 $z\ne0$ 且 $\lvert{}z\rvert$ 足够小, 则两点 $(0,\lvert{}z\rvert,z)$, $(0,-\lvert{}z\rvert,z)$ 都满足 $x^2+y^2-z^2=0$, 都在 $S$ 中且在 $O$ 附近, 有相同的 $(x,z)$ 而 $y$ 不同, 矛盾.

若 $S$ 在 $O$ 附近是 $x=h(y,z)$ 的图, 同上取 $\lvert{}z\rvert$ 足够小的 $z\ne0$, 两点 $(\lvert{}z\rvert,0,z)$, $(-\lvert{}z\rvert,0,z)$ 也都满足 $x^2+y^2-z^2=0$ 且在 $O$ 附近, 有相同的 $(y,z)$ 而 $x$ 不同, 矛盾.

故 $S$ 在 $O$ 处不正则, 双叶锥面不是正则曲面.

$\blacksquare$

## 2.10 (八字形柱面不是正则曲面)

设 $C$ 是 $xy$ 平面内的一个 8 字形曲线, $S$ 是 $C$ 上的柱面, 即

$$
S=\{(x,y,z)\in\mathbf{R}^3\mid(x,y)\in{}C\}.
$$

$S$ 是正则曲面吗?

### 解答 2.10

$S$ 不是正则曲面. 设 $q$ 是 $C$ 的自交点, 取 $P=(q,0)\in{}S$, 反设 $S$ 在 $P$ 处正则. 由**习题 2.2** 中证明的事实, $S$ 在 $P$ 附近是某个坐标平面上的函数图, 分三种情形.

若 $S$ 在 $P$ 附近是 $z=f(x,y)$ 的图, 则每个 $(x,y)$ 只对应一个 $z$. 但取 $C$ 中靠近 $q$ 的一点 $(x,y)$ 与足够小的 $\varepsilon\ne0$, 两点 $(x,y,\varepsilon)$, $(x,y,-\varepsilon)$ 都在 $S$ 中且在 $P$ 附近, 有相同的 $(x,y)$ 而 $z$ 不同, 矛盾.

若 $S$ 在 $P$ 附近是 $y=g(x,z)$ 的图, 则 $(x,y,z)\mapsto(x,z)$ 在 $S$ 的这部分上单射, 特别地 $C$ 在 $q$ 附近必须是 $x$ 的单值图. 但 $C$ 在 $q$ 附近由两条以不同切向通过 $q$ 的光滑弧组成: 若某条弧在 $q$ 处切向竖直, 则它自身在 $q$ 两侧取到同一 $x$ 的两个不同点; 若两条弧都不竖直, 它们分别是 $y=\varphi_1(x)$ 与 $y=\varphi_2(x)$, 由切向不同得 $\varphi_1'(x_q)\ne\varphi_2'(x_q)$, 于是 $q$ 附近同一 $x$ 处两弧给出不同的 $y$. 两种情形都说明 $C$ 在 $q$ 附近不是 $x$ 的单值图, 即存在 $C$ 中两点 $(x,y_1)$, $(x,y_2)$, 它们都在 $q$ 附近且 $y_1\ne{}y_2$; 对应两点 $(x,y_1,0)$, $(x,y_2,0)$ 都在 $S$ 中且在 $P$ 附近, 有相同的 $(x,z)=(x,0)$, 矛盾.

若 $S$ 在 $P$ 附近是 $x=h(y,z)$ 的图, 同上 (把 $x$ 与 $y$ 互换) 得 $S$ 中两点有相同的 $(y,z)=(y,0)$ 而 $x$ 不同, 矛盾.

故 $S$ 在 $P$ 处不正则, 八字形柱面不是正则曲面.

$\blacksquare$
