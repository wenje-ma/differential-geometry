# week6

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\mathrm{I}:=\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{r}\rang=g_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式, 其中 $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$; 它给出切向量长度的平方.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\mathrm{II}:=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}=b_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$.

> **定义 2.6.1 (Weingarten 变换/形状算子)**
> 
> $\mathrm{d}\boldsymbol{n}$ 把切向量映到切向量: 对 $\boldsymbol{v}=v^{\alpha}\boldsymbol{r}_{\alpha}\in{}T_{\boldsymbol{r}(u_{0})}S$, $\mathrm{d}\boldsymbol{n}(\boldsymbol{v})=v^{\alpha}\partial_{\alpha}\boldsymbol{n}=-v^{\alpha}b^{\beta}{}_{\alpha}\boldsymbol{r}_{\beta}$. 定义 $W:=-\mathrm{d}\boldsymbol{n}:T_{\boldsymbol{r}(u_{0})}S\to{}T_{\boldsymbol{r}(u_{0})}S$, 称为曲面的 Weingarten 变换 (形状算子); 在自然基 $\{\boldsymbol{r}_{1},\boldsymbol{r}_{2}\}$ 下其系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$, 其中 $(g^{\alpha\beta})$ 是 $(g_{\alpha\beta})$ 的逆矩阵.

> **推导 2.7.1 (Christoffel 符号由第一基本形式确定)**
> 
> 因 $\{\boldsymbol{r}_{1},\boldsymbol{r}_{2},\boldsymbol{n}\}$ 是 $E^{3}$ 的基, 二阶偏导可分解为 $\boldsymbol{r}_{\alpha\beta}=\Gamma^{\gamma}{}_{\alpha\beta}\boldsymbol{r}_{\gamma}+b_{\alpha\beta}\boldsymbol{n}$. 记第一类 Christoffel 符号 $\Gamma_{\alpha\beta\tau}:=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{r}_{\tau}\rang$, 则 $\Gamma_{\alpha\beta\tau}=g_{\gamma\tau}\Gamma^{\gamma}{}_{\alpha\beta}$, 且由 $\partial_{\varepsilon}g_{\alpha\beta}=\Gamma_{\alpha\varepsilon\beta}+\Gamma_{\beta\varepsilon\alpha}$ 轮换指标求得 $\Gamma_{\alpha\beta\varepsilon}=\frac{1}{2}(\partial_{\alpha}g_{\beta\varepsilon}+\partial_{\beta}g_{\alpha\varepsilon}-\partial_{\varepsilon}g_{\alpha\beta})$, 提升指标得 $\Gamma^{\gamma}{}_{\alpha\beta}=\frac{1}{2}g^{\gamma\varepsilon}(\partial_{\alpha}g_{\beta\varepsilon}+\partial_{\beta}g_{\alpha\varepsilon}-\partial_{\varepsilon}g_{\alpha\beta})$. 右端只含 $g_{\alpha\beta}$ 及其一阶偏导, 故 $\Gamma^{\gamma}{}_{\alpha\beta}$ 完全由第一基本形式确定, 且 $\Gamma^{\gamma}{}_{\alpha\beta}=\Gamma^{\gamma}{}_{\beta\alpha}$.

> **定义 2.7.2 (自然标架的运动方程)**
> 
> 自然标架 $\{\boldsymbol{r};\boldsymbol{r}_{1},\boldsymbol{r}_{2},\boldsymbol{n}\}$ 随参数的运动方程为 $\partial_{\beta}\boldsymbol{r}=\boldsymbol{r}_{\beta}$, $\partial_{\beta}\boldsymbol{r}_{\alpha}=\Gamma^{\gamma}{}_{\alpha\beta}\boldsymbol{r}_{\gamma}+b_{\alpha\beta}\boldsymbol{n}$, $\partial_{\beta}\boldsymbol{n}=-b_{\alpha\beta}g^{\alpha\gamma}\boldsymbol{r}_{\gamma}$. 其中第一式是定义, 第二式是 $\boldsymbol{r}_{\alpha\beta}$ 的分解式, 第三式由 $\lang\partial_{\beta}\boldsymbol{n},\boldsymbol{r}_{\alpha}\rang=-b_{\alpha\beta}$ 与 $(g^{\alpha\beta})=(g_{\alpha\beta})^{-1}$ 而得; 故自然标架的运动完全由第一, 第二基本形式的系数及其一阶偏导决定.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_{1},k_{2}$. 称 $H:=\frac{k_{1}+k_{2}}{2}$ 为该点的平均曲率, 称 $K:=k_{1}k_{2}$ 为该点的总曲率 (Gauss 曲率).

