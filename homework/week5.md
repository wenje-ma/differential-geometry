# week5

> **定义 2.1.1 (参数曲面)**
> 
> 设 $D\subset{}E^{2}$ 是平面区域, $\bs{r}:D\to{}E^{3}$, $\bs{r}(u^{1},u^{2})=(x(u^{1},u^{2}),y(u^{1},u^{2}),z(u^{1},u^{2}))$ 是 $C^{k}$ ($k\ge1$) 映射. 记坐标切向量 $\bs{r}_{\alpha}:=\fr{\pa\bs{r}}{\pa{}u^{\alpha}}$, $\alpha=1,2$. 若处处有 $\op{rank}(\bs{r}_{1},\bs{r}_{2})=2$, 即 $\bs{r}_{1}\wedge\bs{r}_{2}\ne\bs0$, 则称 $\bs{r}(D)\subset{}E^{3}$ 是一张正则 $C^{k}$ 参数曲面, 记作 $S$.

> **定义 2.1.2 (单位法向与定向)**
> 
> 由正则性 $\bs{r}_{1}\wedge\bs{r}_{2}\ne\bs0$, 曲面上每点有确定的单位法向 $\bs{n}:=\fr{\bs{r}_{1}\wedge\bs{r}_{2}}{\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv}$. $\{\bs{r}_{1},\bs{r}_{2},\bs{n}\}$ 构成 $E^{3}$ 的一组正定向标架, 定向由参数化本身给出; 参数反向则 $\bs{n}$ 同时反向.

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\rm{I}:=\lang\rm{d}\bs{r},\rm{d}\bs{r}\rang=g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式 (即弧长平方 $\rm{d}s^{2}$), 其中 $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$. 它给出切向量长度的平方: 对切向量 $\bs{w}=w^{\alpha}\bs{r}_{\alpha}\in{}T_{\bs{r}(u_{0})}S$, $\lang\bs{w},\bs{w}\rang=g_{\alpha\beta}w^{\alpha}w^{\beta}$.

> **命题 2.3.2 (第一基本形式与参数选取无关)**
> 
> 第一基本形式不依赖于曲面的参数选取.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\rm{II}:=\lang\bs{r}_{\alpha\beta},\bs{n}\rang\rm{d}u^{\alpha}\rm{d}u^{\beta}=b_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\bs{r}_{\alpha\beta},\bs{n}\rang$. 等价地 $\rm{II}=-\lang\rm{d}\bs{r},\rm{d}\bs{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$, 故交叉项合并为 $2b_{12}\,\rm{d}u^{1}\rm{d}u^{2}$.

> **定义 2.6.1 (Weingarten 变换/形状算子)**
> 
> 设 $\bs{n}$ 是正则参数曲面 $\bs{r}:D\to{}S$ 的单位法向向量场. 由 $\pa_{\beta}\bs{n}$ 是切向量, 故 $\rm{d}\bs{n}$ 把切向量映到切向量: 对 $\bs{v}=v^{\alpha}\bs{r}_{\alpha}\in{}T_{\bs{r}(u_{0})}S$, $\rm{d}\bs{n}(\bs{v})=v^{\alpha}\pa_{\alpha}\bs{n}=-v^{\alpha}b^{\beta}{}_{\alpha}\bs{r}_{\beta}\in{}T_{\bs{r}(u_{0})}S$. 定义 $W:=-\rm{d}\bs{n}:T_{\bs{r}(u_{0})}S\to{}T_{\bs{r}(u_{0})}S$, 它是切空间到自身的线性映射, 称为曲面的 Weingarten 变换 (形状算子); 在自然基 $\{\bs{r}_{1},\bs{r}_{2}\}$ 下其系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$.

> **定义 3.1.3 (主曲率与主方向)**
> 
> $k_{1}(u),k_{2}(u)$ (即 $W$ 的两个特征值) 称为曲面 $S$ 在 $\bs{r}(u)$ 点的主曲率; $W$ 的单位特征向量 $\bs{e}_{1},\bs{e}_{2}$ 称为该点的主方向.

> **例 3.2.2 (法曲率的定义式)**
> 
> 沿弧长参数曲线 $\bs{c}(s)$, 把 $\ddot{\bs{c}}$ 的法向部分系数定义为法曲率 $k_{n}:=b_{\alpha\beta}\dot{u}^{\alpha}\dot{u}^{\beta}$. 若参数 $u^{\alpha}=u^{\alpha}(t)$ 不必是弧长, 则 $k_{n}=\left.\fr{b_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}}{g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}}\right|_{u=u(t)}=\left.\fr{\rm{II}}{\rm{I}}\right|_{u=u(t)}$.

> **命题 3.3.1 (在一点同时对角化 $g$ 与 $b$)**
> 
> 在任一固定点 $u_{0}\in{}D$, 存在该点处的线性参数变换, 使得新参数基恰为单位正交主方向: 即 $\bs{r}_{\alpha}(u_{0})=\bs{e}_{\alpha}$, 从而在 $u_{0}$ 处 $g_{\alpha\beta}(u_{0})=\delta_{\alpha\beta}$, $b_{\alpha\beta}(u_{0})=k_{\alpha}\delta_{\alpha\beta}$ ($\alpha$ 不求和).

> **命题 3.3.3 (Euler 公式)**
> 
> 设 $\bs{e}_{1},\bs{e}_{2}$ 是 $S$ 在 $\bs{r}(u_{0})$ 的单位正交主方向, $k_{1},k_{2}$ 是对应主曲率. 对任意单位切向量 $\bs{v}\in{}T_{\bs{r}(u_{0})}S$, 设 $\theta$ 为 $\bs{v}$ 与 $\bs{e}_{1}$ 的夹角, 则沿 $\bs{v}$ 的法曲率为 $k_{n}(\bs{v})=k_{1}\cos^{2}\theta+k_{2}\sin^{2}\theta$.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_{1},k_{2}$. 称 $H:=\fr{k_{1}+k_{2}}{2}$ 为曲面在该点的平均曲率, 称 $K:=k_{1}k_{2}$ 为曲面在该点的总曲率 (Gauss 曲率).

> **命题 3.6.2 (特征方程与 $H,K$)**
> 
> 主曲率 $k_{1},k_{2}$ 是方程 $\det(b_{\alpha\beta}-kg_{\alpha\beta})=0$ 的根, 该方程等价于 $k^{2}-2Hk+K=0$.

> **定义 3.8.2 (椭圆点, 双曲点, 抛物点与平点)**
> 
> 设 $\bs{r}(u_{0})\in{}S$, 主曲率 $k_{1}(u_{0})\le{}k_{2}(u_{0})$. 若 $k_{1}k_{2}>0$ (即 $K>0$), 称 $\bs{r}(u_{0})$ 为椭圆点; 若 $k_{1}k_{2}<0$ (即 $K<0$), 称它为双曲点; 若 $k_{1}k_{2}=0$ (即 $K=0$), 称它为抛物点, 若更有 $k_{1}=k_{2}=0$ (即 $b_{\alpha\beta}(u_{0})=0$), 称它为平点.

