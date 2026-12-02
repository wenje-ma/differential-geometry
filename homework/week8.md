# week8

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\mathrm{I}:=\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{r}\rang=g_{\alpha\beta}\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$; 它给出切向量长度的平方.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\mathrm{II}:=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}=b_{\alpha\beta}\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_1,k_2$. 称 $H:=\frac{k_1+k_2}{2}$ 为该点的平均曲率, 称 $K:=k_1k_2$ 为该点的总曲率 (Gauss 曲率).

> **推导 4.2.1 (Gauss 方程的低指标形式)**
> 
> 记 $R_{\alpha\beta\gamma\delta}:=g_{\alpha\varepsilon}(\partial_\delta\Gamma^\varepsilon{}_{\beta\gamma}-\partial_\gamma\Gamma^\varepsilon{}_{\beta\delta}+\Gamma^\tau{}_{\beta\gamma}\Gamma^\varepsilon{}_{\tau\delta}-\Gamma^\tau{}_{\beta\delta}\Gamma^\varepsilon{}_{\tau\gamma})$, 则 $R_{\alpha\beta\gamma\delta}=b_{\beta\gamma}b_{\delta\alpha}-b_{\beta\delta}b_{\gamma\alpha}$, 特别地 $R_{1212}=b_{12}b_{21}-b_{22}b_{11}=-\det(b_{\alpha\beta})$. 又 $\Gamma$ 只由 $g_{\alpha\beta}$ 及其一阶偏导确定, 故 $R_{\alpha\beta\gamma\delta}$ 完全由第一基本形式决定.

