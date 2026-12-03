# week4

> **定义 2.1.1 (参数曲面)**
> 
> 设 $D\subset{}E^{2}$ 是平面区域, $\boldsymbol{r}:D\to{}E^{3}$, $\boldsymbol{r}(u^{1},u^{2})=(x(u^{1},u^{2}),y(u^{1},u^{2}),z(u^{1},u^{2}))$ 是 $C^{k}$ ($k\ge1$) 映射. 记坐标切向量 $\boldsymbol{r}_{\alpha}:=\frac{\partial\boldsymbol{r}}{\partial{}u^{\alpha}}$, $\alpha=1,2$. 若处处有 $\operatorname{rank}(\boldsymbol{r}_{1},\boldsymbol{r}_{2})=2$, 即 $\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\ne\boldsymbol0$, 则称 $\boldsymbol{r}(D)\subset{}E^{3}$ 是一张正则 $C^{k}$ 参数曲面, 记作 $S$; $(u^{1},u^{2})$ 称为曲面的坐标参数.

> **定义 2.1.2 (单位法向与定向)**
> 
> 由正则性 $\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\ne\boldsymbol0$, 曲面上每点有确定的单位法向 $\boldsymbol{n}:=\frac{\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}}{\lvert\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\rvert}$. $\{\boldsymbol{r}_{1},\boldsymbol{r}_{2},\boldsymbol{n}\}$ 构成 $E^{3}$ 的一组正定向标架, 定向由参数化本身给出; 参数反向则 $\boldsymbol{n}$ 同时反向.

> **定义 2.1.3 (切平面)**
> 
> $\boldsymbol{r}_{1},\boldsymbol{r}_{2}$ 张成的二维子空间 $T_{\boldsymbol{r}(u_{0})}S:=\operatorname{span}\{\boldsymbol{r}_{1},\boldsymbol{r}_{2}\}$ 称为曲面 $S$ 在 $\boldsymbol{r}(u_{0})$ 处的切平面. 由正则性, $\boldsymbol{r}_{1},\boldsymbol{r}_{2}$ 线性无关; 它的正交补正是 $\operatorname{span}\{\boldsymbol{n}\}$, 故与切平面垂直的向量只能是 $\boldsymbol{n}$ 的倍数.

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\mathrm{I}:=\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{r}\rang=g_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式 (即弧长平方 $\mathrm{d}s^{2}$), 其中 $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$. 它给出切向量长度的平方: 对切向量 $\boldsymbol{w}=w^{\alpha}\boldsymbol{r}_{\alpha}\in{}T_{\boldsymbol{r}(u_{0})}S$, $\lang\boldsymbol{w},\boldsymbol{w}\rang=g_{\alpha\beta}w^{\alpha}w^{\beta}$.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\mathrm{II}:=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}=b_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang$. 等价地 $\mathrm{II}=-\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$, 故交叉项合并为 $2b_{12}\,\mathrm{d}u^{1}\mathrm{d}u^{2}$.

## 1.1 (二次曲面的参数表达式)

求下列曲面的参数表达式:

(1) $\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1$ (椭球面);

(2) $\frac{x^2}{a^2}+\frac{y^2}{b^2}-\frac{z^2}{c^2}=1$ (单叶双曲面);

(4) $z=\frac{x^2}{a^2}+\frac{y^2}{b^2}$ (椭圆抛物面).

### 解答 1.1

(1) 取 $\boldsymbol{r}(u,v)=(a\sin{}u\cos{}v,b\sin{}u\sin{}v,c\cos{}u)$, $u\in(0,\pi),v\in[0,2\pi)$. 由**定义 2.1.1 (参数曲面)**, 这是椭球面除去南北两极的正则参数曲面. $\blacksquare$

(2) 取 $\boldsymbol{r}(u,v)=(a\cosh{}u\cos{}v,b\cosh{}u\sin{}v,c\sinh{}u)$, $u\in\mathbb{R},v\in[0,2\pi)$. 由**定义 2.1.1 (参数曲面)**, 这是单叶双曲面的正则参数曲面. $\blacksquare$

(4) 取 $\boldsymbol{r}(u,v)=(u,v,\frac{u^{2}}{a^{2}}+\frac{v^{2}}{b^{2}})$, $(u,v)\in\mathbb{R}^{2}$. 由**定义 2.1.1 (参数曲面)**, 这是椭圆抛物面的正则参数曲面. $\blacksquare$

