# week6

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\rm{I}:=\lang\rm{d}\bs{r},\rm{d}\bs{r}\rang=g_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$; 它给出切向量长度的平方.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\rm{II}:=\lang\bs{r}_{\alpha\beta},\bs{n}\rang\rm{d}u^{\alpha}\rm{d}u^{\beta}=b_{\alpha\beta}\,\rm{d}u^{\alpha}\,\rm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\bs{r}_{\alpha\beta},\bs{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$.

> **定义 2.6.1 (Weingarten 变换/形状算子)**
> 
> $\rm{d}\bs{n}$ 把切向量映到切向量: 对 $\bs{v}=v^{\alpha}\bs{r}_{\alpha}\in{}T_{\bs{r}(u_{0})}S$, $\rm{d}\bs{n}(\bs{v})=v^{\alpha}\pa_{\alpha}\bs{n}=-v^{\alpha}b^{\beta}{}_{\alpha}\bs{r}_{\beta}$. 定义 $W:=-\rm{d}\bs{n}:T_{\bs{r}(u_{0})}S\to{}T_{\bs{r}(u_{0})}S$, 称为曲面的 Weingarten 变换 (形状算子); 在自然基 $\{\bs{r}_{1},\bs{r}_{2}\}$ 下其系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$, 其中 $(g^{\alpha\beta})$ 是 $(g_{\alpha\beta})$ 的逆矩阵.

> **推导 2.7.1 (Christoffel 符号由第一基本形式确定)**
> 
> 因 $\{\bs{r}_{1},\bs{r}_{2},\bs{n}\}$ 是 $E^{3}$ 的基, 二阶偏导可分解为 $\bs{r}_{\alpha\beta}=\Gamma^{\gamma}{}_{\alpha\beta}\bs{r}_{\gamma}+b_{\alpha\beta}\bs{n}$. 记第一类 Christoffel 符号 $\Gamma_{\alpha\beta\tau}:=\lang\bs{r}_{\alpha\beta},\bs{r}_{\tau}\rang$, 则 $\Gamma_{\alpha\beta\tau}=g_{\gamma\tau}\Gamma^{\gamma}{}_{\alpha\beta}$, 且由 $\pa_{\ep}g_{\alpha\beta}=\Gamma_{\alpha\ep\beta}+\Gamma_{\beta\ep\alpha}$ 轮换指标求得 $\Gamma_{\alpha\beta\ep}=\fr{1}{2}(\pa_{\alpha}g_{\beta\ep}+\pa_{\beta}g_{\alpha\ep}-\pa_{\ep}g_{\alpha\beta})$, 提升指标得 $\Gamma^{\gamma}{}_{\alpha\beta}=\fr{1}{2}g^{\gamma\ep}(\pa_{\alpha}g_{\beta\ep}+\pa_{\beta}g_{\alpha\ep}-\pa_{\ep}g_{\alpha\beta})$. 右端只含 $g_{\alpha\beta}$ 及其一阶偏导, 故 $\Gamma^{\gamma}{}_{\alpha\beta}$ 完全由第一基本形式确定, 且 $\Gamma^{\gamma}{}_{\alpha\beta}=\Gamma^{\gamma}{}_{\beta\alpha}$.

> **定义 2.7.2 (自然标架的运动方程)**
> 
> 自然标架 $\{\bs{r};\bs{r}_{1},\bs{r}_{2},\bs{n}\}$ 随参数的运动方程为 $\pa_{\beta}\bs{r}=\bs{r}_{\beta}$, $\pa_{\beta}\bs{r}_{\alpha}=\Gamma^{\gamma}{}_{\alpha\beta}\bs{r}_{\gamma}+b_{\alpha\beta}\bs{n}$, $\pa_{\beta}\bs{n}=-b_{\alpha\beta}g^{\alpha\gamma}\bs{r}_{\gamma}$. 其中第一式是定义, 第二式是 $\bs{r}_{\alpha\beta}$ 的分解式, 第三式由 $\lang\pa_{\beta}\bs{n},\bs{r}_{\alpha}\rang=-b_{\alpha\beta}$ 与 $(g^{\alpha\beta})=(g_{\alpha\beta})^{-1}$ 而得; 故自然标架的运动完全由第一, 第二基本形式的系数及其一阶偏导决定.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_{1},k_{2}$. 称 $H:=\fr{k_{1}+k_{2}}{2}$ 为该点的平均曲率, 称 $K:=k_{1}k_{2}$ 为该点的总曲率 (Gauss 曲率).

> **命题 3.6.2 (特征方程与 $H,K$)**
> 
> 主曲率 $k_{1},k_{2}$ 是方程 $\det(b_{\alpha\beta}-kg_{\alpha\beta})=0$ 的根, 该方程等价于 $k^{2}-2Hk+K=0$. 于是 $\op{tr}(g^{-1}b)=2H$, $\det(g^{-1}b)=K$.

> **推导 4.1.2 (Gauss 方程与 Codazzi 方程)**
> 
> 把运动方程代入 $\pa_{\gamma}\pa_{\beta}\bs{r}_{\alpha}=\pa_{\beta}\pa_{\gamma}\bs{r}_{\alpha}$ 并逐项比较系数, 切向部分给出 Gauss 方程 $\pa_{\gamma}\Gamma^{\delta}{}_{\alpha\beta}-\pa_{\beta}\Gamma^{\delta}{}_{\alpha\gamma}+\Gamma^{\ep}{}_{\alpha\beta}\Gamma^{\delta}{}_{\ep\gamma}-\Gamma^{\ep}{}_{\alpha\gamma}\Gamma^{\delta}{}_{\ep\beta}-b_{\alpha\beta}b^{\delta}{}_{\gamma}+b_{\alpha\gamma}b^{\delta}{}_{\beta}=0$, 法向部分给出 Codazzi 方程 $\pa_{\gamma}b_{\alpha\beta}-\pa_{\beta}b_{\alpha\gamma}+\Gamma^{\ep}{}_{\alpha\beta}b_{\ep\gamma}-\Gamma^{\ep}{}_{\alpha\gamma}b_{\ep\beta}=0$.

## 1.1 (基本量与 Christoffel 符号的两个恒等式)

证明:

(1) $g^{\alpha\beta}g_{\alpha\beta}=2$;

(2) $\fr{\pa\ln\sqrt{g}}{\pa{}u^{\alpha}}=\Gamma^{1}_{1\alpha}+\Gamma^{2}_{2\alpha}$, 其中 $g=\det(g_{\alpha\beta})$.

### 解答 1.1

(1) 由**定义 2.6.1 (Weingarten 变换/形状算子)** 中的约定 $(g^{\alpha\beta})=(g_{\alpha\beta})^{-1}$, 有 $g^{\alpha\beta}g_{\beta\gamma}=\delta^{\alpha}{}_{\gamma}$. 故

$$
g^{\alpha\beta}g_{\alpha\beta}=\delta^{\alpha}{}_{\alpha}=\delta^{1}{}_{1}+\delta^{2}{}_{2}=1+1=2.
$$

$\bq$

(2) 由 $g=\det(g_{\alpha\beta})=g_{11}g_{22}-g_{12}^{2}>0$ 与 $\ln\sqrt{g}=\fr{1}{2}\ln{}g$,

$$
\fr{\pa\ln\sqrt{g}}{\pa{}u^{\alpha}}=\fr{1}{2g}\fr{\pa{}g}{\pa{}u^{\alpha}}.
$$

对 $g$ 求偏导:

$$
\fr{\pa{}g}{\pa{}u^{\alpha}}=g_{22}\pa_{\alpha}g_{11}-2g_{12}\pa_{\alpha}g_{12}+g_{11}\pa_{\alpha}g_{22}.
$$

又 $(g^{\alpha\beta})$ 是 $(g_{\alpha\beta})$ 的逆矩阵, 对 $2\times2$ 情形

$$
g^{11}=\fr{g_{22}}{g},\quad{}g^{12}=-\fr{g_{12}}{g},\quad{}g^{22}=\fr{g_{11}}{g},
$$

故

$$
\fr{1}{2}g^{\xi\beta}\pa_{\alpha}g_{\xi\beta}
=\fr{1}{2}(g^{11}\pa_{\alpha}g_{11}+2g^{12}\pa_{\alpha}g_{12}+g^{22}\pa_{\alpha}g_{22})
=\fr{g_{22}\pa_{\alpha}g_{11}-2g_{12}\pa_{\alpha}g_{12}+g_{11}\pa_{\alpha}g_{22}}{2g}
=\fr{1}{2g}\fr{\pa{}g}{\pa{}u^{\alpha}}.
$$

于是

$$
\fr{\pa\ln\sqrt{g}}{\pa{}u^{\alpha}}=\fr{1}{2}g^{\xi\beta}\pa_{\alpha}g_{\xi\beta}.
$$

由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 中的 $\pa_{\ep}g_{\alpha\beta}=\Gamma_{\alpha\ep\beta}+\Gamma_{\beta\ep\alpha}$ (把 $\ep$ 换成 $\alpha$, $\alpha$ 换成 $\xi$ 即 $\pa_{\alpha}g_{\xi\beta}=\Gamma_{\xi\alpha\beta}+\Gamma_{\beta\alpha\xi}$) 与 $\Gamma_{\alpha\beta\tau}=g_{\gamma\tau}\Gamma^{\gamma}{}_{\alpha\beta}$,

$$
\fr{1}{2}g^{\xi\beta}\pa_{\alpha}g_{\xi\beta}
=\fr{1}{2}(g^{\xi\beta}\Gamma_{\xi\alpha\beta}+g^{\xi\beta}\Gamma_{\beta\alpha\xi}).
$$

第一项 $g^{\xi\beta}\Gamma_{\xi\alpha\beta}=g^{\xi\beta}g_{\xi\tau}\Gamma^{\tau}{}_{\alpha\beta}=\delta^{\beta}{}_{\tau}\Gamma^{\tau}{}_{\alpha\beta}=\Gamma^{\beta}{}_{\alpha\beta}$; 第二项 $g^{\xi\beta}\Gamma_{\beta\alpha\xi}=g^{\xi\beta}g_{\beta\tau}\Gamma^{\tau}{}_{\alpha\xi}=\delta^{\xi}{}_{\tau}\Gamma^{\tau}{}_{\alpha\xi}=\Gamma^{\xi}{}_{\alpha\xi}$. 两式相同, 故

$$
\fr{\pa\ln\sqrt{g}}{\pa{}u^{\alpha}}=\fr{1}{2}(2\Gamma^{\beta}{}_{\alpha\beta})=\Gamma^{1}{}_{1\alpha}+\Gamma^{2}{}_{2\alpha}.
$$

$\bq$

## 1.2 (参数变换下第一, 第二基本形式与 Christoffel 符号的变换规律)

设曲面 $S:\bs{r}(u^{1},u^{2})$ 有参数变换 $u^{\alpha}=u^{\alpha}(\tilde{u}^{1},\tilde{u}^{2})$, $\alpha=1,2$. 记

$$
a^{\alpha}_{i}=\fr{\pa{}u^{\alpha}}{\pa\tilde{u}^{i}},\quad\tilde{a}^{i}_{\alpha}=\fr{\pa\tilde{u}^{i}}{\pa{}u^{\alpha}}\quad(1\le\alpha,i\le2),
$$

$S$ 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下的第一, 第二基本形式的系数为 $\tilde{g}_{ij}$, $\tilde{b}_{ij}$, 证明:

(1) $\tilde{g}_{ij}=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$, $\tilde{b}_{ij}=b_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$, $g^{\alpha\beta}=\tilde{g}^{ij}a^{\alpha}_{i}a^{\beta}_{j}$;

(2) $\tilde\Gamma^{k}_{ij}=\Gamma^{\gamma}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\fr{\pa{}a^{\alpha}_{i}}{\pa\tilde{u}^{j}}\tilde{a}^{k}_{\alpha}$.

### 解答 1.2

(1) 由链式法则与**定义 2.7.2 (自然标架的运动方程)** 的第一式 $\pa_{\alpha}\bs{r}=\bs{r}_{\alpha}$,

$$
\bs{r}_{\tilde{u}^{i}}=\fr{\pa{}u^{\alpha}}{\pa\tilde{u}^{i}}\bs{r}_{\alpha}=a^{\alpha}_{i}\bs{r}_{\alpha}.
$$

由**定义 2.3.1 (第一基本形式)** 中 $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$,

$$
\tilde{g}_{ij}=\lang\bs{r}_{\tilde{u}^{i}},\bs{r}_{\tilde{u}^{j}}\rang=a^{\alpha}_{i}a^{\beta}_{j}\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}.
$$

