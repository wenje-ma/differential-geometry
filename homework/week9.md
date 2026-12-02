# week9

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\rm{I}:=\lang\rm{d}\bs{r},\rm{d}\bs{r}\rang=g_{\alpha\beta}\rm{d}u^{\alpha}\rm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\bs{r}_{\alpha},\bs{r}_{\beta}\rang$; 它给出切向量长度的平方.

> **例 5.2.1 (旋转面及其主曲率)**
> 
> 取 $x^3Ox^2$ 平面内的正则曲线 $x^2=x^2(t)$, $x^3=x^3(t)$ $(x^2>0)$, 它绕 $Ox^3$ 轴旋转所得曲面为 $\bs{r}(t,\theta)=(x^2(t)\cos\theta,x^2(t)\sin\theta,x^3(t))$, 且 $g_{12}=0$, $g_{11}=A:=(x^2)'^2+(x^3)'^2$, $g_{22}=(x^2)^2$, 而 $k_1=\fr{b_{11}}{g_{11}}=\fr{(x^2)'(x^3)''-(x^2)''(x^3)'}{A^{3/2}}$, $k_2=\fr{b_{22}}{g_{22}}=\fr{(x^3)'}{x^2\sqrt{A}}$, $K=k_1k_2=\fr{((x^2)'(x^3)''-(x^2)''(x^3)')(x^3)'}{x^2A^2}$.

> **定义 6.1.2 (法曲率与测地曲率)**
> 
> $k_n:=b_{\alpha\beta}\dot{u}^\alpha\dot{u}^\beta$ 称为曲线 $\bs{c}$ 在曲面上的法曲率, $k_g$ 称为曲线 $\bs{c}$ 在曲面上的测地曲率, $\ddot{u}^\alpha+\Gamma^\alpha{}_{\ep\tau}\dot{u}^\ep\dot{u}^\tau$ 称为曲线的测地曲率向量.

> **定义 6.2.1 (测地线)**
> 
> 设 $C=\bs{c}(s)\subset{}S$ 以弧长参数化; 若其测地曲率 $k_g\equiv0$, 则称 $C$ 是曲面 $S$ 上的一条测地线.

> **推导 6.3.1 (正交参数网下的测地曲率)**
> 
> 设 $S$ 上有正交参数网 $\rm{I}=g_{11}(\rm{d}u^1)^2+g_{22}(\rm{d}u^2)^2$ $(g_{12}=0)$, 取 $\bs{e}_\alpha:=\fr{1}{\sqrt{g_{\alpha\alpha}}}\fr{\pa\bs{r}}{\pa{}u^\alpha}$, $\bs{n}=\bs{e}_1\times\bs{e}_2$, 曲线单位切向量 $\dot{\bs{c}}=\cos\theta\,\bs{e}_1+\sin\theta\,\bs{e}_2$, 取 $\bs{t}_g=-\sin\theta\,\bs{e}_1+\cos\theta\,\bs{e}_2$, 则 $k_g=\theta'(s)-\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta+\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta$; 其中 $\Gamma^1{}_{12}=\fr{\pa_2g_{11}}{2g_{11}}$, $\Gamma^1{}_{22}=-\fr{\pa_1g_{22}}{2g_{11}}$, $\Gamma^2{}_{11}=-\fr{\pa_2g_{11}}{2g_{22}}$, $\Gamma^2{}_{12}=\fr{\pa_1g_{22}}{2g_{22}}$.

> **推论 6.3.2 (正交参数网下的测地线方程)**
> 
> 在正交参数网下, 曲线是测地线当且仅当 $\theta'(s)=\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta-\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta$.

> **推导 6.1.1 (曲面上曲线的二阶分解)**
> 
> 设 $S:\,\bs{r}=\bs{r}(u)$ 是参数曲面, 曲线 $\bs{c}=\bs{r}(u(s))\subset{}S$ 以弧长 $s$ 参数化, $\bs{n}$ 为曲面沿 $\bs{c}$ 的单位法向. 则 $\ddot{\bs{c}}=(\ddot{u}^\alpha+\Gamma^\alpha{}_{\ep\tau}\dot{u}^\ep\dot{u}^\tau)\bs{r}_\alpha+b_{\ep\tau}\dot{u}^\ep\dot{u}^\tau\,\bs{n}$, 前一括号为测地曲率向量 $k_g\bs{t}_g$, 其中 $\bs{t}_g$ 是切平面内单位向量且 $\bs{t}_g\perp\dot{\bs{c}}$, 后一项为法曲率向量 $k_n\bs{n}$; 两部分正交, 故 $\kappa^2=k_g^2+k_n^2$.