## 1.7 (椭球面的第一基本形式)

求椭球面 $\boldsymbol{r}(u,v)=(a\sin{}u\cos{}v,b\sin{}u\sin{}v,c\cos{}u)$, $u\in(0,\pi),v\in[0,2\pi)$ 的第一基本形式.

### 解答 1.7

$\boldsymbol{r}_u=(a\cos{}u\cos{}v,b\cos{}u\sin{}v,-c\sin{}u)$, $\boldsymbol{r}_v=(-a\sin{}u\sin{}v,b\sin{}u\cos{}v,0)$. 按**定义 2.3.1 (第一基本形式)**, $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$: $g_{11}=\lang\boldsymbol{r}_{u},\boldsymbol{r}_{u}\rang=(a^{2}\cos^{2}v+b^{2}\sin^{2}v)\cos^{2}u+c^{2}\sin^{2}u$, $g_{12}=\lang\boldsymbol{r}_{u},\boldsymbol{r}_{v}\rang=(b^{2}-a^{2})\sin{}u\cos{}u\sin{}v\cos{}v$, $g_{22}=\lang\boldsymbol{r}_{v},\boldsymbol{r}_{v}\rang=(a^{2}\sin^{2}v+b^{2}\cos^{2}v)\sin^{2}u$. 故 $\mathrm{I}=[(a^{2}\cos^{2}v+b^{2}\sin^{2}v)\cos^{2}u+c^{2}\sin^{2}u]\mathrm{d}u^{2}+2(b^{2}-a^{2})\sin{}u\cos{}u\sin{}v\cos{}v\,\mathrm{d}u\,\mathrm{d}v+(a^{2}\sin^{2}v+b^{2}\cos^{2}v)\sin^{2}u\,\mathrm{d}v^{2}$. $\blacksquare$

## 1.8 (第一基本形式的计算)

求下列曲面的第一基本形式:

(1) $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$;

(2) $\boldsymbol{r}(u,v)=(a(u+v),b(u-v),u^2+v^2)$.

### 解答 1.8

(1)由 $\boldsymbol{r}_{u}=(\cos{}v,\sin{}v,0)$, $\boldsymbol{r}_{v}=(-u\sin{}v,u\cos{}v,b)$ 与**定义 2.3.1 (第一基本形式)**, $g_{11}=\cos^{2}v+\sin^{2}v=1$, $g_{12}=-u\sin{}v\cos{}v+u\sin{}v\cos{}v+0=0$, $g_{22}=u^{2}\sin^{2}v+u^{2}\cos^{2}v+b^{2}=u^{2}+b^{2}$. 故 $\mathrm{I}=\mathrm{d}u^{2}+(u^{2}+b^{2})\mathrm{d}v^{2}$. $\blacksquare$

(2)由 $\boldsymbol{r}_{u}=(a,b,2u)$, $\boldsymbol{r}_{v}=(a,-b,2v)$ 与**定义 2.3.1 (第一基本形式)**, $g_{11}=a^{2}+b^{2}+4u^{2}$, $g_{12}=a^{2}-b^{2}+4uv$, $g_{22}=a^{2}+b^{2}+4v^{2}$. 故 $\mathrm{I}=(a^{2}+b^{2}+4u^{2})\mathrm{d}u^{2}+2(a^{2}-b^{2}+4uv)\mathrm{d}u\,\mathrm{d}v+(a^{2}+b^{2}+4v^{2})\mathrm{d}v^{2}$. $\blacksquare$

## 1.9 (函数图的第一基本形式)

求曲面 $z=f(x,y)$ 的第一基本形式.

### 解答 1.9

取参数 $\boldsymbol{r}(x,y)=(x,y,f(x,y))$. 由 $\boldsymbol{r}_{x}=(1,0,f_{x})$, $\boldsymbol{r}_{y}=(0,1,f_{y})$ 与**定义 2.3.1 (第一基本形式)**, $g_{11}=1+f_{x}^{2}$, $g_{12}=f_{x}f_{y}$, $g_{22}=1+f_{y}^{2}$, 其中 $f_{x}=\frac{\partial{}f}{\partial{}x}$, $f_{y}=\frac{\partial{}f}{\partial{}y}$. 故 $\mathrm{I}=(1+f_{x}^{2})\mathrm{d}x^{2}+2f_{x}f_{y}\,\mathrm{d}x\,\mathrm{d}y+(1+f_{y}^{2})\mathrm{d}y^{2}$. $\blacksquare$

