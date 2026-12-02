# week4

> **定义 2.1.1 (参数曲面)**
> 
> 设 $D\subset{}E^{2}$ 是平面区域, $\bs{r}:D\to{}E^{3}$, $\bs{r}(u^{1},u^{2})=(x(u^{1},u^{2}),y(u^{1},u^{2}),z(u^{1},u^{2}))$ 是 $C^{k}$ ($k\ge1$) 映射. 记坐标切向量 $\bs{r}_{\alpha}:=\fr{\pa\bs{r}}{\pa{}u^{\alpha}}$, $\alpha=1,2$. 若处处有 $\op{rank}(\bs{r}_{1},\bs{r}_{2})=2$, 即 $\bs{r}_{1}\wedge\bs{r}_{2}\ne\bs0$, 则称 $\bs{r}(D)\subset{}E^{3}$ 是一张正则 $C^{k}$ 参数曲面, 记作 $S$; $(u^{1},u^{2})$ 称为曲面的坐标参数.

> **定义 2.1.2 (单位法向与定向)**
> 
> 由正则性 $\bs{r}_{1}\wedge\bs{r}_{2}\ne\bs0$, 曲面上每点有确定的单位法向 $\bs{n}:=\fr{\bs{r}_{1}\wedge\bs{r}_{2}}{\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv}$. $\{\bs{r}_{1},\bs{r}_{2},\bs{n}\}$ 构成 $E^{3}$ 的一组正定向标架, 定向由参数化本身给出; 参数反向则 $\bs{n}$ 同时反向.