> **定义 5.4.1 (直纹面)**
> 
> 设 $\bs{c},\bs{l}$ 是区间 $I$ 上的光滑向量值函数, $\lv\bs{l}(t)\rv\equiv1$, 且 $\bs{c}'(t)$ 与 $\bs{l}(t)$ 处处线性无关. 由一族直线生成的曲面 $\bs{r}(t,u)=\bs{c}(t)+u\,\bs{l}(t)$ 称为直纹面; 对固定的 $t$, 直线 $u\mapsto\bs{r}(t,u)$ 称为直线 (直母线), $\bs{c}(t)$ 称为准线.

> **例 5.4.2 (直纹面的特殊类型)**
> 
> (1) 若 $\bs{l}\equiv$ 常向量, 直母线互相平行, 曲面是柱面; (2) 若 $\bs{c}\equiv$ 常向量, 所有直母线过同一固定点, 曲面是锥面; (3) 若 $\bs{l}=\fr{\bs{c}'}{\lv\bs{c}'\rv}$, 直母线沿准线的切线方向, 曲面是切线面.

## 1 (函数图的 $\rm{I},\rm{II}$ 与平均, Gauss 曲率)

设 $f:D\subset\bb{R}^{2}\to\bb{R}$ 是光滑函数, 而且正则曲面 $S:=\{(x,y,f(x,y))\mid(x,y)\in{}D\}$ 是 $f$ 的图. 试确定 $S$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

### 解答 1

取参数化 $\bs{r}(x,y)=(x,y,f(x,y))$. 坐标切向量

$$
\bs{r}_{x}=(1,0,f_{x}),\quad\bs{r}_{y}=(0,1,f_{y}),
$$

由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=1+f_{x}^{2},\quad{}g_{12}=f_{x}f_{y},\quad{}g_{22}=1+f_{y}^{2},
$$

$$
\rm{I}=(1+f_{x}^{2})\rm{d}x^{2}+2f_{x}f_{y}\,\rm{d}x\,\rm{d}y+(1+f_{y}^{2})\rm{d}y^{2}.
$$

又 $\bs{r}_{x}\wedge\bs{r}_{y}=(-f_{x},-f_{y},1)$, $\lv\bs{r}_{x}\wedge\bs{r}_{y}\rv=\sqrt{1+f_{x}^{2}+f_{y}^{2}}=:W$, 由**定义 2.1.2 (单位法向与定向)**

$$
\bs{n}=\fr{(-f_{x},-f_{y},1)}{W}.
$$

二阶偏导 $\bs{r}_{xx}=(0,0,f_{xx})$, $\bs{r}_{xy}=(0,0,f_{xy})$, $\bs{r}_{yy}=(0,0,f_{yy})$, 由**定义 2.5.2 (第二基本形式)**

$$
b_{11}=\fr{f_{xx}}{W},\quad{}b_{12}=\fr{f_{xy}}{W},\quad{}b_{22}=\fr{f_{yy}}{W},
$$

$$
\rm{II}=\fr{f_{xx}\,\rm{d}x^{2}+2f_{xy}\,\rm{d}x\,\rm{d}y+f_{yy}\,\rm{d}y^{2}}{W}.
$$

两行列式: $\det(g_{\alpha\beta})=(1+f_{x}^{2})(1+f_{y}^{2})-f_{x}^{2}f_{y}^{2}=1+f_{x}^{2}+f_{y}^{2}=W^{2}$, $\det(b_{\alpha\beta})=\fr{f_{xx}f_{yy}-f_{xy}^{2}}{W^{2}}$. 由**命题 3.6.2 (特征方程与 $H,K$)**, 主曲率是 $k^{2}-2Hk+K=0$ 的根, 而 $\det(g^{-1}b)=K$, $\op{tr}(g^{-1}b)=2H$, 其中 $2\times2$ 情形

$$
\op{tr}(g^{-1}b)=\fr{b_{11}g_{22}-2b_{12}g_{12}+b_{22}g_{11}}{\det(g_{\alpha\beta})}.
$$

故由**定义 3.6.1 (平均曲率与总曲率)** 与上式,

$$
K=\fr{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=\fr{f_{xx}f_{yy}-f_{xy}^{2}}{W^{4}}=\fr{f_{xx}f_{yy}-f_{xy}^{2}}{(1+f_{x}^{2}+f_{y}^{2})^{2}},
$$

$$
H=\fr{b_{11}g_{22}-2b_{12}g_{12}+b_{22}g_{11}}{2\det(g_{\alpha\beta})}
=\fr{(1+f_{y}^{2})f_{xx}-2f_{x}f_{y}f_{xy}+(1+f_{x}^{2})f_{yy}}{2W^{3}}
=\fr{(1+f_{y}^{2})f_{xx}-2f_{x}f_{y}f_{xy}+(1+f_{x}^{2})f_{yy}}{2(1+f_{x}^{2}+f_{y}^{2})^{3/2}}.
$$

$\bq$

## 2.18 (法曲率为常数的旋转面)

$S$ 由 $x^{2}+y^{2}-f(z)=0$ 给定, $f(0)=0$, $f'(0)\ne0$, 证明 $S$ 在 $(0,0,0)$ 的法曲率为常数.

### 解答 2.18

记 $\Phi(x,y,z):=x^{2}+y^{2}-f(z)$, 则 $S=\{\Phi=0\}$, 且

$$
\nabla\Phi(0,0,0)=\left.(2x,2y,-f'(z))\right|_{(0,0,0)}=(0,0,-f'(0))\ne\bs0.
$$

因 $\Phi_{z}(0,0,0)=-f'(0)\ne0$, 由隐函数定理, 在 $(0,0,0)$ 邻近 $S$ 可作为 $z$ 关于 $x,y$ 的图, 以 $z=z(x,y)$ 记之, 且由 $x^{2}+y^{2}=f(z)$ 知 $z$ 只通过 $\rho^{2}:=x^{2}+y^{2}$ 依赖 $x,y$, 即

$$
z=\psi(\rho^{2}),\quad\psi(0)=0,
$$

其中 $\psi(0)=0$ 来自 $f(0)=0$. 对 $f(\psi(\rho^{2}))=\rho^{2}$ 关于 $\rho^{2}$ 求导得 $f'(z)\psi'(\rho^{2})=1$, 在 $\rho=0$ (即 $z=0$) 处

$$
\psi'(0)=\fr{1}{f'(0)}.
$$

