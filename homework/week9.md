# week9

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\mathrm{I}:=\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{r}\rang=g_{\alpha\beta}\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$; 它给出切向量长度的平方.

> **例 5.2.1 (旋转面及其主曲率)**
> 
> 取 $x^3Ox^2$ 平面内的正则曲线 $x^2=x^2(t)$, $x^3=x^3(t)$ $(x^2>0)$, 它绕 $Ox^3$ 轴旋转所得曲面为 $\boldsymbol{r}(t,\theta)=(x^2(t)\cos\theta,x^2(t)\sin\theta,x^3(t))$, 且 $g_{12}=0$, $g_{11}=A:=(x^2)'^2+(x^3)'^2$, $g_{22}=(x^2)^2$, 而 $k_1=\frac{b_{11}}{g_{11}}=\frac{(x^2)'(x^3)''-(x^2)''(x^3)'}{A^{3/2}}$, $k_2=\frac{b_{22}}{g_{22}}=\frac{(x^3)'}{x^2\sqrt{A}}$, $K=k_1k_2=\frac{((x^2)'(x^3)''-(x^2)''(x^3)')(x^3)'}{x^2A^2}$.

> **定义 6.1.2 (法曲率与测地曲率)**
> 
> $k_n:=b_{\alpha\beta}\dot{u}^\alpha\dot{u}^\beta$ 称为曲线 $\boldsymbol{c}$ 在曲面上的法曲率, $k_g$ 称为曲线 $\boldsymbol{c}$ 在曲面上的测地曲率, $\ddot{u}^\alpha+\Gamma^\alpha{}_{\varepsilon\tau}\dot{u}^\varepsilon\dot{u}^\tau$ 称为曲线的测地曲率向量.

> **定义 6.2.1 (测地线)**
> 
> 设 $C=\boldsymbol{c}(s)\subset{}S$ 以弧长参数化; 若其测地曲率 $k_g\equiv0$, 则称 $C$ 是曲面 $S$ 上的一条测地线.

> **推导 6.3.1 (正交参数网下的测地曲率)**
> 
> 设 $S$ 上有正交参数网 $\mathrm{I}=g_{11}(\mathrm{d}u^1)^2+g_{22}(\mathrm{d}u^2)^2$ $(g_{12}=0)$, 取 $\boldsymbol{e}_\alpha:=\frac{1}{\sqrt{g_{\alpha\alpha}}}\frac{\partial\boldsymbol{r}}{\partial{}u^\alpha}$, $\boldsymbol{n}=\boldsymbol{e}_1\times\boldsymbol{e}_2$, 曲线单位切向量 $\dot{\boldsymbol{c}}=\cos\theta\,\boldsymbol{e}_1+\sin\theta\,\boldsymbol{e}_2$, 取 $\boldsymbol{t}_g=-\sin\theta\,\boldsymbol{e}_1+\cos\theta\,\boldsymbol{e}_2$, 则 $k_g=\theta'(s)-\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta+\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta$; 其中 $\Gamma^1{}_{12}=\frac{\partial_2g_{11}}{2g_{11}}$, $\Gamma^1{}_{22}=-\frac{\partial_1g_{22}}{2g_{11}}$, $\Gamma^2{}_{11}=-\frac{\partial_2g_{11}}{2g_{22}}$, $\Gamma^2{}_{12}=\frac{\partial_1g_{22}}{2g_{22}}$.

> **推论 6.3.2 (正交参数网下的测地线方程)**
> 
> 在正交参数网下, 曲线是测地线当且仅当 $\theta'(s)=\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta-\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta$.

> **推导 6.1.1 (曲面上曲线的二阶分解)**
> 
> 设 $S:\,\boldsymbol{r}=\boldsymbol{r}(u)$ 是参数曲面, 曲线 $\boldsymbol{c}=\boldsymbol{r}(u(s))\subset{}S$ 以弧长 $s$ 参数化, $\boldsymbol{n}$ 为曲面沿 $\boldsymbol{c}$ 的单位法向. 则 $\ddot{\boldsymbol{c}}=(\ddot{u}^\alpha+\Gamma^\alpha{}_{\varepsilon\tau}\dot{u}^\varepsilon\dot{u}^\tau)\boldsymbol{r}_\alpha+b_{\varepsilon\tau}\dot{u}^\varepsilon\dot{u}^\tau\,\boldsymbol{n}$, 前一括号为测地曲率向量 $k_g\boldsymbol{t}_g$, 其中 $\boldsymbol{t}_g$ 是切平面内单位向量且 $\boldsymbol{t}_g\perp\dot{\boldsymbol{c}}$, 后一项为法曲率向量 $k_n\boldsymbol{n}$; 两部分正交, 故 $\kappa^2=k_g^2+k_n^2$.

> **推导 6.4.2**
> 
> 取 $\boldsymbol{t}=\dot{\boldsymbol{c}}$, $\boldsymbol{n}$ 为曲面沿 $\boldsymbol{c}$ 的单位法向, 则 $\boldsymbol{n}\times\boldsymbol{t}$ 是 $\boldsymbol{t}$ 在切平面内的正交单位向量, 且 $\boldsymbol{t}\times(\boldsymbol{n}\times\boldsymbol{t})=\boldsymbol{n}$.