> **定理 4.2.2 (Gauss 绝妙定理)**
> 
> 曲面的总曲率 (Gauss 曲率) $K=k_1k_2=\frac{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=-\frac{R_{1212}}{\det(g_{\alpha\beta})}$ 只依赖第一基本形式 $\mathrm{I}$ 的系数 $(g_{\alpha\beta})$, 与第二基本形式无关; 换言之, 总曲率是曲面的内蕴量.

> **例 5.2.1 (旋转面及其主曲率)**
> 
> 取 $x^3Ox^2$ 平面内的正则曲线 $x^2=x^2(t)$, $x^3=x^3(t)$ $(x^2>0)$, 它绕 $Ox^3$ 轴旋转所得曲面为 $\boldsymbol{r}(t,\theta)=(x^2(t)\cos\theta,x^2(t)\sin\theta,x^3(t))$, 且 $g_{12}=0$, $g_{11}=A:=(x^2)'^2+(x^3)'^2$, $g_{22}=(x^2)^2$, 而 $k_1=\frac{b_{11}}{g_{11}}=\frac{(x^2)'(x^3)''-(x^2)''(x^3)'}{A^{3/2}}$, $k_2=\frac{b_{22}}{g_{22}}=\frac{(x^3)'}{x^2\sqrt{A}}$, $K=k_1k_2=\frac{((x^2)'(x^3)''-(x^2)''(x^3)')(x^3)'}{x^2A^2}$.

> **推导 7.1.2 (切映射及其系数矩阵)**
> 
> 设 $\sigma:S\to\widetilde{S}$ 是两张曲面间的对应, $P=\boldsymbol{r}(u,v)\in{}S$, $\sigma(P)=\widetilde{\boldsymbol{r}}(\widetilde{u},\widetilde{v})$. 对 $\boldsymbol{v}=a\boldsymbol{r}_u+b\boldsymbol{r}_v\in{}T_PS$, 取 $D$ 中的曲线 $(u(t),v(t))$ 使 $(u,v)(0)=(u,v)$, $(\dot{u},\dot{v})(0)=(a,b)$, 规定 $\sigma_*(\boldsymbol{v}):=\left.\frac{\mathrm{d}}{\mathrm{d}t}\sigma(\boldsymbol{r}(u(t),v(t)))\right|_{t=0}$, 则 $\sigma_*$ 是线性映射, 且它在基 $\{\boldsymbol{r}_u,\boldsymbol{r}_v\}$ 与 $\{\widetilde{\boldsymbol{r}}_{\widetilde{u}},\widetilde{\boldsymbol{r}}_{\widetilde{v}}\}$ 下的矩阵为 $J_\sigma=\begin{bmatrix}\widetilde{u}_u&\widetilde{v}_u\\\widetilde{u}_v&\widetilde{v}_v\end{bmatrix}$.

> **定义 7.1.4 (拉回)**
> 
> 设 $\sigma:S\to\widetilde{S}$ 是一一对应, 其参数表示为 $\widetilde{u}=\widetilde{u}(u,v)$, $\widetilde{v}=\widetilde{v}(u,v)$. 称 $D$ 上的二次微分式 $\sigma^*\widetilde{\mathrm{I}}:=[\mathrm{d}u,\mathrm{d}v]J_\sigma\begin{bmatrix}\widetilde{E}&\widetilde{F}\\\widetilde{F}&\widetilde{G}\end{bmatrix}J_\sigma^{T}\begin{bmatrix}\mathrm{d}u\\\mathrm{d}v\end{bmatrix}$ 为第一基本形式 $\widetilde{\mathrm{I}}$ 经 $\sigma$ 的拉回.

> **命题 7.1.5 (等距变换的判别)**
> 
> $\sigma:S\to\widetilde{S}$ 是等距变换, 当且仅当 $\sigma^*\widetilde{\mathrm{I}}=\mathrm{I}$; 用矩阵写出即 $\begin{bmatrix}E&F\\F&G\end{bmatrix}=J_\sigma\begin{bmatrix}\widetilde{E}&\widetilde{F}\\\widetilde{F}&\widetilde{G}\end{bmatrix}J_\sigma^{T}$.

> **定义 8.3.1 (Christoffel 符号)**
> 
> 称 $\Gamma^\varepsilon{}_{\alpha\beta}:=\frac{1}{2}g^{\varepsilon\lambda}(\partial_\alpha{}g_{\beta\lambda}+\partial_\beta{}g_{\alpha\lambda}-\partial_\lambda{}g_{\alpha\beta})$ 为曲面 (或度量 $\mathrm{I}=g_{\alpha\beta}\mathrm{d}u^\alpha\mathrm{d}u^\beta$) 的 Christoffel 符号; 它由 $g_{\alpha\beta}$ 及其一阶偏导数完全确定, 并且 $\Gamma^\varepsilon{}_{\alpha\beta}=\Gamma^\varepsilon{}_{\beta\alpha}$.

> **命题 8.3.4 (协变微分是普通微分的切向投影)**
> 
> 对切向量场 $\boldsymbol{V}$ 与切向量场 $\boldsymbol{W}$, 有 $D_{\boldsymbol{W}}\boldsymbol{V}=\boldsymbol{W}(\boldsymbol{V})-\lang\boldsymbol{W}(\boldsymbol{V}),\boldsymbol{n}\rang\boldsymbol{n}$, 其中 $\boldsymbol{W}(\boldsymbol{V})$ 表示把 $\boldsymbol{V}$ 的分量沿 $\boldsymbol{W}$ 作普通方向导数所得的 $E^3$ 向量, 即 $\boldsymbol{W}(\boldsymbol{V})=W^\alpha\partial_\alpha(V^\beta\boldsymbol{r}_\beta)$.

> **定义 8.5.1 (平行)**
> 
> 设 $\boldsymbol{c}(t)$ 是 $S$ 上的正则曲线, $\boldsymbol{V}(t)$ 是沿 $\boldsymbol{c}$ 的切向量场. 若 $D_{\boldsymbol{c}'(t)}\boldsymbol{V}(t)=0$ 对一切 $t$ 成立, 则称 $\boldsymbol{V}$ 沿 $\boldsymbol{c}$ 平行.

> **推导 8.5.5 (平行移动的方程组)**
> 
> 设 $\boldsymbol{V}(t)=V^\beta(t)\boldsymbol{r}_\beta(u(t))$, 曲线为 $\boldsymbol{c}(t)=\boldsymbol{r}(u(t))$, 则 $D_{\boldsymbol{c}'}\boldsymbol{V}=[(V^\beta)'+(u^\alpha)'V^\varepsilon\Gamma^\beta{}_{\alpha\varepsilon}]\boldsymbol{r}_\beta$, 因 $\{\boldsymbol{r}_1,\boldsymbol{r}_2\}$ 是切平面的基, $D_{\boldsymbol{c}'}\boldsymbol{V}=0$ 等价于 $(V^\beta)'+V^\varepsilon(u^\alpha)'\Gamma^\beta{}_{\alpha\varepsilon}=0,\quad\beta=1,2$.

> **命题 8.6.1 (内积沿平行场为常数)**
> 
> 设 $\boldsymbol{V}_1(t),\boldsymbol{V}_2(t)$ 是沿 $S$ 上曲线 $\boldsymbol{c}(t)$ 的两个平行切向量场, 则 $\lang\boldsymbol{V}_1(t),\boldsymbol{V}_2(t)\rang$ 与 $t$ 无关.

> **推论 8.6.3 (长度与夹角不变)**
> 
> 设 $\boldsymbol{V}$ 沿 $\boldsymbol{c}$ 平行, 则 $\lvert\boldsymbol{V}\rvert=\sqrt{\lang\boldsymbol{V},\boldsymbol{V}\rang}$ 为常数; 设 $\boldsymbol{V}_1,\boldsymbol{V}_2$ 都沿 $\boldsymbol{c}$ 平行且处处非零, 则它们之间的夹角为常数. 特别地, 平行移动不改变向量的长度与向量间的夹角.

> **定义 9.1.1 (测地线)**
> 
> 设 $\boldsymbol{c}(s)$ 是 $S$ 上以弧长参数化的曲线, 其测地曲率 $k_g:=\lang{}D_{\boldsymbol{c}'}\boldsymbol{c}',\boldsymbol{t}_\perp\rang$, 其中 $\boldsymbol{c}'$ 是单位切向量, $\boldsymbol{t}_\perp$ 是切平面内与 $\boldsymbol{c}'$ 正交的单位向量且 $\{\boldsymbol{c}',\boldsymbol{t}_\perp\}$ 与曲面的定向一致. 若 $k_g\equiv0$, 则称 $\boldsymbol{c}$ 是 $S$ 的测地线.

> **命题 9.1.2 (测地线即切向量平行的曲线)**
> 
> 设 $\boldsymbol{c}(s)$ 是 $S$ 上以弧长参数化的曲线. 则 $\boldsymbol{c}$ 是测地线当且仅当 $\boldsymbol{c}'(s)$ 沿 $\boldsymbol{c}$ 平行.

> **例 9.2.1 (单位球面上的测地线恰为大圆)**
> 
> 设 $S^2(1)=\{(x^1,x^2,x^3)\in{}E^3:\lvert\boldsymbol{x}\rvert=1\}$ 是单位球面, 称 $S^2(1)$ 与过原点的平面的交集为大圆. 则 $S^2(1)$ 上的测地线恰为大圆.

## 1 (链式法则)

设 $S$, $S'$ 和 $S''$ 为曲面片, 且 $\varphi:S\to{}S'$ 和 $\psi:S'\to{}S''$ 为光滑映射. 证明: 对于任意 $p\in{}S$, $\mathrm{d}(\psi\circ\varphi)_p=\mathrm{d}\psi_{\varphi(p)}\circ\mathrm{d}\varphi_p$.

### 解答 1

先看切映射的曲线定义: 设 $p=\boldsymbol{r}(u^1,u^2)$, $\boldsymbol{v}=a^1\boldsymbol{r}_1+a^2\boldsymbol{r}_2\in{}T_pS$. 按**推导 7.1.2 (切映射及其系数矩阵)** 的定义, 取 $S$ 上过 $p$ 的光滑曲线

$$
\alpha(t)=\boldsymbol{r}(u^1+ta^1,u^2+ta^2),\quad\alpha(0)=p,\quad\alpha'(0)=a^1\boldsymbol{r}_1+a^2\boldsymbol{r}_2=\boldsymbol{v},
$$

并规定

$$
\mathrm{d}\varphi_p(\boldsymbol{v}):=(\varphi\circ\alpha)'(0).
$$

再看良定义性与线性: 设 $S,S'$ 的参数为 $u^\alpha,\widetilde{u}^\alpha$, $\varphi$ 的参数表示为 $\widetilde{u}^\alpha=\widetilde{u}^\alpha(u^1,u^2)$, 并记 $\widetilde{u}^\gamma(t):=\widetilde{u}^\gamma(u^1+ta^1,u^2+ta^2)$. 则 $\varphi(\alpha(t))=\widetilde{\boldsymbol{r}}(\widetilde{u}^\gamma(t))$, 由链式法则

$$
(\varphi\circ\alpha)'(0)=(\widetilde{u}^\gamma)'(0)\widetilde{\boldsymbol{r}}_{\widetilde{u}^\gamma}=\frac{\partial\widetilde{u}^\gamma}{\partial{}u^\beta}a^\beta\widetilde{\boldsymbol{r}}_{\widetilde{u}^\gamma},
$$

右端只依赖 $a^\beta$ (即只依赖 $\boldsymbol{v}$) 且对 $a^\beta$ 线性, 故 $\mathrm{d}\varphi_p$ 良定义且是线性映射; 它在基 $\{\boldsymbol{r}_\alpha\}$ 与 $\{\widetilde{\boldsymbol{r}}_\alpha\}$ 下的矩阵正是**推导 7.1.2 (切映射及其系数矩阵)** 的系数矩阵 $J_\varphi:=(\partial\widetilde{u}^\gamma/\partial{}u^\beta)$.

接着看复合的参数表示: 设 $S''$ 的参数为 $\widehat{u}^\alpha$, $\psi$ 的参数表示为 $\widehat{u}^\alpha=\widehat{u}^\alpha(\widetilde{u})$. 则 $\psi\circ\varphi$ 的参数表示为 $\widehat{u}^\alpha=\widehat{u}^\alpha(\widetilde{u}(u))$, 由普通多元函数的链式法则,

$$
\frac{\partial\widehat{u}^\alpha}{\partial{}u^\beta}=\frac{\partial\widehat{u}^\alpha}{\partial\widetilde{u}^\gamma}\frac{\partial\widetilde{u}^\gamma}{\partial{}u^\beta}.
$$

上式中右端的两个因子依次是 $\mathrm{d}\psi_{\varphi(p)}$ 与 $\mathrm{d}\varphi_p$ 的矩阵元素 (见上), 左端是 $\mathrm{d}(\psi\circ\varphi)_p$ 的矩阵元素 (对 $\psi\circ\varphi$ 再用一次上面的公式), 故上式逐元素地说明

$$
\mathrm{d}(\psi\circ\varphi)_p=\mathrm{d}\psi_{\varphi(p)}\circ\mathrm{d}\varphi_p.
$$

$\blacksquare$

## 2.1 (由第一基本形式求 Gauss 曲率)

已知曲面的第一基本形式, 求 Gauss 曲率:

(1) $\mathrm{I}=\mathrm{d}u\mathrm{d}u+u^{2}\mathrm{d}v\mathrm{d}v$;

(2) $\mathrm{I}=\mathrm{d}u\mathrm{d}u+\sin^{2}u\,\mathrm{d}v\mathrm{d}v$;

(3) $\mathrm{I}=\frac{\mathrm{d}u\mathrm{d}u+\mathrm{d}v\mathrm{d}v}{(c+u^{2}+v^{2})^{2}}$;

(4) $\mathrm{I}=\mathrm{d}u\mathrm{d}u+2\cos\theta\,\mathrm{d}u\mathrm{d}v+\mathrm{d}v\mathrm{d}v$ ($\theta$ 是常数).

### 解答 2.1

先看归约: 由**定理 4.2.2 (Gauss 绝妙定理)**, $K=-\frac{R_{1212}}{\det(g_{\alpha\beta})}$; 由**推导 4.2.1 (Gauss 方程的低指标形式)**, $R_{1212}$ 用 $\Gamma^\varepsilon{}_{\alpha\beta}$ 及其一阶偏导表出; 由**定义 8.3.1 (Christoffel 符号)**, $\Gamma^\varepsilon{}_{\alpha\beta}$ 用 $g_{\alpha\beta}$ 及其一阶偏导表出. 故 $K$ 完全由所给的第一基本形式算出, 下面逐小题代入这三个公式.

再看正交参数下的化简: 设 $g_{12}=0$. 由**定义 8.3.1 (Christoffel 符号)**,

$$
\Gamma^1{}_{11}=\frac{\partial_1g_{11}}{2g_{11}},\quad\Gamma^1{}_{12}=\frac{\partial_2g_{11}}{2g_{11}},\quad\Gamma^1{}_{22}=-\frac{\partial_1g_{22}}{2g_{11}},
$$

$$
\Gamma^2{}_{11}=-\frac{\partial_2g_{11}}{2g_{22}},\quad\Gamma^2{}_{12}=\frac{\partial_1g_{22}}{2g_{22}},\quad\Gamma^2{}_{22}=\frac{\partial_2g_{22}}{2g_{22}},
$$

其余 $\Gamma^\varepsilon{}_{\alpha\beta}$ 中凡含 $g_{12}$ 或其偏导数的项均为零. 把这组 $\Gamma$ 代入**推导 4.2.1 (Gauss 方程的低指标形式)** 中 $R_{1212}$ 的定义 (此时因 $g_{12}=0$, 只有 $\varepsilon=1$ 的一项不为零), 逐项化简得

$$
R_{1212}=\sqrt{g_{11}g_{22}}[\partial_2(\frac{\partial_2\sqrt{g_{11}}}{\sqrt{g_{22}}})+\partial_1(\frac{\partial_1\sqrt{g_{22}}}{\sqrt{g_{11}}})],
$$

再由**定理 4.2.2 (Gauss 绝妙定理)** 与 $\det(g_{\alpha\beta})=g_{11}g_{22}$,

$$
K=-\frac{1}{\sqrt{g_{11}g_{22}}}[\partial_2(\frac{\partial_2\sqrt{g_{11}}}{\sqrt{g_{22}}})+\partial_1(\frac{\partial_1\sqrt{g_{22}}}{\sqrt{g_{11}}})].\tag{A}
$$

接着看情形 (1): 此时 $g_{11}=1$, $g_{22}=u^{2}$, 故 $\sqrt{g_{11}}=1$, $\sqrt{g_{22}}=u$, $\sqrt{g_{11}g_{22}}=u$. (A) 中两项分别为 $\partial_2(\frac{0}{u})=0$ 与 $\partial_1(\frac{1}{1})=0$, 故

$$
K=0.
$$

$\blacksqua

re$

然后看情形 (2): 此时 $g_{11}=1$, $g_{22}=\sin^{2}u$, 故 $\sqrt{g_{22}}=\sin{}u$, $\sqrt{g_{11}g_{22}}=\sin{}u$, $\partial_1\sqrt{g_{22}}=\cos{}u$. (A) 中两项分别为 $\partial_2(\frac{0}{\sin{}u})=0$ 与 $\partial_1(\frac{\cos{}u}{1})=-\sin{}u$, 故

$$
K=-\frac{1}{\sin{}u}(-\sin{}u)=1.
$$

$\blacksquare$

然后看情形 (3): 记

$$
\mu:=\frac{1}{c+u^{2}+v^{2}}>0,\quad{}g_{11}=g_{22}=\mu^{2},\quad\sqrt{g_{11}}=\sqrt{g_{22}}=\mu,\quad\sqrt{g_{11}g_{22}}=\mu^{2},
$$

则

$$
\frac{\partial_2\sqrt{g_{11}}}{\sqrt{g_{22}}}=\frac{\partial_2\mu}{\mu}=\partial_2\ln\mu,\quad\frac{\partial_1\sqrt{g_{22}}}{\sqrt{g_{11}}}=\partial_1\ln\mu,
$$

故 (A) 的方括号内为 $\Delta\ln\mu=\partial_1^2\ln\mu+\partial_2^2\ln\mu$.

然后由 $\mu>0$ 得 $\ln\mu=-\ln(c+u^{2}+v^{2})$. 记 $R^{2}=u^{2}+v^{2}$, $h:=\ln(c+R^{2})$, 则

$$
\partial_1h=\frac{2u}{c+R^{2}},\quad\partial_1^2h=\frac{2}{c+R^{2}}-\frac{4u^{2}}{(c+R^{2})^{2}},
$$

同法 $\partial_2^2h=\frac{2}{c+R^{2}}-\frac{4v^{2}}{(c+R^{2})^{2}}$. 相加得

$$
\Delta{}h=\frac{4}{c+R^{2}}-\frac{4R^{2}}{(c+R^{2})^{2}}=\frac{4c}{(c+R^{2})^{2}}=4c\mu^{2}.
$$

于是 $\Delta\ln\mu=-\Delta{}h=-4c\mu^{2}$, 代入 (A) 得

$$
K=-\frac{1}{\mu^{2}}(-4c\mu^{2})=4c.
$$

$\blacksquare$

最后看情形 (4): 此时 $g_{12}=\cos\theta\ne0$ (设 $\sin\theta\ne0$, 否则所给 $\mathrm{I}$ 退化), (A) 不适用. 取参数变换

$$
\widetilde{u}=u\sin\theta,\quad{}w=v+u\cos\theta,
$$

则 $\mathrm{d}\widetilde{u}=\sin\theta\,\mathrm{d}u$, $\mathrm{d}w=\mathrm{d}v+\cos\theta\,\mathrm{d}u$, 即 $\mathrm{d}v=\mathrm{d}w-\cos\theta\,\mathrm{d}u$. 代入所给 $\mathrm{I}$:

$$
\mathrm{d}u^{2}+2\cos\theta\,\mathrm{d}u(\mathrm{d}w-\cos\theta\,\mathrm{d}u)+(\mathrm{d}w-\cos\theta\,\mathrm{d}u)^{2}=(1-2\cos^{2}\theta+\cos^{2}\theta)\mathrm{d}u^{2}+\mathrm{d}w^{2}.
$$

由 $1-2\cos^{2}\theta+\cos^{2}\theta=1-\cos^{2}\theta=\sin^{2}\theta$, 上式即 $\mathrm{I}=\mathrm{d}\widetilde{u}^{2}+\mathrm{d}w^{2}$. 右端与平面在直角坐标下的第一基本形式完全相同, 而平面的 Gauss 曲率为零; 由**定理 4.2.2 (Gauss 绝妙定理)** ($K$ 只依赖 $\mathrm{I}$ 的系数), 在参数 $(\widetilde{u},w)$ 下算出的 $K$ 与平面的 $K$ 相等, 故

$$
K=0.
$$

$\blacksqua

re$

## 2.2 (第一基本形式成比例的两个曲面)

设两个曲面 $S$ 和 $\widetilde{S}$ 的第一基本形式满足 $\mathrm{I}=\lambda\widetilde{\mathrm{I}}$ ($\lambda>0$, 常数), 证明: $K=\frac{1}{\lambda}\widetilde{K}$.

### 解答 2.2

先在对应参数下 $\mathrm{I}=\lambda\widetilde{\mathrm{I}}$ 即 $g_{\alpha\beta}=\lambda\widetilde{g}_{\alpha\beta}$. 以下把 $S$ 在参数 $u^\alpha$ 下的系数记为 $g_{\alpha\beta}$, 把 $\widetilde{S}$ 在同一组参数下的系数记为 $\widetilde{g}_{\alpha\beta}$. 再看 Christoffel 符号不变: 由**定义 8.3.1 (Christoffel 符号)**, 若把系数整体乘以常数 $\lambda>0$, 则算出的 Christoffel 符号为

$$
\Gamma^\varepsilon{}_{\alpha\beta}=\frac{1}{2}(\lambda\widetilde{g})^{\varepsilon\tau}(\lambda\partial_\alpha\widetilde{g}_{\beta\tau}+\lambda\partial_\beta\widetilde{g}_{\alpha\tau}-\lambda\partial_\tau\widetilde{g}_{\alpha\beta}),
$$

而 $(\lambda\widetilde{g})^{-1}=\lambda^{-1}\widetilde{g}^{-1}$, 即 $(\lambda\widetilde{g})^{\varepsilon\tau}=\lambda^{-1}\widetilde{g}^{\varepsilon\tau}$; 于是分子中的 $\lambda$ 与逆矩阵中的 $\lambda^{-1}$ 相消,

$$
\Gamma^\varepsilon{}_{\alpha\beta}(\lambda\widetilde{g})=\frac{1}{2}\widetilde{g}^{\varepsilon\tau}(\partial_\alpha\widetilde{g}_{\beta\tau}+\partial_\beta\widetilde{g}_{\alpha\tau}-\partial_\tau\widetilde{g}_{\alpha\beta})=\Gamma^\varepsilon{}_{\alpha\beta}(\widetilde{g}).
$$

即 $S$ 与 $\widetilde{S}$ 在对应参数下有相同的 Christoffel 符号.

最后看 Riemann 记号按 $\lambda$ 一次放大: 由**推导 4.2.1 (Gauss 方程的低指标形式)**,

$$
R_{1212}=g_{1\varepsilon}(\partial_2\Gamma^\varepsilon{}_{21}-\partial_1\Gamma^\varepsilon{}_{22}+\Gamma^\tau{}_{21}\Gamma^\varepsilon{}_{\tau2}-\Gamma^\tau{}_{22}\Gamma^\varepsilon{}_{\tau1}).
$$

由上面的论证, 右端括号内只含 $\Gamma$ 及其一阶偏导, 对 $S$ 与 $\widetilde{S}$ 是同一个数; 而 $g_{1\varepsilon}=\lambda\widetilde{g}_{1\varepsilon}$, 故

$$
R_{1212}(\lambda\widetilde{g})=\lambda{}R_{1212}(\widetilde{g}).
$$

又 $\det(\lambda\widetilde{g})=\lambda^{2}\det(\widetilde{g})$. 最后由**定理 4.2.2 (Gauss 绝妙定理)**,

$$
K=-\frac{R_{1212}(\lambda\widetilde{g})}{\det(\lambda\widetilde{g})}=-\frac{\lambda{}R_{1212}(\widetilde{g})}{\lambda^{2}\det(\widetilde{g})}=\frac{1}{\lambda}(-\frac{R_{1212}(\widetilde{g})}{\det(\widetilde{g})})=\frac{1}{\lambda}\widetilde{K}.
$$

$\blacksquare$

## 2.3 (两张抛物面的 Gauss 曲率与等距)

设曲面 $S:\boldsymbol{r}(u,v)=(au,bv,\frac{au^{2}+bv^{2}}{2})$ 与 $\widetilde{S}:\widetilde{\boldsymbol{r}}(\widetilde{u},\widetilde{v})=(\widetilde{a}\widetilde{u},\widetilde{b}\widetilde{v},\frac{\widetilde{a}\widetilde{u}^{2}+\widetilde{b}\widetilde{v}^{2}}{2})$.

(1) 证明: 当 $ab=\widetilde{a}\widetilde{b}$ 时, 在对应 $(u,v)=(\widetilde{u},\widetilde{v})$ 下, $S$ 与 $\widetilde{S}$ 的 Gauss 曲率相等;

(2) $(a,b)$ 与 $(\widetilde{a},\widetilde{b})$ 满足什么关系时, $S$ 与 $\widetilde{S}$ 有等距变换?

### 解答 2.3

(1)

以下设 $a,b,\widetilde{a},\widetilde{b}>0$. 直接求导得

$$
\boldsymbol{r}_u=(a,0,au),\quad\boldsymbol{r}_v=(0,b,bv),\quad\boldsymbol{r}_{uu}=(0,0,a),\quad\boldsymbol{r}_{uv}=\boldsymbol0,\quad\boldsymbol{r}_{vv}=(0,0,b),
$$

故由**定义 2.3.1 (第一基本形式)**,

$$
g_{11}=a^{2}(1+u^{2}),\quad{}g_{12}=abuv,\quad{}g_{22}=b^{2}(1+v^{2}).\tag{A}
$$

再证 $\boldsymbol{r}_u\wedge\boldsymbol{r}_v=ab(-v,-u,1)$, 其长度为 $ab\sqrt{1+u^{2}+v^{2}}$, 故单位法向量

$$
\boldsymbol{n}=\frac{1}{W}(-v,-u,1),\quad{}W:=\sqrt{1+u^{2}+v^{2}}.\tag{B}
$$

接着由 (B) 与**定义 2.5.2 (第二基本形式)**,

$$
b_{11}=\lang\boldsymbol{r}_{uu},\boldsymbol{n}\rang=\frac{a}{W},\quad{}b_{12}=\lang\boldsymbol{r}_{uv},\boldsymbol{n}\rang=0,\quad{}b_{22}=\lang\boldsymbol{r}_{vv},\boldsymbol{n}\rang=\frac{b}{W}.\tag{C}
$$

然后由 (A),

$$
\det(g_{\alpha\beta})=a^{2}b^{2}(1+u^{2})(1+v^{2})-a^{2}b^{2}u^{2}v^{2}=a^{2}b^{2}(1+u^{2}+v^{2})=a^{2}b^{2}W^{2},
$$

由 (C) 得 $\det(b_{\alpha\beta})=\frac{ab}{W^{2}}$. 代入**定理 4.2.2 (Gauss 绝妙定理)**,

$$
K=\frac{\det(b_{\alpha\beta})}{\det(g_{\alpha\beta})}=\frac{ab/W^{2}}{a^{2}b^{2}W^{2}}=\frac{1}{ab(1+u^{2}+v^{2})^{2}}.\tag{D}
$$

最后把 $(a,b)$ 换成 $(\widetilde{a},\widetilde{b})$ 重复上面的做法, 得

$$
\widetilde{K}=\frac{1}{\widetilde{a}\widetilde{b}(1+\widetilde{u}^{2}+\widetilde{v}^{2})^{2}}.\tag{E}
$$

在 $(u,v)=(\widetilde{u},\widetilde{v})$ 下 (D) 与 (E) 中的 $(1+u^{2}+v^{2})^{2}$ 相同, 故 $ab=\widetilde{a}\widetilde{b}$ 时 $K=\widetilde{K}$.

$\blacksquare$

(2)

先看充分性, 情形之一: 若 $a=\widetilde{a}$, $b=\widetilde{b}$, 则两曲面的参数表示逐项相同, 恒等映射的参数表示是 $J=\begin{bmatrix}1&0\\0&1\end{bmatrix}$, 代入**命题 7.1.5 (等距变换的判别)** 的矩阵等式显然成立, 故恒等映射是等距变换.

$\blacksquare$

再看充分性, 情形之二: 若 $a=\widetilde{b}$, $b=\widetilde{a}$, 取 $E^3$ 的刚体运动

$$
\tau(x,y,z)=(y,x,z).
$$

则

$$
\tau(\boldsymbol{r}(u,v))=(bv,au,\frac{au^{2}+bv^{2}}{2})=\widetilde{\boldsymbol{r}}(v,u),
$$

即 $\tau(S)=\widetilde{S}$; 刚体运动保持空间中每条曲线的长度, 其限制 $\tau:S\to\widetilde{S}$ 是等距变换. (也可直接用**命题 7.1.5 (等距变换的判别)** 验证: 在对应 $(\widetilde{u},\widetilde{v})=(v,u)$ 下, $\widetilde{g}_{11}=\widetilde{b}^{2}(1+v^{2})=G$, $\widetilde{g}_{22}=\widetilde{a}^{2}(1+u^{2})=E$, $\widetilde{g}_{12}=\widetilde{a}\widetilde{b}uv=F$, 故按**定义 7.1.4 (拉回)** 的拉回有 $\sigma^*\widetilde{\mathrm{I}}=\mathrm{I}$.)

$\blacksquare$

接着看必要性, 曲率的最大值: 设 $\sigma:S\to\widetilde{S}$ 是等距变换. 由**命题 7.1.5 (等距变换的判别)**, 在对应参数下 $g_{\alpha\beta}=\widetilde{g}_{\alpha\beta}$; 由**定理 4.2.2 (Gauss 绝妙定理)**, $K$ 只依赖 $g_{\alpha\beta}$, 故对应点处 $K=\widetilde{K}$. 由 (D), $K=\frac{1}{abW^{4}}\le\frac{1}{ab}$, 等号只在顶点 $(u,v)=(0,0)$ 成立 ($W\ge1$ 且只在顶点取等号); $\widetilde{K}$ 同法以 $\frac{1}{\widetilde{a}\widetilde{b}}$ 为最大值. 等距是一一对应且保持 $K$, 故 $K$ 与 $\widetilde{K}$ 的值域相同, 于是

$$
ab=\widetilde{a}\widetilde{b}.\tag{F}
$$

然后看 $K$ 的等值线: 由 (D), $K$ 只依赖 $W^{2}=1+u^{2}+v^{2}$, 而在 $\left[1,+\infty\right)$ 上 $\frac{1}{abW^{4}}$ 严格单调递减, 故 $S$ 上 $K=c$ $(0<{}c\le\frac{1}{ab})$ 的等值线恰是参数圆

$$
C_\rho:\quad{}u^{2}+v^{2}=\rho^{2},\quad\rho:=\sqrt{\frac{1}{\sqrt{abc}}-1}>0.\tag{G}
$$

$\widetilde{S}$ 上同理. $\sigma$ 保持 $K$, 故把 $K$ 的等值线送到 $K$ 的等值线; 又等距保持曲线长度, 故对每个 $c$ 有

$$
L(\rho)=\widetilde{L}(\rho),\tag{H}
$$

其中 $L(\rho)$ 是 $C_\rho$ 的长度.

然后算长度: 在 $C_\rho$ 上取 $u=\rho\cos\theta$, $v=\rho\sin\theta$, 则 $\mathrm{d}u=-\rho\sin\theta\,\mathrm{d}\theta$, $\mathrm{d}v=\rho\cos\theta\,\mathrm{d}\theta$, 代入 (A) 得

$$
g_{\alpha\beta}\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}=\rho^{2}[a^{2}\sin^{2}\theta+b^{2}\cos^{2}\theta+\rho^{2}(a-b)^{2}\sin^{2}\theta\cos^{2}\theta]\mathrm{d}\theta^{2},
$$

故

$$
L(\rho)=\rho\int_0^{2\pi}\sqrt{a^{2}\sin^{2}\theta+b^{2}\cos^{2}\theta+\rho^{2}(a-b)^{2}\sin^{2}\theta\cos^{2}\theta}\,\mathrm{d}\theta.\tag{I}
$$

然后把 (I) 两边同除以 $\rho^{2}$,

$$
\frac{L(\rho)}{\rho^{2}}=\int_0^{2\pi}\sqrt{(a-b)^{2}\sin^{2}\theta\cos^{2}\theta+\frac{a^{2}\sin^{2}\theta+b^{2}\cos^{2}\theta}{\rho^{2}}}\,\mathrm{d}\theta,
$$

被积函数被与 $\rho$ 无关的可积函数 $\sqrt{(a-b)^{2}\sin^{2}\theta\cos^{2}\theta+a^{2}\sin^{2}\theta+b^{2}\cos^{2}\theta}$ 控制, 故可在积分号下令 $\rho\to+\infty$ 取极限; 又 $\int_0^{2\pi}\lvert\sin\theta\cos\theta\rvert\mathrm{d}\theta=\frac{1}{2}\int_0^{2\pi}\lvert\sin2\theta\rvert\mathrm{d}\theta=2$, 故

$$
\lim_{\rho\to+\infty}\frac{L(\rho)}{\rho^{2}}=\lvert{}a-b\rvert\int_0^{2\pi}\lvert\sin\theta\cos\theta\rvert\mathrm{d}\theta=2\lvert{}a-b\rvert.\tag{J}
$$

对 $\widetilde{S}$ 同法得同型的极限, 由 (H) 两边取同一极限,

$$
\lvert{}a-b\rvert=\lvert\widetilde{a}-\widetilde{b}\rvert.\tag{K}
$$

然后由 (F) 与 (K), $a,b$ 与 $\widetilde{a},\widetilde{b}$ 的和也相同:

$$
a+b=\sqrt{(a-b)^{2}+4ab}=\sqrt{(\widetilde{a}-\widetilde{b})^{2}+4\widetilde{a}\widetilde{b}}=\widetilde{a}+\widetilde{b}.\tag{L}
$$

最后证 $a,b$ 是 $X^{2}-(a+b)X+ab=0$ 的两根, $\widetilde{a},\widetilde{b}$ 是 $X^{2}-(\widetilde{a}+\widetilde{b})X+\widetilde{a}\widetilde{b}=0$ 的两根; 由 (F) 与 (L), 这两个方程相同, 故两根的集合相同:

$$
\{a,b\}=\{\widetilde{a},\widetilde{b}\}.
$$

$\blacksquare$

## 2.8 (沿球面赤道的平行移动)

求沿着球面的赤道, 切向量的平行移动.

### 解答 2.8

先证赤道是过球心的平面与球面的交线, 即大圆. 由**定义 9.1.1 (测地线)**, 测地线是测地曲率 $k_g\equiv0$ 的曲线; 由**例 9.2.1 (单位球面上的测地线恰为大圆)**, 球面上的测地线恰为大圆, 故赤道是球面的测地线. 设 $s$ 是它的弧长参数, $\boldsymbol{t}=\frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}s}$ 是单位切向量场. 再由**命题 9.1.2 (测地线即切向量平行的曲线)**, 测地线的单位切向量 $\boldsymbol{t}$ 沿赤道平行, 即 $D_{\boldsymbol{t}}\boldsymbol{t}=\boldsymbol0$.

接着设 $\boldsymbol{v}(s)$ 是沿赤道平行的切向量场. 因 $\boldsymbol{t}$ 也沿赤道平行, 由**命题 8.6.1 (内积沿平行场为常数)**

$$
\lang\boldsymbol{v}(s),\boldsymbol{t}(s)\rang\equiv{}c
$$

是常数; 又由**推论 8.6.3 (长度与夹角不变)**, $\lvert\boldsymbol{v}(s)\rvert\equiv{}r$ 是常数.

然后看取定一组沿赤道平行的正交基: 以单位球面的赤道 $z=0$ 为例,

$$
\boldsymbol{r}(s)=(\cos{}s,\sin{}s,0),\quad\boldsymbol{t}=(-\sin{}s,\cos{}s,0),\quad\boldsymbol{n}=\boldsymbol{r},\quad\boldsymbol{e}_2:=\boldsymbol{n}\wedge\boldsymbol{t}=(0,0,1).
$$

$\boldsymbol{e}_2$ 作为 $E^3$ 中的常向量场, 沿 $\boldsymbol{c}'(s)$ 的普通方向导数为零; 由**命题 8.3.4 (协变微分是普通微分的切向投影)**, 协变微分是普通方向导数在切平面上的投影, 故 $D_{\boldsymbol{c}'}\boldsymbol{e}_2=\boldsymbol0$, 即 $\boldsymbol{e}_2$ 沿赤道平行. 又 $\{\boldsymbol{t},\boldsymbol{e}_2\}$ 是切平面的单位正交基, 且 $\boldsymbol{t}=\boldsymbol{c}'$ 也沿赤道平行.