> **推导 6.4.2**
> 
> 取 $\bs{t}=\dot{\bs{c}}$, $\bs{n}$ 为曲面沿 $\bs{c}$ 的单位法向, 则 $\bs{n}\times\bs{t}$ 是 $\bs{t}$ 在切平面内的正交单位向量, 且 $\bs{t}\times(\bs{n}\times\bs{t})=\bs{n}$.

> **推导 6.4.3 (测地曲率的展开)**
> 
> 测地曲率由切平面内与 $\bs{t}$ 正交的单位向量 $\bs{n}\times\bs{t}$ 定向: $k_g:=\lang\fr{D\bs{t}}{\rm{d}s},\bs{n}\times\bs{t}\rang$; 因 $\fr{D\bs{t}}{\rm{d}s}$ 是 $\dot{\bs{t}}$ 在切平面上的投影而 $\bs{n}\times\bs{t}$ 在切平面内, 故 $k_g=\lang\dot{\bs{t}},\bs{n}\times\bs{t}\rang$.

> **定义 8.2.1 (协变微分)**
> 
> 称由切向量场 $(\bs{W},\bs{V})$ 给出切向量场 $D_{\bs{W}}\bs{V}$ 的运算 $D$ 为曲面 $S$ 上的协变微分, 若对任意光滑函数 $\lambda,\mu$ 与任意切向量场 $\bs{W},\bs{W}_1,\bs{W}_2,\bs{V},\bs{V}_1,\bs{V}_2$ 满足 $D_{\lambda\bs{W}_1+\mu\bs{W}_2}\bs{V}=\lambda{}D_{\bs{W}_1}\bs{V}+\mu{}D_{\bs{W}_2}\bs{V}$, $D_{\bs{W}}(\lambda\bs{V}_1+\mu\bs{V}_2)=\bs{W}(\lambda)\bs{V}_1+\lambda{}D_{\bs{W}}\bs{V}_1+\bs{W}(\mu)\bs{V}_2+\mu{}D_{\bs{W}}\bs{V}_2$, $\bs{W}\lang\bs{V}_1,\bs{V}_2\rang=\lang{}D_{\bs{W}}\bs{V}_1,\bs{V}_2\rang+\lang\bs{V}_1,{D}_{\bs{W}}\bs{V}_2\rang$, $D_{\bs{r}_\alpha}\bs{r}_\beta=D_{\bs{r}_\beta}\bs{r}_\alpha$.

> **定义 8.3.1 (Christoffel 符号)**
> 
> 称 $\Gamma^\ep{}_{\alpha\beta}:=\fr{1}{2}g^{\ep\lambda}(\pa_\alpha{}g_{\beta\lambda}+\pa_\beta{}g_{\alpha\lambda}-\pa_\lambda{}g_{\alpha\beta})$ 为曲面 (或度量 $\rm{I}=g_{\alpha\beta}\rm{d}u^\alpha\rm{d}u^\beta$) 的 Christoffel 符号; 它由 $g_{\alpha\beta}$ 及其一阶偏导完全确定, 且 $\Gamma^\ep{}_{\alpha\beta}=\Gamma^\ep{}_{\beta\alpha}$.

> **命题 8.3.4 (协变微分是普通微分的切向投影)**
> 
> 对切向量场 $\bs{V}$ 与切向量场 $\bs{W}$, 有 $D_{\bs{W}}\bs{V}=\bs{W}(\bs{V})-\lang\bs{W}(\bs{V}),\bs{n}\rang\bs{n}$, 其中 $\bs{W}(\bs{V})$ 是把 $\bs{V}$ 的分量沿 $\bs{W}$ 作普通方向导数所得的 $E^3$ 向量.