## 1.11 (参数变换下法向的指向)

设 $(x,y)$ 是曲面 $\boldsymbol{r}(u,v)$ 的另一组参数, 问: $\boldsymbol{r}_u\wedge\boldsymbol{r}_v$ 与 $\boldsymbol{r}_x\wedge\boldsymbol{r}_y$ 的指向是否相同?

### 解答 1.11

不一定相同, 指向是否相同由参数变换的 Jacobi 行列式的符号决定. 换元意味着 $u=u(x,y),v=v(x,y)$, 则 $\begin{cases}\boldsymbol{r}_x=u_x\boldsymbol{r}_u+v_x\boldsymbol{r}_v\\\boldsymbol{r}_y=u_y\boldsymbol{r}_u+v_y\boldsymbol{r}_v\end{cases}$, 则将叉积展开得 $\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}=(u_{x}v_{y}-v_{x}u_{y})\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}=\det{}J\cdot\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}$, 其中 $J:=\frac{\partial(u,v)}{\partial(x,y)}$. $\blacksquare$

## 1.14 (第二基本形式的计算)

求下列曲面的第二基本形式:

(1) $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$;

(2) $\boldsymbol{r}(u,v)=(a(u+v),b(u-v),u^2+v^2)$.

### 解答 1.14

(1) $\boldsymbol{r}_{u}=(\cos{}v,\sin{}v,0)$, $\boldsymbol{r}_{v}=(-u\sin{}v,u\cos{}v,b)$, $\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}=(b\sin{}v,-b\cos{}v,u)$, $\lvert\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}\rvert=\sqrt{b^{2}+u^{2}}$, 则由**定义 2.1.2 (单位法向与定向)** 知 $\boldsymbol{n}=\frac{(b\sin{}v,-b\cos{}v,u)}{\sqrt{b^{2}+u^{2}}}$; $\boldsymbol{r}_{uu}=\boldsymbol0$, $\boldsymbol{r}_{uv}=(-\sin{}v,\cos{}v,0)$, $\boldsymbol{r}_{vv}=(-u\cos{}v,-u\sin{}v,0)$, 由**定义 2.5.2 (第二基本形式)** 得 $b_{11}=\lang\boldsymbol{r}_{uu},\boldsymbol{n}\rang=0$, $b_{12}=\lang\boldsymbol{r}_{uv},\boldsymbol{n}\rang=\frac{-b\sin^{2}v-b\cos^{2}v}{\sqrt{b^{2}+u^{2}}}=-\frac{b}{\sqrt{b^{2}+u^{2}}}$, $b_{22}=\lang\boldsymbol{r}_{vv},\boldsymbol{n}\rang=\frac{bu\sin{}v\cos{}v-bu\cos{}v\sin{}v}{\sqrt{b^{2}+u^{2}}}=0$. 故 $\mathrm{II}=-\frac{2b}{\sqrt{b^{2}+u^{2}}}\,\mathrm{d}u\,\mathrm{d}v$. $\blacksquare$

(2) $\boldsymbol{r}_{u}=(a,b,2u)$, $\boldsymbol{r}_{v}=(a,-b,2v)$, $\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}=(2b(u+v),2a(u-v),-2ab)$. 记 $\Delta:=\sqrt{b^{2}(u+v)^{2}+a^{2}(u-v)^{2}+a^{2}b^{2}}$, 则 $\lvert\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}\rvert=2\Delta$, 则由**定义 2.1.2 (单位法向与定向)** 知 $\boldsymbol{n}=\frac{(b(u+v),a(u-v),-ab)}{\Delta}$; $\boldsymbol{r}_{uu}=(0,0,2)$, $\boldsymbol{r}_{uv}=\boldsymbol0$, $\boldsymbol{r}_{vv}=(0,0,2)$, 由**定义 2.5.2 (第二基本形式)** 得 $b_{11}=\frac{2(-ab)}{\Delta}=-\frac{2ab}{\Delta}$, $b_{12}=0$, $b_{22}=-\frac{2ab}{\Delta}$. 故 $\mathrm{II}=-\frac{2ab}{\Delta}(\mathrm{d}u^{2}+\mathrm{d}v^{2})$. $\blacksquare$

