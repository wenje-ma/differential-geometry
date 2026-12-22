# week6

## 1.1 (基本量与 Christoffel 符号的两个恒等式)

证明:

(1) $g^{\alpha\beta}g_{\alpha\beta}=2$;

(2) $\frac{\partial\ln\sqrt{g}}{\partial{}u^{\alpha}}=\Gamma^{1}_{1\alpha}+\Gamma^{2}_{2\alpha}$, 其中 $g=\det(g_{\alpha\beta})$.

## 思路

(1) $g^{\alpha\beta}g_{\beta\gamma}=\delta^{\alpha}_{\gamma}$, 求和 $g^{\alpha\beta}g_{\alpha\beta}=\delta^{\alpha}_{\alpha}=2$ (二维).

(2) 由行列式求导公式 $\partial_\alpha g=g\,g^{\beta\gamma}\partial_\alpha g_{\beta\gamma}$; 而 Christoffel 符号 $\Gamma^{\xi}_{\beta\alpha}=\frac12 g^{\xi\eta}(\partial_\beta g_{\eta\alpha}+\partial_\alpha g_{\beta\eta}-\partial_\eta g_{\beta\alpha})$, 缩并 $\Gamma^{\xi}_{\xi\alpha}=\frac12 g^{\beta\gamma}\partial_\alpha g_{\beta\gamma}$; 代入即 $\partial_\alpha\ln\sqrt g=\frac12 g^{\beta\gamma}\partial_\alpha g_{\beta\gamma}=\Gamma^{\xi}_{\xi\alpha}$, 写开即 $\Gamma^{1}_{1\alpha}+\Gamma^{2}_{2\alpha}$.

## 1.2 (参数变换下第一, 第二基本形式与 Christoffel 符号的变换规律)

设曲面 $S:\boldsymbol{r}(u^{1},u^{2})$ 有参数变换 $u^{\alpha}=u^{\alpha}(\tilde{u}^{1},\tilde{u}^{2})$, $\alpha=1,2$. 记 $a^{\alpha}_{i}=\frac{\partial{}u^{\alpha}}{\partial\tilde{u}^{i}}$, $\tilde{a}^{i}_{\alpha}=\frac{\partial\tilde{u}^{i}}{\partial{}u^{\alpha}}$, $(1\le\alpha,i\le2)$, $S$ 在参数 $(\tilde{u}^{1},\tilde{u}^{2})$ 下的第一, 第二基本形式的系数为 $\tilde{g}_{ij}$, $\tilde{b}_{ij}$, 证明:

(1) $\tilde{g}_{ij}=g_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$, $\tilde{b}_{ij}=b_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}$, $g^{\alpha\beta}=\tilde{g}^{ij}a^{\alpha}_{i}a^{\beta}_{j}$;

(2) $\tilde\Gamma^{k}_{ij}=\Gamma^{\gamma}_{\alpha\beta}a^{\alpha}_{i}a^{\beta}_{j}\tilde{a}^{k}_{\gamma}+\frac{\partial{}a^{\alpha}_{i}}{\partial\tilde{u}^{j}}\tilde{a}^{k}_{\alpha}$.

## 思路

(1) 切向量按链式法则 $\boldsymbol{r}_i=\boldsymbol{r}_\alpha a^\alpha_i$, 内积 $g_{ij}=\lang\boldsymbol{r}_i,\boldsymbol{r}_j\rang$ 直接给出协变二阶张量的变换律; $b_{ij}$ 同理. 逆度量由 $g^{\alpha\beta}g_{\beta\gamma}=\delta^\alpha_\gamma$ 反推, 得逆矩阵的混合变换式.

(2) Christoffel 不是张量: 对 $\boldsymbol{r}_{ij}$ 求二阶偏导, 链式求导多出 $\partial_j a^\alpha_i$ 项; 把 $\boldsymbol{r}_{ij}$ 分解到 $\boldsymbol{r}_\gamma$ 与 $\boldsymbol{n}$ 方向, 切向分量系数即 $\tilde\Gamma^k_{ij}$, 其中原有 $\Gamma$ 项经基变换缩并, 附加项为 $\partial_j a^\alpha_i\,\tilde a^k_\alpha$.

## 1.3 (平均曲率的张量表达式)

证明: 平均曲率 $H=\frac{1}{2}b_{\alpha\beta}g^{\beta\alpha}$.

## 思路