由**定义 2.1.1 (参数曲面)**, 该图是 $S$ 在原点邻近的正则参数化 (因 $f'(0)\ne0$ 使 $1+f_{x}^{2}+f_{y}^{2}>0$, 见下文). 对 $u(x,y):=\psi(x^{2}+y^{2})$ 用 解答 1 的函数图公式: 记 $u_{x},u_{y},u_{xx},u_{xy},u_{yy}$ 为其偏导,

$$
u_{x}=2x\psi',\quad{}u_{y}=2y\psi',\quad
u_{xx}=2\psi'+4x^{2}\psi'',\quad{}u_{xy}=4xy\psi'',\quad{}u_{yy}=2\psi'+4y^{2}\psi''.
$$

在 $(0,0)$ 处 $u_{x}=u_{y}=0$, $u_{xx}=u_{yy}=2\psi'(0)$, $u_{xy}=0$, 故 $W=\sqrt{1+0+0}=1$, 且由 解答 1,

$$
\rm{I}=\rm{d}x^{2}+\rm{d}y^{2},\quad
\rm{II}=2\psi'(0)(\rm{d}x^{2}+\rm{d}y^{2}),
$$

即 $g_{11}=g_{22}=1$, $g_{12}=0$, $b_{11}=b_{22}=2\psi'(0)$, $b_{12}=0$. 于是由**命题 3.3.1 (在一点同时对角化 $g$ 与 $b$)** (此参数在原点已是同时对角化的单位正交主方向), 两个主曲率相等,

$$
k_{1}=k_{2}=2\psi'(0)=\fr{2}{f'(0)}.
$$

由**例 3.2.2 (法曲率的定义式)**, 沿任一非零切方向 $(\rm{d}x,\rm{d}y)$ 的法曲率为 $\fr{\rm{II}}{\rm{I}}$, 而此处 $\rm{II}=2\psi'(0)\rm{I}$, 故

$$
k_{n}=\fr{\rm{II}}{\rm{I}}=2\psi'(0)=\fr{2}{f'(0)}
$$