> **定义 2.1.3 (切平面)**
> 
> $\bs{r}_{1},\bs{r}_{2}$ 张成的二维子空间 $T_{\bs{r}(u_{0})}S:=\op{span}\{\bs{r}_{1},\bs{r}_{2}\}$ 称为曲面 $S$ 在 $\bs{r}(u_{0})$ 处的切平面. 由正则性, $\bs{r}_{1},\bs{r}_{2}$ 线性无关; 它的正交补正是 $\op{span}\{\bs{n}\}$, 故与切平面垂直的向量只能是 $\bs{n}$ 的倍数.

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\rm{I}:=\lang\rm{d}\bs{r},\rm{d}\bs{r}\rang=g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式 (即弧长平方 $\rm{d}s^{2}$), 其中 $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$. 它给出切向量长度的平方: 对切向量 $\bs{w}=w^{\alpha}\bs{r}_{\alpha}\in{}T_{\bs{r}(u_{0})}S$, $\lang\bs{w},\bs{w}\rang=g_{\alpha\beta}w^{\alpha}w^{\beta}$.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\rm{II}:=\lang\bs{r}_{\alpha\beta},\bs{n}\rang\rm{d}u^{\alpha}\rm{d}u^{\beta}=b_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\bs{r}_{\alpha\beta},\bs{n}\rang$. 等价地 $\rm{II}=-\lang\rm{d}\bs{r},\rm{d}\bs{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$, 故交叉项合并为 $2b_{12}\,\rm{d}u^{1}\rm{d}u^{2}$.

## 1.1 (二次曲面的参数表达式)

求下列曲面的参数表达式:

(1) $\fr{x^2}{a^2}+\fr{y^2}{b^2}+\fr{z^2}{c^2}=1$ (椭球面);

(2) $\fr{x^2}{a^2}+\fr{y^2}{b^2}-\fr{z^2}{c^2}=1$ (单叶双曲面);

(4) $z=\fr{x^2}{a^2}+\fr{y^2}{b^2}$ (椭圆抛物面).

### 解答 1.1

(1) 椭球面 $\fr{x^2}{a^2}+\fr{y^2}{b^2}+\fr{z^2}{c^2}=1$. 取

$$
\bs{r}(u,v)=(a\sin{}u\cos{}v,b\sin{}u\sin{}v,c\cos{}u),\quad{}u\in(0,\pi),v\in\left[0,2\pi\right).
$$

像点落在曲面上: 由 $\sin^{2}u\cos^{2}v+\sin^{2}u\sin^{2}v+\cos^{2}u=1$,

$$
\fr{(a\sin{}u\cos{}v)^{2}}{a^{2}}+\fr{(b\sin{}u\sin{}v)^{2}}{b^{2}}+\fr{(c\cos{}u)^{2}}{c^{2}}=1.
$$

正则性按**定义 2.1.1 (参数曲面)** 验证:

$$
\bs{r}_{u}=(a\cos{}u\cos{}v,b\cos{}u\sin{}v,-c\sin{}u),\quad
\bs{r}_{v}=(-a\sin{}u\sin{}v,b\sin{}u\cos{}v,0),
$$

$$
\bs{r}_{u}\wedge\bs{r}_{v}=\sin{}u(bc\sin{}u\cos{}v,ac\sin{}u\sin{}v,ab\cos{}u).
$$

$u\in(0,\pi)$ 时 $\sin{}u>0$; 而前两个分量同为零要求 $\cos{}v=\sin{}v=0$, 不可能, 故 $\bs{r}_{u}\wedge\bs{r}_{v}\ne\bs0$. 由**定义 2.1.1 (参数曲面)**, 这是椭球面除去南北两极的正则参数曲面. $\bq$

(2) 单叶双曲面 $\fr{x^2}{a^2}+\fr{y^2}{b^2}-\fr{z^2}{c^2}=1$. 取

$$
\bs{r}(u,v)=(a\cosh{}u\cos{}v,b\cosh{}u\sin{}v,c\sinh{}u),\quad{}u\in\bb{R},v\in\left[0,2\pi\right).
$$

由 $\cosh^{2}u-\sinh^{2}u=1$ 知像点落在曲面上. 正则性按**定义 2.1.1 (参数曲面)** 验证:

$$
\bs{r}_{u}=(a\sinh{}u\cos{}v,b\sinh{}u\sin{}v,c\cosh{}u),\quad
\bs{r}_{v}=(-a\cosh{}u\sin{}v,b\cosh{}u\cos{}v,0),
$$

$$
\bs{r}_{u}\wedge\bs{r}_{v}=(-bc\cosh^{2}u\cos{}v,-ac\cosh^{2}u\sin{}v,ab\sinh{}u\cosh{}u).
$$

$\cosh{}u>0$ 恒成立, 前两个分量同为零同样要求 $\cos{}v=\sin{}v=0$, 不可能, 故 $\bs{r}_{u}\wedge\bs{r}_{v}\ne\bs0$. 由**定义 2.1.1 (参数曲面)**, 这是单叶双曲面的正则参数曲面. $\bq$

(4) 椭圆抛物面 $z=\fr{x^2}{a^2}+\fr{y^2}{b^2}$. 取

$$
\bs{r}(u,v)=(u,v,\fr{u^{2}}{a^{2}}+\fr{v^{2}}{b^{2}}),\quad(u,v)\in\bb{R}^{2}.
$$

像点显然落在曲面上. 正则性按**定义 2.1.1 (参数曲面)** 验证:

$$
\bs{r}_{u}=(1,0,\fr{2u}{a^{2}}),\quad
\bs{r}_{v}=(0,1,\fr{2v}{b^{2}}),\quad
\bs{r}_{u}\wedge\bs{r}_{v}=(-\fr{2u}{a^{2}},-\fr{2v}{b^{2}},1),
$$

第三个分量恒为 $1$, 故 $\bs{r}_{u}\wedge\bs{r}_{v}\ne\bs0$ 处处成立, 由**定义 2.1.1 (参数曲面)**, 这是椭圆抛物面的正则参数曲面. $\bq$

## 1.7 (椭球面的第一基本形式)

求椭球面

$$
\bs{r}(u,v)=(a\sin{}u\cos{}v,b\sin{}u\sin{}v,c\cos{}u),\quad{}u\in(0,\pi),v\in\left[0,2\pi\right).
$$

的第一基本形式.

### 解答 1.7

取 1.1 (1) 中的参数化, 其 $\bs{r}_{u}$, $\bs{r}_{v}$ 已在 解答 1.1 算出. 按**定义 2.3.1 (第一基本形式)**, $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$:

$$
g_{11}=\lang\bs{r}_{u},\bs{r}_{u}\rang
=a^{2}\cos^{2}u\cos^{2}v+b^{2}\cos^{2}u\sin^{2}v+c^{2}\sin^{2}u
=(a^{2}\cos^{2}v+b^{2}\sin^{2}v)\cos^{2}u+c^{2}\sin^{2}u,
$$

$$
g_{12}=\lang\bs{r}_{u},\bs{r}_{v}\rang
=-a^{2}\sin{}u\cos{}u\sin{}v\cos{}v+b^{2}\sin{}u\cos{}u\sin{}v\cos{}v
=(b^{2}-a^{2})\sin{}u\cos{}u\sin{}v\cos{}v,
$$

$$
g_{22}=\lang\bs{r}_{v},\bs{r}_{v}\rang
=a^{2}\sin^{2}u\sin^{2}v+b^{2}\sin^{2}u\cos^{2}v
=(a^{2}\sin^{2}v+b^{2}\cos^{2}v)\sin^{2}u.
$$

故

$$
\rm{I}=[(a^{2}\cos^{2}v+b^{2}\sin^{2}v)\cos^{2}u+c^{2}\sin^{2}u]\rm{d}u^{2}
+2(b^{2}-a^{2})\sin{}u\cos{}u\sin{}v\cos{}v\,\rm{d}u\,\rm{d}v
+(a^{2}\sin^{2}v+b^{2}\cos^{2}v)\sin^{2}u\,\rm{d}v^{2}.
$$

$\bq$

## 1.8 (第一基本形式的计算)

求下列曲面的第一基本形式:

(1) $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$;

(2) $\bs{r}(u,v)=(a(u+v),b(u-v),u^2+v^2)$.

### 解答 1.8

由**定义 2.3.1 (第一基本形式)**, $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$, 故只需算 $\bs{r}_{u}$, $\bs{r}_{v}$ 并作内积.

(1) $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$.

$$
\bs{r}_{u}=(\cos{}v,\sin{}v,0),\quad
\bs{r}_{v}=(-u\sin{}v,u\cos{}v,b),
$$

$$
g_{11}=\cos^{2}v+\sin^{2}v=1,\quad
g_{12}=-u\sin{}v\cos{}v+u\sin{}v\cos{}v+0=0,\quad
g_{22}=u^{2}\sin^{2}v+u^{2}\cos^{2}v+b^{2}=u^{2}+b^{2}.
$$

故

$$
\rm{I}=\rm{d}u^{2}+(u^{2}+b^{2})\rm{d}v^{2}.
$$

$\bq$

(2) $\bs{r}(u,v)=(a(u+v),b(u-v),u^{2}+v^{2})$.

$$
\bs{r}_{u}=(a,b,2u),\quad
\bs{r}_{v}=(a,-b,2v),
$$

$$
g_{11}=a^{2}+b^{2}+4u^{2},\quad
g_{12}=a^{2}-b^{2}+4uv,\quad
g_{22}=a^{2}+b^{2}+4v^{2}.
$$

故

$$
\rm{I}=(a^{2}+b^{2}+4u^{2})\rm{d}u^{2}+2(a^{2}-b^{2}+4uv)\rm{d}u\,\rm{d}v+(a^{2}+b^{2}+4v^{2})\rm{d}v^{2}.
$$

$\bq$

## 1.9 (函数图的第一基本形式)

求曲面 $z=f(x,y)$ 的第一基本形式.

### 解答 1.9

取参数 $\bs{r}(x,y)=(x,y,f(x,y))$. 按**定义 2.3.1 (第一基本形式)**,

$$
\bs{r}_{x}=(1,0,f_{x}),\quad
\bs{r}_{y}=(0,1,f_{y}),
$$

$$
g_{11}=1+f_{x}^{2},\quad{}g_{12}=f_{x}f_{y},\quad{}g_{22}=1+f_{y}^{2},
$$

其中 $f_{x}=\fr{\pa{}f}{\pa{}x}$, $f_{y}=\fr{\pa{}f}{\pa{}y}$. 故

$$
\rm{I}=(1+f_{x}^{2})\rm{d}x^{2}+2f_{x}f_{y}\,\rm{d}x\,\rm{d}y+(1+f_{y}^{2})\rm{d}y^{2}.
$$

$\bq$

## 1.11 (参数变换下法向的指向)

设 $(x,y)$ 是曲面 $\bs{r}(u,v)$ 的另一组参数, 问: $\bs{r}_u\wedge\bs{r}_v$ 与 $\bs{r}_x\wedge\bs{r}_y$ 的指向是否相同?

### 解答 1.11

不一定相同, 指向是否相同由参数变换的 Jacobi 行列式的符号决定.

由 $\bs{r}(x,y)=\bs{r}(u(x,y),v(x,y))$ 与链式法则,

$$
\bs{r}_{x}=\bs{r}_{u}u_{x}+\bs{r}_{v}v_{x},\quad
\bs{r}_{y}=\bs{r}_{u}u_{y}+\bs{r}_{v}v_{y},
$$

故由外积的双线性与 $\bs{r}_{u}\wedge\bs{r}_{u}=\bs{r}_{v}\wedge\bs{r}_{v}=\bs0$,

$$
\bs{r}_{x}\wedge\bs{r}_{y}
=(u_{x}v_{y}-v_{x}u_{y})\bs{r}_{u}\wedge\bs{r}_{v}
=\det{}J\cdot\bs{r}_{u}\wedge\bs{r}_{v},
\quad{}J:=\fr{\pa(u,v)}{\pa(x,y)}.
$$

于是 $\det{}J>0$ 时两外积同向, $\det{}J<0$ 时反向; 归一化后即**定义 2.1.2 (单位法向与定向)** 所述: 定向由参数化本身给出, 参数反向则 $\bs{n}$ 同时反向.

$\bq$

## 1.14 (第二基本形式的计算)

求下列曲面的第二基本形式:

(1) $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$;

(2) $\bs{r}(u,v)=(a(u+v),b(u-v),u^2+v^2)$.

### 解答 1.14

两小题都先按**定义 2.1.2 (单位法向与定向)** 取单位法向 $\bs{n}=\fr{\bs{r}_{u}\wedge\bs{r}_{v}}{\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv}$, 再按**定义 2.5.2 (第二基本形式)** 算 $b_{\alpha\beta}=\lang\bs{r}_{\alpha\beta},\bs{n}\rang$.

(1) $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$. 由 解答 1.8 (1),

$$
\bs{r}_{u}=(\cos{}v,\sin{}v,0),\quad\bs{r}_{v}=(-u\sin{}v,u\cos{}v,b),
$$

$$
\bs{r}_{u}\wedge\bs{r}_{v}=(b\sin{}v,-b\cos{}v,u),\quad
\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv=\sqrt{b^{2}+u^{2}},
$$

故

$$
\bs{n}=\fr{(b\sin{}v,-b\cos{}v,u)}{\sqrt{b^{2}+u^{2}}}.
$$

二阶偏导

$$
\bs{r}_{uu}=\bs0,\quad
\bs{r}_{uv}=(-\sin{}v,\cos{}v,0),\quad
\bs{r}_{vv}=(-u\cos{}v,-u\sin{}v,0).
$$

于是

$$
b_{11}=\lang\bs{r}_{uu},\bs{n}\rang=0,\quad
b_{12}=\lang\bs{r}_{uv},\bs{n}\rang=\fr{-b\sin^{2}v-b\cos^{2}v}{\sqrt{b^{2}+u^{2}}}=-\fr{b}{\sqrt{b^{2}+u^{2}}},\quad
b_{22}=\lang\bs{r}_{vv},\bs{n}\rang=\fr{bu\sin{}v\cos{}v-bu\cos{}v\sin{}v}{\sqrt{b^{2}+u^{2}}}=0.
$$

故

$$
\rm{II}=-\fr{2b}{\sqrt{b^{2}+u^{2}}}\,\rm{d}u\,\rm{d}v.
$$

$\bq$

(2) $\bs{r}(u,v)=(a(u+v),b(u-v),u^{2}+v^{2})$. 由 解答 1.8 (2),

$$
\bs{r}_{u}=(a,b,2u),\quad\bs{r}_{v}=(a,-b,2v),\quad
\bs{r}_{u}\wedge\bs{r}_{v}=(2b(u+v),2a(u-v),-2ab).
$$

记 $\Delta:=\sqrt{b^{2}(u+v)^{2}+a^{2}(u-v)^{2}+a^{2}b^{2}}$, 则 $\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv=2\Delta$, 故

$$
\bs{n}=\fr{(b(u+v),a(u-v),-ab)}{\Delta}.
$$

二阶偏导 $\bs{r}_{uu}=(0,0,2)$, $\bs{r}_{uv}=\bs0$, $\bs{r}_{vv}=(0,0,2)$, 于是

$$
b_{11}=\fr{2(-ab)}{\Delta}=-\fr{2ab}{\Delta},\quad
b_{12}=0,\quad
b_{22}=-\fr{2ab}{\Delta}.
$$

故

$$
\rm{II}=-\fr{2ab}{\Delta}(\rm{d}u^{2}+\rm{d}v^{2}).
$$

$\bq$

## 1.15 (函数图的第二基本形式)

求曲面 $z=f(x,y)$ 的第二基本形式.

### 解答 1.15

取参数 $\bs{r}(x,y)=(x,y,f(x,y))$, 由 解答 1.9,

$$
\bs{r}_{x}=(1,0,f_{x}),\quad\bs{r}_{y}=(0,1,f_{y}),\quad
\bs{r}_{x}\wedge\bs{r}_{y}=(-f_{x},-f_{y},1),
$$

$$
\lv\bs{r}_{x}\wedge\bs{r}_{y}\rv=\sqrt{1+f_{x}^{2}+f_{y}^{2}},
$$

故由**定义 2.1.2 (单位法向与定向)**,

$$
\bs{n}=\fr{(-f_{x},-f_{y},1)}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}.
$$