> **定义 8.5.1 (平行)**
> 
> 设 $\bs{c}(t)$ 是 $S$ 上的正则曲线, $\bs{V}(t)$ 是沿 $\bs{c}$ 的切向量场; 若 $D_{\bs{c}'(t)}\bs{V}(t)=0$ 对一切 $t$ 成立, 则称 $\bs{V}$ 沿 $\bs{c}$ 平行.

> **定义 8.5.4 (平行移动)**
> 
> 设 $\bs{c}(t)$, $t\in[0,1]$ 是 $S$ 上的曲线, $\bs{V}_0\in{}T_{\bs{c}(0)}S$; 若 $\bs{V}(t)$ 是沿 $\bs{c}$ 的平行切向量场且 $\bs{V}(0)=\bs{V}_0$, 则称 $\bs{V}(1)$ 是 $\bs{V}_0$ 沿 $\bs{c}$ 平行移动到 $\bs{c}(1)$ 的结果; 它与 $\bs{c}$ 的参数化无关.

> **推导 8.5.5 (平行移动的方程组)**
> 
> 设 $\bs{V}(t)=V^\beta(t)\bs{r}_\beta(u(t))$, 曲线 $\bs{c}(t)=\bs{r}(u(t))$; 则 $D_{\bs{c}'}\bs{V}=[(V^\beta)'+(u^\alpha)'V^\ep\Gamma^\beta{}_{\alpha\ep}]\bs{r}_\beta$, 故 $D_{\bs{c}'}\bs{V}=0$ 等价于 $(V^\beta)'+V^\ep(u^\alpha)'\Gamma^\beta{}_{\alpha\ep}=0$, $\beta=1,2$.

> **命题 8.5.6 (平行移动的存在唯一性与线性性)**
> 
> 设 $\bs{c}(t)$, $t\in[0,1]$ 是 $S$ 上的正则曲线, $\bs{V}_0\in{}T_{\bs{c}(0)}S$; 则存在唯一的沿 $\bs{c}$ 的平行切向量场 $\bs{V}(t)$ 使 $\bs{V}(0)=\bs{V}_0$, 并且 $\bs{V}_0\mapsto\bs{V}(1)$ 是线性同构 $T_{\bs{c}(0)}S\to{}T_{\bs{c}(1)}S$.

> **推论 8.6.3 (长度与夹角不变)**
> 
> 设 $\bs{V}$ 沿 $\bs{c}$ 平行, 则 $\lv\bs{V}\rv=\sqrt{\lang\bs{V},\bs{V}\rang}$ 为常数; 设 $\bs{V}_1,\bs{V}_2$ 都沿 $\bs{c}$ 平行且处处非零, 则它们之间的夹角为常数; 特别地, 平行移动不改变向量的长度与向量间的夹角.

> **例 10.2.2 (圆柱面)**
> 
> 圆柱面 $x^2+y^2=1$ 可用柱面坐标参数化为 $\bs{r}(\theta,u)=(\cos\theta,\sin\theta,u)$, $\theta$ 按模 $2\pi$ 理解, $u$ 取遍实数; 它分成 $\Sigma_1=\{x<1\}$ 与 $\Sigma_2=\{x>-1\}$ 两块, 分别取 $\theta\in(0,2\pi)$ 与 $\varphi\in(-\pi,\pi)$, 两块重叠处的拼接为 $\varphi=\theta-2\pi$ $(\theta\in(\pi,2\pi))$.

## 1.10 (球面上曲线的测地曲率)

在球面 $\bs{r}=(a\cos{}u\cos{}v,a\cos{}u\sin{}v,a\sin{}u)$ 上,

(1) 证明: 曲线的测地曲率可以表示为

$$
k_g=\fr{\rm{d}\theta}{\rm{d}s}-\sin{}u\fr{\rm{d}v}{\rm{d}s},
$$

其中 $s$ 是曲线 $(u(s),v(s))$ 的弧长参数, $\theta$ 是曲线与经线 ($u$ 线) 的夹角;

(2) 求球面纬圆的测地曲率.

### 解答 1.10

(1) 直接求导得

$$
\begin{aligned}
\bs{r}_u&=(-a\sin{}u\cos{}v,-a\sin{}u\sin{}v,a\cos{}u),\\
\bs{r}_v&=(-a\cos{}u\sin{}v,a\cos{}u\cos{}v,0),\\
g_{11}&=\lang\bs{r}_u,\bs{r}_u\rang=a^2(\sin^2u\cos^2v+\sin^2u\sin^2v+\cos^2u)=a^2,\\
g_{12}&=\lang\bs{r}_u,\bs{r}_v\rang=a^2\sin{}u\cos{}u\sin{}v\cos{}v-a^2\sin{}u\cos{}u\sin{}v\cos{}v=0,\\
g_{22}&=\lang\bs{r}_v,\bs{r}_v\rang=a^2\cos^2u(\sin^2v+\cos^2v)=a^2\cos^2u,\\
\end{aligned}
$$

故由**定义 2.3.1 (第一基本形式)**

$$
\rm{I}=a^2\rm{d}u^2+a^2\cos^2u\,\rm{d}v^2,
$$

取 $\lv{}u\rv<\pi/2$ 使 $\cos{}u>0$, 参数正则.

$g_{12}=0$ 即参数网正交, 故由**推导 6.3.1 (正交参数网下的测地曲率)**

$$
k_g=\theta'(s)-\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta+\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta,
$$

其中 $\pa_1=\pa/\pa{}u$, $\pa_2=\pa/\pa{}v$, $\theta$ 是 $\dot{\bs{c}}$ 与 $\bs{e}_1=\bs{r}_u/\sqrt{g_{11}}$ 的夹角. 该条取定向 $\bs{n}=\bs{e}_1\times\bs{e}_2$, 而本题参数下

$$
\bs{r}_u\wedge\bs{r}_v=-a^2\cos{}u(\cos{}u\cos{}v,\cos{}u\sin{}v,\sin{}u),\quad\bs{e}_1\times\bs{e}_2=-(\cos{}u\cos{}v,\cos{}u\sin{}v,\sin{}u),
$$

即 $\bs{n}$ 是内法向; 以下 $k_g$ 的符号都按这个定向确定.

由上面的 $\rm{I}$ 得 $\pa_2g_{11}=0$, $\pa_1g_{22}=-2a^2\sin{}u\cos{}u$, $\sqrt{g_{11}}=a$, $\sqrt{g_{22}}=a\cos{}u$, 故

$$
\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}=0,\quad\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}=\fr{-2a^2\sin{}u\cos{}u}{2a^2\cos^2u\cdot{}a}=-\fr{\sin{}u}{a\cos{}u}.
$$