> **推导 6.4.3 (测地曲率的展开)**
> 
> 测地曲率由切平面内与 $\boldsymbol{t}$ 正交的单位向量 $\boldsymbol{n}\times\boldsymbol{t}$ 定向: $k_g:=\lang\frac{D\boldsymbol{t}}{\mathrm{d}s},\boldsymbol{n}\times\boldsymbol{t}\rang$; 因 $\frac{D\boldsymbol{t}}{\mathrm{d}s}$ 是 $\dot{\boldsymbol{t}}$ 在切平面上的投影而 $\boldsymbol{n}\times\boldsymbol{t}$ 在切平面内, 故 $k_g=\lang\dot{\boldsymbol{t}},\boldsymbol{n}\times\boldsymbol{t}\rang$.

> **定义 8.2.1 (协变微分)**
> 
> 称由切向量场 $(\boldsymbol{W},\boldsymbol{V})$ 给出切向量场 $D_{\boldsymbol{W}}\boldsymbol{V}$ 的运算 $D$ 为曲面 $S$ 上的协变微分, 若对任意光滑函数 $\lambda,\mu$ 与任意切向量场 $\boldsymbol{W},\boldsymbol{W}_1,\boldsymbol{W}_2,\boldsymbol{V},\boldsymbol{V}_1,\boldsymbol{V}_2$ 满足 $D_{\lambda\boldsymbol{W}_1+\mu\boldsymbol{W}_2}\boldsymbol{V}=\lambda{}D_{\boldsymbol{W}_1}\boldsymbol{V}+\mu{}D_{\boldsymbol{W}_2}\boldsymbol{V}$, $D_{\boldsymbol{W}}(\lambda\boldsymbol{V}_1+\mu\boldsymbol{V}_2)=\boldsymbol{W}(\lambda)\boldsymbol{V}_1+\lambda{}D_{\boldsymbol{W}}\boldsymbol{V}_1+\boldsymbol{W}(\mu)\boldsymbol{V}_2+\mu{}D_{\boldsymbol{W}}\boldsymbol{V}_2$, $\boldsymbol{W}\lang\boldsymbol{V}_1,\boldsymbol{V}_2\rang=\lang{}D_{\boldsymbol{W}}\boldsymbol{V}_1,\boldsymbol{V}_2\rang+\lang\boldsymbol{V}_1,{D}_{\boldsymbol{W}}\boldsymbol{V}_2\rang$, $D_{\boldsymbol{r}_\alpha}\boldsymbol{r}_\beta=D_{\boldsymbol{r}_\beta}\boldsymbol{r}_\alpha$.

> **定义 8.3.1 (Christoffel 符号)**
> 
> 称 $\Gamma^\varepsilon{}_{\alpha\beta}:=\frac{1}{2}g^{\varepsilon\lambda}(\partial_\alpha{}g_{\beta\lambda}+\partial_\beta{}g_{\alpha\lambda}-\partial_\lambda{}g_{\alpha\beta})$ 为曲面 (或度量 $\mathrm{I}=g_{\alpha\beta}\mathrm{d}u^\alpha\mathrm{d}u^\beta$) 的 Christoffel 符号; 它由 $g_{\alpha\beta}$ 及其一阶偏导完全确定, 且 $\Gamma^\varepsilon{}_{\alpha\beta}=\Gamma^\varepsilon{}_{\beta\alpha}$.

> **命题 8.3.4 (协变微分是普通微分的切向投影)**
> 
> 对切向量场 $\boldsymbol{V}$ 与切向量场 $\boldsymbol{W}$, 有 $D_{\boldsymbol{W}}\boldsymbol{V}=\boldsymbol{W}(\boldsymbol{V})-\lang\boldsymbol{W}(\boldsymbol{V}),\boldsymbol{n}\rang\boldsymbol{n}$, 其中 $\boldsymbol{W}(\boldsymbol{V})$ 是把 $\boldsymbol{V}$ 的分量沿 $\boldsymbol{W}$ 作普通方向导数所得的 $E^3$ 向量.