再对 $\tilde{u}^{j}$ 求偏导, 用乘积法则与链式法则:

$$
\bs{r}_{\tilde{u}^{i}\tilde{u}^{j}}=\fr{\pa}{\pa\tilde{u}^{j}}(a^{\alpha}_{i}\bs{r}_{\alpha})=\fr{\pa{}a^{\alpha}_{i}}{\pa\tilde{u}^{j}}\bs{r}_{\alpha}+a^{\alpha}_{i}a^{\beta}_{j}\pa_{\beta}\bs{r}_{\alpha},
$$

代入**定义 2.7.2 (自然标架的运动方程)** 的第二式 $\pa_{\beta}\bs{r}_{\alpha}=\Gamma^{\gamma}{}_{\alpha\beta}\bs{r}_{\gamma}+b_{\alpha\beta}\bs{n}$:

$$
\bs{r}_{\tilde{u}^{i}\tilde{u}^{j}}=(\fr{\pa{}a^{\gamma}_{i}}{\pa\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})\bs{r}_{\gamma}+a^{\alpha}_{i}a^{\beta}_{j}b_{\alpha\beta}\bs{n}.\quad(\rm{A})
$$

因 $\lang\bs{r}_{\gamma},\bs{n}\rang=0$, 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下用同一个单位法向 $\bs{n}$ 计算第二基本形式 (**定义 2.5.2 (第二基本形式)**) 得