然后把 $\boldsymbol{v}$ 按这组基展开,

$$
\boldsymbol{v}(s)=c\,\boldsymbol{t}(s)+d\,\boldsymbol{e}_2(s)=c\,\boldsymbol{t}(s)+(0,0,d),
$$

其中 $c=\lang\boldsymbol{v},\boldsymbol{t}\rang$ 由上面的计算为常数, $d=\lang\boldsymbol{v},\boldsymbol{e}_2\rang$ 由**命题 8.6.1 (内积沿平行场为常数)** (两个平行场的内积) 也是常数. 反过来, 常数 $c,d$ 给出的上式右端由 $\boldsymbol{t},\boldsymbol{e}_2$ 的平行性与**定义 8.5.1 (平行)** 是沿赤道的平行场.

最后看结果: 沿赤道平行移动的切向量, 其沿赤道切向的分量 $c\,\boldsymbol{t}(s)$ 随赤道的切向量一起绕 $Ox^3$ 轴转动, 而沿 $Ox^3$ 轴的分量 $(0,0,d)$ 保持为常向量; 即与赤道的夹角 $\arccos(c/r)$ 与到 $Ox^3$ 轴的分量 $d$ 都不变.

$\blacksquare$

## 2.9 (切向量场沿曲线平行的充要条件)