二阶偏导 $\bs{r}_{xx}=(0,0,f_{xx})$, $\bs{r}_{xy}=(0,0,f_{xy})$, $\bs{r}_{yy}=(0,0,f_{yy})$, 按**定义 2.5.2 (第二基本形式)**

$$
b_{11}=\fr{f_{xx}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}},\quad
b_{12}=\fr{f_{xy}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}},\quad
b_{22}=\fr{f_{yy}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}.
$$

故

$$
\rm{II}=\fr{f_{xx}\,\rm{d}x^{2}+2f_{xy}\,\rm{d}x\,\rm{d}y+f_{yy}\,\rm{d}y^{2}}{\sqrt{1+f_{x}^{2}+f_{y}^{2}}}.
$$

$\bq$

## 2 (单位球面的三种参数化与基本形式)

对于曲面 $S^{2}(1)=\{(x,y,z)\mid{}x^{2}+y^{2}+z^{2}=1\}$, 利用三种参数表示, 分别确定其切空间和法线; 计算第一基本形式和第二基本形式.

### 解答 2

先对单位球面的任一参数化 $\bs{r}=\bs{r}(u,v)$ 作通用处理. 由 $\lang\bs{r},\bs{r}\rang\equiv1$ 对参数求偏导得 $\lang\bs{r}_{u},\bs{r}\rang=\lang\bs{r}_{v},\bs{r}\rang=0$, 故 $\bs{r}$ 与 $\bs{r}_{u}$, $\bs{r}_{v}$ 都垂直; 由**定义 2.1.3 (切平面)**, 切平面 $\op{span}\{\bs{r}_{u},\bs{r}_{v}\}$ 的正交补正是 $\op{span}\{\bs{r}\}$, 故