与切方向无关; 也可直接由**命题 3.3.3 (Euler 公式)** 看出: $k_{n}=k_{1}\cos^{2}\theta+k_{2}\sin^{2}\theta=k(\cos^{2}\theta+\sin^{2}\theta)=k$, 故 $S$ 在 $(0,0,0)$ 的法曲率为常数 $\fr{2}{f'(0)}$.

$\bq$

## 2.2 (隐函数型曲面的基本量与曲率)

试确定隐函数型曲面 $S:=\{(x,y,z)\mid{}F(x,y,z)=0\}$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

### 解答 2.2

在 $F_{z}\ne0$ 的邻域, 由隐函数定理, $S$ 是图 $z=z(x,y)$, 满足 $F(x,y,z(x,y))\equiv0$, 且

$$
z_{x}=-\fr{F_{x}}{F_{z}},\quad{}z_{y}=-\fr{F_{y}}{F_{z}}.
$$

由**定义 2.1.1 (参数曲面)**, 图 $\bs{r}(x,y)=(x,y,z(x,y))$ 在 $1+z_{x}^{2}+z_{y}^{2}>0$ 处是正则参数化, 而 $1+z_{x}^{2}+z_{y}^{2}=\fr{F_{x}^{2}+F_{y}^{2}+F_{z}^{2}}{F_{z}^{2}}>0$. 由 解答 1 的函数图公式与上式,

$$
\rm{I}=(1+z_{x}^{2})\rm{d}x^{2}+2z_{x}z_{y}\,\rm{d}x\,\rm{d}y+(1+z_{y}^{2})\rm{d}y^{2}
=\fr{(F_{x}^{2}+F_{z}^{2})\rm{d}x^{2}+2F_{x}F_{y}\,\rm{d}x\,\rm{d}y+(F_{y}^{2}+F_{z}^{2})\rm{d}y^{2}}{F_{z}^{2}}.
$$

为算 $\rm{II}$ 需 $z$ 的二阶偏导. 对 $z_{x}=-F_{x}/F_{z}$ 关于 $x$ 求导, 用 $\fr{\rm{d}}{\rm{d}x}F_{x}=F_{xx}+F_{xz}z_{x}$, $\fr{\rm{d}}{\rm{d}x}F_{z}=F_{xz}+F_{zz}z_{x}$ 与 $z_{x}F_{z}=-F_{x}$,

$$
z_{xx}=-\fr{(F_{xx}+F_{xz}z_{x})F_{z}-F_{x}(F_{xz}+F_{zz}z_{x})}{F_{z}^{2}}
=\fr{-F_{xx}F_{z}^{2}+2F_{x}F_{xz}F_{z}-F_{x}^{2}F_{zz}}{F_{z}^{3}},
$$

同理

$$
z_{yy}=\fr{-F_{yy}F_{z}^{2}+2F_{y}F_{yz}F_{z}-F_{y}^{2}F_{zz}}{F_{z}^{3}},
$$

$$
z_{xy}=\fr{-F_{xy}F_{z}^{2}+F_{x}F_{yz}F_{z}+F_{y}F_{xz}F_{z}-F_{x}F_{y}F_{zz}}{F_{z}^{3}}.
$$

记 $W:=\sqrt{1+z_{x}^{2}+z_{y}^{2}}=\fr{\sqrt{F_{x}^{2}+F_{y}^{2}+F_{z}^{2}}}{\lv{}F_{z}\rv}$, 由 解答 1 与**定义 2.5.2 (第二基本形式)**,

$$
\rm{II}=\fr{z_{xx}\,\rm{d}x^{2}+2z_{xy}\,\rm{d}x\,\rm{d}y+z_{yy}\,\rm{d}y^{2}}{W},
$$

其中 $z_{x},z_{y},z_{xx},z_{xy},z_{yy}$ 由上式代入. 由 解答 1 的公式, 图 $z=z(x,y)$ 的

$$
K=\fr{z_{xx}z_{yy}-z_{xy}^{2}}{(1+z_{x}^{2}+z_{y}^{2})^{2}},\quad
H=\fr{(1+z_{y}^{2})z_{xx}-2z_{x}z_{y}z_{xy}+(1+z_{x}^{2})z_{yy}}{2(1+z_{x}^{2}+z_{y}^{2})^{3/2}},
$$

而 解答 1 中 $H,K$ 的这两个表达式正是**定义 3.6.1 (平均曲率与总曲率)** 与**命题 3.6.2 (特征方程与 $H,K$)** 的直接推论 ($K=\fr{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}$, $2H=\op{tr}(g^{-1}b)$). 把 $z_{x},z_{y},z_{xx},z_{xy},z_{yy}$ 的表达式代入并约去 $F_{z}$ 的幂, 即得隐函数型曲面的 Gauss 曲率与平均曲率: 例如 $K$ 的分母 $(1+z_{x}^{2}+z_{y}^{2})^{2}=\fr{(F_{x}^{2}+F_{y}^{2}+F_{z}^{2})^{2}}{F_{z}^{4}}$, 而分子 $z_{xx}z_{yy}-z_{xy}^{2}$ 是 $F$ 的二阶偏导的二次型除以 $F_{z}^{6}$, 故 $K$ 是关于 $F_{x},F_{y},F_{z},F_{xx},F_{xy},\dots,F_{zz}$ 的有理式, 只在 $S$ 上取值.

$\bq$

## 3.27 (平行曲面的曲率)

设曲面 $S:\bs{r}=\bs{r}(u,v)$ 上没有抛物点, $\bs{n}$ 是 $S$ 的法向量; 曲面 $S_{\lambda}:\bs{r}_{\lambda}(u,v)=\bs{r}(u,v)+\lambda\bs{n}(u,v)$ (常数 $\lambda$ 充分小) 称为 $S$ 的平行曲面.

(1) 证明 $S$ 与 $S_{\lambda}$ 在对应点的切平面平行;

(2) 可以选取 $S_{\lambda}$ 的单位法向量 $\bs{n}_{\lambda}$, 使得 $S_{\lambda}$ 的 Gauss 曲率与平均曲率分别为 $K_{\lambda}=\fr{K}{1-2\lambda{}H+\lambda^{2}K}$, $H_{\lambda}=\fr{H-\lambda{}K}{1-2\lambda{}H+\lambda^{2}K}$.

### 解答 3.27

以 $k_{1},k_{2}$ 记 $S$ 的主曲率, 由**定义 3.6.1 (平均曲率与总曲率)**, $H=\fr{k_{1}+k_{2}}{2}$, $K=k_{1}k_{2}$.

(1) 切平面平行. 由**定义 2.6.1 (Weingarten 变换/形状算子)**, $\bs{n}_{\alpha}=-\rm{d}\bs{n}(\bs{r}_{\alpha})=W(\bs{r}_{\alpha})\in{}T_{\bs{r}}S$ 是切向量, 故

$$
\pa_{\alpha}\bs{r}_{\lambda}=\bs{r}_{\alpha}+\lambda\bs{n}_{\alpha}\in{}T_{\bs{r}}S,\quad\alpha=1,2.
$$

于是 $T_{\bs{r}_{\lambda}}S_{\lambda}=\op{span}\{\bs{r}_{\lambda,1},\bs{r}_{\lambda,2}\}\subset{}T_{\bs{r}}S$. 反之, 由**命题 3.3.1 (在一点同时对角化 $g$ 与 $b$)**, 在点 $P$ 取同时对角化的单位正交主方向参数, 使 $g_{\alpha\beta}=\delta_{\alpha\beta}$, $b_{\alpha\beta}=k_{\alpha}\delta_{\alpha\beta}$; 由**定义 3.1.3 (主曲率与主方向)**, $\bs{r}_{\alpha}$ 是 $W$ 的特征向量, $W(\bs{r}_{\alpha})=k_{\alpha}\bs{r}_{\alpha}$, 故 $\bs{n}_{\alpha}=-k_{\alpha}\bs{r}_{\alpha}$, 从而

$$
\bs{r}_{\lambda,\alpha}=\bs{r}_{\alpha}+\lambda\bs{n}_{\alpha}=(1-\lambda{}k_{\alpha})\bs{r}_{\alpha}.
$$

$S$ 上无抛物点即由**定义 3.8.2 (椭圆点, 双曲点, 抛物点与平点)**, $K=k_{1}k_{2}\ne0$, 故 $k_{1},k_{2}$ 都非零; 在该点的邻域内 $\lv{}k_{\alpha}\rv$ 有界, 取 $\lambda$ 充分小使 $1-\lambda{}k_{\alpha}\ne0$ ($\alpha=1,2$). 此时 $\bs{r}_{\lambda,1},\bs{r}_{\lambda,2}$ 线性无关, $\dim{}T_{\bs{r}_{\lambda}}S_{\lambda}=2$, 与 $T_{\bs{r}}S$ 的二维子空间 $T_{\bs{r}}S$ 同维且含于其中, 故

$$
T_{\bs{r}_{\lambda}}S_{\lambda}=T_{\bs{r}}S,
$$

即对应点的切平面平行. 又 $\bs{r}_{\lambda,1}\wedge\bs{r}_{\lambda,2}=(1-\lambda{}k_{1})(1-\lambda{}k_{2})\bs{r}_{1}\wedge\bs{r}_{2}$, 在 $\lambda$ 充分小时其系数为正, 由**定义 2.1.2 (单位法向与定向)** 可取单位法向

$$
\bs{n}_{\lambda}=\bs{n}.
$$

(2) Gauss 曲率与平均曲率.

沿用 (1) 中同时对角化的参数 ($g_{\alpha\beta}=\delta_{\alpha\beta}$, $b_{\alpha\beta}=k_{\alpha}\delta_{\alpha\beta}$), 由 $\bs{r}_{\lambda,\alpha}=(1-\lambda{}k_{\alpha})\bs{r}_{\alpha}$ 且 $\bs{r}_{\alpha}$ 两两正交,

$$
\rm{I}_{\lambda}=(1-\lambda{}k_{1})^{2}\rm{d}u^{2}+(1-\lambda{}k_{2})^{2}\rm{d}v^{2}.
$$

再算 $\rm{II}_{\lambda}$. 由 $\bs{n}_{1}=-k_{1}\bs{r}_{1}$ 对 $u$ 求导得 $0=\lang\bs{n}_{11},\bs{n}\rang+\lang\bs{n}_{1},\bs{n}_{1}\rang$, 即 $\lang\bs{n}_{11},\bs{n}\rang=-\lv\bs{n}_{1}\rv^{2}=-k_{1}^{2}$; 同理 $\lang\bs{n}_{22},\bs{n}\rang=-k_{2}^{2}$. 于是由**定义 2.5.2 (第二基本形式)**,

$$
b_{11,\lambda}=\lang\bs{r}_{\lambda,11},\bs{n}\rang=\lang\bs{r}_{11}+\lambda\bs{n}_{11},\bs{n}\rang=b_{11}-\lambda{}k_{1}^{2}=k_{1}-\lambda{}k_{1}^{2}=k_{1}(1-\lambda{}k_{1}),
$$

$$
b_{22,\lambda}=k_{2}(1-\lambda{}k_{2}),\quad
b_{12,\lambda}=\lang\bs{r}_{\lambda,12},\bs{n}\rang=b_{12}-\lambda\lang\bs{n}_{1},\bs{n}_{2}\rang=0,
$$

最后一式因 $\bs{n}_{1}\parallel\bs{r}_{1}$, $\bs{n}_{2}\parallel\bs{r}_{2}$ 而 $\bs{r}_{1}\perp\bs{r}_{2}$; 且 $b_{12}=0$ (同时对角化). 故

$$
\rm{II}_{\lambda}=k_{1}(1-\lambda{}k_{1})\rm{d}u^{2}+k_{2}(1-\lambda{}k_{2})\rm{d}v^{2}.
$$

$\rm{I}_{\lambda}$ 与 $\rm{II}_{\lambda}$ 同时对角且坐标方向是主方向 (仍由**定义 3.1.3 (主曲率与主方向)**: $\{1,2\}$ 方向上的 Weingarten 变换对角), 故 $S_{\lambda}$ 的主曲率由**命题 3.6.2 (特征方程与 $H,K$)** 的特征方程给出, 在同时对角化参数下即比值

$$
k_{\alpha}^{\lambda}=\fr{b_{\alpha\alpha,\lambda}}{g_{\alpha\alpha,\lambda}}=\fr{k_{\alpha}(1-\lambda{}k_{\alpha})}{(1-\lambda{}k_{\alpha})^{2}}=\fr{k_{\alpha}}{1-\lambda{}k_{\alpha}}\quad(\alpha=1,2).
$$

由**定义 3.6.1 (平均曲率与总曲率)**,

$$
K_{\lambda}=k_{1}^{\lambda}k_{2}^{\lambda}=\fr{k_{1}k_{2}}{(1-\lambda{}k_{1})(1-\lambda{}k_{2})}=\fr{K}{1-\lambda(k_{1}+k_{2})+\lambda^{2}k_{1}k_{2}}=\fr{K}{1-2\lambda{}H+\lambda^{2}K},
$$

$$
H_{\lambda}=\fr{k_{1}^{\lambda}+k_{2}^{\lambda}}{2}=\fr{k_{1}(1-\lambda{}k_{2})+k_{2}(1-\lambda{}k_{1})}{2(1-\lambda{}k_{1})(1-\lambda{}k_{2})}
=\fr{H-\lambda{}K}{1-2\lambda{}H+\lambda^{2}K}.
$$

$\bq$

## 4.35 (Scherk 曲面的唯一性)

若曲面 $z=f(x)+g(y)$ 是极小曲面, 证明除相差一个常数外它可以写成 $\fr{1}{a}\ln\fr{\cos{}ay}{\cos{}ax}$, 这个曲面称为 Scherk 曲面.

### 解答 4.35

称 $H\equiv0$ 的曲面为极小曲面 (由**定义 3.6.1 (平均曲率与总曲率)**). 设 $h(x,y)=f(x)+g(y)$, $S$ 是 $h$ 的图. 则由 解答 1, 记 $h_{x}=f'$, $h_{y}=g'$, $h_{xx}=f''$, $h_{xy}=0$, $h_{yy}=g''$, 极小条件 $H\equiv0$ 即

$$
(1+h_{y}^{2})h_{xx}-2h_{x}h_{y}h_{xy}+(1+h_{x}^{2})h_{yy}=0,
$$

代入 $h_{xy}=0$ 得

$$
(1+(g')^{2})f''+(1+(f')^{2})g''=0.
$$

把含 $x$ 与含 $y$ 的项分离:

$$
\fr{f''}{1+(f')^{2}}=-\fr{g''}{1+(g')^{2}}.
$$

左端只依赖 $x$, 右端只依赖 $y$, 故二者同为常数, 记为 $c$:

$$
\fr{f''}{1+(f')^{2}}=c,\quad\fr{g''}{1+(g')^{2}}=-c.
$$

由 $\fr{\rm{d}}{\rm{d}x}\arctan(f')=\fr{f''}{1+(f')^{2}}$, 第一式积分得 $\arctan(f')=cx+\alpha$, 即 $f'=\tan(cx+\alpha)$, 故

$$
f(x)=-\fr{1}{c}\ln\lv\cos(cx+\alpha)\rv+C_{1},
$$

同理 $\fr{\rm{d}}{\rm{d}y}\arctan(g')=-c$ 给出 $g'=\tan(-cy+\beta)$, 故

$$
g(y)=\fr{1}{c}\ln\lv\cos(cy-\beta)\rv+C_{2}.
$$

于是

$$
z=-\fr{1}{c}\ln\lv\cos(cx+\alpha)\rv+\fr{1}{c}\ln\lv\cos(cy-\beta)\rv+C
=\fr{1}{c}\ln\fr{\cos(cy-\beta)}{\cos(cx+\alpha)}+C,
$$

其中 $C=C_{1}+C_{2}$. 作自变量平移 $\bar{x}=x+\fr{\alpha}{c}$, $\bar{y}=y-\fr{\beta}{c}$, 则上式成为 $\fr{1}{c}\ln\fr{\cos{c\bar{y}}}{\cos{c\bar{x}}}+C$, 即除相差常数 $C$ 外具形式 $\fr{1}{a}\ln\fr{\cos{}ay}{\cos{}ax}$ ($a=c$); 常数 $c=0$ 时 $f,g$ 均为线性函数, 曲面是平面, 是极小曲面的退化情形.

$\bq$

## 4.36 (直纹极小曲面与正螺面)

证明正螺面 $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$ 是极小曲面; 并证明直纹极小曲面是平面或正螺面.

### 解答 4.36

(i) 正螺面是极小曲面.

$$
\bs{r}_{u}=(\cos{}v,\sin{}v,0),\quad\bs{r}_{v}=(-u\sin{}v,u\cos{}v,b),
$$

由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=1,\quad{}g_{12}=0,\quad{}g_{22}=u^{2}+b^{2}.
$$

又 $\bs{r}_{u}\wedge\bs{r}_{v}=(b\sin{}v,-b\cos{}v,u)$, $\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv=\sqrt{b^{2}+u^{2}}$, 故由**定义 2.1.2 (单位法向与定向)**

$$
\bs{n}=\fr{(b\sin{}v,-b\cos{}v,u)}{\sqrt{b^{2}+u^{2}}}.
$$

二阶偏导 $\bs{r}_{uu}=\bs0$, $\bs{r}_{uv}=(-\sin{}v,\cos{}v,0)$, $\bs{r}_{vv}=(-u\cos{}v,-u\sin{}v,0)$, 由**定义 2.5.2 (第二基本形式)**

$$
b_{11}=0,\quad
b_{12}=\fr{-b\sin^{2}v-b\cos^{2}v}{\sqrt{b^{2}+u^{2}}}=-\fr{b}{\sqrt{b^{2}+u^{2}}},\quad
b_{22}=\fr{-bu\sin{}v\cos{}v+bu\cos{}v\sin{}v}{\sqrt{b^{2}+u^{2}}}=0.
$$

由**命题 3.6.2 (特征方程与 $H,K$)**, $2H=\op{tr}(g^{-1}b)=\fr{b_{11}g_{22}-2b_{12}g_{12}+b_{22}g_{11}}{\det(g_{\alpha\beta})}=\fr{0-0+0}{u^{2}+b^{2}}=0$, 故 $H\equiv0$, 正螺面是极小曲面.

$\bq$

(ii) 直纹极小曲面是平面或正螺面.

设直纹面 $\bs{r}(t,u)=\bs{c}(t)+u\,\bs{l}(t)$, $\lv\bs{l}\rv\equiv1$, $\bs{c}'$ 与 $\bs{l}$ 线性无关 (**定义 5.4.1 (直纹面)**). 极小指由**定义 3.6.1 (平均曲率与总曲率)** 的 $H\equiv0$. 先归一化 $\lang\bs{c}',\bs{l}\rang=0$. 记 $a:=\lang\bs{c}',\bs{l}\rang$, 取 $f(t):=\int{}a\,\rm{d}t$, $\tilde{\bs{c}}:=\bs{c}-f\bs{l}$. 由 $\lang\bs{l},\bs{l}'\rang=0$,

$$
\lang\tilde{\bs{c}}',\bs{l}\rang=\lang\bs{c}',\bs{l}\rang-f'-f\lang\bs{l}',\bs{l}\rang=a-a=0.
$$

又 $\bs{r}=\tilde{\bs{c}}+(f+u)\bs{l}$, 而 $f+u$ 与 $u$ 取遍同一范围, 直母线族不变, 故可设 $\lang\bs{c}',\bs{l}\rang=0$.

柱面情形 $\bs{l}'\equiv\bs0$. 此时 $\bs{l}$ 为常向量, 由**例 5.4.2 (直纹面的特殊类型)** (1), 曲面是柱面; 且 $\lang\bs{c}',\bs{l}\rang=0$ 给出 $g_{12}=0$, $g_{22}=1$, $g_{11}=\lv\bs{c}'\rv^{2}$, 而 $\bs{r}_{uu}=\bs0$, $\bs{l}'=\bs0$ 给出 $b_{22}=0$, $b_{12}=0$. 由**命题 3.6.2 (特征方程与 $H,K$)**,

$$
H=\fr{b_{11}g_{22}-2b_{12}g_{12}+b_{22}g_{11}}{2\det(g_{\alpha\beta})}=\fr{b_{11}}{2\lv\bs{c}'\rv^{2}},
$$

故 $H\equiv0$ 当且仅当 $b_{11}=\lang\bs{c}'',\bs{n}\rang\equiv0$. 因 $\lang\bs{c}',\bs{l}\rang=0$ 而 $\bs{n}\perp\bs{c}',\bs{l}$, $\{\bs{c}',\bs{l},\bs{n}\}$ 是正交基; 把 $\bs{c}''$ 在此基下展开, $b_{11}\equiv0$ 即 $\bs{c}''$ 沿 $\bs{n}$ 的分量为零, 故 $\bs{c}''\in\op{span}\{\bs{c}',\bs{l}\}$. 取平面 $\Pi:=\op{span}\{\bs{c}'(t_{0}),\bs{l}\}$: 由 $\bs{c}'(t_{0})\in\Pi$ 与 $\bs{c}''\in\op{span}\{\bs{c}',\bs{l}\}\subset\Pi$ 可知 $\bs{c}'(t)\in\Pi$ 对一切 $t$ 成立, 从而

$$
\bs{c}(t)-\bs{c}(t_{0})=\int_{t_{0}}^{t}\bs{c}'\,\rm{d}t\in\Pi.
$$

于是 $\bs{c}$ 与方向 $\bs{l}$ 都平行于固定平面 $\Pi$, 全部直母线落在仿射平面 $\bs{c}(t_{0})+\Pi$ 内, 即 $S$ 是平面的一部分.

非柱面情形 $\bs{l}'\not\equiv\bs0$. 取 $\kappa:=\lv\bs{l}'\rv>0$, $\bs{p}:=\fr{\bs{l}'}{\kappa}$, $\bs{q}:=\bs{l}\wedge\bs{p}$; 由 $\lv\bs{l}\rv=1$ 得 $\lang\bs{l},\bs{l}'\rang=0$, 故 $\lang\bs{l},\bs{p}\rang=0$, $\{\bs{l},\bs{p},\bs{q}\}$ 是右手单位正交标架. 记 $\tau:=\lang\bs{p}',\bs{q}\rang$, 把 $\bs{p}',\bs{q}'$ 在上述标架下展开并用 $\lang\bs{p}',\bs{p}\rang=\lang\bs{q}',\bs{q}\rang=0$ 得

$$
\bs{l}'=\kappa\bs{p},\quad
\bs{p}'=-\kappa\bs{l}+\tau\bs{q},\quad
\bs{q}'=-\tau\bs{p},
$$

其中 $\lang\bs{p}',\bs{l}\rang=-\lang\bs{p},\bs{l}'\rang=-\kappa$, $\lang\bs{q}',\bs{l}\rang=-\lang\bs{q},\bs{l}'\rang=0$, $\lang\bs{q}',\bs{p}\rang=-\lang\bs{q},\bs{p}'\rang=-\tau$.

由上面的 $\lang\bs{c}',\bs{l}\rang=0$, 记 $\bs{c}'=\alpha\bs{p}+\beta\bs{q}$. 于是

$$
\bs{r}_{t}=\bs{c}'+u\bs{l}'=(\alpha+u\kappa)\bs{p}+\beta\bs{q},\quad\bs{r}_{u}=\bs{l},
$$

故 $g_{12}=\lang\bs{r}_{t},\bs{l}\rang=0$, $g_{22}=1$, $g_{11}=(\alpha+u\kappa)^{2}+\beta^{2}$. 且

$$
\bs{r}_{t}\wedge\bs{r}_{u}=(\alpha+u\kappa)(\bs{p}\wedge\bs{l})+\beta(\bs{q}\wedge\bs{l})=-(\alpha+u\kappa)\bs{q}+\beta\bs{p},
$$

故由**定义 2.1.2 (单位法向与定向)**,

$$
\bs{n}=\fr{\beta\bs{p}-(\alpha+u\kappa)\bs{q}}{\sqrt{\beta^{2}+(\alpha+u\kappa)^{2}}}.
$$

二阶偏导: $\bs{r}_{uu}=\bs0$, $\bs{r}_{tu}=\bs{l}'=\kappa\bs{p}$, 且由 $\bs{p}',\bs{q}'$ 的表达式

$$
\bs{c}''=\alpha'\bs{p}+\alpha\bs{p}'+\beta'\bs{q}+\beta\bs{q}'
=-\alpha\kappa\bs{l}+(\alpha'-\beta\tau)\bs{p}+(\alpha\tau+\beta')\bs{q},
$$

$$
\bs{l}''=\kappa'\bs{p}+\kappa\bs{p}'=-\kappa^{2}\bs{l}+\kappa'\bs{p}+\kappa\tau\bs{q},
$$

$$
\bs{r}_{tt}=\bs{c}''+u\bs{l}''
=-\kappa(\alpha+u\kappa)\bs{l}+(\alpha'-\beta\tau+u\kappa')\bs{p}+(\alpha\tau+\beta'+u\kappa\tau)\bs{q}.
$$

由**定义 2.5.2 (第二基本形式)**, $b_{22}=\lang\bs{r}_{uu},\bs{n}\rang=0$, $b_{12}=\lang\bs{r}_{tu},\bs{n}\rang=\fr{\kappa\beta}{\sqrt{\beta^{2}+(\alpha+u\kappa)^{2}}}$, 且

$$
b_{11}=\lang\bs{r}_{tt},\bs{n}\rang
=\fr{(\alpha'-\beta\tau+u\kappa')\beta-(\alpha\tau+\beta'+u\kappa\tau)(\alpha+u\kappa)}{\sqrt{\beta^{2}+(\alpha+u\kappa)^{2}}}.
$$

由**命题 3.6.2 (特征方程与 $H,K$)**, 因 $g_{12}=0$, $g_{22}=1$, $b_{22}=0$,

$$
2H=\fr{b_{11}g_{22}-2b_{12}g_{12}+b_{22}g_{11}}{\det(g_{\alpha\beta})}
=\fr{b_{11}}{(\alpha+u\kappa)^{2}+\beta^{2}},
$$

故 $H\equiv0$ 当且仅当其分子 (关于 $u$ 的多项式) 恒为零. 把分子按 $u$ 的幂整理, 三个系数为

$$
u^{2}:-\kappa^{2}\tau,\quad
u^{1}:\beta\kappa'-\kappa\beta'-2\kappa\alpha\tau,\quad
u^{0}:\alpha'\beta-\alpha\beta'-(\alpha^{2}+\beta^{2})\tau.
$$

由 $\kappa>0$ 与 $u^{2}$ 系数为零得 $\tau\equiv0$; 代入后另两个条件化为

$$
\beta\kappa'=\kappa\beta',\quad\alpha'\beta=\alpha\beta'.\quad(\ast)
$$

于是 $\bs{q}'=-\tau\bs{p}=\bs0$, 即 $\bs{q}$ 为常向量, 而 $\bs{l}\perp\bs{q}$, 故 $\bs{l}$ 在平面 $\bs{q}^{\perp}$ 的单位圆上取值.

若 $\beta\equiv0$: 则 $\bs{c}'=\alpha\bs{p}$ 与 $\bs{p}$ 平行, 而 $\bs{p}\perp\bs{q}$, $\bs{l}\perp\bs{q}$, 故 $\lang\bs{c}',\bs{q}\rang=\lang\bs{l},\bs{q}\rang=0$, 从而 $\lang\bs{c},\bs{q}\rang\equiv$ 常数. 于是全部直母线落在平面 $\{\bs{x}:\lang\bs{x},\bs{q}\rang=\lang\bs{c}(t_{0}),\bs{q}\rang\}$ 内, $S$ 是平面的一部分.

若 $\beta\not\equiv0$: 由 $(\ast)$, $(\fr{\kappa}{\beta})'=0$ 与 $(\fr{\alpha}{\beta})'=0$, 故有常数 $c$ 与 $d\ne0$ 使 $\alpha=c\beta$, $\kappa=d\beta$. 取 $\bs{q}^{\perp}$ 的单位正交基 $\bs{e}_{1},\bs{e}_{2}$ 与函数 $\theta$ 使 $\bs{l}=\cos\theta\,\bs{e}_{1}+\sin\theta\,\bs{e}_{2}$; 由 $\bs{l}'=\theta'(-\sin\theta\,\bs{e}_{1}+\cos\theta\,\bs{e}_{2})$ 与 $\kappa=\lv\bs{l}'\rv$ 知 $\kappa=\lv\theta'\rv$, 取 $\theta'>0$ 的定向后 $\bs{p}=-\sin\theta\,\bs{e}_{1}+\cos\theta\,\bs{e}_{2}$, $\kappa=\theta'$. 由

$$
\bs{c}'=\alpha\bs{p}+\beta\bs{q}=\fr{c}{d}\kappa\bs{p}+\fr{\kappa}{d}\bs{q}=\fr{c}{d}\bs{l}'+\fr{\kappa}{d}\bs{q}
$$

积分 (用 $\kappa=\theta'$) 得

$$
\bs{c}(t)=\fr{c}{d}\bs{l}(t)+\fr{\theta(t)}{d}\bs{q}+\bs{c}_{0},\quad\bs{c}_{0}\text{~为常向量}.
$$

于是

$$
\bs{r}(t,u)=(u+\fr{c}{d})\bs{l}(t)+\fr{\theta(t)}{d}\bs{q}+\bs{c}_{0}.
$$

记 $w:=u+\fr{c}{d}$, $b:=\fr{1}{d}\ne0$; 当 $u$ 取遍 $\bb{R}$ 时 $w$ 也取遍 $\bb{R}$, 故

$$
\bs{r}=w(\cos\theta\,\bs{e}_{1}+\sin\theta\,\bs{e}_{2})+b\theta\,\bs{q}+\bs{c}_{0}.
$$

在以 $(\bs{c}_{0};\bs{e}_{1},\bs{e}_{2},\bs{q})$ 为原点和基的直角坐标 $(X,Y,Z)$ 下, $X=w\cos\theta$, $Y=w\sin\theta$, $Z=b\theta$, 即 $Z=b\arctan\fr{Y}{X}$, 这正是正螺面 $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$ 的方程 (取 $u=w$, $v=\theta$), 即 $S$ 与正螺面只差 $E^{3}$ 的一个刚体运动.

综合两步: 直纹极小曲面是平面或正螺面.

$\bq$

## 5 (曲面的面积与 Gauss 曲率的面积比)

设 $S$ 是参数曲面片 $\bs{r}:D\to\bb{R}^{3}$, $(u,v)\mapsto\bs{r}(u,v)$.

(a) 定义参数曲面片 $S$ 的面积为 $\rm{Area}(S):=\int_{D}\lv\bs{r}_u\times\bs{r}_v\rv\rm{d}u\,\rm{d}v=\int_{D}\sqrt{g_{11}g_{22}-g_{12}^{2}}\,\rm{d}u\,\rm{d}v$. 试证明面积的定义与参数选取无关.

(b) 设 $p_0=\bs{r}(u_0,v_0)$ 是参数曲面片上的一点, 且 Gauss 曲率 $K(p_0)>0$. 考虑参数区域 $D$ 中 $(u_0,v_0)$ 的球形开邻域 $B_{\delta}(u_0,v_0):=\{(u,v)\mid\sqrt{(u-u_0)^{2}+(v-v_0)^{2}}<\delta\}$. 试证明当 $\delta$ 充分小时, $\tilde{\bs{r}}=g\circ\bs{r}:B_{\delta}(u_0,v_0)\to\bb{R}^{3}$, $(u,v)\mapsto\bs{n}(u,v)$ 是参数曲面片, 即单位球面 $S^{2}(1)$ 在点 $\bs{n}(u_0,v_0)$ 附近的参数化, 其中 $g$ 和 $\bs{n}$ 分别是参数曲面片 $S$ 的 Gauss 映射和单位法向量. 进一步证明

$$
K(p_0)=\lim_{\delta\to0}\fr{\rm{Area}(\tilde{\bs{r}}(B_{\delta}(u_0,v_0)))}{\rm{Area}(\bs{r}(B_{\delta}(u_0,v_0)))}.
$$

### 解答 5

(a) 面积与参数选取无关. 由**定义 2.1.2 (单位法向与定向)** 与**定义 2.3.1 (第一基本形式)**, $\bs{r}_{u}\wedge\bs{r}_{v}$ 的长度与 $\det(g_{\alpha\beta})$ 满足

$$
\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv^{2}=\lv\bs{r}_{u}\rv^{2}\lv\bs{r}_{v}\rv^{2}-\lang\bs{r}_{u},\bs{r}_{v}\rang^{2}=g_{11}g_{22}-g_{12}^{2}=\det(g_{\alpha\beta}),
$$

故 $\rm{Area}(S)=\int_{D}\sqrt{\det(g_{\alpha\beta})}\,\rm{d}u\,\rm{d}v$ (面积微元的来处即参数小矩形经 $\bs{r}$ 的像为以 $\bs{r}_{u}\rm{d}u$, $\bs{r}_{v}\rm{d}v$ 为邻边的平行四边形, 其面积为 $\lv\bs{r}_{u}\wedge\bs{r}_{v}\rv\rm{d}u\,\rm{d}v$). 设 $(\tilde{u},\tilde{v})$ 是另一组参数, 由链式法则 $\tilde{\bs{r}}_{\alpha}=\bs{r}_{\ep}\fr{\pa{}u^{\ep}}{\pa\tilde{u}^{\alpha}}$, 故由**命题 2.3.2 (第一基本形式与参数选取无关)**,

$$
\tilde{\rm{I}}=\rm{I},\quad\text{即}\quad(\tilde{g}_{\alpha\beta})=\bs{J}^{\top}(g_{\ep\tau})\bs{J},\quad
\bs{J}:=(\fr{\pa{}u^{\ep}}{\pa\tilde{u}^{\alpha}}).
$$

取行列式得 $\det(\tilde{g}_{\alpha\beta})=(\det\bs{J})^{2}\det(g_{\alpha\beta})$, 而换元公式 $\rm{d}u\,\rm{d}v=\lv\det\bs{J}\rv\rm{d}\tilde{u}\,\rm{d}\tilde{v}$, 故

$$
\sqrt{\det(\tilde{g}_{\alpha\beta})}\,\rm{d}\tilde{u}\,\rm{d}\tilde{v}
=\lv\det\bs{J}\rv\sqrt{\det(g_{\alpha\beta})}\cdot\fr{1}{\lv\det\bs{J}\rv}\,\rm{d}u\,\rm{d}v
=\sqrt{\det(g_{\alpha\beta})}\,\rm{d}u\,\rm{d}v,
$$

即面积与参数选取无关.

$\bq$

(b) $\tilde{\bs{r}}=g\circ\bs{r}$ 是参数曲面片及极限公式. 先证正则性. 由**定义 2.6.1 (Weingarten 变换/形状算子)**, $\bs{n}_{\alpha}=\pa_{\alpha}\bs{n}=-\rm{d}\bs{n}(\bs{r}_{\alpha})=-W(\bs{r}_{\alpha})=-b^{\beta}{}_{\alpha}\bs{r}_{\beta}$, 故 $\bs{n}_{\alpha}$ 在基 $\{\bs{r}_{1},\bs{r}_{2}\}$ 下的系数矩阵为 $(-b^{\beta}{}_{\alpha})$, 得

$$
\bs{n}_{1}\wedge\bs{n}_{2}=(b^{1}{}_{1}b^{2}{}_{2}-b^{2}{}_{1}b^{1}{}_{2})\bs{r}_{1}\wedge\bs{r}_{2}
=\det(g^{-1}b)\bs{r}_{1}\wedge\bs{r}_{2}.
$$

由**定义 3.6.1 (平均曲率与总曲率)** 与**命题 3.6.2 (特征方程与 $H,K$)**, $\det(g^{-1}b)=k_{1}k_{2}=K$, 故

$$
\bs{n}_{1}\wedge\bs{n}_{2}=K\,\bs{r}_{1}\wedge\bs{r}_{2}.
$$

在 $(u_{0},v_{0})$ 处 $K(p_{0})>0$, 而 $K$ 连续, 故存在 $\delta_{0}>0$ 使 $K>0$ 于 $B_{\delta_{0}}(u_{0},v_{0})$. 在该邻域内 $\bs{r}_{1}\wedge\bs{r}_{2}\ne\bs0$ 且 $K\ne0$, 故 $\bs{n}_{1}\wedge\bs{n}_{2}\ne\bs0$, 即 $\bs{n}_{1},\bs{n}_{2}$ 线性无关; 由**定义 2.1.1 (参数曲面)**, $\tilde{\bs{r}}:(u,v)\mapsto\bs{n}(u,v)$ 是正则参数曲面片. 又 $\lv\bs{n}\rv=1$, 故 $\tilde{\bs{r}}$ 取值于 $S^{2}(1)$, 是单位球面在 $\bs{n}(u_{0},v_{0})$ 附近的参数化.

再证极限公式. 由 $\bs{n}_{1}\wedge\bs{n}_{2}=K\bs{r}_{1}\wedge\bs{r}_{2}$ 与 (a) 中面积微元, 像 $\tilde{\bs{r}}(B_{\delta})$ 的面积为

$$
\rm{Area}(\tilde{\bs{r}}(B_{\delta}))=\int_{B_{\delta}}\lv\bs{n}_{1}\wedge\bs{n}_{2}\rv\rm{d}u\,\rm{d}v
=\int_{B_{\delta}}K\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv\rm{d}u\,\rm{d}v,
$$

其中 $K>0$ 于 $B_{\delta}$ 已取 $\delta<\delta_{0}$. 原像的面积为 $\rm{Area}(\bs{r}(B_{\delta}))=\int_{B_{\delta}}\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv\rm{d}u\,\rm{d}v$, 故

$$
\fr{\rm{Area}(\tilde{\bs{r}}(B_{\delta}))}{\rm{Area}(\bs{r}(B_{\delta}))}
=\fr{\int_{B_{\delta}}K\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv\rm{d}u\,\rm{d}v}{\int_{B_{\delta}}\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv\rm{d}u\,\rm{d}v}.
$$

右端是以 $\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv\rm{d}u\,\rm{d}v$ 为权的 $K$ 在 $B_{\delta}$ 上的加权平均; 权函数连续且正, $K$ 连续, 而 $B_{\delta}$ 收缩到 $(u_{0},v_{0})$, 故该加权平均当 $\delta\to0$ 时趋于 $K(u_{0},v_{0})=K(p_{0})$, 即

$$
K(p_{0})=\lim_{\delta\to0}\fr{\rm{Area}(\tilde{\bs{r}}(B_{\delta}(u_0,v_0)))}{\rm{Area}(\bs{r}(B_{\delta}(u_0,v_0)))}.
$$

$\bq$