$$
\tilde{b}_{ij}=\lang\bs{r}_{\tilde{u}^{i}\tilde{u}^{j}},\bs{n}\rang=a^{\alpha}_{i}a^{\beta}_{j}b_{\alpha\beta}.
$$

最后算 $g^{\alpha\beta}$. 由 $\fr{\pa{}u^{\alpha}}{\pa\tilde{u}^{i}}\fr{\pa\tilde{u}^{i}}{\pa{}u^{\beta}}=\delta^{\alpha}{}_{\beta}$ 得

$$
a^{\alpha}_{i}\tilde{a}^{i}_{\beta}=\delta^{\alpha}{}_{\beta},\quad\tilde{a}^{i}_{\alpha}a^{\alpha}_{j}=\delta^{i}{}_{j},
$$

即 $A\tilde{A}=I_{2}$ 与 $\tilde{A}A=I_{2}$, 其中 $A=(a^{\alpha}_{i})$, $\tilde{A}=(\tilde{a}^{i}_{\alpha})$; 故 $\tilde{A}=A^{-1}$. 已证的 $\tilde{g}_{ij}=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$ 即矩阵等式 $\tilde{G}=A^{\top}GA$, 于是

$$
\tilde{G}^{-1}=\tilde{A}G^{-1}\tilde{A}^{\top},\quad\text{即}\quad\tilde{g}^{ij}=g^{\alpha\beta}\tilde{a}^{i}_{\alpha}\tilde{a}^{j}_{\beta}.
$$