> **命题 3.6.2 (特征方程与 $H,K$)**
> 
> 主曲率 $k_{1},k_{2}$ 是方程 $\det(b_{\alpha\beta}-kg_{\alpha\beta})=0$ 的根, 该方程等价于 $k^{2}-2Hk+K=0$. 于是 $\operatorname{tr}(g^{-1}b)=2H$, $\det(g^{-1}b)=K$.

> **推导 4.1.2 (Gauss 方程与 Codazzi 方程)**
> 
> 把运动方程代入 $\partial_{\gamma}\partial_{\beta}\boldsymbol{r}_{\alpha}=\partial_{\beta}\partial_{\gamma}\boldsymbol{r}_{\alpha}$ 并逐项比较系数, 切向部分给出 Gauss 方程 $\partial_{\gamma}\Gamma^{\delta}{}_{\alpha\beta}-\partial_{\beta}\Gamma^{\delta}{}_{\alpha\gamma}+\Gamma^{\varepsilon}{}_{\alpha\beta}\Gamma^{\delta}{}_{\varepsilon\gamma}-\Gamma^{\varepsilon}{}_{\alpha\gamma}\Gamma^{\delta}{}_{\varepsilon\beta}-b_{\alpha\beta}b^{\delta}{}_{\gamma}+b_{\alpha\gamma}b^{\delta}{}_{\beta}=0$, 法向部分给出 Codazzi 方程 $\partial_{\gamma}b_{\alpha\beta}-\partial_{\beta}b_{\alpha\gamma}+\Gamma^{\varepsilon}{}_{\alpha\beta}b_{\varepsilon\gamma}-\Gamma^{\varepsilon}{}_{\alpha\gamma}b_{\varepsilon\beta}=0$.

## 1.1 (基本量与 Christoffel 符号的两个恒等式)

证明:

(1) $g^{\alpha\beta}g_{\alpha\beta}=2$;

(2) $\frac{\partial\ln\sqrt{g}}{\partial{}u^{\alpha}}=\Gamma^{1}_{1\alpha}+\Gamma^{2}_{2\alpha}$, 其中 $g=\det(g_{\alpha\beta})$.

### 解答 1.1

(1) $g^{\alpha\beta}g_{\alpha\beta}=\sum_{\alpha=1,2}\sum_{\beta=1,2}g^{\alpha\beta}g_{\alpha\beta}=2$. $\blacksquare$

(2) 已知 $g=\det(g_{\alpha\beta})=g_{11}g_{22}-g_{12}^{2}>0$ 与 $\ln\sqrt{g}=\frac{1}{2}\ln{}g$, $\frac{\partial\ln\sqrt{g}}{\partial{}u^{\alpha}}=\frac{1}{2g}\frac{\partial{}g}{\partial{}u^{\alpha}}$, 则对 $g$ 求偏导: $\frac{\partial{}g}{\partial{}u^{\alpha}}=g_{22}\partial_{\alpha}g_{11}-2g_{12}\partial_{\alpha}g_{12}+g_{11}\partial_{\alpha}g_{22}$. 又 $(g^{\alpha\beta})$ 是 $(g_{\alpha\beta})$ 的逆矩阵, 对 $2\times2$ 情形 $g^{11}=\frac{g_{22}}{g}$, $g^{12}=-\frac{g_{12}}{g}$, $g^{22}=\frac{g_{11}}{g}$, 故 $\frac{1}{2}g^{\xi\beta}\partial_{\alpha}g_{\xi\beta}=\frac{1}{2}(g^{11}\partial_{\alpha}g_{11}+2g^{12}\partial_{\alpha}g_{12}+g^{22}\partial_{\alpha}g_{22})=\frac{g_{22}\partial_{\alpha}g_{11}-2g_{12}\partial_{\alpha}g_{12}+g_{11}\partial_{\alpha}g_{22}}{2g}=\frac{1}{2g}\frac{\partial{}g}{\partial{}u^{\alpha}}$. 于是 $\frac{\partial\ln\sqrt{g}}{\partial{}u^{\alpha}}=\frac{1}{2}g^{\xi\beta}\partial_{\alpha}g_{\xi\beta}$. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 中的 $\partial_{\alpha}g_{\xi\beta}=\Gamma_{\xi\alpha\beta}+\Gamma_{\beta\alpha\xi}$ 与 $\Gamma_{\alpha\beta\tau}=g_{\gamma\tau}\Gamma^{\gamma}{}_{\alpha\beta}$, $\frac{1}{2}g^{\xi\beta}\partial_{\alpha}g_{\xi\beta}=\frac{1}{2}(g^{\xi\beta}\Gamma_{\xi\alpha\beta}+g^{\xi\beta}\Gamma_{\beta\alpha\xi})=\frac{1}{2}(2\Gamma^{\beta}{}_{\alpha\beta})=\Gamma^{1}{}_{1\alpha}+\Gamma^{2}{}_{2\alpha}$. $\blacksquare$