又由 $\dot{\bs{c}}=\dot{u}\bs{r}_u+\dot{v}\bs{r}_v$, $\lv\dot{\bs{c}}\rv=1$ 与 $\{\bs{e}_1,\bs{e}_2\}$ 单位正交得

$$
\cos\theta=\lang\dot{\bs{c}},\bs{e}_1\rang=\dot{u}\sqrt{g_{11}}=a\dot{u},\quad\sin\theta=\lang\dot{\bs{c}},\bs{e}_2\rang=\dot{v}\sqrt{g_{22}}=a\cos{}u\,\dot{v}.
$$

把这两个式子代入测地曲率的公式,

$$
k_g=\dot\theta-\fr{\sin{}u}{a\cos{}u}\cdot{}a\cos{}u\,\dot{v}=\dot\theta-\sin{}u\,\dot{v}=\fr{\rm{d}\theta}{\rm{d}s}-\sin{}u\fr{\rm{d}v}{\rm{d}s}.
$$

$\bq$

(2) 纬圆 $u\equiv{}u_0$ $(\lv{}u_0\rv<\pi/2)$ 的切向量沿 $v$ 线, 故 $\theta\equiv\pi/2$, $\dot\theta=0$; 又 $s$ 是纬圆的弧长参数, 由 $\lv\dot{\bs{c}}\rv=\lv\dot{v}\rv\sqrt{g_{22}}=1$ 得 $\dot{v}=1/(a\cos{}u_0)$. 代入上面 $k_g$ 的表达式

$$
k_g=-\sin{}u_0\cdot\fr{1}{a\cos{}u_0}=-\fr{\tan{}u_0}{a}.
$$

$\bq$

## 1.11 (旋转面上纬线的测地曲率)

求旋转曲面上纬线的测地曲率.

### 解答 1.11

设旋转面为 $\bs{r}(u,v)=(f(u)\cos{}v,f(u)\sin{}v,g(u))$ $(f>0)$; 这是**例 5.2.1 (旋转面及其主曲率)** 中 $(t,\theta)=(u,v)$, $x^2=f$, $x^3=g$ 的情形, 故

$$
g_{11}=A:=(f')^2+(g')^2,\quad{}g_{12}=0,\quad{}g_{22}=f^2.
$$

纬线是 $v$ 线, 其切向量沿 $\bs{e}_2=\bs{r}_v/\sqrt{g_{22}}$, 故 $\theta\equiv\pi/2$, $\theta'=0$, $\cos\theta=0$, $\sin\theta=1$; 又 $A$ 与 $f$ 都只依赖 $u$, 故 $\pa_2g_{11}=0$, $\pa_1g_{22}=2ff'$. 代入**推导 6.3.1 (正交参数网下的测地曲率)**, 纬线的测地曲率为