两边左乘 $A$ 右乘 $A^{\top}$ 并用 $A\tilde{A}=I_{2}$ 得 $G^{-1}=A\tilde{G}^{-1}A^{\top}$, 即

$$
g^{\alpha\beta}=\tilde{g}^{ij}a^{\alpha}_{i}a^{\beta}_{j}.
$$

$\bq$

(2) 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 中 $\Gamma^{\gamma}{}_{\alpha\beta}g_{\gamma\tau}=\lang\bs{r}_{\alpha\beta},\bs{r}_{\tau}\rang$, 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下

$$
\tilde\Gamma^{k}_{ij}\tilde{g}_{k\ell}=\lang\bs{r}_{\tilde{u}^{i}\tilde{u}^{j}},\bs{r}_{\tilde{u}^{\ell}}\rang.
$$

把 (A) 与 $\bs{r}_{\tilde{u}^{\ell}}=a^{\sigma}_{\ell}\bs{r}_{\sigma}$ 代入右端, 用 $\lang\bs{r}_{\gamma},\bs{r}_{\sigma}\rang=g_{\gamma\sigma}$:

$$
\lang\bs{r}_{\tilde{u}^{i}\tilde{u}^{j}},\bs{r}_{\tilde{u}^{\ell}}\rang=(\fr{\pa{}a^{\gamma}_{i}}{\pa\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})a^{\sigma}_{\ell}g_{\gamma\sigma}.
$$

又由 (1) $\tilde{g}_{k\ell}=g_{\alpha\beta}a^{\alpha}_{k}a^{\beta}_{\ell}$, 故

$$
\tilde\Gamma^{k}_{ij}g_{\alpha\beta}a^{\alpha}_{k}a^{\beta}_{\ell}
=(\fr{\pa{}a^{\gamma}_{i}}{\pa\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})g_{\gamma\sigma}a^{\sigma}_{\ell}.
$$

两边乘 $\tilde{a}^{\ell}_{\theta}$ 并对 $\ell$ 求和, 用 $a^{\beta}_{\ell}\tilde{a}^{\ell}_{\theta}=\delta^{\beta}{}_{\theta}$ 与 $a^{\sigma}_{\ell}\tilde{a}^{\ell}_{\theta}=\delta^{\sigma}{}_{\theta}$:

$$
\tilde\Gamma^{k}_{ij}g_{\alpha\beta}a^{\alpha}_{k}\delta^{\beta}{}_{\theta}
=(\fr{\pa{}a^{\gamma}_{i}}{\pa\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})g_{\gamma\theta},
$$

即

$$
g_{\alpha\theta}(a^{\alpha}_{k}\tilde\Gamma^{k}_{ij})
=(\fr{\pa{}a^{\gamma}_{i}}{\pa\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})g_{\gamma\theta}.
$$

两边乘 $g^{\theta\rho}$ 并对 $\theta$ 求和, 用 $g_{\alpha\theta}g^{\theta\rho}=\delta^{\rho}{}_{\alpha}$, $g_{\gamma\theta}g^{\theta\rho}=\delta^{\rho}{}_{\gamma}$:

$$
a^{\rho}_{k}\tilde\Gamma^{k}_{ij}=\fr{\pa{}a^{\rho}_{i}}{\pa\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\rho}{}_{\alpha\beta}.
$$

两边再乘 $\tilde{a}^{m}_{\rho}$ 并对 $\rho$ 求和, 用 $\tilde{a}^{m}_{\rho}a^{\rho}_{k}=\delta^{m}{}_{k}$, 并把哑指标 $m,\rho$ 改记为 $k,\gamma$:

$$
\tilde\Gamma^{k}_{ij}=\Gamma^{\gamma}{}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\fr{\pa{}a^{\gamma}_{i}}{\pa\tilde{u}^{j}}\tilde{a}^{k}_{\gamma}
=\Gamma^{\gamma}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\fr{\pa{}a^{\alpha}_{i}}{\pa\tilde{u}^{j}}\tilde{a}^{k}_{\alpha}.
$$

$\bq$

## 1.3 (平均曲率的张量表达式)

证明: 平均曲率 $H=\fr{1}{2}b_{\alpha\beta}g^{\beta\alpha}$.

### 解答 1.3

由**定义 2.6.1 (Weingarten 变换/形状算子)**, $W$ 在自然基下的系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$, 即 $g^{-1}b$; 其迹为

$$
\op{tr}(g^{-1}b)=b^{\gamma}{}_{\gamma}=b_{\gamma\xi}g^{\xi\gamma}=b_{\alpha\beta}g^{\beta\alpha},
$$

最后一式只是改名 ($\gamma\to\alpha$, $\xi\to\beta$) 与用 $b_{\alpha\beta}=b_{\beta\alpha}$. 又由**命题 3.6.2 (特征方程与 $H,K$)**, $\op{tr}(g^{-1}b)=k_{1}+k_{2}=2H$ (**定义 3.6.1 (平均曲率与总曲率)**), 故

$$
H=\fr{1}{2}\op{tr}(g^{-1}b)=\fr{1}{2}b_{\alpha\beta}g^{\beta\alpha}.
$$

$\bq$

## 1.4 (第一基本形式为 $\rm{d}u^{2}+\rho^{2}\rm{d}v^{2}$ 的曲面的 Christoffel 符号)

已知曲面的第一基本形式 $\rm{I}=\rm{d}u^{2}+\rho^{2}(u,v)\rm{d}v^{2}$, 求它的 Christoffel 符号.

### 解答 1.4

由**定义 2.3.1 (第一基本形式)**, $g_{11}=1$, $g_{12}=0$, $g_{22}=\rho^{2}$; 由**定义 2.6.1 (Weingarten 变换/形状算子)** 的约定, 逆矩阵为 $g^{11}=1$, $g^{12}=0$, $g^{22}=\fr{1}{\rho^{2}}$. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式

$$
\Gamma^{\gamma}{}_{\alpha\beta}=\fr{1}{2}g^{\gamma\ep}(\pa_{\alpha}g_{\beta\ep}+\pa_{\beta}g_{\alpha\ep}-\pa_{\ep}g_{\alpha\beta}),
$$

只需知道 $g_{\alpha\beta}$ 的一阶偏导: $\pa_{1}g_{11}=\pa_{2}g_{11}=0$, $\pa_{\alpha}g_{12}=0$, $\pa_{1}g_{22}=2\rho\rho_{u}$, $\pa_{2}g_{22}=2\rho\rho_{v}$.

含 $\gamma=1$ 的三个符号:

$$
\Gamma^{1}{}_{11}=\fr{1}{2}g^{11}(\pa_{1}g_{11}+\pa_{1}g_{11}-\pa_{1}g_{11})=0,
$$

$$
\Gamma^{1}{}_{12}=\Gamma^{1}{}_{21}=\fr{1}{2}g^{11}(\pa_{1}g_{21}+\pa_{2}g_{11}-\pa_{1}g_{12})=0,
$$

$$
\Gamma^{1}{}_{22}=\fr{1}{2}g^{11}(\pa_{2}g_{21}+\pa_{2}g_{21}-\pa_{1}g_{22})=\fr{1}{2}(0-2\rho\rho_{u})=-\rho\rho_{u}.
$$

含 $\gamma=2$ 的三个符号:

$$
\Gamma^{2}{}_{11}=\fr{1}{2}g^{22}(2\pa_{1}g_{12}-\pa_{2}g_{11})=0,
$$

$$
\Gamma^{2}{}_{12}=\Gamma^{2}{}_{21}=\fr{1}{2}g^{22}(\pa_{1}g_{22}+\pa_{2}g_{12}-\pa_{2}g_{12})=\fr{1}{2\rho^{2}}\cdot2\rho\rho_{u}=\fr{\rho_{u}}{\rho},
$$

$$
\Gamma^{2}{}_{22}=\fr{1}{2}g^{22}(\pa_{2}g_{22}+\pa_{2}g_{22}-\pa_{2}g_{22})=\fr{1}{2\rho^{2}}\cdot2\rho\rho_{v}=\fr{\rho_{v}}{\rho}.
$$

$\bq$

## 1.5 (曲面 $z=f(x,y)$ 的 Christoffel 符号)

求曲面 $z=f(x,y)$ 的 Christoffel 符号.

### 解答 1.5