## 1.15 (函数图的第二基本形式)

求曲面 $z=f(x,y)$ 的第二基本形式.

### 解答 1.15

$\boldsymbol{r}_{x}=(1,0,f_{x})$, $\boldsymbol{r}_{y}=(0,1,f_{y})$, $\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}=(-f_{x},-f_{y},1)$, $\lvert\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}\rvert=\sqrt{1+f_{x}^{2}+f_{y}^{2}}$, 则由**定义 2.1.2 (单位法向与定向)** 知 $\boldsymbol{n}=\frac{(-f_{x},-f_{y},1)}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}$; $\boldsymbol{r}_{xx}=(0,0,f_{xx})$, $\boldsymbol{r}_{xy}=(0,0,f_{xy})$, $\boldsymbol{r}_{yy}=(0,0,f_{yy})$, 由**定义 2.5.2 (第二基本形式)** 得 $b_{11}=\frac{f_{xx}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}$, $b_{12}=\frac{f_{xy}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}$, $b_{22}=\frac{f_{yy}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}$. 故 $\mathrm{II}=\frac{f_{xx}\,\mathrm{d}x^{2}+2f_{xy}\,\mathrm{d}x\,\mathrm{d}y+f_{yy}\,\mathrm{d}y^{2}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}$. $\blacksquare$

## 2 (单位球面的三种参数化与基本形式)

对于曲面 $S^{2}(1)=\{(x,y,z)\mid{}x^{2}+y^{2}+z^{2}=1\}$, 利用三种参数表示, 分别确定其切空间和法线; 计算第一基本形式和第二基本形式.

### 解答 2