> **定义 8.5.1 (平行)**
> 
> 设 $\boldsymbol{c}(t)$ 是 $S$ 上的正则曲线, $\boldsymbol{V}(t)$ 是沿 $\boldsymbol{c}$ 的切向量场; 若 $D_{\boldsymbol{c}'(t)}\boldsymbol{V}(t)=0$ 对一切 $t$ 成立, 则称 $\boldsymbol{V}$ 沿 $\boldsymbol{c}$ 平行.

> **定义 8.5.4 (平行移动)**
> 
> 设 $\boldsymbol{c}(t)$, $t\in[0,1]$ 是 $S$ 上的曲线, $\boldsymbol{V}_0\in{}T_{\boldsymbol{c}(0)}S$; 若 $\boldsymbol{V}(t)$ 是沿 $\boldsymbol{c}$ 的平行切向量场且 $\boldsymbol{V}(0)=\boldsymbol{V}_0$, 则称 $\boldsymbol{V}(1)$ 是 $\boldsymbol{V}_0$ 沿 $\boldsymbol{c}$ 平行移动到 $\boldsymbol{c}(1)$ 的结果; 它与 $\boldsymbol{c}$ 的参数化无关.

> **推导 8.5.5 (平行移动的方程组)**
> 
> 设 $\boldsymbol{V}(t)=V^\beta(t)\boldsymbol{r}_\beta(u(t))$, 曲线 $\boldsymbol{c}(t)=\boldsymbol{r}(u(t))$; 则 $D_{\boldsymbol{c}'}\boldsymbol{V}=[(V^\beta)'+(u^\alpha)'V^\varepsilon\Gamma^\beta{}_{\alpha\varepsilon}]\boldsymbol{r}_\beta$, 故 $D_{\boldsymbol{c}'}\boldsymbol{V}=0$ 等价于 $(V^\beta)'+V^\varepsilon(u^\alpha)'\Gamma^\beta{}_{\alpha\varepsilon}=0$, $\beta=1,2$.

> **命题 8.5.6 (平行移动的存在唯一性与线性性)**
> 
> 设 $\boldsymbol{c}(t)$, $t\in[0,1]$ 是 $S$ 上的正则曲线, $\boldsymbol{V}_0\in{}T_{\boldsymbol{c}(0)}S$; 则存在唯一的沿 $\boldsymbol{c}$ 的平行切向量场 $\boldsymbol{V}(t)$ 使 $\boldsymbol{V}(0)=\boldsymbol{V}_0$, 并且 $\boldsymbol{V}_0\mapsto\boldsymbol{V}(1)$ 是线性同构 $T_{\boldsymbol{c}(0)}S\to{}T_{\boldsymbol{c}(1)}S$.

> **推论 8.6.3 (长度与夹角不变)**
> 
> 设 $\boldsymbol{V}$ 沿 $\boldsymbol{c}$ 平行, 则 $\left|\boldsymbol{V}\right|=\sqrt{\lang\boldsymbol{V},\boldsymbol{V}\rang}$ 为常数; 设 $\boldsymbol{V}_1,\boldsymbol{V}_2$ 都沿 $\boldsymbol{c}$ 平行且处处非零, 则它们之间的夹角为常数; 特别地, 平行移动不改变向量的长度与向量间的夹角.

> **例 10.2.2 (圆柱面)**
> 
> 圆柱面 $x^2+y^2=1$ 可用柱面坐标参数化为 $\boldsymbol{r}(\theta,u)=(\cos\theta,\sin\theta,u)$, $\theta$ 按模 $2\pi$ 理解, $u$ 取遍实数; 它分成 $\Sigma_1=\{x<1\}$ 与 $\Sigma_2=\{x>-1\}$ 两块, 分别取 $\theta\in(0,2\pi)$ 与 $\varphi\in(-\pi,\pi)$, 两块重叠处的拼接为 $\varphi=\theta-2\pi$ $(\theta\in(\pi,2\pi))$.

## 1.10 (球面上曲线的测地曲率)

在球面 $\boldsymbol{r}=(a\cos{}u\cos{}v,a\cos{}u\sin{}v,a\sin{}u)$ 上,

(1) 证明: 曲线的测地曲率可以表示为

$$
k_g=\frac{\mathrm{d}\theta}{\mathrm{d}s}-\sin{}u\frac{\mathrm{d}v}{\mathrm{d}s},
$$

其中 $s$ 是曲线 $(u(s),v(s))$ 的弧长参数, $\theta$ 是曲线与经线 ($u$ 线) 的夹角;

(2) 求球面纬圆的测地曲率.

### 解答 1.10

(1) 直接求导得

$$
\begin{aligned}
\boldsymbol{r}_u&=(-a\sin{}u\cos{}v,-a\sin{}u\sin{}v,a\cos{}u),\\
\boldsymbol{r}_v&=(-a\cos{}u\sin{}v,a\cos{}u\cos{}v,0),\\
g_{11}&=\lang\boldsymbol{r}_u,\boldsymbol{r}_u\rang=a^2(\sin^2u\cos^2v+\sin^2u\sin^2v+\cos^2u)=a^2,\\
g_{12}&=\lang\boldsymbol{r}_u,\boldsymbol{r}_v\rang=a^2\sin{}u\cos{}u\sin{}v\cos{}v-a^2\sin{}u\cos{}u\sin{}v\cos{}v=0,\\
g_{22}&=\lang\boldsymbol{r}_v,\boldsymbol{r}_v\rang=a^2\cos^2u(\sin^2v+\cos^2v)=a^2\cos^2u,\\
\end{aligned}
$$

故由**定义 2.3.1 (第一基本形式)**

$$
\mathrm{I}=a^2\mathrm{d}u^2+a^2\cos^2u\,\mathrm{d}v^2,
$$

取 $\left|u\right|<\pi/2$ 使 $\cos{}u>0$, 参数正则.

$g_{12}=0$ 即参数网正交, 故由**推导 6.3.1 (正交参数网下的测地曲率)**

$$
k_g=\theta'(s)-\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta+\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta,
$$

其中 $\partial_1=\partial/\partial{}u$, $\partial_2=\partial/\partial{}v$, $\theta$ 是 $\dot{\boldsymbol{c}}$ 与 $\boldsymbol{e}_1=\boldsymbol{r}_u/\sqrt{g_{11}}$ 的夹角. 该条取定向 $\boldsymbol{n}=\boldsymbol{e}_1\times\boldsymbol{e}_2$, 而本题参数下

$$
\boldsymbol{r}_u\wedge\boldsymbol{r}_v=-a^2\cos{}u(\cos{}u\cos{}v,\cos{}u\sin{}v,\sin{}u),\quad\boldsymbol{e}_1\times\boldsymbol{e}_2=-(\cos{}u\cos{}v,\cos{}u\sin{}v,\sin{}u),
$$

即 $\boldsymbol{n}$ 是内法向; 以下 $k_g$ 的符号都按这个定向确定.

由上面的 $\mathrm{I}$ 得 $\partial_2g_{11}=0$, $\partial_1g_{22}=-2a^2\sin{}u\cos{}u$, $\sqrt{g_{11}}=a$, $\sqrt{g_{22}}=a\cos{}u$, 故

$$
\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}=0,\quad\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}=\frac{-2a^2\sin{}u\cos{}u}{2a^2\cos^2u\cdot{}a}=-\frac{\sin{}u}{a\cos{}u}.
$$