取参数 $(u,v)=(x,y)$ 与 $\bs{r}(u,v)=(u,v,f(u,v))$, 记 $p:=f_{u}$, $q:=f_{v}$, $r_{0}:=f_{uu}$, $s_{0}:=f_{uv}$, $t_{0}:=f_{vv}$. 则

$$
\bs{r}_{1}=(1,0,p),\quad\bs{r}_{2}=(0,1,q),
$$

由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=1+p^{2},\quad{}g_{12}=pq,\quad{}g_{22}=1+q^{2},
$$

$$
g=\det(g_{\alpha\beta})=(1+p^{2})(1+q^{2})-p^{2}q^{2}=1+p^{2}+q^{2}=:W^{2}.
$$

由**定义 2.6.1 (Weingarten 变换/形状算子)** 的约定,

$$
g^{11}=\fr{g_{22}}{g}=\fr{1+q^{2}}{W^{2}},\quad
g^{12}=-\fr{g_{12}}{g}=-\fr{pq}{W^{2}},\quad
g^{22}=\fr{g_{11}}{g}=\fr{1+p^{2}}{W^{2}}.
$$

一阶偏导为

$$
\pa_{1}g_{11}=2pr_{0},\quad\pa_{2}g_{11}=2ps_{0},\quad
\pa_{1}g_{12}=r_{0}q+ps_{0},\quad\pa_{2}g_{12}=s_{0}q+pt_{0},
$$

$$
\pa_{1}g_{22}=2qs_{0},\quad\pa_{2}g_{22}=2qt_{0}.
$$

按**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式 $\Gamma^{\gamma}{}_{\alpha\beta}=\fr{1}{2}g^{\gamma\ep}(\pa_{\alpha}g_{\beta\ep}+\pa_{\beta}g_{\alpha\ep}-\pa_{\ep}g_{\alpha\beta})$ 逐个计算.

$\gamma=1$, $\alpha=\beta=1$:

$$
\Gamma^{1}{}_{11}=\fr{1}{2}g^{11}\pa_{1}g_{11}+\fr{1}{2}g^{12}(2\pa_{1}g_{12}-\pa_{2}g_{11})
=\fr{1}{W^{2}}[(1+q^{2})pr_{0}-pq(r_{0}q+ps_{0}-ps_{0})]=\fr{pr_{0}}{W^{2}}.
$$

$\gamma=1$, $\alpha=1$, $\beta=2$ (对称地 $\Gamma^{1}{}_{21}=\Gamma^{1}{}_{12}$):

$$
\Gamma^{1}{}_{12}=\fr{1}{2}g^{11}(\pa_{1}g_{21}+\pa_{2}g_{11}-\pa_{1}g_{12})+\fr{1}{2}g^{12}(\pa_{1}g_{22})
=\fr{1}{W^{2}}[(1+q^{2})ps_{0}-pq\cdot{}qs_{0}]=\fr{ps_{0}}{W^{2}}.
$$

$\gamma=1$, $\alpha=\beta=2$:

$$
\Gamma^{1}{}_{22}=\fr{1}{2}g^{11}(2\pa_{2}g_{21}-\pa_{1}g_{22})+\fr{1}{2}g^{12}\pa_{2}g_{22}
=\fr{1}{W^{2}}[(1+q^{2})(s_{0}q+pt_{0}-qs_{0})-pq\cdot{}qt_{0}]=\fr{pt_{0}}{W^{2}}.
$$

$\gamma=2$, $\alpha=\beta=1$:

$$
\Gamma^{2}{}_{11}=\fr{1}{2}g^{21}\pa_{1}g_{11}+\fr{1}{2}g^{22}(2\pa_{1}g_{12}-\pa_{2}g_{11})
=\fr{1}{W^{2}}[-pq\cdot{}pr_{0}+(1+p^{2})(r_{0}q+ps_{0}-ps_{0})]=\fr{qr_{0}}{W^{2}}.
$$

$\gamma=2$, $\alpha=1$, $\beta=2$ (对称地 $\Gamma^{2}{}_{21}=\Gamma^{2}{}_{12}$):

$$
\Gamma^{2}{}_{12}=\fr{1}{2}g^{21}(\pa_{1}g_{21}+\pa_{2}g_{11}-\pa_{1}g_{12})+\fr{1}{2}g^{22}\pa_{1}g_{22}
=\fr{1}{W^{2}}[-pq\cdot{}ps_{0}+(1+p^{2})qs_{0}]=\fr{qs_{0}}{W^{2}}.
$$

$\gamma=2$, $\alpha=\beta=2$:

$$
\Gamma^{2}{}_{22}=\fr{1}{2}g^{21}(2\pa_{2}g_{21}-\pa_{1}g_{22})+\fr{1}{2}g^{22}\pa_{2}g_{22}
=\fr{1}{W^{2}}[-pq(s_{0}q+pt_{0}-qs_{0})+(1+p^{2})qt_{0}]=\fr{qt_{0}}{W^{2}}.
$$