$$
T_{\bs{r}}S=\{\bs{w}:\lang\bs{w},\bs{r}\rang=0\},\quad
\bs{n}=\fr{\bs{r}_{u}\wedge\bs{r}_{v}}{\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv}=\sigma\bs{r},\quad\sigma=\pm1,
$$

其中 $\sigma$ 由 $\bs{r}_{u}\wedge\bs{r}_{v}$ 与 $\bs{r}$ 同向或反向决定 (**定义 2.1.2 (单位法向与定向)**). 第二基本形式与第一基本形式的关系. 由 $\lang\bs{r}_{\alpha},\bs{r}\rang\equiv0$ 对 $u^{\beta}$ 求导,

$$
0=\lang\bs{r}_{\alpha\beta},\bs{r}\rang+\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang=\lang\bs{r}_{\alpha\beta},\bs{r}\rang+g_{\alpha\beta},
$$

即 $\lang\bs{r}_{\alpha\beta},\bs{r}\rang=-g_{\alpha\beta}$. 由 $\bs{n}=\sigma\bs{r}$ 与**定义 2.5.2 (第二基本形式)**,

$$
b_{\alpha\beta}=\lang\bs{r}_{\alpha\beta},\bs{n}\rang=\sigma\lang\bs{r}_{\alpha\beta},\bs{r}\rang=-\sigma{}g_{\alpha\beta},
$$