先对单位球面的任一参数化 $\boldsymbol{r}=\boldsymbol{r}(u,v)$ 作通用处理. 由 $\lang\boldsymbol{r},\boldsymbol{r}\rang\equiv1$ 对参数分别求偏导得 $\lang\boldsymbol{r}_{u},\boldsymbol{r}\rang=\lang\boldsymbol{r}_{v},\boldsymbol{r}\rang=0$, 故 $\boldsymbol{r}$ 与 $\boldsymbol{r}_{u}$, $\boldsymbol{r}_{v}$ 都垂直; 由**定义 2.1.3 (切平面)**, 切平面 $\operatorname{span}\{\boldsymbol{r}_{u},\boldsymbol{r}_{v}\}$ 的正交补正是 $\operatorname{span}\{\boldsymbol{r}\}$, 故 $T_{\boldsymbol{r}}S=\operatorname{span}\{\boldsymbol{r}_u,\boldsymbol{r}_v\}$. $\blacksquare$ 由**定义 2.1.2 (单位法向与定向)**, $\boldsymbol{n}=\frac{\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}}{\lvert\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}\rvert}=\sigma\boldsymbol{r}$, $\sigma=\pm1$. $\blacksquare$ 第二基本形式与第一基本形式的关系. 由 $\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}\rang\equiv0$ 对 $u^{\beta}$ 求导, 得到 $\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{r}\rang=-g_{\alpha\beta}$. 由 $\boldsymbol{n}=\sigma\boldsymbol{r}$ 与**定义 2.5.2 (第二基本形式)**, $b_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang=\sigma\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{r}\rang=-\sigma{}g_{\alpha\beta}$, 故 $\mathrm{II}=-\sigma{}g_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}=-\sigma\,\mathrm{I}$. $\blacksquare$ (i) 球坐标. 取 $\boldsymbol{r}(\theta,\varphi)=(\sin\varphi\cos\theta,\sin\varphi\sin\theta,\cos\varphi)$, $\varphi\in(0,\pi)$, $\theta\in[0,2\pi)$, 则 $\boldsymbol{r}_{\theta}=(-\sin\varphi\sin\theta,\sin\varphi\cos\theta,0)$, $\boldsymbol{r}_{\varphi}=(\cos\varphi\cos\theta,\cos\varphi\sin\theta,-\sin\varphi)$, $\boldsymbol{r}_{\theta}\wedge\boldsymbol{r}_{\varphi}=-\sin\varphi(\sin\varphi\cos\theta,\sin\varphi\sin\theta,\cos\varphi)=-\sin\varphi\,\boldsymbol{r}$, 进而 $\lvert\boldsymbol{r}_{\theta}\wedge\boldsymbol{r}_{\varphi}\rvert=\sin\varphi$, 由**定义 2.1.2 (单位法向与定向)**, $\boldsymbol{n}=-\boldsymbol{r}$. 由**定义 2.3.1 (第一基本形式)**, $g_{11}=\lang\boldsymbol{r}_{\theta},\boldsymbol{r}_{\theta}\rang=\sin^{2}\varphi$, $g_{12}=0$, $g_{22}=\lang\boldsymbol{r}_{\varphi},\boldsymbol{r}_{\varphi}\rang=1$, 故 $\mathrm{I}=\sin^{2}\varphi\,\mathrm{d}\theta^{2}+\mathrm{d}\varphi^{2}$, 由 $\mathrm{II}=-\sigma\,\mathrm{I}$ 得 $\mathrm{II}=\mathrm{I}$. $\blacksquare$ (ii) 函数图 (上半球). 取 $\boldsymbol{r}(x,y)=(x,y,\sqrt{1-x^{2}-y^{2}})$, $x^{2}+y^{2}<1$. 记 $f:=\sqrt{1-x^{2}-y^{2}}$, 则 $f_{x}=-\frac{x}{f}$, $f_{y}=-\frac{y}{f}$. 坐标切向量 $\boldsymbol{r}_{x}=(1,0,-\frac{x}{f})$, $\boldsymbol{r}_{y}=(0,1,-\frac{y}{f})$, $\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}=(\frac{x}{f},\frac{y}{f},1)=\frac{1}{f}(x,y,f)=\frac{1}{f}\,\boldsymbol{r}$, $\lvert\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}\rvert=\frac{1}{f}$, 故 $\boldsymbol{n}=\boldsymbol{r}$. 由**定义 2.3.1 (第一基本形式)**, $g_{11}=1+\frac{x^{2}}{f^{2}}=\frac{1-y^{2}}{f^{2}}$, $g_{12}=\frac{xy}{f^{2}}$, $g_{22}=1+\frac{y^{2}}{f^{2}}=\frac{1-x^{2}}{f^{2}}$, 其中用了 $f^{2}=1-x^{2}-y^{2}$. 故 $\mathrm{I}=\frac{(1-y^{2})\mathrm{d}x^{2}+2xy\,\mathrm{d}x\,\mathrm{d}y+(1-x^{2})\mathrm{d}y^{2}}{1-x^{2}-y^{2}}$, $\mathrm{II}=\mathrm{I}$. $\blacksquare$ (iii) 球极投影. 取从北极 $(0,0,1)$ 的球极投影 $\boldsymbol{r}(u,v)=\frac{(2u,2v,u^{2}+v^{2}-1)}{1+u^{2}+v^{2}}$, $(u,v)\in\mathbb{R}^{2}$. 记 $\rho^{2}:=u^{2}+v^{2}$, $D:=1+\rho^{2}$, 则 $\boldsymbol{r}=\frac{1}{D}(2u,2v,\rho^{2}-1)$, 且由 $(2u)^{2}+(2v)^{2}+(\rho^{2}-1)^{2}=(1+\rho^{2})^{2}$ 知 $\lvert\boldsymbol{r}\rvert=1$. 坐标切向量 $\boldsymbol{r}_{u}=\frac{2}{D^{2}}(1+v^{2}-u^{2},-2uv,2u)$, $\boldsymbol{r}_{v}=\frac{2}{D^{2}}(-2uv,1+u^{2}-v^{2},2v)$, $\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}=\frac{4}{D^{3}}(-2u,-2v,1-\rho^{2})=\frac{4}{D^{3}}(-D)\boldsymbol{r}=-\frac{4}{D^{2}}\,\boldsymbol{r}$, $\lvert\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}\rvert=\frac{4}{D^{2}}$, 故 $\boldsymbol{n}=-\boldsymbol{r}$. 由**定义 2.3.1 (第一基本形式)**, $g_{11}=\lang\boldsymbol{r}_{u},\boldsymbol{r}_{u}\rang=\frac{4}{D^{2}}$, $g_{12}=0$, $g_{22}=\lang\boldsymbol{r}_{v},\boldsymbol{r}_{v}\rang=\frac{4}{D^{2}}$, 故 $\mathrm{I}=\frac{4(\mathrm{d}u^{2}+\mathrm{d}v^{2})}{(1+u^{2}+v^{2})^{2}}$, $\mathrm{II}=\mathrm{I}$. $\blacksquare$