$\bq$

## 2 (Codazzi 方程两种形式的等价性)

证明: 对任意 $\alpha,\beta,\gamma$,

$$
\fr{\pa{}b_{\alpha\beta}}{\pa{}u^{\gamma}}-\fr{\pa{}b_{\alpha\gamma}}{\pa{}u^{\beta}}+\Gamma^{\xi}_{\alpha\beta}b_{\xi\gamma}-\Gamma^{\xi}_{\alpha\gamma}b_{\xi\beta}=0
$$

等价于对任意 $\alpha,\beta,\xi$,

$$
\fr{\pa{}b^{\xi}_{\alpha}}{\pa{}u^{\beta}}-\fr{\pa{}b^{\xi}_{\beta}}{\pa{}u^{\alpha}}+b^{\gamma}_{\alpha}\Gamma^{\xi}_{\gamma\beta}-b^{\gamma}_{\beta}\Gamma^{\xi}_{\gamma\alpha}=0.
$$

### 解答 2

记第一式为 (I), 第二式为 (II). 两式的左端都是某个量关于一对下标反对称; 证明的要点是认出这个量就是 $b$ 的协变导数, 再说明这一种对称性与另一种对称性等价. 由**推导 4.1.2 (Gauss 方程与 Codazzi 方程)**, (I) 就是由运动方程的法向部分给出的 Codazzi 方程. 又由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)**, $\Gamma^{\sigma}{}_{\alpha\gamma}=\Gamma^{\sigma}{}_{\gamma\alpha}$; 由**定义 2.5.2 (第二基本形式)**, $b_{\alpha\beta}=b_{\beta\alpha}$; 由**定义 2.6.1 (Weingarten 变换/形状算子)**, $b^{\sigma}{}_{\alpha}=b_{\alpha\tau}g^{\tau\sigma}$. 下面记两个量 (它们就是 $b$ 的协变导数)

$$
\nabla_{\gamma}b_{\alpha\beta}:=\pa_{\gamma}b_{\alpha\beta}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\sigma\beta}-\Gamma^{\sigma}{}_{\beta\gamma}b_{\alpha\sigma},
$$

$$
\nabla_{\beta}b^{\xi}{}_{\alpha}:=\pa_{\beta}b^{\xi}{}_{\alpha}+\Gamma^{\xi}{}_{\sigma\beta}b^{\sigma}{}_{\alpha}-\Gamma^{\sigma}{}_{\alpha\beta}b^{\xi}{}_{\sigma}.
$$

先证两式即 $\nabla{}b$ 的两个对称性. 把上述定义展开并用 $\Gamma^{\sigma}{}_{\beta\gamma}=\Gamma^{\sigma}{}_{\gamma\beta}$, $\Gamma^{\sigma}{}_{\beta\alpha}=\Gamma^{\sigma}{}_{\alpha\beta}$ (**推导 2.7.1 (Christoffel 符号由第一基本形式确定)**), 有

$$
\nabla_{\gamma}b_{\alpha\beta}-\nabla_{\beta}b_{\alpha\gamma}
=\pa_{\gamma}b_{\alpha\beta}-\pa_{\beta}b_{\alpha\gamma}
+\Gamma^{\sigma}{}_{\alpha\beta}b_{\sigma\gamma}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\sigma\beta},
$$

$$
\nabla_{\beta}b^{\xi}{}_{\alpha}-\nabla_{\alpha}b^{\xi}{}_{\beta}
=\pa_{\beta}b^{\xi}{}_{\alpha}-\pa_{\alpha}b^{\xi}{}_{\beta}
+b^{\sigma}{}_{\alpha}\Gamma^{\xi}{}_{\sigma\beta}-b^{\sigma}{}_{\beta}\Gamma^{\xi}{}_{\sigma\alpha},
$$

其中第二式的两个 $\Gamma^{\sigma}{}_{\beta\alpha}b^{\xi}{}_{\sigma}$ 与 $\Gamma^{\sigma}{}_{\alpha\beta}b^{\xi}{}_{\sigma}$ 相消, 而 $b^{\sigma}{}_{\alpha}=b_{\alpha\tau}g^{\tau\sigma}$ 与 $b^{\sigma}{}_{\beta}=b_{\beta\tau}g^{\tau\sigma}$. 由于哑指标改名不改变求和, 上两式的右端分别就是 (I) 与 (II) 的左端, 故

$$
(\rm{I})\text{对一切}\alpha,\beta,\gamma\text{成立}\Leftrightarrow\nabla_{\gamma}b_{\alpha\beta}\text{关于}\gamma,\beta\text{对称},
$$

$$
(\rm{II})\text{对一切}\alpha,\beta,\xi\text{成立}\Leftrightarrow\nabla_{\beta}b^{\xi}{}_{\alpha}\text{关于}\alpha,\beta\text{对称}.
$$