故

$$
\rm{II}=-\sigma{}g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}=-\sigma\,\rm{I}.
$$

下面逐组参数给出 $T_{\bs{r}}S$, $\bs{n}$, $\rm{I}$, $\rm{II}$.

(i) 球坐标. 取

$$
\bs{r}(\theta,\varphi)=(\sin\varphi\cos\theta,\sin\varphi\sin\theta,\cos\varphi),\quad\varphi\in(0,\pi),\theta\in\left[0,2\pi\right).
$$

坐标切向量与法向:

$$
\bs{r}_{\theta}=(-\sin\varphi\sin\theta,\sin\varphi\cos\theta,0),\quad
\bs{r}_{\varphi}=(\cos\varphi\cos\theta,\cos\varphi\sin\theta,-\sin\varphi),
$$

$$
\bs{r}_{\theta}\wedge\bs{r}_{\varphi}=-\sin\varphi(\sin\varphi\cos\theta,\sin\varphi\sin\theta,\cos\varphi)=-\sin\varphi\,\bs{r}.
$$

$\varphi\in(0,\pi)$ 时 $\sin\varphi>0$, $\lv\bs{r}_{\theta}\wedge\bs{r}_{\varphi}\rv=\sin\varphi$, 由**定义 2.1.2 (单位法向与定向)**, $\bs{n}=-\bs{r}$ (内法向, $\sigma=-1$). 由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=\lang\bs{r}_{\theta},\bs{r}_{\theta}\rang=\sin^{2}\varphi,\quad
g_{12}=0,\quad
g_{22}=\lang\bs{r}_{\varphi},\bs{r}_{\varphi}\rang=1,
$$