## 1.2 (参数变换下第一, 第二基本形式与 Christoffel 符号的变换规律)

设曲面 $S:\boldsymbol{r}(u^{1},u^{2})$ 有参数变换 $u^{\alpha}=u^{\alpha}(\tilde{u}^{1},\tilde{u}^{2})$, $\alpha=1,2$. 记 $a^{\alpha}_{i}=\frac{\partial{}u^{\alpha}}{\partial\tilde{u}^{i}}$, $\tilde{a}^{i}_{\alpha}=\frac{\partial\tilde{u}^{i}}{\partial{}u^{\alpha}}$, $(1\le\alpha,i\le2)$, $S$ 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下的第一, 第二基本形式的系数为 $\tilde{g}_{ij}$, $\tilde{b}_{ij}$, 证明:

(1) $\tilde{g}_{ij}=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$, $\tilde{b}_{ij}=b_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$, $g^{\alpha\beta}=\tilde{g}^{ij}a^{\alpha}_{i}a^{\beta}_{j}$;

(2) $\tilde\Gamma^{k}_{ij}=\Gamma^{\gamma}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\frac{\partial{}a^{\alpha}_{i}}{\partial\tilde{u}^{j}}\tilde{a}^{k}_{\alpha}$.

### 解答 1.2

(1) 由链式法则与**定义 2.7.2 (自然标架的运动方程)** 的第一式 $\partial_{\alpha}\boldsymbol{r}=\boldsymbol{r}_{\alpha}$, $\boldsymbol{r}_{\tilde{u}^{i}}=\frac{\partial{}u^{\alpha}}{\partial\tilde{u}^{i}}\boldsymbol{r}_{\alpha}=a^{\alpha}_{i}\boldsymbol{r}_{\alpha}$. 由**定义 2.3.1 (第一基本形式)** 中 $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$, $\tilde{g}_{ij}=\lang\boldsymbol{r}_{\tilde{u}^{i}},\boldsymbol{r}_{\tilde{u}^{j}}\rang=a^{\alpha}_{i}a^{\beta}_{j}\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$. $\blacksquare$ 再对 $\tilde{u}^{j}$ 求偏导, 用乘积法则与链式法则: $\boldsymbol{r}_{\tilde{u}^{i}\tilde{u}^{j}}=\frac{\partial}{\partial\tilde{u}^{j}}(a^{\alpha}_{i}\boldsymbol{r}_{\alpha})=\frac{\partial{}a^{\alpha}_{i}}{\partial\tilde{u}^{j}}\boldsymbol{r}_{\alpha}+a^{\alpha}_{i}a^{\beta}_{j}\partial_{\beta}\boldsymbol{r}_{\alpha}$, 代入**定义 2.7.2 (自然标架的运动方程)** 的第二式 $\partial_{\beta}\boldsymbol{r}_{\alpha}=\Gamma^{\gamma}{}_{\alpha\beta}\boldsymbol{r}_{\gamma}+b_{\alpha\beta}\boldsymbol{n}$:

$$
\boldsymbol{r}_{\tilde{u}^{i}\tilde{u}^{j}}=(\frac{\partial{}a^{\gamma}_{i}}{\partial\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})\boldsymbol{r}_{\gamma}+a^{\alpha}_{i}a^{\beta}_{j}b_{\alpha\beta}\boldsymbol{n}.\tag{1.2-1}
$$

因 $\lang\boldsymbol{r}_{\gamma},\boldsymbol{n}\rang=0$, 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下用同一个单位法向 $\boldsymbol{n}$ 计算第二基本形式 (**定义 2.5.2 (第二基本形式)**) 得 $\tilde{b}_{ij}=\lang\boldsymbol{r}_{\tilde{u}^{i}\tilde{u}^{j}},\boldsymbol{n}\rang=a^{\alpha}_{i}a^{\beta}_{j}b_{\alpha\beta}$. $\blacksquare$ 最后算 $g^{\alpha\beta}$. 由 $\frac{\partial{}u^{\alpha}}{\partial\tilde{u}^{i}}\frac{\partial\tilde{u}^{i}}{\partial{}u^{\beta}}=\delta^{\alpha}{}_{\beta}$ 得 $a^{\alpha}_{i}\tilde{a}^{i}_{\beta}=\delta^{\alpha}{}_{\beta}$, $\tilde{a}^{i}_{\alpha}a^{\alpha}_{j}=\delta^{i}{}_{j}$, 即 $A\tilde{A}=I_{2}$ 与 $\tilde{A}A=I_{2}$, 其中 $A=(a^{\alpha}_{i})$, $\tilde{A}=(\tilde{a}^{i}_{\alpha})$; 故 $\tilde{A}=A^{-1}$. 已证的 $\tilde{g}_{ij}=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$ 即矩阵等式 $\tilde{G}=A^{\top}GA$, 于是 $\tilde{G}^{-1}=\tilde{A}G^{-1}\tilde{A}^{\top}$. 两边左乘 $A$ 右乘 $A^{\top}$ 并用 $A\tilde{A}=I_{2}$ 得 $G^{-1}=A\tilde{G}^{-1}A^{\top}$, 即 $g^{\alpha\beta}=\tilde{g}^{ij}a^{\alpha}_{i}a^{\beta}_{j}$. $\blacksquare$

(2) 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 中 $\Gamma^{\gamma}{}_{\alpha\beta}g_{\gamma\tau}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{r}_{\tau}\rang$, 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下 $\tilde\Gamma^{k}_{ij}\tilde{g}_{k\ell}=\lang\boldsymbol{r}_{\tilde{u}^{i}\tilde{u}^{j}},\boldsymbol{r}_{\tilde{u}^{\ell}}\rang$. 把 (1.2-1) 与 $\boldsymbol{r}_{\tilde{u}^{\ell}}=a^{\sigma}_{\ell}\boldsymbol{r}_{\sigma}$ 代入右端, 用 $\lang\boldsymbol{r}_{\gamma},\boldsymbol{r}_{\sigma}\rang=g_{\gamma\sigma}$: $\lang\boldsymbol{r}_{\tilde{u}^{i}\tilde{u}^{j}},\boldsymbol{r}_{\tilde{u}^{\ell}}\rang=(\frac{\partial{}a^{\gamma}_{i}}{\partial\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})a^{\sigma}_{\ell}g_{\gamma\sigma}$. 又由 (1) $\tilde{g}_{k\ell}=g_{\alpha\beta}a^{\alpha}_{k}a^{\beta}_{\ell}$, 故 $\tilde\Gamma^{k}_{ij}g_{\alpha\beta}a^{\alpha}_{k}a^{\beta}_{\ell}=(\frac{\partial{}a^{\gamma}_{i}}{\partial\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})g_{\gamma\sigma}a^{\sigma}_{\ell}$. 两边乘 $\tilde{a}^{\ell}_{\theta}$ 并对 $\ell$ 求和, 用 $a^{\beta}_{\ell}\tilde{a}^{\ell}_{\theta}=\delta^{\beta}{}_{\theta}$ 与 $a^{\sigma}_{\ell}\tilde{a}^{\ell}_{\theta}=\delta^{\sigma}{}_{\theta}$: $\tilde\Gamma^{k}_{ij}g_{\alpha\beta}a^{\alpha}_{k}\delta^{\beta}{}_{\theta}=(\frac{\partial{}a^{\gamma}_{i}}{\partial\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})g_{\gamma\theta}$, 即 $g_{\alpha\theta}(a^{\alpha}_{k}\tilde\Gamma^{k}_{ij})=(\frac{\partial{}a^{\gamma}_{i}}{\partial\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\gamma}{}_{\alpha\beta})g_{\gamma\theta}$. 两边乘 $g^{\theta\rho}$ 并对 $\theta$ 求和, 用 $g_{\alpha\theta}g^{\theta\rho}=\delta^{\rho}{}_{\alpha}$, $g_{\gamma\theta}g^{\theta\rho}=\delta^{\rho}{}_{\gamma}$: $a^{\rho}_{k}\tilde\Gamma^{k}_{ij}=\frac{\partial{}a^{\rho}_{i}}{\partial\tilde{u}^{j}}+a^{\alpha}_{i}a^{\beta}_{j}\Gamma^{\rho}{}_{\alpha\beta}$. 两边再乘 $\tilde{a}^{m}_{\rho}$ 并对 $\rho$ 求和, 用 $\tilde{a}^{m}_{\rho}a^{\rho}_{k}=\delta^{m}{}_{k}$, 并把哑指标 $m,\rho$ 改记为 $k,\gamma$: $\tilde\Gamma^{k}_{ij}=\Gamma^{\gamma}{}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\frac{\partial{}a^{\gamma}_{i}}{\partial\tilde{u}^{j}}\tilde{a}^{k}_{\gamma}=\Gamma^{\gamma}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\frac{\partial{}a^{\alpha}_{i}}{\partial\tilde{u}^{j}}\tilde{a}^{k}_{\alpha}$. $\blacksquare$