再证 $\nabla{}b$ 本来就关于 $b$ 的两个下标对称. 由 $b_{\alpha\beta}=b_{\beta\alpha}$ 与 $\Gamma^{\sigma}{}_{\beta\gamma}=\Gamma^{\sigma}{}_{\gamma\beta}$, 在 $\nabla_{\gamma}b_{\alpha\beta}$ 的定义中交换 $\alpha,\beta$ 得

$$
\nabla_{\gamma}b_{\alpha\beta}=\pa_{\gamma}b_{\alpha\beta}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\sigma\beta}-\Gamma^{\sigma}{}_{\beta\gamma}b_{\alpha\sigma}
=\pa_{\gamma}b_{\beta\alpha}-\Gamma^{\sigma}{}_{\beta\gamma}b_{\sigma\alpha}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\beta\sigma}
=\nabla_{\gamma}b_{\beta\alpha}.
$$

因此 $(\rm{I})$ 等价于说 $\nabla{}b$ 三个下标两两对称, 即 $\nabla_{\gamma}b_{\alpha\beta}$ 关于全部下标对称.

最后证提升指标不改变对称性. 由 $\nabla_{\gamma}g^{\xi\sigma}=0$, 其中 $\nabla_{\gamma}g^{\xi\sigma}:=\pa_{\gamma}g^{\xi\sigma}+\Gamma^{\xi}{}_{\tau\gamma}g^{\tau\sigma}+\Gamma^{\sigma}{}_{\tau\gamma}g^{\xi\tau}$. 事实上对 $g_{\alpha\tau}g^{\tau\sigma}=\delta^{\sigma}{}_{\alpha}$ 求导得

$$
\pa_{\gamma}g^{\tau\sigma}=-g^{\tau\mu}g^{\sigma\nu}\pa_{\gamma}g_{\mu\nu},
$$

代入 $\pa_{\gamma}g_{\mu\nu}=\Gamma_{\mu\gamma\nu}+\Gamma_{\nu\gamma\mu}$ (**推导 2.7.1 (Christoffel 符号由第一基本形式确定)**) 得

$$
\pa_{\gamma}g^{\tau\sigma}=-g^{\tau\mu}g^{\sigma\nu}(\Gamma_{\mu\gamma\nu}+\Gamma_{\nu\gamma\mu})=-\Gamma^{\sigma}{}_{\gamma\mu}g^{\tau\mu}-\Gamma^{\tau}{}_{\gamma\nu}g^{\sigma\nu},
$$

即 $\nabla_{\gamma}g^{\tau\sigma}=0$. 于是由乘积法则

$$
\nabla_{\gamma}b^{\xi}{}_{\alpha}=\nabla_{\gamma}(b_{\alpha\sigma}g^{\sigma\xi})=g^{\sigma\xi}\nabla_{\gamma}b_{\alpha\sigma}+b_{\alpha\sigma}\nabla_{\gamma}g^{\sigma\xi}=g^{\sigma\xi}\nabla_{\gamma}b_{\alpha\sigma}.\quad(\rm{B})
$$

若 $\nabla{}b$ 全对称, 则 $\nabla_{\beta}b_{\alpha\sigma}=\nabla_{\alpha}b_{\beta\sigma}$; 用 (B),

$$
\nabla_{\beta}b^{\xi}{}_{\alpha}=g^{\sigma\xi}\nabla_{\beta}b_{\alpha\sigma}=g^{\sigma\xi}\nabla_{\alpha}b_{\beta\sigma}=\nabla_{\alpha}b^{\xi}{}_{\beta},
$$

即 (II) 成立.

反之设 (II) 成立, 即 $\nabla_{\beta}b^{\xi}{}_{\alpha}=\nabla_{\alpha}b^{\xi}{}_{\beta}$; 两边乘 $g_{\xi\mu}$ 并对 $\xi$ 求和, 由 (B) 与 $g^{\sigma\xi}g_{\xi\mu}=\delta^{\sigma}{}_{\mu}$ 得

$$
\nabla_{\beta}b_{\alpha\mu}=g^{\sigma\xi}g_{\xi\mu}\nabla_{\beta}b_{\alpha\sigma}=\nabla_{\beta}b^{\xi}{}_{\alpha}g_{\xi\mu}
=\nabla_{\alpha}b^{\xi}{}_{\beta}g_{\xi\mu}=\nabla_{\alpha}b_{\beta\mu}.
$$

这与上面的 $\nabla_{\gamma}b_{\alpha\beta}=\nabla_{\gamma}b_{\beta\alpha}$ 合并, 得 $\nabla{}b$ 关于三个下标全对称: 任取两个下标, 若两者都是 $b$ 的下标则由上面的对称性交换, 若其中一个是指标 $\gamma$ 则由上式交换. 于是由上面的等式, (I) 成立. 故两式等价.

$\bq$