又由 $\dot{\boldsymbol{c}}=\dot{u}\boldsymbol{r}_u+\dot{v}\boldsymbol{r}_v$, $\left|\dot{\boldsymbol{c}}\right|=1$ 与 $\{\boldsymbol{e}_1,\boldsymbol{e}_2\}$ 单位正交得

$$
\cos\theta=\lang\dot{\boldsymbol{c}},\boldsymbol{e}_1\rang=\dot{u}\sqrt{g_{11}}=a\dot{u},\quad\sin\theta=\lang\dot{\boldsymbol{c}},\boldsymbol{e}_2\rang=\dot{v}\sqrt{g_{22}}=a\cos{}u\,\dot{v}.
$$

把这两个式子代入测地曲率的公式,

$$
k_g=\dot\theta-\frac{\sin{}u}{a\cos{}u}\cdot{}a\cos{}u\,\dot{v}=\dot\theta-\sin{}u\,\dot{v}=\frac{\mathrm{d}\theta}{\mathrm{d}s}-\sin{}u\frac{\mathrm{d}v}{\mathrm{d}s}.
$$

$\blacksquare$

(2) 纬圆 $u\equiv{}u_0$ $(\left|u_0\right|<\pi/2)$ 的切向量沿 $v$ 线, 故 $\theta\equiv\pi/2$, $\dot\theta=0$; 又 $s$ 是纬圆的弧长参数, 由 $\left|\dot{\boldsymbol{c}}\right|=\left|\dot{v}\right|\sqrt{g_{22}}=1$ 得 $\dot{v}=1/(a\cos{}u_0)$. 代入上面 $k_g$ 的表达式

$$
k_g=-\sin{}u_0\cdot\frac{1}{a\cos{}u_0}=-\frac{\tan{}u_0}{a}.
$$

$\blacksquare$

## 1.11 (旋转面上纬线的测地曲率)

求旋转曲面上纬线的测地曲率.

### 解答 1.11

设旋转面为 $\boldsymbol{r}(u,v)=(f(u)\cos{}v,f(u)\sin{}v,g(u))$ $(f>0)$; 这是**例 5.2.1 (旋转面及其主曲率)** 中 $(t,\theta)=(u,v)$, $x^2=f$, $x^3=g$ 的情形, 故

$$
g_{11}=A:=(f')^2+(g')^2,\quad{}g_{12}=0,\quad{}g_{22}=f^2.
$$

纬线是 $v$ 线, 其切向量沿 $\boldsymbol{e}_2=\boldsymbol{r}_v/\sqrt{g_{22}}$, 故 $\theta\equiv\pi/2$, $\theta'=0$, $\cos\theta=0$, $\sin\theta=1$; 又 $A$ 与 $f$ 都只依赖 $u$, 故 $\partial_2g_{11}=0$, $\partial_1g_{22}=2ff'$. 代入**推导 6.3.1 (正交参数网下的测地曲率)**, 纬线的测地曲率为

$$
k_g=\theta'-\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta+\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta=0-0+\frac{2ff'}{2f^2\sqrt{A}}\cdot1=\frac{f'(u)}{f(u)\sqrt{(f')^2+(g')^2}}.
$$

$\blacksquare$

## 1.12 (沿曲线的正交标架与测地挠率)

沿曲面 $S$ 上弧长参数曲线 $C:\boldsymbol{r}=\boldsymbol{r}(s)$ 有正交标架 $\{\boldsymbol{e}_1=\frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}s},\boldsymbol{e}_2,\boldsymbol{e}_3=\boldsymbol{n}\}$, 设

$$
\frac{\mathrm{d}}{\mathrm{d}s}\begin{bmatrix}\boldsymbol{e}_1\\\boldsymbol{e}_2\\\boldsymbol{e}_3\end{bmatrix}=\begin{bmatrix}0&\lambda_1&\lambda_2\\-\lambda_1&0&\lambda_3\\-\lambda_2&-\lambda_3&0\end{bmatrix}\begin{bmatrix}\boldsymbol{e}_1\\\boldsymbol{e}_2\\\boldsymbol{e}_3\end{bmatrix},
$$