## 1.3 (平均曲率的张量表达式)

证明: 平均曲率 $H=\frac{1}{2}b_{\alpha\beta}g^{\beta\alpha}$.

### 解答 1.3

由**定义 2.6.1 (Weingarten 变换/形状算子)**, $W$ 在自然基下的系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$, 即 $g^{-1}b$; 其迹为 $\operatorname{tr}(g^{-1}b)=b^{\gamma}{}_{\gamma}=b_{\gamma\xi}g^{\xi\gamma}=b_{\alpha\beta}g^{\beta\alpha}$. 又由**命题 3.6.2 (特征方程与 $H,K$)**, $\operatorname{tr}(g^{-1}b)=k_{1}+k_{2}=2H$ (**定义 3.6.1 (平均曲率与总曲率)**), 故 $H=\frac{1}{2}\operatorname{tr}(g^{-1}b)=\frac{1}{2}b_{\alpha\beta}g^{\beta\alpha}$. $\blacksquare$

## 1.4 (第一基本形式为 $\mathrm{d}u^{2}+\rho^{2}\mathrm{d}v^{2}$ 的曲面的 Christoffel 符号)

已知曲面的第一基本形式 $\mathrm{I}=\mathrm{d}u^{2}+\rho^{2}(u,v)\mathrm{d}v^{2}$, 求它的 Christoffel 符号.

### 解答 1.4

