# week11

## 1 (不存在紧致的极小正则曲面)

证明: $\mathbf{R}^{3}$ 中不存在紧致极小正则曲面.

## 思路

反设存在紧致极小曲面 $S$, 极小条件 $H\equiv0$. 紧致曲面在 $\mathbf{R}^{3}$ 中可取到距原点最远的点 $q_0$, 该点为椭圆点 ($K>0$, 见下一题), 两主曲率同号. 而 $H=(k_1+k_2)/2=0$ 要求两主曲率互为相反数, 即异号或同为零, 与 $K=k_1k_2>0$ 矛盾. 另一路径: 紧致曲面必有 $H$ 取非零极值点, 极小曲面 $H\equiv0$ 无法容纳最远点处的椭圆结构. 故不存在紧致极小正则曲面.

## 2 (距离函数的最大值点是椭圆点)

设 $S\subset\mathbf{R}^{3}$ 是紧致无边界的正则曲面, 固定 $p_{0}\in\mathbf{R}^{3}\setminus{}S$, 定义光滑函数 $d(q)=\frac12\|q-p_{0}\|^{2}$, $q\in{}S$.

由 $S$ 的紧致性, 存在 $q_{0}\in{}S$, 使对任意 $q\in{}S$ 都有 $d(q_{0})\ge{}d(q)$. 证明: $q_{0}$ 是 $S$ 的椭圆点, 即 $S$ 在 $q_{0}$ 处的 Gauss 曲率满足 $K(q_{0})>0$.

## 思路

$d$ 在 $q_0$ 取极大, 其沿任意切方向 $\boldsymbol{v}$ 的二阶方向导数 $\operatorname{Hess}_d(\boldsymbol{v},\boldsymbol{v})\le0$. 位置向量差 $\boldsymbol{w}=q_0-p_0$, 二阶导分解: 沿曲面切方向, Hessian 的法向部分为 $\lang\boldsymbol{w},D_{\boldsymbol{v}}\boldsymbol{n}\rangle$ 类项; 取法向使 $\boldsymbol{w}$ 与 $\boldsymbol{n}$ 同向 (最远点处径向向外), 则 $\boldsymbol{w}=R\boldsymbol{n}$, 第二基本形式满足 $II(\boldsymbol{v},\boldsymbol{v})=\lang D_{\boldsymbol{v}}\boldsymbol{n},\boldsymbol{v}\rangle R$ 与 Hessian 反号. 极大条件迫使 $II$ 在各方向定号, 两主曲率同号, 故 $K=k_1k_2>0$, $q_0$ 为椭圆点.

## 3 (紧致连通全脐正则曲面是圆球面)

证明紧致连通全脐正则曲面一定是圆球面.

## 思路

全脐点即 $b_{\alpha\beta}=H g_{\alpha\beta}$, 主曲率 $k_1=k_2=H$. 先证 $H$ 为常数: 对 $b_{\alpha\beta}=Hg_{\alpha\beta}$ 用 Codazzi 方程, 协变导数给出 $(\nabla_\gamma H)g_{\alpha\beta}=(\nabla_\beta H)g_{\alpha\gamma}$, 二维下迫使 $\nabla H=0$, 故 $H$ 局部为常数.

常数 $H\ne0$ 时, 位置向量与法向满足 $\boldsymbol{r}+(1/H)\boldsymbol{n}$ 沿切向导数为零 (Weingarten 方程代入), 即该向量为固定点 $\boldsymbol{c}$, 于是 $|\boldsymbol{r}-\boldsymbol{c}|=1/|H|$ 为常数, 曲面落在球面上; 紧致连通曲面落在一球面上且维数为二维, 必为整个球面. $H=0$ 时法向恒定, 为平面, 不可能紧致, 排除.

## 4 (非球面的紧致可定向曲面上 Gauss 曲率变号)

设 $S$ 是 $\mathbf{R}^{3}$ 中紧致连通可定向的正则曲面, 且不同胚于球面. 证明 $S$ 上存在 Gauss 曲率分别为正, 负和零的点.

## 思路

由 Gauss-Bonnet, $\int_S K\,dA=2\pi\chi(S)$; 不同胚于球面的可定向紧致曲面亏格 $g\ge1$, $\chi(S)=2(1-g)\le0$, 积分非正. 紧致曲面必有距原点最远点, 该点 $K>0$ (椭圆点), 故正曲率点存在; 若 $K\ge0$ 且有正点, 积分严格为正, 与 $\chi\le0$ 矛盾, 故必有 $K<0$ 的点. $K$ 在曲面上连续, 从正值点到负值点沿连通曲面上的路径 Intermediate Value 给出 $K=0$ 的点. 三类点同时存在.

## 5 (平均曲率最大与 Gauss 曲率最小不能同时取得)

设 $S\subset\mathbf{R}^{3}$ 是正则曲面, 其 Gauss 曲率 $K$ 处处为正, 且 $S$ 上没有脐点. 选取单位法向, 使平均曲率 $H=\frac{k_{1}+k_{2}}{2}>0$, 其中 $k_{1},k_{2}$ 为主曲率. 证明: 不存在一点 $p\in{}S$, 使得平均曲率 $H$ 在 $p$ 处取得最大值, 同时 Gauss 曲率 $K$ 在 $p$ 处取得最小值.

## 思路

在非脐点处取曲率线网为主方向, 主曲率 $k_1<k_2$. 对 $H=(k_1+k_2)/2$ 与 $K=k_1k_2$ 沿主方向求二阶导数, 用 Codazzi 方程把主曲率的一阶偏导联系起来, 得到 $H$ 的 Laplace 算子与 $K$ 的一阶方向导数之间的不等式 (Hopf 极大值原理型): 在 $H$ 的局部极大点, $\Delta H\le0$, 推得 $K$ 的梯度受 $H$ 二阶结构约束.

反设 $p$ 同时是 $H$ 最大点与 $K$ 最小点: 极大点处 $H$ 的 Hessian 半负定, 极小点处 $K$ 的 Hessian 半正定; 结合 $k_1,k_2$ 异于相等条件 ($k_1\ne k_2$) 与 $K>0$, 两条件在 Codazzi 导出的主曲率微分关系下互相冲突, 即同一主方向上 $H$ 的曲率符号与 $K$ 的曲率符号无法同时满足, 矛盾. 故这样的点不存在.