设曲面 $S$ 的参数表示为 $\boldsymbol{r}=\boldsymbol{r}(u^{1},u^{2})$, 证明: 切向量场 $\boldsymbol{v}=\frac{\boldsymbol{r}_1}{\sqrt{E}}$ 沿曲线 $C:(u^{1}(t),u^{2}(t))$ 平行的充要条件是: 沿着 $C$ 有 $\Gamma^{2}_{1\alpha}\frac{\mathrm{d}u^{\alpha}}{\mathrm{d}t}=0$.

### 解答 2.9

先由 $g_{11}=\lang\boldsymbol{r}_1,\boldsymbol{r}_1\rang=E$ 得 $\lvert\boldsymbol{r}_1\rvert=\sqrt{E}$, 故 $\boldsymbol{v}=\frac{\boldsymbol{r}_1}{\sqrt{E}}$ 是单位切向量场, 且它的分量只有

$$
v^{1}=\frac{1}{\sqrt{E}},\quad{}v^{2}=0
$$

不为零.

再看用平行移动方程组: 由**推导 8.5.5 (平行移动的方程组)**, 沿 $C$

$$
D_{\boldsymbol{c}'}\boldsymbol{v}=[(v^{\beta})'+(u^{\alpha})'v^{\varepsilon}\Gamma^{\beta}{}_{\alpha\varepsilon}]\boldsymbol{r}_{\beta},
$$

其中 $\boldsymbol{c}'=(u^{\alpha})'\boldsymbol{r}_{\alpha}$. 把上面的分量代入, 右端两个方括号成为

$$
\beta=1:\quad(\frac{1}{\sqrt{E}})'+(u^{\alpha})'\frac{1}{\sqrt{E}}\Gamma^{1}{}_{1\alpha},\quad
\beta=2:\quad(u^{\alpha})'\frac{1}{\sqrt{E}}\Gamma^{2}{}_{1\alpha}.
$$

由**定义 8.5.1 (平行)** 与 $\boldsymbol{r}_1,\boldsymbol{r}_2$ 线性无关, $\boldsymbol{v}$ 沿 $C$ 平行 $\Leftrightarrow$ 上面两个式子同时为零, 即

$$
(\frac{1}{\sqrt{E}})'+\frac{1}{\sqrt{E}}(u^{\alpha})'\Gamma^{1}{}_{1\alpha}=0,\tag{B}
$$

$$
\Gamma^{2}{}_{1\alpha}(u^{\alpha})'=0.\tag{C}
$$

接着由 $(\frac{1}{\sqrt{E}})'=-\frac{1}{2}E^{-3/2}(u^{\alpha})'\partial_\alpha{}g_{11}$, 把 (B) 两边乘以 $\sqrt{E}E$ 得等价形式

$$
-\frac{1}{2}(u^{\alpha})'\partial_\alpha{}g_{11}+g_{11}(u^{\alpha})'\Gamma^{1}{}_{1\alpha}=0.\tag{D}
$$

然后算出 $g_{11}\Gamma^{1}{}_{1\alpha}$: 记 $\Gamma_{1\alpha1}:=g_{1\varepsilon}\Gamma^{\varepsilon}{}_{1\alpha}$. 由**定义 8.3.1 (Christoffel 符号)**,

$$
\Gamma_{1\alpha1}=\frac{1}{2}g_{1\varepsilon}g^{\varepsilon\lambda}(\partial_1g_{\alpha\lambda}+\partial_\alpha{}g_{1\lambda}-\partial_\lambda{}g_{1\alpha}),
$$

而 $g_{1\varepsilon}g^{\varepsilon\lambda}=\delta_{1\lambda}$, 故右端的 $\lambda$ 求和只剩 $\lambda=1$ 一项, 即

$$
\Gamma_{1\alpha1}=\frac{1}{2}(\partial_1g_{\alpha1}+\partial_\alpha{}g_{11}-\partial_1g_{\alpha1})=\frac{1}{2}\partial_\alpha{}g_{11}.
$$

另一方面, 同一个 $\Gamma_{1\alpha1}$ 按 $\varepsilon$ 写开就是 $g_{1\varepsilon}\Gamma^{\varepsilon}{}_{1\alpha}=g_{11}\Gamma^{1}{}_{1\alpha}+g_{12}\Gamma^{2}{}_{1\alpha}$, 故

$$
g_{11}\Gamma^{1}{}_{1\alpha}=\frac{1}{2}\partial_\alpha{}g_{11}-g_{12}\Gamma^{2}{}_{1\alpha}.\tag{E}
$$

然后把 (E) 代入 (D), 两个 $\frac{1}{2}(u^{\alpha})'\partial_\alpha{}g_{11}$ 相消,

$$
-g_{12}\Gamma^{2}{}_{1\alpha}(u^{\alpha})'=0.\tag{F}
$$

故 (B) 与 (F) 等价.

最后由上面的论证, (B) 成立 $\Leftrightarrow$ (F) 成立; 于是

若 (C) 成立, 则 (F) 成立, 从而 (B) 成立, 两个式子同时成立;

若 (B) 与 (C) 同时成立, 则 (C) 成立.

故 (B) 与 (C) 同时成立 $\Leftrightarrow$ (C) 成立, 即 $\boldsymbol{v}=\frac{\boldsymbol{r}_1}{\sqrt{E}}$ 沿 $C$ 平行当且仅当沿着 $C$ 有

$$
\Gamma^{2}{}_{1\alpha}\frac{\mathrm{d}u^{\alpha}}{\mathrm{d}t}=0.
$$

(当 $g_{12}=0$, 即 $u$ 线与 $v$ 线正交时, (F) 自动成立, 此时只需 (C) 一式.)

$\blacksquare$

## 3.1 (由 Gauss 绝妙定理判定不等距)

利用 Gauss 绝妙定理证明下列正则曲面或其一部分都不等距:

(1) $S^{2}(1)$; (2) 圆柱面 $C$; (3) $z=x^{2}-y^{2}$.

### 解答 3.1

设 $\sigma:S\to\widetilde{S}$ 是等距变换. 由**命题 7.1.5 (等距变换的判别)**, 在对应参数下两组系数满足 $g_{\alpha\beta}=\widetilde{g}_{\alpha\beta}$; 由**定理 4.2.2 (Gauss 绝妙定理)**, $K$ 只依赖 $g_{\alpha\beta}$, 故对应点处 $K=\widetilde{K}$. 等距变换限制在参数区域的任意一块上仍是等距变换, 故只需比较三张曲面的 $K$ 的取值范围.

(1) 把单位球面写成旋转面, 取**例 5.2.1 (旋转面及其主曲率)** 的母线 $x^2=\sin{}t$, $x^3=\cos{}t$ $(0<{}t<\pi)$, 则 $(x^2)'=\cos{}t$, $(x^3)'=-\sin{}t$, $(x^2)''=-\sin{}t$, $(x^3)''=-\cos{}t$, $A=\cos^{2}t+\sin^{2}t=1$. 由**例 5.2.1 (旋转面及其主曲率)**

$$
k_1=\frac{\cos{}t(-\cos{}t)-(-\sin{}t)(-\sin{}t)}{1}=-1,\quad{}k_2=\frac{-\sin{}t}{\sin{}t\cdot1}=-1,
$$

故由**定义 3.6.1 (平均曲率与总曲率)**

$$
K=k_1k_2=1.
$$

$\blacksquare$

(2) 圆柱面是旋转面, 母线取 $x^2=1$, $x^3=t$, 则 $(x^2)'=(x^2)''=(x^3)''=0$, $(x^3)'=1$, $A=1$. 由**例 5.2.1 (旋转面及其主曲率)**

$$
k_1=0,\quad{}k_2=\frac{1}{1\cdot1}=1,\quad{}K=k_1k_2=0.
$$

$\blacksquare$

(3) 取参数 $(u,v)=(x,y)$, 把曲面写成函数图 $\boldsymbol{r}(u,v)=(u,v,u^{2}-v^{2})$, 则

$$
\boldsymbol{r}_u=(1,0,2u),\quad\boldsymbol{r}_v=(0,1,-2v),\quad\boldsymbol{r}_{uu}=(0,0,2),\quad\boldsymbol{r}_{uv}=\boldsymbol0,\quad\boldsymbol{r}_{vv}=(0,0,-2).
$$

由**定义 2.3.1 (第一基本形式)**, $g_{11}=1+4u^{2}$, $g_{12}=-4uv$, $g_{22}=1+4v^{2}$, $\det(g_{\alpha\beta})=(1+4u^{2})(1+4v^{2})-16u^{2}v^{2}=1+4u^{2}+4v^{2}$.

$\boldsymbol{r}_u\wedge\boldsymbol{r}_v=(-2u,2v,1)$, $\lvert\boldsymbol{r}_u\wedge\boldsymbol{r}_v\rvert=\sqrt{1+4u^{2}+4v^{2}}=:W$, 故 $\boldsymbol{n}=\frac{1}{W}(-2u,2v,1)$; 由**定义 2.5.2 (第二基本形式)**

$$
b_{11}=\frac{2}{W},\quad{}b_{12}=0,\quad{}b_{22}=-\frac{2}{W},
$$

故 $\det(b_{\alpha\beta})=-\frac{4}{W^{2}}$. 由**定理 4.2.2 (Gauss 绝妙定理)**

$$
K=\frac{-4/W^{2}}{W^{2}}=-\frac{4}{(1+4u^{2}+4v^{2})^{2}}<0.
$$

$\blacksquare$

三张曲面的 Gauss 曲率分别处处等于 $1$, $0$ 与负数, 任意两张都不可能在对应点处相等, 由上面的论证它们两两不等距, 其一部分也不等距.

$\blacksquare$

## 3.2 (Gauss 曲率相同而互不等距的一对曲面)

给定参数曲面片 $S_1:\boldsymbol{r}_1(u,v)=(u\cos{}v,u\sin{}v,\log{}u)$ 与 $S_2:\boldsymbol{r}_2(u,v)=(u\cos{}v,u\sin{}v,v)$. 证明: $S_1$ 在点 $\boldsymbol{r}_1(u,v)$ 和 $S_2$ 在相应点 $\boldsymbol{r}_2(u,v)$ 处的 Gauss 曲率相同, 但是 $S_1$ 和 $S_2$ 不等距.

### 解答 3.2

先看 $S_1$ 的基本量: $S_1$ 是旋转面, 母线为 $x^2=u$, $x^3=\log{}u$ $(u>0)$, 则 $(x^2)'=1$, $(x^3)'=\frac{1}{u}$, $(x^2)''=0$, $(x^3)''=-\frac{1}{u^{2}}$, $A=1+\frac{1}{u^{2}}$. 由**例 5.2.1 (旋转面及其主曲率)**, $g_{11}=A=1+\frac{1}{u^{2}}$, $g_{12}=0$, $g_{22}=(x^2)^{2}=u^{2}$, 且

$$
K_1=\frac{(1\cdot(-\frac{1}{u^{2}})-0)\frac{1}{u}}{u(1+\frac{1}{u^{2}})^{2}}=-\frac{1}{u^{4}(1+\frac{1}{u^{2}})^{2}}=-\frac{1}{(1+u^{2})^{2}}.
$$

$\blacksquare$

再看 $S_2$ 的基本量: 直接求导得

$$
\boldsymbol{r}_u=(\cos{}v,\sin{}v,0),\quad\boldsymbol{r}_v=(-u\sin{}v,u\cos{}v,1),
$$

$$
\boldsymbol{r}_{uu}=\boldsymbol0,\quad\boldsymbol{r}_{uv}=(-\sin{}v,\cos{}v,0),\quad\boldsymbol{r}_{vv}=(-u\cos{}v,-u\sin{}v,0),
$$

故由**定义 2.3.1 (第一基本形式)**, $g_{11}=1$, $g_{12}=0$, $g_{22}=1+u^{2}$.

接着证 $\boldsymbol{r}_u\wedge\boldsymbol{r}_v=(\sin{}v,-\cos{}v,u)$, $\lvert\boldsymbol{r}_u\wedge\boldsymbol{r}_v\rvert=\sqrt{1+u^{2}}=:W$, 故 $\boldsymbol{n}=\frac{1}{W}(\sin{}v,-\cos{}v,u)$; 由**定义 2.5.2 (第二基本形式)**

$$
b_{11}=0,\quad{}b_{12}=\lang\boldsymbol{r}_{uv},\boldsymbol{n}\rang=\frac{-\sin^{2}v-\cos^{2}v}{W}=-\frac{1}{W},\quad{}b_{22}=\lang\boldsymbol{r}_{vv},\boldsymbol{n}\rang=\frac{-u\cos{}v\sin{}v+u\sin{}v\cos{}v}{W}=0.
$$

由**定理 4.2.2 (Gauss 绝妙定理)**

$$
K_2=\frac{0-(-\frac{1}{W})^{2}}{1\cdot(1+u^{2})}=-\frac{1}{(1+u^{2})^{2}}.
$$

$\blacksquare$

然后比较上两段的结论, $K_1=K_2$ 是同一个函数, 即两曲面在相应点处的 Gauss 曲率相同.

$\blacksquare$

然后看不等距: 反设存在等距变换 $\sigma:S_1\to{}S_2$. 由**命题 7.1.5 (等距变换的判别)** 与**定理 4.2.2 (Gauss 绝妙定理)**, 对应点处 $K_1=K_2$; 且等距保持曲线长度, 从而把 $K$ 的等值线送到 $K$ 的等值线并保持其长度.

然后看 $K$ 的等值线: 由上面的结果, $K_1$ 只依赖 $u$, 在 $u>0$ 上 $u^{2}+1$ 严格单调增, 故 $K_1=c$ $(-1<{}c<0)$ 的等值线是纬圆 $u=u_0$, 其中

$$
u_0=\sqrt{\frac{1}{\sqrt{-c}}-1}>0.
$$

由 $g_{22}=u^{2}$,

$$
\ell_1(c)=\int_0^{2\pi}\sqrt{g_{22}}\,\mathrm{d}v=2\pi{}u_0=2\pi\sqrt{\frac{1}{\sqrt{-c}}-1}.
$$

然后由上面的结果, $K_2$ 与 $K_1$ 是同一个函数, 故 $K_2=c$ 的等值线对应同一个参数值 $u=u_0$; 由 $g_{22}=1+u^{2}$,

$$
\ell_2(c)=\int_0^{2\pi}\sqrt{g_{22}}\,\mathrm{d}v=2\pi\sqrt{1+u_0^{2}}=2\pi\sqrt{\frac{1}{\sqrt{-c}}}.
$$

最后由 $u_0^{2}>0$ 得 $\sqrt{\frac{1}{\sqrt{-c}}-1}<\sqrt{\frac{1}{\sqrt{-c}}}$, 故对一切 $-1<{}c<0$ 有

$$
\ell_1(c)<\ell_2(c),
$$

这与上面要求的 $\ell_1(c)=\ell_2(c)$ 矛盾, 故 $S_1$ 与 $S_2$ 不等距.

$\blacksquare$

> 这说明, $\text{等距}\Rightarrow{}K\;\text{相同}$.