(1) 证明: $\lambda_1=k_g$, $\lambda_2=k_n$;

(2) $\tau_g=\lambda_3$ 称为曲线 $C$ 的测地挠率, 证明:

$$
\tau_g=(\boldsymbol{e}_3,\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1)=(\boldsymbol{n},\dot{\boldsymbol{n}},\dot{\boldsymbol{r}}).
$$

### 解答 1.12

以下按右手标架 $\boldsymbol{e}_1\times\boldsymbol{e}_2=\boldsymbol{e}_3$ 取定 ($\boldsymbol{e}_2$ 若反向, 下面 $\lambda_1$ 的符号随之改变). 于是

$$
\boldsymbol{e}_2=\boldsymbol{e}_3\times\boldsymbol{e}_1=\boldsymbol{n}\times\boldsymbol{e}_1.
$$

(1) $\boldsymbol{e}_1=\dot{\boldsymbol{r}}=\boldsymbol{t}$, $\boldsymbol{e}_3=\boldsymbol{n}$, 故 $\dot{\boldsymbol{e}}_1=\dot{\boldsymbol{t}}$; 由**推导 6.1.1 (曲面上曲线的二阶分解)**, $\dot{\boldsymbol{t}}=k_g\boldsymbol{t}_g+k_n\boldsymbol{n}$ 且 $\{\boldsymbol{t}_g,\boldsymbol{n}\}$ 是 $\boldsymbol{t}^{\perp}$ 的正交基, 又由**推导 6.4.2** 与**推导 6.4.3 (测地曲率的展开)**, $\boldsymbol{t}_g=\boldsymbol{n}\times\boldsymbol{t}$ 且 $k_g=\lang\dot{\boldsymbol{t}},\boldsymbol{n}\times\boldsymbol{t}\rang$; 于是

$$
\dot{\boldsymbol{e}}_1=\dot{\boldsymbol{t}}=k_g(\boldsymbol{n}\times\boldsymbol{t})+k_n\boldsymbol{n}=k_g\boldsymbol{e}_2+k_n\boldsymbol{e}_3,
$$

其中 $k_n$ 按**定义 6.1.2 (法曲率与测地曲率)** 就是法曲率. 与题给矩阵的第一行 $\dot{\boldsymbol{e}}_1=\lambda_1\boldsymbol{e}_2+\lambda_2\boldsymbol{e}_3$ 比较, 由 $\boldsymbol{e}_2,\boldsymbol{e}_3$ 线性无关得

$$
\lambda_1=k_g,\quad\lambda_2=k_n.
$$

$\blacksquare$

(2) 题给矩阵的第二行给出 $\dot{\boldsymbol{e}}_2=-\lambda_1\boldsymbol{e}_1+\lambda_3\boldsymbol{e}_3$, 故

$$
\lambda_3=\lang\dot{\boldsymbol{e}}_2,\boldsymbol{e}_3\rang=-\lang\boldsymbol{e}_2,\dot{\boldsymbol{e}}_3\rang;
$$

第三行给出 $\dot{\boldsymbol{e}}_3=-\lambda_2\boldsymbol{e}_1-\lambda_3\boldsymbol{e}_2$.

于是三重积为

$$
(\boldsymbol{e}_3,\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1)=\lang\boldsymbol{e}_3\times\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1\rang=-\lambda_2\lang\boldsymbol{e}_3\times\boldsymbol{e}_1,\boldsymbol{e}_1\rang-\lambda_3\lang\boldsymbol{e}_3\times\boldsymbol{e}_2,\boldsymbol{e}_1\rang.
$$

由标架右手正交, $\boldsymbol{e}_3\times\boldsymbol{e}_1=\boldsymbol{e}_2$, $\boldsymbol{e}_3\times\boldsymbol{e}_2=-\boldsymbol{e}_1$, 故右端为

$$
-\lambda_2\lang\boldsymbol{e}_2,\boldsymbol{e}_1\rang-\lambda_3\lang-\boldsymbol{e}_1,\boldsymbol{e}_1\rang=\lambda_3,
$$

即 $(\boldsymbol{e}_3,\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1)=\lambda_3=\tau_g$.

又由 $\boldsymbol{e}_1=\dot{\boldsymbol{r}}$, $\boldsymbol{e}_3=\boldsymbol{n}$, $\dot{\boldsymbol{e}}_3=\dot{\boldsymbol{n}}$ 得 $(\boldsymbol{n},\dot{\boldsymbol{n}},\dot{\boldsymbol{r}})=(\boldsymbol{e}_3,\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1)=\tau_g$.

$\blacksquare$

## 1.13 (两个单位切向量场的夹角导数)

设 $S$ 是 $E^3$ 中的曲面, $\boldsymbol{n}$ 是 $S$ 的单位法向量场, $\boldsymbol{r}(t)$ 是曲面 $S$ 上的正则曲线. 若 $\boldsymbol{v}=\boldsymbol{v}(t)$, $\boldsymbol{w}=\boldsymbol{w}(t)$ 是沿曲线 $\boldsymbol{r}(t)$ 的曲面的单位切向量场, $\theta$ 是 $\boldsymbol{v}$ 和 $\boldsymbol{w}$ 的夹角, 证明:

$$
\lang\frac{D\boldsymbol{w}}{\mathrm{d}t},\boldsymbol{n}\wedge\boldsymbol{w}\rang-\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\wedge\boldsymbol{v}\rang=\frac{\mathrm{d}\theta}{\mathrm{d}t}.
$$

### 解答 1.13

令 $\boldsymbol{e}_2:=\boldsymbol{n}\times\boldsymbol{v}$, 则 $\{\boldsymbol{v},\boldsymbol{e}_2,\boldsymbol{n}\}$ 是右手正交标架. 取沿曲线光滑的 $\theta$ 使

$$
\boldsymbol{w}=\cos\theta\,\boldsymbol{v}+\sin\theta\,\boldsymbol{e}_2,
$$

即 $\cos\theta=\lang\boldsymbol{v},\boldsymbol{w}\rang$, $\sin\theta=\lang\boldsymbol{w},\boldsymbol{e}_2\rang$; 这只用到 $\left|\boldsymbol{w}\right|=1$, $\lang\boldsymbol{w},\boldsymbol{n}\rang=0$ 与上面的正交基.

由 $\boldsymbol{n}\times\boldsymbol{v}=\boldsymbol{e}_2$ 与 $\boldsymbol{n}\times\boldsymbol{e}_2=\boldsymbol{n}\times(\boldsymbol{n}\times\boldsymbol{v})=-\boldsymbol{v}$ 得

$$
\boldsymbol{n}\times\boldsymbol{w}=\cos\theta\,\boldsymbol{e}_2-\sin\theta\,\boldsymbol{v};
$$

又对切向量 $\boldsymbol{a},\boldsymbol{b}$ 有

$$
\lang\boldsymbol{n}\times\boldsymbol{a},\boldsymbol{n}\times\boldsymbol{b}\rang=\lang\boldsymbol{n},\boldsymbol{n}\rang\lang\boldsymbol{a},\boldsymbol{b}\rang-\lang\boldsymbol{n},\boldsymbol{b}\rang\lang\boldsymbol{a},\boldsymbol{n}\rang=\lang\boldsymbol{a},\boldsymbol{b}\rang.
$$

由**定义 8.2.1 (协变微分)** 的 Leibniz 法则, 对上面 $\boldsymbol{w}$ 的展开式求导,

$$
\frac{D\boldsymbol{w}}{\mathrm{d}t}=\theta'(-\sin\theta\,\boldsymbol{v}+\cos\theta\,\boldsymbol{e}_2)+\cos\theta\frac{D\boldsymbol{v}}{\mathrm{d}t}+\sin\theta\frac{D\boldsymbol{e}_2}{\mathrm{d}t}.
$$

又由 $\left|\boldsymbol{v}\right|=1$ 与**定义 8.2.1 (协变微分)** 的度量相容性,

$$
0=\frac{\mathrm{d}}{\mathrm{d}t}\lang\boldsymbol{v},\boldsymbol{v}\rang=2\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{v}\rang;
$$

记

$$
\omega:=\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{e}_2\rang=\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{v}\rang.
$$

又 $\boldsymbol{e}_2=\boldsymbol{n}\times\boldsymbol{v}$, 而

$$
\frac{\mathrm{d}}{\mathrm{d}t}(\boldsymbol{n}\times\boldsymbol{v})=\dot{\boldsymbol{n}}\times\boldsymbol{v}+\boldsymbol{n}\times\frac{\mathrm{d}\boldsymbol{v}}{\mathrm{d}t},
$$