主曲率是 Weingarten 变换 $b^\alpha{}_\beta=g^{\alpha\gamma}b_{\gamma\beta}$ 的特征值, 平均曲率为两主曲率算术平均, 即该变换矩阵迹的一半: $H=\frac12 b^\alpha{}_\alpha=\frac12 g^{\alpha\gamma}b_{\gamma\alpha}$, 指标重命名即题中式子.

## 1.4 (第一基本形式为 $du^{2}+\rho^{2}dv^{2}$ 的曲面的 Christoffel 符号)

已知曲面的第一基本形式 $\mathrm{I}=du^{2}+\rho^{2}(u,v)dv^{2}$, 求它的 Christoffel 符号.

## 思路

此时 $g_{11}=1$, $g_{12}=0$, $g_{22}=\rho^{2}$, 代入正交网 Christoffel 公式 $\Gamma^\alpha_{\beta\gamma}=\frac12 g^{\alpha\delta}(\partial_\beta g_{\gamma\delta}+\partial_\gamma g_{\beta\delta}-\partial_\delta g_{\beta\gamma})$; 非零项为 $\Gamma^{2}_{12}=\Gamma^{2}_{21}=\rho_u/\rho$, $\Gamma^{1}_{22}=-\rho\rho_u$, $\Gamma^{2}_{22}=\rho_v/\rho$, $\Gamma^{1}_{22}$ 中含 $\rho_u$, 其余含 $\rho_v$ 项逐项核对; $g_{11}$ 为常数故 $\Gamma$ 中上标为 $1$ 且第一下标为 $1$ 的项均为零.

## 1.5 (曲面 $z=f(x,y)$ 的 Christoffel 符号)

求曲面 $z=f(x,y)$ 的 Christoffel 符号.

## 思路

先由函数图度量 $g_{11}=1+f_x^{2}$, $g_{12}=f_xf_y$, $g_{22}=1+f_y^{2}$ 算 $\det g=1+f_x^{2}+f_y^{2}=W^{2}$ 与 $g^{\alpha\beta}$; 三阶导只出现在度量一阶偏导中, 即 $g_{\alpha\beta,\gamma}$ 含 $f$ 的二阶、三阶偏导. 代入 Christoffel 公式逐项计算, 六个分量分别用 $f_x,f_y,f_{xx},f_{xy},f_{yy}$ 及 $W$ 表示, 不必强行化简. 可先与 week5 的 $H,K$ 公式核对度量部分一致.

## 2 (Codazzi 方程两种形式的等价性)

证明: 对任意 $\alpha,\beta,\gamma$,

$$
\frac{\partial{}b_{\alpha\beta}}{\partial{}u^{\gamma}}-\frac{\partial{}b_{\alpha\gamma}}{\partial{}u^{\beta}}+\Gamma^{\xi}_{\alpha\beta}b_{\xi\gamma}-\Gamma^{\xi}_{\alpha\gamma}b_{\xi\beta}=0\tag{2-1}
$$

等价于对任意 $\alpha,\beta,\xi$,

$$
\frac{\partial{}b^{\xi}_{\alpha}}{\partial{}u^{\beta}}-\frac{\partial{}b^{\xi}_{\beta}}{\partial{}u^{\alpha}}+b^{\gamma}_{\alpha}\Gamma^{\xi}_{\gamma\beta}-b^{\gamma}_{\beta}\Gamma^{\xi}_{\gamma\alpha}=0.\tag{2-2}
$$

## 思路

(2-1) 是协变张量 $b_{\alpha\beta}$ 的协变旋度: $\nabla_\gamma b_{\alpha\beta}-\nabla_\beta b_{\alpha\gamma}=0$. 用度量逆 $g^{\xi\gamma}$ 把第一指标提升, 得 $b^\xi{}_\alpha=g^{\xi\gamma}b_{\gamma\alpha}$; 求导时 $\partial_\beta g^{\xi\gamma}$ 项与 Christoffel 缩并后, 协变导数改写为 $\partial_\beta b^\xi{}_\alpha+\Gamma^\xi_{\gamma\beta}b^\gamma{}_\alpha-\Gamma^\gamma_{\alpha\beta}b^\xi{}_\gamma$. 把 (2-1) 提升指标后与该式对比, 交换 $\alpha,\gamma$ 缩并关系, 即得 (2-2); 两式只是同一 Codazzi 方程的协变与混合指标写法, 互相经 $g^{\alpha\beta}$ 升降得到.