$$
k_g=\theta'-\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta+\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta=0-0+\fr{2ff'}{2f^2\sqrt{A}}\cdot1=\fr{f'(u)}{f(u)\sqrt{(f')^2+(g')^2}}.
$$

$\bq$

## 1.12 (沿曲线的正交标架与测地挠率)

沿曲面 $S$ 上弧长参数曲线 $C:\bs{r}=\bs{r}(s)$ 有正交标架 $\{\bs{e}_1=\fr{\rm{d}\bs{r}}{\rm{d}s},\bs{e}_2,\bs{e}_3=\bs{n}\}$, 设

$$
\fr{\rm{d}}{\rm{d}s}\begin{bmatrix}\bs{e}_1\\\bs{e}_2\\\bs{e}_3\end{bmatrix}=\begin{bmatrix}0&\lambda_1&\lambda_2\\-\lambda_1&0&\lambda_3\\-\lambda_2&-\lambda_3&0\end{bmatrix}\begin{bmatrix}\bs{e}_1\\\bs{e}_2\\\bs{e}_3\end{bmatrix},
$$

(1) 证明: $\lambda_1=k_g$, $\lambda_2=k_n$;

(2) $\tau_g=\lambda_3$ 称为曲线 $C$ 的测地挠率, 证明:

$$
\tau_g=(\bs{e}_3,\dot{\bs{e}}_3,\bs{e}_1)=(\bs{n},\dot{\bs{n}},\dot{\bs{r}}).
$$

### 解答 1.12

以下按右手标架 $\bs{e}_1\times\bs{e}_2=\bs{e}_3$ 取定 ($\bs{e}_2$ 若反向, 下面 $\lambda_1$ 的符号随之改变). 于是

$$
\bs{e}_2=\bs{e}_3\times\bs{e}_1=\bs{n}\times\bs{e}_1.
$$

(1) $\bs{e}_1=\dot{\bs{r}}=\bs{t}$, $\bs{e}_3=\bs{n}$, 故 $\dot{\bs{e}}_1=\dot{\bs{t}}$; 由**推导 6.1.1 (曲面上曲线的二阶分解)**, $\dot{\bs{t}}=k_g\bs{t}_g+k_n\bs{n}$ 且 $\{\bs{t}_g,\bs{n}\}$ 是 $\bs{t}^{\perp}$ 的正交基, 又由**推导 6.4.2** 与**推导 6.4.3 (测地曲率的展开)**, $\bs{t}_g=\bs{n}\times\bs{t}$ 且 $k_g=\lang\dot{\bs{t}},\bs{n}\times\bs{t}\rang$; 于是

$$
\dot{\bs{e}}_1=\dot{\bs{t}}=k_g(\bs{n}\times\bs{t})+k_n\bs{n}=k_g\bs{e}_2+k_n\bs{e}_3,
$$

其中 $k_n$ 按**定义 6.1.2 (法曲率与测地曲率)** 就是法曲率. 与题给矩阵的第一行 $\dot{\bs{e}}_1=\lambda_1\bs{e}_2+\lambda_2\bs{e}_3$ 比较, 由 $\bs{e}_2,\bs{e}_3$ 线性无关得

$$
\lambda_1=k_g,\quad\lambda_2=k_n.
$$

$\bq$

(2) 题给矩阵的第二行给出 $\dot{\bs{e}}_2=-\lambda_1\bs{e}_1+\lambda_3\bs{e}_3$, 故

$$
\lambda_3=\lang\dot{\bs{e}}_2,\bs{e}_3\rang=-\lang\bs{e}_2,\dot{\bs{e}}_3\rang;
$$

第三行给出 $\dot{\bs{e}}_3=-\lambda_2\bs{e}_1-\lambda_3\bs{e}_2$.

于是三重积为

$$
(\bs{e}_3,\dot{\bs{e}}_3,\bs{e}_1)=\lang\bs{e}_3\times\dot{\bs{e}}_3,\bs{e}_1\rang=-\lambda_2\lang\bs{e}_3\times\bs{e}_1,\bs{e}_1\rang-\lambda_3\lang\bs{e}_3\times\bs{e}_2,\bs{e}_1\rang.
$$

由标架右手正交, $\bs{e}_3\times\bs{e}_1=\bs{e}_2$, $\bs{e}_3\times\bs{e}_2=-\bs{e}_1$, 故右端为

$$
-\lambda_2\lang\bs{e}_2,\bs{e}_1\rang-\lambda_3\lang-\bs{e}_1,\bs{e}_1\rang=\lambda_3,
$$

即 $(\bs{e}_3,\dot{\bs{e}}_3,\bs{e}_1)=\lambda_3=\tau_g$.

又由 $\bs{e}_1=\dot{\bs{r}}$, $\bs{e}_3=\bs{n}$, $\dot{\bs{e}}_3=\dot{\bs{n}}$ 得 $(\bs{n},\dot{\bs{n}},\dot{\bs{r}})=(\bs{e}_3,\dot{\bs{e}}_3,\bs{e}_1)=\tau_g$.

$\bq$

## 1.13 (两个单位切向量场的夹角导数)

设 $S$ 是 $E^3$ 中的曲面, $\bs{n}$ 是 $S$ 的单位法向量场, $\bs{r}(t)$ 是曲面 $S$ 上的正则曲线. 若 $\bs{v}=\bs{v}(t)$, $\bs{w}=\bs{w}(t)$ 是沿曲线 $\bs{r}(t)$ 的曲面的单位切向量场, $\theta$ 是 $\bs{v}$ 和 $\bs{w}$ 的夹角, 证明:

$$
\lang\fr{D\bs{w}}{\rm{d}t},\bs{n}\wedge\bs{w}\rang-\lang\fr{D\bs{v}}{\rm{d}t},\bs{n}\wedge\bs{v}\rang=\fr{\rm{d}\theta}{\rm{d}t}.
$$

### 解答 1.13

令 $\bs{e}_2:=\bs{n}\times\bs{v}$, 则 $\{\bs{v},\bs{e}_2,\bs{n}\}$ 是右手正交标架. 取沿曲线光滑的 $\theta$ 使

$$
\bs{w}=\cos\theta\,\bs{v}+\sin\theta\,\bs{e}_2,
$$

即 $\cos\theta=\lang\bs{v},\bs{w}\rang$, $\sin\theta=\lang\bs{w},\bs{e}_2\rang$; 这只用到 $\lv\bs{w}\rv=1$, $\lang\bs{w},\bs{n}\rang=0$ 与上面的正交基.

由 $\bs{n}\times\bs{v}=\bs{e}_2$ 与 $\bs{n}\times\bs{e}_2=\bs{n}\times(\bs{n}\times\bs{v})=-\bs{v}$ 得

$$
\bs{n}\times\bs{w}=\cos\theta\,\bs{e}_2-\sin\theta\,\bs{v};
$$

又对切向量 $\bs{a},\bs{b}$ 有

$$
\lang\bs{n}\times\bs{a},\bs{n}\times\bs{b}\rang=\lang\bs{n},\bs{n}\rang\lang\bs{a},\bs{b}\rang-\lang\bs{n},\bs{b}\rang\lang\bs{a},\bs{n}\rang=\lang\bs{a},\bs{b}\rang.
$$

由**定义 8.2.1 (协变微分)** 的 Leibniz 法则, 对上面 $\bs{w}$ 的展开式求导,

$$
\fr{D\bs{w}}{\rm{d}t}=\theta'(-\sin\theta\,\bs{v}+\cos\theta\,\bs{e}_2)+\cos\theta\fr{D\bs{v}}{\rm{d}t}+\sin\theta\fr{D\bs{e}_2}{\rm{d}t}.
$$

又由 $\lv\bs{v}\rv=1$ 与**定义 8.2.1 (协变微分)** 的度量相容性,

$$
0=\fr{\rm{d}}{\rm{d}t}\lang\bs{v},\bs{v}\rang=2\lang\fr{D\bs{v}}{\rm{d}t},\bs{v}\rang;
$$

记

$$
\omega:=\lang\fr{D\bs{v}}{\rm{d}t},\bs{e}_2\rang=\lang\fr{D\bs{v}}{\rm{d}t},\bs{n}\times\bs{v}\rang.
$$

又 $\bs{e}_2=\bs{n}\times\bs{v}$, 而

$$
\fr{\rm{d}}{\rm{d}t}(\bs{n}\times\bs{v})=\dot{\bs{n}}\times\bs{v}+\bs{n}\times\fr{\rm{d}\bs{v}}{\rm{d}t},
$$

右端第一项是两个切向量的叉积, 沿 $\bs{n}$; 第二项中 $\fr{\rm{d}\bs{v}}{\rm{d}t}$ 的法向分量为 $\lang\fr{\rm{d}\bs{v}}{\rm{d}t},\bs{n}\rang\bs{n}$, 它与 $\bs{n}$ 的叉积为零. 故由**命题 8.3.4 (协变微分是普通微分的切向投影)**

$$
\fr{D\bs{e}_2}{\rm{d}t}=\bs{n}\times\fr{D\bs{v}}{\rm{d}t}.
$$

把上面的结果代入待证式子的左端,

$$
\lang\fr{D\bs{w}}{\rm{d}t},\bs{n}\times\bs{w}\rang=\theta'+\cos\theta\lang\fr{D\bs{v}}{\rm{d}t},\bs{n}\times\bs{w}\rang+\sin\theta\lang\fr{D\bs{e}_2}{\rm{d}t},\bs{n}\times\bs{w}\rang,
$$

其中由上面的 $\bs{n}\times\bs{w}$ 与 $\fr{D\bs{e}_2}{\rm{d}t}$ 的表达式

$$
\lang\fr{D\bs{v}}{\rm{d}t},\bs{n}\times\bs{w}\rang=\cos\theta\lang\fr{D\bs{v}}{\rm{d}t},\bs{e}_2\rang-\sin\theta\lang\fr{D\bs{v}}{\rm{d}t},\bs{v}\rang=\cos\theta\,\omega,
$$

$$
\lang\fr{D\bs{e}_2}{\rm{d}t},\bs{n}\times\bs{w}\rang=\lang\bs{n}\times\fr{D\bs{v}}{\rm{d}t},\bs{n}\times\bs{w}\rang=\lang\fr{D\bs{v}}{\rm{d}t},\bs{w}\rang=\cos\theta\lang\fr{D\bs{v}}{\rm{d}t},\bs{v}\rang+\sin\theta\lang\fr{D\bs{v}}{\rm{d}t},\bs{e}_2\rang=\sin\theta\,\omega.
$$

代入得

$$
\lang\fr{D\bs{w}}{\rm{d}t},\bs{n}\times\bs{w}\rang=\theta'+\cos^2\theta\,\omega+\sin^2\theta\,\omega=\theta'+\omega.
$$

于是两式相减,

$$
\lang\fr{D\bs{w}}{\rm{d}t},\bs{n}\wedge\bs{w}\rang-\lang\fr{D\bs{v}}{\rm{d}t},\bs{n}\wedge\bs{v}\rang=\theta'+\omega-\omega=\theta'=\fr{\rm{d}\theta}{\rm{d}t}.
$$

$\bq$

## 1.14 (旋转面测地线的克莱罗关系)

设曲线 $C$ 是旋转曲面 $\bs{r}(u,v)=(f(u)\cos{}v,f(u)\sin{}v,g(u))$ 上的一条测地线, $\theta$ 是曲线 $C$ 与经线的夹角, 证明: 沿 $C$ 有 $f(u)\sin\theta=$ 常数.

### 解答 1.14

这是**例 5.2.1 (旋转面及其主曲率)** 中 $(t,\theta)=(u,v)$, $x^2=f$, $x^3=g$ 的情形, 故

$$
g_{11}=A:=(f')^2+(g')^2,\quad{}g_{12}=0,\quad{}g_{22}=f^2.
$$

$C$ 是测地线, 由**定义 6.2.1 (测地线)** $k_g\equiv0$, 故由**推论 6.3.2 (正交参数网下的测地线方程)** 沿 $C$

$$
\theta'=\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta-\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta.
$$

$A$ 与 $f$ 都只依赖 $u$, 故 $\pa_2g_{11}=0$, $\pa_1g_{22}=2ff'$, 代入上式

$$
\theta'=-\fr{2ff'}{2f^2\sqrt{A}}\sin\theta=-\fr{f'}{f\sqrt{A}}\sin\theta.
$$

又由 $\dot{\bs{c}}=\dot{u}\bs{r}_u+\dot{v}\bs{r}_v$, $\lv\dot{\bs{c}}\rv=1$ 与 $\{\bs{r}_u/\sqrt{g_{11}},\bs{r}_v/\sqrt{g_{22}}\}$ 单位正交得

$$
\cos\theta=\lang\dot{\bs{c}},\bs{r}_u/\sqrt{g_{11}}\rang=\dot{u}\sqrt{g_{11}}=\dot{u}\sqrt{A}.
$$

于是

$$
\fr{\rm{d}}{\rm{d}s}(f\sin\theta)=f'\dot{u}\sin\theta+f\cos\theta\,\theta'=f'\fr{\cos\theta}{\sqrt{A}}\sin\theta-f\cos\theta\fr{f'}{f\sqrt{A}}\sin\theta=0,
$$

