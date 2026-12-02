# week7

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\rm{I}:=\lang\rm{d}\bs{r},\rm{d}\bs{r}\rang=g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$; 它给出切向量长度的平方.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\rm{II}:=\lang\bs{r}_{\alpha\beta},\bs{n}\rang\rm{d}u^{\alpha}\rm{d}u^{\beta}=b_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\bs{r}_{\alpha\beta},\bs{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$.

> **定义 2.6.1 (Weingarten 变换/形状算子)**
> 
> 设 $\bs{n}$ 是正则参数曲面 $\bs{r}:D\to{}S$ 的单位法向向量场. 因 $\pa_{\beta}\bs{n}$ 是切向量, $\rm{d}\bs{n}$ 把切向量映到切向量: 对 $\bs{v}=v^{\alpha}\bs{r}_{\alpha}\in{}T_{\bs{r}(u_0)}S$, $\rm{d}\bs{n}(\bs{v})=v^{\alpha}\pa_{\alpha}\bs{n}=-v^{\alpha}b^{\beta}{}_{\alpha}\bs{r}_{\beta}$. 定义 $W:=-\rm{d}\bs{n}:T_{\bs{r}(u_0)}S\to{}T_{\bs{r}(u_0)}S$, 它是切空间到自身的线性映射, 称为曲面的 Weingarten 变换 (形状算子); 在自然基 $\{\bs{r}_1,\bs{r}_2\}$ 下其系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$.

> **推导 2.7.1 (Christoffel 符号由第一基本形式确定)**
> 
> 记 $\Gamma_{\alpha\beta\tau}:=\lang\bs{r}_{\alpha\beta},\bs{r}_{\tau}\rang$, 则 $\Gamma_{\alpha\beta\tau}=g_{\gamma\tau}\Gamma^{\gamma}{}_{\alpha\beta}$, 且 $\Gamma_{\alpha\beta\ep}=\fr{1}{2}(\pa_{\alpha}g_{\beta\ep}+\pa_{\beta}g_{\alpha\ep}-\pa_{\ep}g_{\alpha\beta})$, $\Gamma^{\gamma}{}_{\alpha\beta}=\fr{1}{2}g^{\gamma\ep}(\pa_{\alpha}g_{\beta\ep}+\pa_{\beta}g_{\alpha\ep}-\pa_{\ep}g_{\alpha\beta})$, 故 $\Gamma^{\gamma}{}_{\alpha\beta}$ 完全由第一基本形式确定, 且 $\Gamma^{\gamma}{}_{\alpha\beta}=\Gamma^{\gamma}{}_{\beta\alpha}$.

> **定义 2.7.2 (自然标架的运动方程)**
> 
> 自然标架 $\{\bs{r};\bs{r}_1,\bs{r}_2,\bs{n}\}$ 随参数的运动方程为 $\pa_{\beta}\bs{r}=\bs{r}_{\beta},\quad\pa_{\beta}\bs{r}_{\alpha}=\Gamma^{\gamma}{}_{\alpha\beta}\bs{r}_{\gamma}+b_{\alpha\beta}\bs{n},\quad\pa_{\beta}\bs{n}=-b_{\alpha\beta}g^{\alpha\gamma}\bs{r}_{\gamma}$. 故自然标架的运动完全由第一, 第二基本形式的系数及其一阶偏导决定.

> **定义 3.5.1 (曲率线)**
> 
> 设 $C\subset{}S$ 是一条曲线. 若 $C$ 在每点 $\bs{r}(u)\in{}C$ 的切向量都是 $S$ 在该点的一个主方向, 则称 $C$ 是 $S$ 的一条曲率线.

> **定义 3.5.2 (脐点)**
> 
> 使 $k_{1}(u)=k_{2}(u)$ 的点 $\bs{r}(u)$ 称为 $S$ 的脐点; 脐点处公共主曲率 $k\ne0$ 时称圆点, $k=0$ (即 $b_{\alpha\beta}=0$) 时称平点.

> **定理 3.5.7 (曲率线网参数)**
> 
> 在 $S$ 的非脐点附近, 存在参数 $(u^{1},u^{2})$ 使 $\fr{\pa\bs{r}}{\pa{}u^{\alpha}}$ 是第 $\alpha$ 个主方向, 即坐标曲线是曲率线. 在此参数下 $\rm{I}=g_{11}(u)(\rm{d}u^{1})^{2}+g_{22}(u)(\rm{d}u^{2})^{2}$, $\rm{II}=k_{1}(u)g_{11}(u)(\rm{d}u^{1})^{2}+k_{2}(u)g_{22}(u)(\rm{d}u^{2})^{2}$, 即 $g_{12}=0$, $b_{12}=0$, $b_{\alpha\alpha}=k_{\alpha}g_{\alpha\alpha}$ ($\alpha$ 不求和). 这样的参数称为曲率线网参数.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_{1},k_{2}$. 称 $H:=\fr{k_{1}+k_{2}}{2}$ 为该点的平均曲率, 称 $K:=k_{1}k_{2}$ 为该点的总曲率 (Gauss 曲率).

> **命题 3.6.2 (特征方程与 $H,K$)**
> 
> 主曲率 $k_{1},k_{2}$ 是方程 $\det(b_{\alpha\beta}-kg_{\alpha\beta})=0$ 的根, 该方程等价于 $k^{2}-2Hk+K=0$. 于是 $\op{tr}(g^{-1}b)=k_{1}+k_{2}=2H$, $\det(g^{-1}b)=k_{1}k_{2}=K$.

> **推导 4.1.2 (Gauss 方程与 Codazzi 方程)**
> 
> 把运动方程代入 $\pa_{\gamma}\pa_{\beta}\bs{r}_{\alpha}=\pa_{\beta}\pa_{\gamma}\bs{r}_{\alpha}$ 并比较系数, 切向部分给出 Gauss 方程 $\pa_{\gamma}\Gamma^{\delta}{}_{\alpha\beta}-\pa_{\beta}\Gamma^{\delta}{}_{\alpha\gamma}+\Gamma^{\ep}{}_{\alpha\beta}\Gamma^{\delta}{}_{\ep\gamma}-\Gamma^{\ep}{}_{\alpha\gamma}\Gamma^{\delta}{}_{\ep\beta}-b_{\alpha\beta}b^{\delta}{}_{\gamma}+b_{\alpha\gamma}b^{\delta}{}_{\beta}=0$, 法向部分给出 Codazzi 方程 $\pa_{\gamma}b_{\alpha\beta}-\pa_{\beta}b_{\alpha\gamma}+\Gamma^{\ep}{}_{\alpha\beta}b_{\ep\gamma}-\Gamma^{\ep}{}_{\alpha\gamma}b_{\ep\beta}=0$.

> **定理 4.1.3 (曲面的基本定理)**
> 
> 设 $\varphi=g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$, $\psi=b_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 是参数域 $D$ 上的两个二次微分式, $(g_{\alpha\beta})$ 对称正定, $(b_{\alpha\beta})$ 对称. 则存在曲面 $\bs{r}:D\to{}E^{3}$ 以 $\varphi,\psi$ 为第一, 第二基本形式, 当且仅当 $(g_{\alpha\beta}),(b_{\alpha\beta})$ 满足 Gauss-Codazzi 方程组; 且这样的曲面在 $E^{3}$ 的刚体运动意义下唯一.

> **定理 4.2.2 (Gauss 绝妙定理)**
> 
> 曲面的总曲率 $K(u)=k_{1}k_{2}=\fr{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=-\fr{R_{1212}}{\det(g_{\alpha\beta})}$, 只依赖第一基本形式的系数 $(g_{\alpha\beta})$, 与第二基本形式无关; 即总曲率是内蕴量.

> **定义 5.1.1 (全脐曲面)**
> 
> 若曲面 $S$ 上每一点都是脐点 (即 $k_{1}=k_{2}$ 处处成立), 则称 $S$ 为全脐曲面.

> **定理 5.1.2 (全脐曲面必为平面或球面)**
> 
> 全脐曲面一定是平面的一部分或球面的一部分.

> **例 5.2.1 (旋转面及其主曲率)**
> 
> 设 $x^{2}>0$ 的平面曲线 $x^{2}=x^{2}(t)$, $x^{3}=x^{3}(t)$ 绕 $Ox^{3}$ 轴旋转, 得曲面 $\bs{r}(t,\theta)=(x^{2}\cos\theta,x^{2}\sin\theta,x^{3})$. 记 $A=(x^{2})'^{2}+(x^{3})'^{2}$, 则 $g_{11}=A$, $g_{12}=0$, $g_{22}=(x^{2})^{2}$, $b_{11}=\fr{(x^{2})'(x^{3})''-(x^{2})''(x^{3})'}{\sqrt{A}}$, $b_{12}=0$, $b_{22}=\fr{x^{2}(x^{3})'}{\sqrt{A}}$, 主曲率为 $k_{1}=\fr{(x^{2})'(x^{3})''-(x^{2})''(x^{3})'}{A^{3/2}}$, $k_{2}=\fr{(x^{3})'}{x^{2}\sqrt{A}}$.

> **定义 5.4.1 (直纹面)**
> 
> 由一族直线生成的曲面 $\bs{r}(t,u)=\bs{c}(t)+u\,\bs{l}(t)$ ($\lv\bs{l}\rv\equiv1$, $\bs{c}'$ 与 $\bs{l}$ 处处线性无关) 称为直纹面; 对固定的 $t$, 直线 $u\mapsto\bs{r}(t,u)$ 称为直母线, $\bs{c}(t)$ 称为准线.

> **例 5.4.2 (直纹面的特殊类型)**
> 
> (1) 若 $\bs{l}\equiv$ 常向量, 直母线互相平行, 曲面是柱面; (2) 若 $\bs{c}\equiv$ 常向量, 所有直母线过同一固定点, 曲面是锥面; (3) 若 $\bs{l}=\fr{\bs{c}'}{\lv\bs{c}'\rv}$, 直母线沿准线的切线方向, 曲面是切线面.

## 1.6 (正交曲率线网下 Codazzi 方程的化简)

证明: 当 $(u,v)$ 是曲面的正交曲率线网时, Codazzi 方程可简化为

$$
L_{v}=HE_{v},\quad{}N_{u}=HG_{u},
$$

其中 $L_{v}=\fr{\pa{}L}{\pa{}v}$, $N_{u}=\fr{\pa{}N}{\pa{}u}$, $E_{v}=\fr{\pa{}E}{\pa{}v}$, $G_{u}=\fr{\pa{}G}{\pa{}u}$.

### 解答 1.6

题中的 $E,F,G$ 与 $L,M,N$ 就是 $g_{11},g_{12},g_{22}$ 与 $b_{11},b_{12},b_{22}$; 下面按讲义记号写, 并记 $\pa_{1}=\fr{\pa}{\pa{}u}$, $\pa_{2}=\fr{\pa}{\pa{}v}$. 先看曲率线网给出的对角形. 由**定义 3.5.1 (曲率线)**, 正交曲率线网就是坐标曲线都是曲率线且互相正交的参数; 由**定理 3.5.7 (曲率线网参数)**, 这样的参数正是曲率线网参数, 故

$$
g_{12}=0,\quad{}b_{12}=0,\quad{}b_{11}=k_{1}g_{11},\quad{}b_{22}=k_{2}g_{22}.\tag{A}
$$

由 $(g_{\alpha\beta})$ 对角, 其逆矩阵也对角: $g^{11}=\fr{1}{g_{11}}$, $g^{22}=\fr{1}{g_{22}}$, $g^{12}=0$.

再算出用到的 Christoffel 符号. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式, 并注意 $\pa_{1}g_{12}=\pa_{2}g_{12}=0$ 与 $\pa_{1}g_{11}$, $\pa_{2}g_{11}$ 只需保留真正出现者:

$$
\Gamma^{1}{}_{12}=\Gamma^{1}{}_{21}=\fr{1}{2}g^{11}(\pa_{1}g_{21}+\pa_{2}g_{11}-\pa_{1}g_{12})=\fr{\pa_{2}g_{11}}{2g_{11}},\tag{B}
$$

$$
\Gamma^{2}{}_{11}=\fr{1}{2}g^{22}(2\pa_{1}g_{12}-\pa_{2}g_{11})=-\fr{\pa_{2}g_{11}}{2g_{22}},\tag{C}
$$

$$
\Gamma^{1}{}_{22}=\fr{1}{2}g^{11}(2\pa_{2}g_{21}-\pa_{1}g_{22})=-\fr{\pa_{1}g_{22}}{2g_{11}},\tag{D}
$$

$$
\Gamma^{2}{}_{12}=\Gamma^{2}{}_{21}=\fr{1}{2}g^{22}(\pa_{1}g_{22}+\pa_{2}g_{12}-\pa_{2}g_{12})=\fr{\pa_{1}g_{22}}{2g_{22}}.\tag{E}
$$

接着看 Codazzi 方程的 $\left(1,1,2\right$ 分量). 在**推导 4.1.2 (Gauss 方程与 Codazzi 方程)** 的 Codazzi 方程中取 $\alpha=1$, $\beta=1$, $\gamma=2$:

$$
\pa_{2}b_{11}-\pa_{1}b_{12}+\Gamma^{\ep}{}_{11}b_{\ep2}-\Gamma^{\ep}{}_{12}b_{\ep1}=0.
$$

由 (A) 中 $b_{12}=0$, 上式第一组 $\Gamma$ 项只剩 $\ep=2$, 第二组只剩 $\ep=1$:

$$
\pa_{2}b_{11}+\Gamma^{2}{}_{11}b_{22}-\Gamma^{1}{}_{12}b_{11}=0.\tag{F}
$$

把 (B)(C)(A) 代入 (F):

$$
\pa_{2}(k_{1}g_{11})-\fr{\pa_{2}g_{11}}{2g_{22}}\cdot{}k_{2}g_{22}-\fr{\pa_{2}g_{11}}{2g_{11}}\cdot{}k_{1}g_{11}
=(\pa_{2}k_{1})g_{11}+k_{1}\pa_{2}g_{11}-\fr{k_{2}}{2}\pa_{2}g_{11}-\fr{k_{1}}{2}\pa_{2}g_{11}=0,
$$

即

$$
(\pa_{2}k_{1})g_{11}=\fr{k_{2}-k_{1}}{2}\pa_{2}g_{11}.\tag{G}
$$

由 (G) 与 $\pa_{2}b_{11}=(\pa_{2}k_{1})g_{11}+k_{1}\pa_{2}g_{11}$,

$$
\pa_{2}b_{11}=\fr{k_{2}-k_{1}}{2}\pa_{2}g_{11}+k_{1}\pa_{2}g_{11}=\fr{k_{1}+k_{2}}{2}\pa_{2}g_{11}=H\pa_{2}g_{11},
$$

最后一步用了**定义 3.6.1 (平均曲率与总曲率)** ($H=\fr{k_{1}+k_{2}}{2}$). 即 $L_{v}=HE_{v}$.

$\bq$

最后看 Codazzi 方程的 $\left(2,2,1\right$ 分量). 同法取 $\alpha=2$, $\beta=2$, $\gamma=1$:

$$
\pa_{1}b_{22}-\pa_{2}b_{21}+\Gamma^{\ep}{}_{22}b_{\ep1}-\Gamma^{\ep}{}_{21}b_{\ep2}=0,
$$

由 $b_{12}=0$ 化为

$$
\pa_{1}b_{22}+\Gamma^{1}{}_{22}b_{11}-\Gamma^{2}{}_{21}b_{22}=0.
$$

把 (D)(E)(A) 代入:

$$
\pa_{1}(k_{2}g_{22})-\fr{\pa_{1}g_{22}}{2g_{11}}\cdot{}k_{1}g_{11}-\fr{\pa_{1}g_{22}}{2g_{22}}\cdot{}k_{2}g_{22}
=(\pa_{1}k_{2})g_{22}+k_{2}\pa_{1}g_{22}-\fr{k_{1}}{2}\pa_{1}g_{22}-\fr{k_{2}}{2}\pa_{1}g_{22}=0,
$$

即 $(\pa_{1}k_{2})g_{22}=\fr{k_{1}-k_{2}}{2}\pa_{1}g_{22}$, 于是

$$
\pa_{1}b_{22}=(\pa_{1}k_{2})g_{22}+k_{2}\pa_{1}g_{22}=\fr{k_{1}+k_{2}}{2}\pa_{1}g_{22}=H\pa_{1}g_{22},
$$

即 $N_{u}=HG_{u}$.

$\bq$

## 1.7 (常平均曲率曲面的两种可能)

证明: 平均曲率为常数的曲面, 或是全脐点曲面, 或者它的第一, 第二基本形式可以表示为

$$
\rm{I}=\lambda(u,v)(\rm{d}u^{2}+\rm{d}v^{2})\,(\lambda>0),\quad\rm{II}=(1+\lambda{}H)\rm{d}u^{2}-(1-\lambda{}H)\rm{d}v^{2}.
$$

### 解答 1.7

先看取曲率线网参数. 设 $H$ 是常数. 若 $S$ 是**定义 5.1.1 (全脐曲面)** 意义下的全脐曲面, 则结论的第一种情形已成立. 否则 $S$ 上有非脐点, 由**定理 3.5.7 (曲率线网参数)** 在非脐点邻域内可取曲率线网参数, 使

$$
g_{12}=b_{12}=0,\quad{}b_{11}=k_{1}g_{11},\quad{}b_{22}=k_{2}g_{22},\tag{A}
$$

且在此邻域内 $k_{1}\ne{}k_{2}$. 令

$$
\ep:=\fr{k_{1}-k_{2}}{2}\ne0,\quad\text{则}\quad{}k_{1}=H+\ep,\quad{}k_{2}=H-\ep,\tag{B}
$$

其中 $k_{1}+k_{2}=2H$ 用了**定义 3.6.1 (平均曲率与总曲率)** (或**命题 3.6.2 (特征方程与 $H,K$)**). 不妨设 $\ep>0$ (若 $\ep<0$, 交换 $u,v$ 两坐标, $\ep$ 变号而 $H$ 与结论的形式不变).

再看 Codazzi 方程给出 $\left(\ep{}g_{11}\right_{v}=0$ 等). 由**解答 1.6** 的第三个式子 (Codazzi 方程的 $(1,1,2)$ 分量), 在 (A) 之下有

$$
\pa_{2}b_{11}=H\pa_{2}g_{11}.
$$

把 (B) 与 $b_{11}=k_{1}g_{11}=(H+\ep)g_{11}$ 代入:

$$
\pa_{2}[(H+\ep)g_{11}]=H\pa_{2}g_{11}.
$$

因 $H$ 为常数, 左端为 $H\pa_{2}g_{11}+\pa_{2}(\ep{}g_{11})$, 故

$$
\pa_{2}(\ep{}g_{11})=0.\tag{C}
$$

同理由解答 1.6 中的论证与 $b_{22}=(H-\ep)g_{22}$:

$$
\pa_{1}[(H-\ep)g_{22}]=H\pa_{1}g_{22}\,\Longrightarrow\,\pa_{1}(\ep{}g_{22})=0.\tag{D}
$$

接着看换参数使 $g_{11}=g_{22}$. 由 (C), $\ep{}g_{11}$ 与 $v$ 无关, 记 $\ep{}g_{11}=\varphi(u)$; 由 (D), $\ep{}g_{22}$ 与 $u$ 无关, 记 $\ep{}g_{22}=\psi(v)$. 因 $\ep>0$ 且 $g_{\alpha\alpha}>0$, 有 $\varphi>0$, $\psi>0$. 取新参数

$$
\tilde{u}:=\int\sqrt{\varphi(u)}\,\rm{d}u,\quad\tilde{v}:=\int\sqrt{\psi(v)}\,\rm{d}v,
$$

则 $\fr{\rm{d}u}{\rm{d}\tilde{u}}=\fr{1}{\sqrt{\varphi}}$, $\fr{\rm{d}v}{\rm{d}\tilde{v}}=\fr{1}{\sqrt{\psi}}$. 由 $\bs{r}_{\tilde{u}}=\bs{r}_{1}\fr{\rm{d}u}{\rm{d}\tilde{u}}$, $\bs{r}_{\tilde{v}}=\bs{r}_{2}\fr{\rm{d}v}{\rm{d}\tilde{v}}$ 与内积的双线性,

$$
\tilde{g}_{11}=g_{11}(\fr{\rm{d}u}{\rm{d}\tilde{u}})^{2}=\fr{g_{11}}{\varphi}=\fr{1}{\ep},\quad
\tilde{g}_{22}=g_{22}(\fr{\rm{d}v}{\rm{d}\tilde{v}})^{2}=\fr{g_{22}}{\psi}=\fr{1}{\ep},\quad
\tilde{g}_{12}=0.\tag{E}
$$

接着证的结论: 记 $\lambda:=\fr{1}{\ep}>0$, 由 (E) 得

$$
\rm{I}=\lambda(\rm{d}\tilde{u}^{2}+\rm{d}\tilde{v}^{2}).\tag{F}
$$

$\bq$

然后算第二基本形式. 第二基本形式的系数按二次微分式的同一换元变化, 且 $\tilde{k}_{\alpha}$ 不变 (主曲率是几何量):

$$
\tilde{b}_{11}=\fr{b_{11}}{\varphi}=\fr{(H+\ep)g_{11}}{\ep{}g_{11}}=\fr{H+\ep}{\ep}=1+\fr{H}{\ep}=1+\lambda{}H,
$$

$$
\tilde{b}_{22}=\fr{b_{22}}{\psi}=\fr{(H-\ep)g_{22}}{\ep{}g_{22}}=\fr{H-\ep}{\ep}=\fr{H}{\ep}-1=-(1-\lambda{}H),\quad
\tilde{b}_{12}=0,
$$

故

$$
\rm{II}=(1+\lambda{}H)\rm{d}\tilde{u}^{2}-(1-\lambda{}H)\rm{d}\tilde{v}^{2}.\tag{G}
$$

$\bq$

## 1.8 (第一, 第二基本形式系数全为常数的曲面)

证明: 第一, 第二基本形式的系数 $E,F,G,L,M,N$ 均为常数的曲面是平面或圆柱面.

### 解答 1.8

即 $g_{\alpha\beta}$ 与 $b_{\alpha\beta}$ 都是常数矩阵的情形. 先看 $\Gamma=0$ 的情形. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)**, $\Gamma^{\gamma}{}_{\alpha\beta}$ 是 $g_{\alpha\beta}$ 及其一阶偏导的表达式; $g_{\alpha\beta}$ 为常数使这些偏导全为零, 于是

$$
\Gamma^{\gamma}{}_{\alpha\beta}=0\quad(\forall\alpha,\beta,\gamma).\tag{A}
$$

再看 Gauss 方程化为 $b$ 的秩条件. 把 (A) 代入**推导 4.1.2 (Gauss 方程与 Codazzi 方程)** 中的 Gauss 方程, 含 $\Gamma$ 的四项全为零, 得

$$
-b_{\alpha\beta}b^{\delta}{}_{\gamma}+b_{\alpha\gamma}b^{\delta}{}_{\beta}=0,\quad\text{即}\quad{}b_{\alpha\beta}b^{\delta}{}_{\gamma}=b_{\alpha\gamma}b^{\delta}{}_{\beta}.\tag{B}
$$

(B) 两端乘 $g_{\delta\ep}$ 并对 $\delta$ 求和, 用 $b^{\delta}{}_{\gamma}=b_{\gamma\tau}g^{\tau\delta}$ (见**定义 2.6.1 (Weingarten 变换/形状算子)**) 与 $g^{\tau\delta}g_{\delta\ep}=\delta^{\tau}{}_{\ep}$:

$$
b_{\alpha\beta}b_{\gamma\ep}=b_{\alpha\gamma}b_{\beta\ep}.\tag{C}
$$

接着看总曲率为零. 在 (C) 中取 $(\alpha,\beta,\gamma,\ep)=(1,1,2,2)$, 得 $b_{11}b_{22}=b_{12}^{2}$, 即 $\det(b_{\alpha\beta})=0$. 由**定理 4.2.2 (Gauss 绝妙定理)**,

$$
K=\fr{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=0.\tag{D}
$$

然后看第二基本形式为零的情形. 若 $b_{\alpha\beta}=0$, 则 $S$ 上处处 $k_{1}=k_{2}=0$, 即**定义 3.5.2 (脐点)** ** 的平点; 于是 $S$ 是**定义 5.1.1 (全脐曲面)** 意义下的全脐曲面, 由**定理 5.1.2 (全脐曲面必为平面或球面)** 及 $K=0$ (球面 $K>0$), $S$ 是平面的一部分.

$\bq$

然后看第二基本形式不为零的情形: 取直母线方向. 设 $B:=(b_{\alpha\beta})\ne0$ 而 $\det{}B=0$, 则 $\op{rank}B=1$, 故 $B$ 有属于特征值 $0$ 的非零常向量 $(a^{1},a^{2})$ ($B$ 为常数矩阵, 可取其常值特征向量), 即

$$
b_{\alpha\beta}a^{\beta}=0\quad(\alpha=1,2),\quad(a^{1},a^{2})\ne(0,0).\tag{E}
$$

以下作常值线性参数变换使 $(a^{1},a^{2})=(1,0)$: 这样的变换把 $g_{\alpha\beta},b_{\alpha\beta}$ 变为仍然为常数的矩阵, 且不改变曲面, 故可设

$$
b_{1\beta}=0\quad(\beta=1,2),\quad\text{即}\quad{}b_{11}=b_{12}=b_{21}=0.\tag{F}
$$

然后看 $\bs{r}_{1}$ 是常向量. 由**定义 2.7.2 (自然标架的运动方程)** 的运动方程第二式与 (A)(F):

$$
\pa_{\beta}\bs{r}_{1}=\Gamma^{\gamma}{}_{1\beta}\bs{r}_{\gamma}+b_{1\beta}\bs{n}=0\quad(\beta=1,2),
$$

故 $\bs{r}_{1}\equiv\bs{\xi}$ 是常向量; 因参数表示正则, $\bs{\xi}=\bs{r}_{1}\ne0$.

然后看曲面是柱面. 由 $\pa_{1}\bs{r}=\bs{r}_{1}=\bs{\xi}$ 对 $u$ 积分, 得

$$
\bs{r}(u,v)=\bs{c}(v)+u\,\bs{\xi},\quad\bs{c}(v):=\bs{r}(0,v).\tag{G}
$$

把 $\bs{\xi}$ 换成单位向量 $\bs{l}:=\fr{\bs{\xi}}{\lv\bs{\xi}\rv}$ (直母线方向), 则 (G) 即 $\bs{r}=\bs{c}(v)+\tilde{u}\,\bs{l}$ ($\tilde{u}=u\lv\bs{\xi}\rv$), 其中 $\lv\bs{l}\rv=1$ 为常向量, $\bs{c}'=\bs{r}_{2}$ 与 $\bs{l}=\bs{r}_{1}$ 线性无关 (参数表示正则). 由**定义 5.4.1 (直纹面)**, $S$ 是直纹面; 由**例 5.4.2 (直纹面的特殊类型)** (1), $\bs{l}$ 常向量时直母线互相平行, $S$ 是柱面.

$\bq$

然后看把准线改为与直母线正交, 再证它是圆. 取 $\lv\bs{\xi}\rv=1$ 并把 (G) 写成 $\bs{r}(u,v)=\bs{c}(v)+u\bs{\xi}$; 记 $\rho:=\lang\bs{c}',\bs{\xi}\rang$, 则 $g_{12}=\lang\bs{r}_{1},\bs{r}_{2}\rang=\lang\bs{\xi},\bs{c}'\rang=\rho$, 且 $\rho$ 为常数 (因 $g_{12}$ 为常数). 令

$$
\tilde{\bs{c}}(v):=\bs{c}(v)-\rho\,v\,\bs{\xi},\quad{}w:=u+\rho\,v,
$$

则由 $\bs{\xi}$ 为常向量, $\tilde{\bs{c}}'=\bs{c}'-\rho\bs{\xi}$ 与 $\pa_{1}$ 无关, 且

$$
\bs{r}=\bs{c}(v)+u\bs{\xi}=\tilde{\bs{c}}(v)+(u+\rho{}v)\bs{\xi}=\tilde{\bs{c}}(v)+w\,\bs{\xi},\quad
\lang\tilde{\bs{c}}',\bs{\xi}\rang=\lang\bs{c}',\bs{\xi}\rang-\rho=0.
$$

(这是常系数的线性换元, 故 $g_{\alpha\beta},b_{\alpha\beta}$ 仍为常数, 曲面不变.) 于是以下可设

$$
g_{11}=1,\quad{}g_{12}=0,\quad{}g_{22}=\lv\bs{c}'\rv^{2}=:\Lambda>0\,(\text{常数}),\quad
b_{11}=b_{12}=0,\quad{}b_{22}\ne0\,(\text{常数}),\tag{H}
$$

其中 $b_{11}=\lang\pa_{1}\bs{r}_{1},\bs{n}\rang=0$ 因 $\bs{r}_{1}=\bs{\xi}$ 为常向量, $\Lambda>0$ 因 $\bs{c}'=\bs{r}_{2}$ 与 $\bs{r}_{1}=\bs{\xi}$ 正交且非零, $b_{12}=0$ 与 $b_{22}\ne0$ 由 (C)(F).

由于 $\rm{II}$ 的 $b_{22}$ 就是 $\lang\bs{c}'',\bs{n}\rang$, 故

$$
\lang\bs{c}'',\bs{c}'\rang=\fr{1}{2}\pa_{2}\lang\bs{c}',\bs{c}'\rang=\fr{1}{2}\pa_{2}g_{22}=0,\quad
\lang\bs{c}'',\bs{\xi}\rang=\pa_{2}\lang\bs{c}',\bs{\xi}\rang=0,\quad
\lang\bs{c}'',\bs{n}\rang=b_{22}.
$$

第一式用了 $\lv\bs{c}'\rv^{2}=g_{22}$ 为常数, 第三式用了 $\bs{r}_{22}=\bs{c}''$ 与**定义 2.5.2 (第二基本形式)**. 前两式说明 $\bs{c}''$ 与 $\bs{c}'$ 和 $\bs{\xi}$ 都正交, 而 $\{\bs{c}',\bs{\xi}\}$ 张成的平面的法向与 $\bs{n}$ 平行 (因 $g_{12}=0$, $\bs{n}$ 垂直于 $\bs{\xi}$ 与 $\bs{c}'$), 故 $\bs{c}''$ 平行于 $\bs{n}$, 结合第三式得 $\lv\bs{c}''\rv=\lv{}b_{22}\rv$ 为常数.

最后看准线是圆. 由 (H) 中 $g_{12}=0$ 知曲线 $\bs{c}$ 落在与 $\bs{\xi}$ 垂直的平面内, 故其挠率 $\tau_{c}=0$; 又 $\lv\bs{c}'\rv^{2}=\Lambda$ 与 $\lv\bs{c}''\rv^{2}=b_{22}^{2}$ 都是常数, 故 $\bs{c}$ 的曲率

$$
\kappa_{c}=\fr{\lv\bs{c}''\rv}{\lv\bs{c}'\rv^{2}}=\fr{\lv{}b_{22}\rv}{\Lambda}
$$

为常数. 曲率为常数且挠率为零的曲线是圆, 其半径 $\fr{\Lambda}{\lv{}b_{22}\rv}$; 于是 $S$ 是以 $\bs{\xi}$ 为轴, 以该圆为准线的圆柱面.

$\bq$

## 1.9 (两个二次微分式能否作为第一, 第二基本形式)

问是否存在曲面, 以 $\varphi$ 和 $\psi$ 为第一, 第二基本形式?

(1) $\varphi=\rm{d}u^{2}+\rm{d}v^{2}$, $\psi=\rm{d}u^{2}-\rm{d}v^{2}$;

(2) $\varphi=\rm{d}u^{2}+\cos^{2}u\,\rm{d}v^{2}$, $\psi=\cos^{2}u\,\rm{d}u^{2}+\rm{d}v^{2}$.

### 解答 1.9

两问的 $\varphi,\psi$ 都没有 $\rm{d}u\rm{d}v$ 项, 即 $g_{12}=b_{12}=0$. 若存在这样的曲面, 则由**定理 4.1.3 (曲面的基本定理)**, $(g_{\alpha\beta})$ 与 $(b_{\alpha\beta})$ 必须满足 Gauss-Codazzi 方程组; 下面用其中两个分量导出矛盾.

(1) 此时 $g_{11}=g_{22}=1$, $b_{11}=1$, $b_{22}=-1$. $g_{\alpha\beta}$ 为常数, 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式 $\Gamma^{\gamma}{}_{\alpha\beta}=0$; 代入**推导 4.1.2 (Gauss 方程与 Codazzi 方程)** 的 Gauss 方程得 $-b_{\alpha\beta}b^{\delta}{}_{\gamma}+b_{\alpha\gamma}b^{\delta}{}_{\beta}=0$, 两端乘 $g_{\delta\ep}$ 求和得 $b_{\alpha\beta}b_{\gamma\ep}=b_{\alpha\gamma}b_{\beta\ep}$. 取 $(\alpha,\beta,\gamma,\ep)=(1,1,2,2)$:

$$
b_{11}b_{22}=b_{12}^{2}\,\Longrightarrow\,1\cdot(-1)=0,
$$

矛盾. 故不存在这样的曲面.

$\bq$

(2) 此时 $g_{11}=1$, $g_{22}=\cos^{2}u$, $g_{12}=0$, $b_{11}=\cos^{2}u$, $b_{22}=1$, $b_{12}=0$. 记 $\pa_{1}=\fr{\pa}{\pa{}u}$, $\pa_{2}=\fr{\pa}{\pa{}v}$; 由 $g_{12}=0$ 得 $g^{11}=1$, $g^{22}=\fr{1}{\cos^{2}u}$.

先算出用到的 $\Gamma$. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式, 并注意各量与 $v$ 无关:

$$
\Gamma^{1}{}_{22}=\fr{1}{2}g^{11}(2\pa_{2}g_{12}-\pa_{1}g_{22})=-\fr{1}{2}\pa_{1}(\cos^{2}u)=\cos{}u\sin{}u,
$$

$$
\Gamma^{2}{}_{21}=\Gamma^{2}{}_{12}=\fr{1}{2}g^{22}(\pa_{1}g_{22})=\fr{1}{2\cos^{2}u}\cdot(-2\cos{}u\sin{}u)=-\tan{}u.
$$

再看 Codazzi 方程的 $\left(2,2,1\right$ 分量). 在**推导 4.1.2 (Gauss 方程与 Codazzi 方程)** 的 Codazzi 方程中取 $\alpha=2$, $\beta=2$, $\gamma=1$, 并用 $b_{12}=0$:

$$
\pa_{1}b_{22}-\pa_{2}b_{21}+\Gamma^{\ep}{}_{22}b_{\ep1}-\Gamma^{\ep}{}_{21}b_{\ep2}=0
\,\Longrightarrow\,\pa_{1}b_{22}+\Gamma^{1}{}_{22}b_{11}-\Gamma^{2}{}_{21}b_{22}=0.
$$

代入 $b_{11}=\cos^{2}u$, $b_{22}=1$ 与上面 $\Gamma$ 的表达式:

$$
0+\cos{}u\sin{}u\cdot\cos^{2}u-(-\tan{}u)\cdot1=\cos^{3}u\sin{}u+\tan{}u
=\sin{}u(\cos^{3}u+\fr{1}{\cos{}u})=\fr{\sin{}u(\cos^{4}u+1)}{\cos{}u}.
$$

最后看导出矛盾. 上式在 $\sin{}u\ne0$ 的点不等于零, 与 Codazzi 方程矛盾. 参数域 $D$ 是开集, 其上 $u$ 不能恒等于常数 (否则 $\bs{r}$ 关于 $u$ 退化), 故 $D$ 内必有一点使 $\sin{}u\ne0$, 在该点矛盾. 故不存在这样的曲面.

$\bq$

## 1.10 (隐式曲面 $F(x,y,z)=0$ 的 Gauss 曲率)

求曲面 $F(x,y,z)=0$ 的 Gauss 曲率.

### 解答 1.10

先看化为函数图. 设在点 $P$ 处 $\nabla{}F(P)\ne\bs0$. 若 $F_{z}(P)\ne0$, 由隐函数定理, $P$ 邻近 $S$ 可写成图 $z=z(x,y)$, 取参数 $(u,v)=(x,y)$, 则 $\bs{r}(u,v)=(u,v,z(u,v))$. 若 $F_{z}(P)=0$, 则 $F_{x},F_{y}$ 至少一个非零, 同法把 $x$ 或 $y$ 解成另两个变量的函数, 以下各步照搬; 又最终公式关于 $x,y,z$ 对称, 故三支给出同一个 $K$. 以下按 $F_{z}\ne0$ 写出.

再看图的几何量. 记 $p:=z_{u}$, $q:=z_{v}$, $r:=z_{uu}$, $s:=z_{uv}$, $t:=z_{vv}$, $W:=\sqrt{1+p^{2}+q^{2}}$. 由 $\bs{r}_{1}=(1,0,p)$, $\bs{r}_{2}=(0,1,q)$ 与**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=1+p^{2},\quad{}g_{12}=pq,\quad{}g_{22}=1+q^{2},\quad\det(g_{\alpha\beta})=1+p^{2}+q^{2}=W^{2}.\tag{A}
$$

单位法向 $\bs{n}=\fr{\bs{r}_{1}\wedge\bs{r}_{2}}{\lv\bs{r}_{1}\wedge\bs{r}_{2}\rv}=\fr{(-p,-q,1)}{W}$. 由 $\bs{r}_{11}=(0,0,r)$, $\bs{r}_{12}=(0,0,s)$, $\bs{r}_{22}=(0,0,t)$ 与**定义 2.5.2 (第二基本形式)**,

$$
b_{11}=\fr{r}{W},\quad{}b_{12}=\fr{s}{W},\quad{}b_{22}=\fr{t}{W}.\tag{B}
$$

接着看用 $F$ 的偏导表示 $p,q,r,s,t$. 由 $F(u,v,z(u,v))=0$ 对 $u$, $v$ 求偏导:

$$
F_{x}+F_{z}p=0,\quad{}F_{y}+F_{z}q=0\,\Longrightarrow\,p=-\fr{F_{x}}{F_{z}},\quad{}q=-\fr{F_{y}}{F_{z}}.\tag{C}
$$

再对 $(C)$ 求一次偏导 (第一式对 $u$ 与对 $v$, 第二式对 $v$):

$$
F_{xx}+2F_{xz}p+F_{zz}p^{2}+F_{z}r=0,
$$

$$
F_{xy}+F_{xz}q+F_{yz}p+F_{zz}pq+F_{z}s=0,\quad
F_{yy}+2F_{yz}q+F_{zz}q^{2}+F_{z}t=0.
$$

把 (C) 代入并通分:

$$
r=-\fr{F_{xx}F_{z}^{2}-2F_{xz}F_{x}F_{z}+F_{zz}F_{x}^{2}}{F_{z}^{3}},\quad
t=-\fr{F_{yy}F_{z}^{2}-2F_{yz}F_{y}F_{z}+F_{zz}F_{y}^{2}}{F_{z}^{3}},
$$

$$
s=-\fr{F_{xy}F_{z}^{2}-F_{xz}F_{y}F_{z}-F_{yz}F_{x}F_{z}+F_{zz}F_{x}F_{y}}{F_{z}^{3}}.\tag{D}
$$

最后看总曲率. 由**定理 4.2.2 (Gauss 绝妙定理)** 与 (A)(B),

$$
K=\fr{b_{11}b_{22}-b_{12}^{2}}{g_{11}g_{22}-g_{12}^{2}}=\fr{rt-s^{2}}{W^{4}}.\tag{E}
$$

又由 (C) 与 $W^{2}=1+p^{2}+q^{2}$,

$$
W^{2}=1+\fr{F_{x}^{2}+F_{y}^{2}}{F_{z}^{2}}=\fr{F_{x}^{2}+F_{y}^{2}+F_{z}^{2}}{F_{z}^{2}},\quad\text{即}\quad{}W^{4}=\fr{\lv\nabla{}F\rv^{4}}{F_{z}^{4}}.\tag{F}
$$

把 (D)(F) 代入 (E). 记

$$
\Omega:=F_{x}^{2}(F_{yy}F_{zz}-F_{yz}^{2})+F_{y}^{2}(F_{xx}F_{zz}-F_{xz}^{2})+F_{z}^{2}(F_{xx}F_{yy}-F_{xy}^{2})
+2F_{x}F_{y}(F_{xz}F_{yz}-F_{xy}F_{zz})+2F_{y}F_{z}(F_{xy}F_{xz}-F_{yz}F_{xx})+2F_{x}F_{z}(F_{xy}F_{yz}-F_{xz}F_{yy}),
$$

则逐项展开并合并同类项得 $rt-s^{2}=\fr{\Omega}{F_{z}^{4}}$, 故

$$
K=\fr{\Omega}{F_{z}^{4}}\cdot\fr{F_{z}^{4}}{\lv\nabla{}F\rv^{4}}=\fr{\Omega}{\lv\nabla{}F\rv^{4}}.
$$

即

$$
K=\fr{F_{x}^{2}(F_{yy}F_{zz}-F_{yz}^{2})+F_{y}^{2}(F_{xx}F_{zz}-F_{xz}^{2})+F_{z}^{2}(F_{xx}F_{yy}-F_{xy}^{2})+2F_{x}F_{y}(F_{xz}F_{yz}-F_{xy}F_{zz})+2F_{y}F_{z}(F_{xy}F_{xz}-F_{yz}F_{xx})+2F_{x}F_{z}(F_{xy}F_{yz}-F_{xz}F_{yy})}{(F_{x}^{2}+F_{y}^{2}+F_{z}^{2})^{2}}.
$$

$\bq$

## 1.11 (由第一, 第二基本形式求曲面)

求曲面, 它的第一, 第二基本形式分别为

$$
\rm{I}=(1+u^{2})\rm{d}u^{2}+u^{2}\rm{d}v^{2},\quad\rm{II}=\fr{1}{\sqrt{1+u^{2}}}(\rm{d}u^{2}+u^{2}\rm{d}v^{2}).
$$

### 解答 1.11

先看读出系数. 题给的两个二次微分式都没有 $\rm{d}u\rm{d}v$ 项, 故

$$
g_{11}=1+u^{2},\quad{}g_{12}=0,\quad{}g_{22}=u^{2},\quad
b_{11}=\fr{1}{\sqrt{1+u^{2}}},\quad{}b_{12}=0,\quad{}b_{22}=\fr{u^{2}}{\sqrt{1+u^{2}}}.\tag{A}
$$

再看猜旋转面并按**例 5.2.1 (旋转面及其主曲率** 反解母线). 两基本形式只依赖 $u$, 且 $g_{22}$ 与 $b_{22}$ 之比只依赖 $u$, 这与**例 5.2.1 (旋转面及其主曲率)** 的旋转面一致. 取母线 $x^{2}=u$, $x^{3}=\varphi(u)$, 即

$$
\bs{r}(u,v)=(u\cos{}v,u\sin{}v,\varphi(u)).
$$

由**例 5.2.1 (旋转面及其主曲率)**, $(x^{2})'=1$, $(x^{2})''=0$, $(x^{3})'=\varphi'$, $(x^{3})''=\varphi''$, 故

$$
A=(x^{2})'^{2}+(x^{3})'^{2}=1+\varphi'^{2},\quad
g_{11}=1+\varphi'^{2},\quad{}g_{22}=u^{2},
$$

$$
b_{11}=\fr{(x^{2})'(x^{3})''-(x^{2})''(x^{3})'}{\sqrt{A}}=\fr{\varphi''}{\sqrt{1+\varphi'^{2}}},\quad
b_{22}=\fr{x^{2}(x^{3})'}{\sqrt{A}}=\fr{u\varphi'}{\sqrt{1+\varphi'^{2}}}.\tag{B}
$$

接着看解出母线. 由 (A)(B), $g_{11}=1+u^{2}$ 要求 $\varphi'^{2}=u^{2}$, 取 $\varphi'=u$; 又 $b_{22}=u^{2}/\sqrt{1+u^{2}}$ 要求

$$
\fr{u\varphi'}{\sqrt{1+\varphi'^{2}}}=\fr{u^{2}}{\sqrt{1+u^{2}}},
$$

以 $\varphi'=u$ 代入左端得 $\fr{u^{2}}{\sqrt{1+u^{2}}}$, 与右端相同, 故此式自动满足. 再由 $b_{11}$:

$$
\fr{\varphi''}{\sqrt{1+\varphi'^{2}}}=\fr{1}{\sqrt{1+u^{2}}},
$$

以 $\varphi'=u$, $\varphi''=1$ 代入左端得 $\fr{1}{\sqrt{1+u^{2}}}$, 亦满足. 故 $\varphi'=u$, 积分得 $\varphi(u)=\fr{u^{2}}{2}$ (常数项对应沿轴平移).

最后看结论与唯一性. 于是所求曲面可取为旋转抛物面

$$
\bs{r}(u,v)=(u\cos{}v,u\sin{}v,\fr{u^{2}}{2}),
$$

且由 (A)(B) 的验算, 它的第一, 第二基本形式正是题给的两个二次微分式. 由**定理 4.1.3 (曲面的基本定理)**, 以给定 $\varphi,\psi$ 为第一, 第二基本形式的曲面在 $E^{3}$ 的刚体运动意义下唯一 (初始法向的取反只把 $\rm{II}$ 变号, 与题给 $\rm{II}$ 的符号相符, 故解在刚体运动与定向的意义下唯一).

$\bq$

## 1.12 ($\varphi=E\,\rm{d}u^{2}+G\,\rm{d}v^{2}$ 与 $\psi=\lambda\varphi$ 作为基本形式的条件)

已知两个微分式 $\varphi=E\,\rm{d}u^{2}+G\,\rm{d}v^{2}\,(E,G>0)$, $\psi=\lambda(u,v)\varphi$.

(1) $E,G,\lambda$ 满足什么条件时 $\varphi,\psi$ 可作为曲面的第一, 第二基本形式?

(2) $E=G$ 时, 求解 $E,G$ 和 $\lambda$.

### 解答 1.12

(1) 记 $\varphi,\psi$ 的系数为

$$
g_{11}=E,\quad{}g_{12}=0,\quad{}g_{22}=G;\quad{}b_{11}=\lambda{}E,\quad{}b_{12}=0,\quad{}b_{22}=\lambda{}G.\tag{A}
$$

先看判定准则. 由**定理 4.1.3 (曲面的基本定理)**, $\varphi,\psi$ 可作为第一, 第二基本形式当且仅当 (A) 中的 $(g_{\alpha\beta})$ 与 $(b_{\alpha\beta})$ 满足 Gauss-Codazzi 方程组. 下面把这组方程在 (A) 之下算成 $E,G,\lambda$ 的条件.

再看 Codazzi 方程给出 $\lambda$ 为常数. 由 (A), $g_{12}=b_{12}=0$, 极像解答 1.6 的情形, 只是此处 $b_{\alpha\beta}=\lambda{}g_{\alpha\beta}$ 的比例函数 $\lambda$ 不必是主曲率. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 算得

$$
\Gamma^{1}{}_{12}=\fr{\pa_{2}g_{11}}{2g_{11}},\quad
\Gamma^{2}{}_{11}=-\fr{\pa_{2}g_{11}}{2g_{22}},\quad
\Gamma^{1}{}_{22}=-\fr{\pa_{1}g_{22}}{2g_{11}},\quad
\Gamma^{2}{}_{21}=\fr{\pa_{1}g_{22}}{2g_{22}}.\tag{B}
$$

取 Codazzi 方程 (**推导 4.1.2 (Gauss 方程与 Codazzi 方程)**) 的 $(1,1,2)$ 分量 $\alpha=\beta=1$, $\gamma=2$:

$$
\pa_{2}b_{11}-\pa_{1}b_{12}+\Gamma^{\ep}{}_{11}b_{\ep2}-\Gamma^{\ep}{}_{12}b_{\ep1}=0
\,\Longrightarrow\,\pa_{2}b_{11}+\Gamma^{2}{}_{11}b_{22}-\Gamma^{1}{}_{12}b_{11}=0.
$$

把 (A)(B) 代入:

$$
\pa_{2}(\lambda{}E)-\fr{\pa_{2}E}{2G}\cdot\lambda{}G-\fr{\pa_{2}E}{2E}\cdot\lambda{}E
=(\pa_{2}\lambda)E+\lambda\pa_{2}E-\fr{\lambda}{2}\pa_{2}E-\fr{\lambda}{2}\pa_{2}E=(\pa_{2}\lambda)E=0.
$$

因 $E>0$, 得 $\pa_{2}\lambda=0$. 同法取 $\alpha=\beta=2$, $\gamma=1$ 的分量并用 $\Gamma^{1}{}_{22}$, $\Gamma^{2}{}_{21}$ 得 $(\pa_{1}\lambda)G=0$, 即 $\pa_{1}\lambda=0$. 故

$$
\lambda\equiv\text{常数}.\tag{C}
$$

$\bq$

接着看 Gauss 方程给出 $K=\lambda^{2}$. 二维情形的 Gauss 方程只有一个独立分量, 即 $R_{1212}=-\det(b_{\alpha\beta})$ (见**定理 4.2.2 (Gauss 绝妙定理)** 的证明); 由**定理 4.2.2 (Gauss 绝妙定理)** 与上一段的 (A),

$$
K=\fr{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=\fr{\lambda^{2}EG}{EG}=\lambda^{2}.\tag{D}
$$

而 $K$ 只依赖 $(g_{\alpha\beta})=\rm{diag}(E,G)$, 即 $K$ 是由 $E,G$ 算出的一个量. 故 Gauss 方程 $\Leftrightarrow$ 以 $E,G$ 为系数的第一基本形式具有常值 Gauss 曲率 $\lambda^{2}$.

最后看结论. $\varphi,\psi$ 可作为某曲面的第一, 第二基本形式 $\Leftrightarrow$

$$
\lambda\equiv\text{常数},\quad\text{且度量}\;E\,\rm{d}u^{2}+G\,\rm{d}v^{2}\;\text{的~Gauss~曲率}\;K\equiv\lambda^{2}.\tag{E}
$$

特别地 $\lambda=0$ 时要求该度量平坦 ($K\equiv0$), 此时曲面是可展的 (由**定理 5.1.2 (全脐曲面必为平面或球面)** 与 $K=0$ 只是必要条件的一部分, 具体形状由 $E,G$ 定出).

$\bq$

(2) 设 $E=G=f(u,v)>0$, 即 $\varphi=f(\rm{d}u^{2}+\rm{d}v^{2})$, $\psi=\lambda\varphi$.

先看 $\lambda$ 为常数. 由 (1) 中已证的 $\lambda\equiv$ 常数.

再看化为 Liouville 方程. 此时 $\varphi$ 是共形度量: $\rm{I}=f(\rm{d}u^{2}+\rm{d}v^{2})$, 取 $\rho:=\sqrt{f}$, 则 $\rm{I}=\rho^{2}(\rm{d}u^{2}+\rm{d}v^{2})$. 记 $\Psi:=\ln\rho=\fr{1}{2}\ln{}f$, 则由平面上的共形度量公式 (可直接由 $\Gamma$ 与**定理 4.2.2 (Gauss 绝妙定理)** 验算) 有

$$
K=-\fr{1}{\rho^{2}}(\pa_{1}^{2}\Psi+\pa_{2}^{2}\Psi)=-\fr{\Delta\Psi}{f},\quad\Delta:=\pa_{1}^{2}+\pa_{2}^{2}.\tag{F}
$$

于是 (1) 的条件 $K=\lambda^{2}$ 成为

$$
\Delta\Psi=-\lambda^{2}f=-\lambda^{2}e^{2\Psi}.\tag{G}
$$

(G) 即 Liouville 方程; 于是 $f=e^{2\Psi}$, 其中 $\Psi$ 是 (G) 的任一解.

最后看写出一族解. 取 $z=u+\rm{i}v$ 与任一解析函数 $w=w(z)$, 令

$$
f=\fr{4\lv{}w'(z)\rv^{2}}{\lambda^{2}(1+\lv{}w(z)\rv^{2})^{2}},\tag{H}
$$

则 (G) 成立 (这可由直接求导验证: 对 $w=z$ 的情形, $\Psi=\ln\fr{2}{\lambda(1+u^{2}+v^{2})}$, $\Delta\ln(1+u^{2}+v^{2})=\fr{4}{(1+u^{2}+v^{2})^{2}}$, 故 $\Delta\Psi=-\fr{4}{(1+u^{2}+v^{2})^{2}}=-\lambda^{2}e^{2\Psi}$). 取 $w=z$ 得最常用的一支:

$$
E=G=f(u,v)=\fr{4}{\lambda^{2}(1+u^{2}+v^{2})^{2}},\quad\lambda\equiv\text{常数},\tag{I}
$$

它正是半径 $\fr{1}{\lv\lambda\rv}$ 的球面在球极投影参数下的第一基本形式, 而 $\psi=\lambda\varphi$ 给出 $K=\lambda^{2}$, 与球面的 $K$ 相符.

$\bq$