故 $\rm{I}=\sin^{2}\varphi\,\rm{d}\theta^{2}+\rm{d}\varphi^{2}$, 由 $\rm{II}=-\sigma\,\rm{I}$ 得 $\rm{II}=\rm{I}$.

$\bq$

(ii) 函数图 (上半球). 取

$$
\bs{r}(x,y)=(x,y,\sqrt{1-x^{2}-y^{2}}),\quad{}x^{2}+y^{2}<1.
$$

记 $f:=\sqrt{1-x^{2}-y^{2}}$, 则 $f_{x}=-\fr{x}{f}$, $f_{y}=-\fr{y}{f}$. 坐标切向量

$$
\bs{r}_{x}=(1,0,-\fr{x}{f}),\quad
\bs{r}_{y}=(0,1,-\fr{y}{f}),
$$

$$
\bs{r}_{x}\wedge\bs{r}_{y}=(\fr{x}{f},\fr{y}{f},1)=\fr{1}{f}(x,y,f)=\fr{1}{f}\,\bs{r},\quad
\lv\bs{r}_{x}\wedge\bs{r}_{y}\rv=\fr{1}{f},
$$

故 $\bs{n}=\bs{r}$ (外法向, $\sigma=+1$). 由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=1+\fr{x^{2}}{f^{2}}=\fr{1-y^{2}}{f^{2}},\quad
g_{12}=\fr{xy}{f^{2}},\quad
g_{22}=1+\fr{y^{2}}{f^{2}}=\fr{1-x^{2}}{f^{2}},
$$

其中用了 $f^{2}=1-x^{2}-y^{2}$. 故

$$
\rm{I}=\fr{(1-y^{2})\rm{d}x^{2}+2xy\,\rm{d}x\,\rm{d}y+(1-x^{2})\rm{d}y^{2}}{1-x^{2}-y^{2}},
\quad\rm{II}=-\rm{I}.
$$

$\bq$

(iii) 球极投影. 取从北极 $(0,0,1)$ 的球极投影

$$
\bs{r}(u,v)=\fr{(2u,2v,u^{2}+v^{2}-1)}{1+u^{2}+v^{2}},\quad(u,v)\in\bb{R}^{2}.
$$

记 $\rho^{2}:=u^{2}+v^{2}$, $D:=1+\rho^{2}$, 则 $\bs{r}=\fr{1}{D}(2u,2v,\rho^{2}-1)$, 且由 $(2u)^{2}+(2v)^{2}+(\rho^{2}-1)^{2}=(1+\rho^{2})^{2}$ 知 $\lv\bs{r}\rv=1$. 坐标切向量

$$
\bs{r}_{u}=\fr{2}{D^{2}}(1+v^{2}-u^{2},-2uv,2u),\quad
\bs{r}_{v}=\fr{2}{D^{2}}(-2uv,1+u^{2}-v^{2},2v),
$$

$$
\bs{r}_{u}\wedge\bs{r}_{v}=\fr{4}{D^{3}}(-2u,-2v,1-\rho^{2})=\fr{4}{D^{3}}(-D)\bs{r}=-\fr{4}{D^{2}}\,\bs{r},\quad
\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv=\fr{4}{D^{2}},
$$

故 $\bs{n}=-\bs{r}$ (内法向, $\sigma=-1$). 由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=\lang\bs{r}_{u},\bs{r}_{u}\rang=\fr{4}{D^{2}},\quad
g_{12}=0,\quad
g_{22}=\lang\bs{r}_{v},\bs{r}_{v}\rang=\fr{4}{D^{2}},
$$

故

$$
\rm{I}=\fr{4(\rm{d}u^{2}+\rm{d}v^{2})}{(1+u^{2}+v^{2})^{2}},\quad\rm{II}=\rm{I}.
$$

$\bq$