右端第一项是两个切向量的叉积, 沿 $\boldsymbol{n}$; 第二项中 $\frac{\mathrm{d}\boldsymbol{v}}{\mathrm{d}t}$ 的法向分量为 $\lang\frac{\mathrm{d}\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\rang\boldsymbol{n}$, 它与 $\boldsymbol{n}$ 的叉积为零. 故由**命题 8.3.4 (协变微分是普通微分的切向投影)**

$$
\frac{D\boldsymbol{e}_2}{\mathrm{d}t}=\boldsymbol{n}\times\frac{D\boldsymbol{v}}{\mathrm{d}t}.
$$

把上面的结果代入待证式子的左端,

$$
\lang\frac{D\boldsymbol{w}}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang=\theta'+\cos\theta\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang+\sin\theta\lang\frac{D\boldsymbol{e}_2}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang,
$$

其中由上面的 $\boldsymbol{n}\times\boldsymbol{w}$ 与 $\frac{D\boldsymbol{e}_2}{\mathrm{d}t}$ 的表达式

$$
\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang=\cos\theta\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{e}_2\rang-\sin\theta\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{v}\rang=\cos\theta\,\omega,
$$

$$
\lang\frac{D\boldsymbol{e}_2}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang=\lang\boldsymbol{n}\times\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang=\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{w}\rang=\cos\theta\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{v}\rang+\sin\theta\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{e}_2\rang=\sin\theta\,\omega.
$$

代入得

$$
\lang\frac{D\boldsymbol{w}}{\mathrm{d}t},\boldsymbol{n}\times\boldsymbol{w}\rang=\theta'+\cos^2\theta\,\omega+\sin^2\theta\,\omega=\theta'+\omega.
$$

于是两式相减,

$$
\lang\frac{D\boldsymbol{w}}{\mathrm{d}t},\boldsymbol{n}\wedge\boldsymbol{w}\rang-\lang\frac{D\boldsymbol{v}}{\mathrm{d}t},\boldsymbol{n}\wedge\boldsymbol{v}\rang=\theta'+\omega-\omega=\theta'=\frac{\mathrm{d}\theta}{\mathrm{d}t}.
$$

$\blacksquare$

## 1.14 (旋转面测地线的克莱罗关系)

设曲线 $C$ 是旋转曲面 $\boldsymbol{r}(u,v)=(f(u)\cos{}v,f(u)\sin{}v,g(u))$ 上的一条测地线, $\theta$ 是曲线 $C$ 与经线的夹角, 证明: 沿 $C$ 有 $f(u)\sin\theta=$ 常数.

### 解答 1.14

这是**例 5.2.1 (旋转面及其主曲率)** 中 $(t,\theta)=(u,v)$, $x^2=f$, $x^3=g$ 的情形, 故

$$
g_{11}=A:=(f')^2+(g')^2,\quad{}g_{12}=0,\quad{}g_{22}=f^2.
$$

$C$ 是测地线, 由**定义 6.2.1 (测地线)** $k_g\equiv0$, 故由**推论 6.3.2 (正交参数网下的测地线方程)** 沿 $C$

$$
\theta'=\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta-\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta.
$$

$A$ 与 $f$ 都只依赖 $u$, 故 $\partial_2g_{11}=0$, $\partial_1g_{22}=2ff'$, 代入上式

$$
\theta'=-\frac{2ff'}{2f^2\sqrt{A}}\sin\theta=-\frac{f'}{f\sqrt{A}}\sin\theta.
$$

又由 $\dot{\boldsymbol{c}}=\dot{u}\boldsymbol{r}_u+\dot{v}\boldsymbol{r}_v$, $\left|\dot{\boldsymbol{c}}\right|=1$ 与 $\{\boldsymbol{r}_u/\sqrt{g_{11}},\boldsymbol{r}_v/\sqrt{g_{22}}\}$ 单位正交得

$$
\cos\theta=\lang\dot{\boldsymbol{c}},\boldsymbol{r}_u/\sqrt{g_{11}}\rang=\dot{u}\sqrt{g_{11}}=\dot{u}\sqrt{A}.
$$

于是

$$
\frac{\mathrm{d}}{\mathrm{d}s}(f\sin\theta)=f'\dot{u}\sin\theta+f\cos\theta\,\theta'=f'\frac{\cos\theta}{\sqrt{A}}\sin\theta-f\cos\theta\frac{f'}{f\sqrt{A}}\sin\theta=0,
$$

即 $f(u)\sin\theta$ 沿 $C$ 为常数.

$\blacksquare$

## 1.15 (旋转面的测地线)

求旋转曲面 $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,f(u))$ 的测地线.

### 解答 1.15

直接求导得