由**定义 2.3.1 (第一基本形式)**, $g_{11}=1$, $g_{12}=0$, $g_{22}=\rho^{2}$; 由**定义 2.6.1 (Weingarten 变换/形状算子)** 的约定, 逆矩阵为 $g^{11}=1$, $g^{12}=0$, $g^{22}=\frac{1}{\rho^{2}}$. 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式 $\Gamma^{\gamma}{}_{\alpha\beta}=\frac{1}{2}g^{\gamma\varepsilon}(\partial_{\alpha}g_{\beta\varepsilon}+\partial_{\beta}g_{\alpha\varepsilon}-\partial_{\varepsilon}g_{\alpha\beta})$, 只需知道 $g_{\alpha\beta}$ 的一阶偏导: $\partial_{1}g_{11}=\partial_{2}g_{11}=0$, $\partial_{\alpha}g_{12}=0$, $\partial_{1}g_{22}=2\rho\rho_{u}$, $\partial_{2}g_{22}=2\rho\rho_{v}$. 含 $\gamma=1$ 的三个符号: $\Gamma^{1}{}_{11}=\frac{1}{2}g^{11}(\partial_{1}g_{11}+\partial_{1}g_{11}-\partial_{1}g_{11})=0$, $\Gamma^{1}{}_{12}=\Gamma^{1}{}_{21}=\frac{1}{2}g^{11}(\partial_{1}g_{21}+\partial_{2}g_{11}-\partial_{1}g_{12})=0$, $\Gamma^{1}{}_{22}=\frac{1}{2}g^{11}(\partial_{2}g_{21}+\partial_{2}g_{21}-\partial_{1}g_{22})=\frac{1}{2}(0-2\rho\rho_{u})=-\rho\rho_{u}$. $\blacksquare$ 含 $\gamma=2$ 的三个符号: $\Gamma^{2}{}_{11}=\frac{1}{2}g^{22}(2\partial_{1}g_{12}-\partial_{2}g_{11})=0$, $\Gamma^{2}{}_{12}=\Gamma^{2}{}_{21}=\frac{1}{2}g^{22}(\partial_{1}g_{22}+\partial_{2}g_{12}-\partial_{2}g_{12})=\frac{1}{2\rho^{2}}\cdot2\rho\rho_{u}=\frac{\rho_{u}}{\rho}$, $\Gamma^{2}{}_{22}=\frac{1}{2}g^{22}(\partial_{2}g_{22}+\partial_{2}g_{22}-\partial_{2}g_{22})=\frac{1}{2\rho^{2}}\cdot2\rho\rho_{v}=\frac{\rho_{v}}{\rho}$. $\blacksquare$

## 1.5 (曲面 $z=f(x,y)$ 的 Christoffel 符号)

求曲面 $z=f(x,y)$ 的 Christoffel 符号.

### 解答 1.5

取参数 $(u,v)=(x,y)$ 与 $\boldsymbol{r}(u,v)=(u,v,f(u,v))$, 记 $p:=f_{u}$, $q:=f_{v}$, $r_{0}:=f_{uu}$, $s_{0}:=f_{uv}$, $t_{0}:=f_{vv}$. 则 $\boldsymbol{r}_{1}=(1,0,p)$, $\boldsymbol{r}_{2}=(0,1,q)$, 由**定义 2.3.1 (第一基本形式)**, $g_{11}=1+p^{2}$, $g_{12}=pq$, $g_{22}=1+q^{2}$, $g=\det(g_{\alpha\beta})=(1+p^{2})(1+q^{2})-p^{2}q^{2}=1+p^{2}+q^{2}=:W^{2}$. 由**定义 2.6.1 (Weingarten 变换/形状算子)** 的约定, $g^{11}=\frac{g_{22}}{g}=\frac{1+q^{2}}{W^{2}}$, $g^{12}=-\frac{g_{12}}{g}=-\frac{pq}{W^{2}}$, $g^{22}=\frac{g_{11}}{g}=\frac{1+p^{2}}{W^{2}}$. 一阶偏导为 $\partial_{1}g_{11}=2pr_{0}$, $\partial_{2}g_{11}=2ps_{0}$, $\partial_{1}g_{12}=r_{0}q+ps_{0}$, $\partial_{2}g_{12}=s_{0}q+pt_{0}$, $\partial_{1}g_{22}=2qs_{0}$, $\partial_{2}g_{22}=2qt_{0}$. 按**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的公式 $\Gamma^{\gamma}{}_{\alpha\beta}=\frac{1}{2}g^{\gamma\varepsilon}(\partial_{\alpha}g_{\beta\varepsilon}+\partial_{\beta}g_{\alpha\varepsilon}-\partial_{\varepsilon}g_{\alpha\beta})$ 逐个计算. $\gamma=1$, $\alpha=\beta=1$: $\Gamma^{1}{}_{11}=\frac{1}{2}g^{11}\partial_{1}g_{11}+\frac{1}{2}g^{12}(2\partial_{1}g_{12}-\partial_{2}g_{11})=\frac{1}{W^{2}}[(1+q^{2})pr_{0}-pq(r_{0}q+ps_{0}-ps_{0})]=\frac{pr_{0}}{W^{2}}$. $\blacksquare$ $\gamma=1$, $\alpha=1$, $\beta=2$ (对称地 $\Gamma^{1}{}_{21}=\Gamma^{1}{}_{12}$): $\Gamma^{1}{}_{12}=\frac{1}{2}g^{11}(\partial_{1}g_{21}+\partial_{2}g_{11}-\partial_{1}g_{12})+\frac{1}{2}g^{12}(\partial_{1}g_{22})=\frac{1}{W^{2}}[(1+q^{2})ps_{0}-pq\cdot{}qs_{0}]=\frac{ps_{0}}{W^{2}}$. $\blacksquare$ $\gamma=1$, $\alpha=\beta=2$: $\Gamma^{1}{}_{22}=\frac{1}{2}g^{11}(2\partial_{2}g_{21}-\partial_{1}g_{22})+\frac{1}{2}g^{12}\partial_{2}g_{22}=\frac{1}{W^{2}}[(1+q^{2})(s_{0}q+pt_{0}-qs_{0})-pq\cdot{}qt_{0}]=\frac{pt_{0}}{W^{2}}$. $\blacksquare$ $\gamma=2$, $\alpha=\beta=1$: $\Gamma^{2}{}_{11}=\frac{1}{2}g^{21}\partial_{1}g_{11}+\frac{1}{2}g^{22}(2\partial_{1}g_{12}-\partial_{2}g_{11})=\frac{1}{W^{2}}[-pq\cdot{}pr_{0}+(1+p^{2})(r_{0}q+ps_{0}-ps_{0})]=\frac{qr_{0}}{W^{2}}$. $\blacksquare$ $\gamma=2$, $\alpha=1$, $\beta=2$ (对称地 $\Gamma^{2}{}_{21}=\Gamma^{2}{}_{12}$): $\Gamma^{2}{}_{12}=\frac{1}{2}g^{21}(\partial_{1}g_{21}+\partial_{2}g_{11}-\partial_{1}g_{12})+\frac{1}{2}g^{22}\partial_{1}g_{22}=\frac{1}{W^{2}}[-pq\cdot{}ps_{0}+(1+p^{2})qs_{0}]=\frac{qs_{0}}{W^{2}}$. $\blacksquare$ $\gamma=2$, $\alpha=\beta=2$: $\Gamma^{2}{}_{22}=\frac{1}{2}g^{21}(2\partial_{2}g_{21}-\partial_{1}g_{22})+\frac{1}{2}g^{22}\partial_{2}g_{22}=\frac{1}{W^{2}}[-pq(s_{0}q+pt_{0}-qs_{0})+(1+p^{2})qt_{0}]=\frac{qt_{0}}{W^{2}}$. $\blacksquare$