即 $f(u)\sin\theta$ 沿 $C$ 为常数.

$\bq$

## 1.15 (旋转面的测地线)

求旋转曲面 $\bs{r}(u,v)=(u\cos{}v,u\sin{}v,f(u))$ 的测地线.

### 解答 1.15

直接求导得

$$
\bs{r}_u=(\cos{}v,\sin{}v,f'),\quad\bs{r}_v=(-u\sin{}v,u\cos{}v,0),
$$

故由**定义 2.3.1 (第一基本形式)**, 取参数区域 $u>0$,

$$
g_{11}=1+(f')^2=:A,\quad{}g_{12}=0,\quad{}g_{22}=u^2.
$$

$g_{12}=0$ 即参数网正交; 取 $\bs{e}_1=\bs{r}_u/\sqrt{g_{11}}$, $\bs{e}_2=\bs{r}_v/\sqrt{g_{22}}$, 记 $\theta$ 为曲线单位切向量 $\dot{\bs{c}}$ 与 $\bs{e}_1$ (即经线) 的夹角. 由 $\dot{\bs{c}}=\dot{u}\bs{r}_u+\dot{v}\bs{r}_v$, $\lv\dot{\bs{c}}\rv=1$ 与 $\{\bs{e}_1,\bs{e}_2\}$ 单位正交得

$$
\cos\theta=\lang\dot{\bs{c}},\bs{e}_1\rang=\dot{u}\sqrt{g_{11}}=\dot{u}\sqrt{A},\quad\sin\theta=\lang\dot{\bs{c}},\bs{e}_2\rang=\dot{v}\sqrt{g_{22}}=u\dot{v}.
$$

设 $C$ 是测地线, 由**定义 6.2.1 (测地线)** $k_g\equiv0$; $A$ 与 $g_{22}=u^2$ 都只依赖 $u$, 故 $\pa_2g_{11}=0$, $\pa_1g_{22}=2u$, 代入**推论 6.3.2 (正交参数网下的测地线方程)**

$$
\theta'=\fr{\pa_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta-\fr{\pa_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta=-\fr{2u}{2u^2\sqrt{A}}\sin\theta=-\fr{\sin\theta}{u\sqrt{A}}.
$$

于是

$$
\fr{\rm{d}}{\rm{d}s}(u\sin\theta)=\dot{u}\sin\theta+u\cos\theta\,\theta'=\fr{\cos\theta}{\sqrt{A}}\sin\theta-\fr{u\cos\theta\sin\theta}{u\sqrt{A}}=0,
$$

故沿 $C$

$$
u\sin\theta\equiv{}h
$$

为常数.

由 $\lv\dot{\bs{c}}\rv^2=A\dot{u}^2+u^2\dot{v}^2=1$ 与 $u\sin\theta=u^2\dot{v}=h$ 得

$$
A\dot{u}^2=1-\fr{h^2}{u^2},
$$

故必须有 $u\ge\lv{}h\rv$, 且 $\dot{u}=\pm\sqrt{(1-h^2/u^2)/A}$.

$h=0$ 时 $\dot{v}=0$, 即 $v\equiv{}v_0$, 曲线是经线, 其弧长参数满足 $A\dot{u}^2=1$, 即 $\dot{u}=\pm1/\sqrt{A}$.

不妨设 $h>0$ (否则把 $v$ 换成 $-v$ 即化归 $h>0$), 把 $\dot{v}=h/u^2$ 与 $\dot{u}$ 相除,

$$
\fr{\rm{d}v}{\rm{d}u}=\fr{\dot{v}}{\dot{u}}=\pm\fr{h/u^2}{\sqrt{(1-h^2/u^2)/A}}=\pm\fr{h\sqrt{A}}{u\sqrt{u^2-h^2}},
$$

积分得

$$
v=v_0\pm\int_{h}^{u}\fr{h\sqrt{1+(f'(\sigma))^2}}{\sigma\sqrt{\sigma^2-h^2}}\,\rm{d}\sigma,\quad{}u>h.
$$

$\bq$

## 2 (圆柱面的和乐群)

试确定圆柱面 $\{(x,y,z)\mid{}x^2+y^2=1\}$ 的和乐群.

### 解答 2

由**例 10.2.2 (圆柱面)**, 圆柱面可用 $\bs{r}(\theta,u)=(\cos\theta,\sin\theta,u)$ 参数化 ($\theta$ 按模 $2\pi$ 理解, $u$ 取遍实数), 且

$$
\bs{r}_\theta=(-\sin\theta,\cos\theta,0),\quad\bs{r}_u=(0,0,1),
$$

故由**定义 2.3.1 (第一基本形式)**

$$
g_{11}=\lang\bs{r}_\theta,\bs{r}_\theta\rang=1,\quad{}g_{12}=\lang\bs{r}_\theta,\bs{r}_u\rang=0,\quad{}g_{22}=\lang\bs{r}_u,\bs{r}_u\rang=1,
$$

即 $\rm{I}=\rm{d}\theta^2+\rm{d}u^2$, 全部系数为常数.

由**定义 8.3.1 (Christoffel 符号)**, $\Gamma^\ep{}_{\alpha\beta}$ 只由 $g_{\alpha\beta}$ 及其一阶偏导算出, 而上面的 $g_{\alpha\beta}$ 全为常数, 故

$$
\Gamma^\ep{}_{\alpha\beta}\equiv0,\quad\alpha,\beta,\ep\in\{1,2\}.
$$

于是 $D_{\bs{r}_\alpha}\bs{r}_\beta=\Gamma^\ep{}_{\alpha\beta}\bs{r}_\ep=0$: 坐标标架 $\{\bs{r}_\theta,\bs{r}_u\}$ 的协变导数处处为零.

设 $\bs{V}$ 是沿圆柱面上曲线 $\bs{c}$ 的平行切向量场 (即由**定义 8.5.1 (平行)** $D_{\bs{c}'}\bs{V}=0$), $\bs{V}=V^1\bs{r}_\theta+V^2\bs{r}_u$. 由**推导 8.5.5 (平行移动的方程组)**

$$
(V^\beta)'+V^\ep(u^\alpha)'\Gamma^\beta{}_{\alpha\ep}=0,\quad\beta=1,2,
$$

上面的 $\Gamma\equiv0$ 使之化为 $(V^1)'=(V^2)'=0$, 故 $V^1,V^2$ 都是常数.

故每个 $\Phi_{\bs{c}}$ 都是恒等映射,

$$
\rm{Hol}(P)=\{\rm{id}\},
$$

即圆柱面的和乐群是平凡群; 这对圆柱面上每个 $P$ 都成立.

$\bq$