$$
\boldsymbol{r}_u=(\cos{}v,\sin{}v,f'),\quad\boldsymbol{r}_v=(-u\sin{}v,u\cos{}v,0),
$$

故由**定义 2.3.1 (第一基本形式)**, 取参数区域 $u>0$,

$$
g_{11}=1+(f')^2=:A,\quad{}g_{12}=0,\quad{}g_{22}=u^2.
$$

$g_{12}=0$ 即参数网正交; 取 $\boldsymbol{e}_1=\boldsymbol{r}_u/\sqrt{g_{11}}$, $\boldsymbol{e}_2=\boldsymbol{r}_v/\sqrt{g_{22}}$, 记 $\theta$ 为曲线单位切向量 $\dot{\boldsymbol{c}}$ 与 $\boldsymbol{e}_1$ (即经线) 的夹角. 由 $\dot{\boldsymbol{c}}=\dot{u}\boldsymbol{r}_u+\dot{v}\boldsymbol{r}_v$, $\left|\dot{\boldsymbol{c}}\right|=1$ 与 $\{\boldsymbol{e}_1,\boldsymbol{e}_2\}$ 单位正交得

$$
\cos\theta=\lang\dot{\boldsymbol{c}},\boldsymbol{e}_1\rang=\dot{u}\sqrt{g_{11}}=\dot{u}\sqrt{A},\quad\sin\theta=\lang\dot{\boldsymbol{c}},\boldsymbol{e}_2\rang=\dot{v}\sqrt{g_{22}}=u\dot{v}.
$$

设 $C$ 是测地线, 由**定义 6.2.1 (测地线)** $k_g\equiv0$; $A$ 与 $g_{22}=u^2$ 都只依赖 $u$, 故 $\partial_2g_{11}=0$, $\partial_1g_{22}=2u$, 代入**推论 6.3.2 (正交参数网下的测地线方程)**

$$
\theta'=\frac{\partial_2g_{11}}{2g_{11}\sqrt{g_{22}}}\cos\theta-\frac{\partial_1g_{22}}{2g_{22}\sqrt{g_{11}}}\sin\theta=-\frac{2u}{2u^2\sqrt{A}}\sin\theta=-\frac{\sin\theta}{u\sqrt{A}}.
$$

于是

$$
\frac{\mathrm{d}}{\mathrm{d}s}(u\sin\theta)=\dot{u}\sin\theta+u\cos\theta\,\theta'=\frac{\cos\theta}{\sqrt{A}}\sin\theta-\frac{u\cos\theta\sin\theta}{u\sqrt{A}}=0,
$$

故沿 $C$

$$
u\sin\theta\equiv{}h
$$

为常数.

由 $\left|\dot{\boldsymbol{c}}\right|^2=A\dot{u}^2+u^2\dot{v}^2=1$ 与 $u\sin\theta=u^2\dot{v}=h$ 得

$$
A\dot{u}^2=1-\frac{h^2}{u^2},
$$

故必须有 $u\ge\left|h\right|$, 且 $\dot{u}=\pm\sqrt{(1-h^2/u^2)/A}$.

$h=0$ 时 $\dot{v}=0$, 即 $v\equiv{}v_0$, 曲线是经线, 其弧长参数满足 $A\dot{u}^2=1$, 即 $\dot{u}=\pm1/\sqrt{A}$.

不妨设 $h>0$ (否则把 $v$ 换成 $-v$ 即化归 $h>0$), 把 $\dot{v}=h/u^2$ 与 $\dot{u}$ 相除,

$$
\frac{\mathrm{d}v}{\mathrm{d}u}=\frac{\dot{v}}{\dot{u}}=\pm\frac{h/u^2}{\sqrt{(1-h^2/u^2)/A}}=\pm\frac{h\sqrt{A}}{u\sqrt{u^2-h^2}},
$$

积分得

$$
v=v_0\pm\int_{h}^{u}\frac{h\sqrt{1+(f'(\sigma))^2}}{\sigma\sqrt{\sigma^2-h^2}}\,\mathrm{d}\sigma,\quad{}u>h.
$$

$\blacksquare$

## 2 (圆柱面的和乐群)

试确定圆柱面 $\{(x,y,z)\mid{}x^2+y^2=1\}$ 的和乐群.

### 解答 2

由**例 10.2.2 (圆柱面)**, 圆柱面可用 $\boldsymbol{r}(\theta,u)=(\cos\theta,\sin\theta,u)$ 参数化 ($\theta$ 按模 $2\pi$ 理解, $u$ 取遍实数), 且

$$
\boldsymbol{r}_\theta=(-\sin\theta,\cos\theta,0),\quad\boldsymbol{r}_u=(0,0,1),
$$

故由**定义 2.3.1 (第一基本形式)**

$$
g_{11}=\lang\boldsymbol{r}_\theta,\boldsymbol{r}_\theta\rang=1,\quad{}g_{12}=\lang\boldsymbol{r}_\theta,\boldsymbol{r}_u\rang=0,\quad{}g_{22}=\lang\boldsymbol{r}_u,\boldsymbol{r}_u\rang=1,
$$

即 $\mathrm{I}=\mathrm{d}\theta^2+\mathrm{d}u^2$, 全部系数为常数.

由**定义 8.3.1 (Christoffel 符号)**, $\Gamma^\varepsilon{}_{\alpha\beta}$ 只由 $g_{\alpha\beta}$ 及其一阶偏导算出, 而上面的 $g_{\alpha\beta}$ 全为常数, 故

$$
\Gamma^\varepsilon{}_{\alpha\beta}\equiv0,\quad\alpha,\beta,\varepsilon\in\{1,2\}.
$$

于是 $D_{\boldsymbol{r}_\alpha}\boldsymbol{r}_\beta=\Gamma^\varepsilon{}_{\alpha\beta}\boldsymbol{r}_\varepsilon=0$: 坐标标架 $\{\boldsymbol{r}_\theta,\boldsymbol{r}_u\}$ 的协变导数处处为零.

设 $\boldsymbol{V}$ 是沿圆柱面上曲线 $\boldsymbol{c}$ 的平行切向量场 (即由**定义 8.5.1 (平行)** $D_{\boldsymbol{c}'}\boldsymbol{V}=0$), $\boldsymbol{V}=V^1\boldsymbol{r}_\theta+V^2\boldsymbol{r}_u$. 由**推导 8.5.5 (平行移动的方程组)**

$$
(V^\beta)'+V^\varepsilon(u^\alpha)'\Gamma^\beta{}_{\alpha\varepsilon}=0,\quad\beta=1,2,
$$

上面的 $\Gamma\equiv0$ 使之化为 $(V^1)'=(V^2)'=0$, 故 $V^1,V^2$ 都是常数.

故每个 $\Phi_{\boldsymbol{c}}$ 都是恒等映射,

$$
\mathrm{Hol}(P)=\{\mathrm{id}\},
$$

即圆柱面的和乐群是平凡群; 这对圆柱面上每个 $P$ 都成立.

$\blacksquare$