## 2 (Codazzi 方程两种形式的等价性)

证明: 对任意 $\alpha,\beta,\gamma$,

$$
\frac{\partial{}b_{\alpha\beta}}{\partial{}u^{\gamma}}-\frac{\partial{}b_{\alpha\gamma}}{\partial{}u^{\beta}}+\Gamma^{\xi}_{\alpha\beta}b_{\xi\gamma}-\Gamma^{\xi}_{\alpha\gamma}b_{\xi\beta}=0\tag{2-1}
$$

等价于对任意 $\alpha,\beta,\xi$,

$$
\frac{\partial{}b^{\xi}_{\alpha}}{\partial{}u^{\beta}}-\frac{\partial{}b^{\xi}_{\beta}}{\partial{}u^{\alpha}}+b^{\gamma}_{\alpha}\Gamma^{\xi}_{\gamma\beta}-b^{\gamma}_{\beta}\Gamma^{\xi}_{\gamma\alpha}=0.\tag{2-2}
$$

### 解答 2

取 $A_{\gamma\alpha\beta}:=\partial_{\gamma}b_{\alpha\beta}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\sigma\beta}-\Gamma^{\sigma}{}_{\beta\gamma}b_{\alpha\sigma}$ 作缩写, 由**推导 2.7.1 (Christoffel 符号由第一基本形式确定)** 的 $\Gamma^{\sigma}{}_{\gamma\alpha}=\Gamma^{\sigma}{}_{\alpha\gamma}$ 与**定义 2.5.2 (第二基本形式)** 的 $b_{\alpha\beta}=b_{\beta\alpha}$, $A_{\gamma\alpha\beta}-A_{\beta\gamma\alpha}=\partial_{\gamma}b_{\alpha\beta}-\partial_{\beta}b_{\alpha\gamma}+\Gamma^{\sigma}{}_{\alpha\beta}b_{\sigma\gamma}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\sigma\beta}$, 右端即 (2-1) 的左端; 又 $A_{\gamma\beta\alpha}=\partial_{\gamma}b_{\beta\alpha}-\Gamma^{\sigma}{}_{\beta\gamma}b_{\sigma\alpha}-\Gamma^{\sigma}{}_{\alpha\gamma}b_{\beta\sigma}=A_{\gamma\alpha\beta}$, 即 $A$ 关于后两个下标恒对称; 故 (2-1) 等价于 $A$ 关于第一, 第三个下标对称. 再对 $g^{\tau\xi}g_{\xi\nu}=\delta^{\tau}{}_{\nu}$ 求 $\partial_{\beta}$, 用 $\partial_{\beta}g_{\xi\nu}=\Gamma_{\xi\beta\nu}+\Gamma_{\nu\beta\xi}=g_{\sigma\nu}\Gamma^{\sigma}{}_{\xi\beta}+g_{\sigma\xi}\Gamma^{\sigma}{}_{\nu\beta}$, 两边乘 $g^{\nu\lambda}$ 得 $\partial_{\beta}g^{\tau\lambda}=-g^{\tau\xi}\Gamma^{\lambda}{}_{\xi\beta}-g^{\lambda\nu}\Gamma^{\tau}{}_{\nu\beta}$; 由**定义 2.6.1 (Weingarten 变换/形状算子)** 的 $b^{\xi}{}_{\alpha}=b_{\alpha\tau}g^{\tau\xi}$ 与乘积法则, $\partial_{\beta}b^{\xi}{}_{\alpha}=g^{\tau\xi}\partial_{\beta}b_{\alpha\tau}+b_{\alpha\tau}\partial_{\beta}g^{\tau\xi}=g^{\tau\xi}\partial_{\beta}b_{\alpha\tau}-b^{\sigma}{}_{\alpha}\Gamma^{\xi}{}_{\sigma\beta}-g^{\xi\sigma}b_{\alpha\tau}\Gamma^{\tau}{}_{\sigma\beta}$, 该式右端第二项与 $b^{\sigma}{}_{\alpha}\Gamma^{\xi}{}_{\sigma\beta}$ 相消, 再把 $b^{\xi}{}_{\sigma}\Gamma^{\sigma}{}_{\alpha\beta}=g^{\xi\tau}b_{\sigma\tau}\Gamma^{\sigma}{}_{\alpha\beta}$ 并入, 余下各项统一提出 $g^{\xi\tau}$, 其中末项用 $\Gamma^{\sigma}{}_{\tau\beta}=\Gamma^{\sigma}{}_{\beta\tau}$ 并对哑指标改名, 得 $\partial_{\beta}b^{\xi}{}_{\alpha}+b^{\sigma}{}_{\alpha}\Gamma^{\xi}{}_{\sigma\beta}-b^{\xi}{}_{\sigma}\Gamma^{\sigma}{}_{\alpha\beta}=g^{\xi\tau}(\partial_{\beta}b_{\alpha\tau}-\Gamma^{\sigma}{}_{\alpha\beta}b_{\sigma\tau}-\Gamma^{\sigma}{}_{\tau\beta}b_{\alpha\sigma})=g^{\xi\tau}A_{\beta\alpha\tau}$; 故 (2-2) 的左端是两个 $\xi$ 相同, 下标对调的量之差 $\frac{\partial{}b^{\xi}{}_{\alpha}}{\partial{}u^{\beta}}-\frac{\partial{}b^{\xi}{}_{\beta}}{\partial{}u^{\alpha}}+b^{\gamma}{}_{\alpha}\Gamma^{\xi}{}_{\gamma\beta}-b^{\gamma}{}_{\beta}\Gamma^{\xi}{}_{\gamma\alpha}=g^{\xi\tau}(A_{\beta\alpha\tau}-A_{\alpha\beta\tau})$, $g^{\xi\tau}$ 可逆, 故 (2-2) 等价于 $A$ 关于前两个下标对称. 最后, 已知 $A$ 关于后两个下标恒对称, 故 (2-1) 与 (2-2) 等价. $\blacksquare$
