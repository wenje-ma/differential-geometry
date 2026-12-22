# week5

## 1 (函数图的 $\mathrm{I},\mathrm{II}$ 与平均, Gauss 曲率)

设 $f:D\subset\mathbb{R}^{2}\to\mathbb{R}$ 是光滑函数, 而且正则曲面 $S:=\{(x,y,f(x,y))\mid(x,y)\in{}D\}$ 是 $f$ 的图. 试确定 $S$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

## 思路

沿用函数图切向量与法向: $g_{11}=1+f_x^{2}$, $g_{12}=f_xf_y$, $g_{22}=1+f_y^{2}$; $b_{\alpha\beta}=f_{\alpha\beta}/W$, $W=\sqrt{1+f_x^{2}+f_y^{2}}$. 先求 $g^{\alpha\beta}=(\det g)^{-1}\begin{pmatrix}g_{22}&-g_{12}\\-g_{12}&g_{11}\end{pmatrix}$, 再由 $H=\frac12 b_{\alpha\beta}g^{\alpha\beta}$, $K=\det(b_{\alpha\beta})/\det(g_{\alpha\beta})$ 代入; 化简后 $K=(f_{xx}f_{yy}-f_{xy}^{2})/W^{4}$, $H=[(1+f_y^{2})f_{xx}-2f_xf_yf_{xy}+(1+f_x^{2})f_{yy}]/(2W^{3})$.

## 2.18 (法曲率为常数的旋转面)

$S$ 由 $x^{2}+y^{2}-f(z)=0$ 给定, $f(0)=0$, $f'(0)\ne0$, 证明 $S$ 在 $(0,0,0)$ 的法曲率为常数.

## 思路

在原点处作隐式曲面 Taylor 展开, $f(z)=f'(0)z+o(z)$, 故曲面在原点邻近近似为 $x^{2}+y^{2}=f'(0)z$, 即椭圆抛物面; 原点是该旋转抛物面的顶点, 两个主曲率相等 (脐点), 各方向法曲率相同. 也可直接用隐式曲面公式在原点代入: 一阶导给出法向, 二阶导在旋转对称下两方向曲率相等, 故法曲率与切方向无关.

## 2.2 (隐函数型曲面的基本量与曲率)

试确定隐函数型曲面 $S:=\{(x,y,z)\mid{}F(x,y,z)=0\}$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

## 思路

设 $\nabla F\ne0$, 单位法向 $\boldsymbol{n}=\nabla F/|\nabla F|$. 在曲面上任取局部参数 $(u,v)$, 切向量满足 $\lang\nabla F,\boldsymbol{r}_\alpha\rang=0$; 二阶方向上对约束求导, 得 $\lang\nabla F,\boldsymbol{r}_{\alpha\beta}\rang=-\lang D^{2}F(\boldsymbol{r}_\alpha,\boldsymbol{r}_\beta),\boldsymbol{n}\rangle$ 类关系, 从而 $b_{\alpha\beta}$ 由 $F$ 的 Hessian 在切平面上的限制给出. 第一基本形式即切向量内积; $H$ 为 Hessian 限制的平均, $K$ 为其行列式与度量行列式之比. 最终可写成 $H$ 与 $K$ 用 $F_x,F_y,F_z$ 及二阶偏导表示的公式.

## 3.27 (平行曲面的曲率)

设曲面 $S:\boldsymbol{r}=\boldsymbol{r}(u,v)$ 上没有抛物点, $\boldsymbol{n}$ 是 $S$ 的法向量; 曲面

$$
S_{\lambda}:\boldsymbol{r}_{\lambda}(u,v)=\boldsymbol{r}(u,v)+\lambda\boldsymbol{n}(u,v)\tag{3.27-1}
$$

(常数 $\lambda$ 充分小) 称为 $S$ 的平行曲面.

(1) 证明 $S$ 与 $S_{\lambda}$ 在对应点的切平面平行;

(2) 可以选取 $S_{\lambda}$ 的单位法向量 $\boldsymbol{n}_{\lambda}$, 使得 $S_{\lambda}$ 的 Gauss 曲率与平均曲率分别为 $K_{\lambda}=\frac{K}{1-2\lambda{}H+\lambda^{2}K}$, $H_{\lambda}=\frac{H-\lambda{}K}{1-2\lambda{}H+\lambda^{2}K}$.

## 思路

(1) $\boldsymbol{r}_{\lambda\alpha}=\boldsymbol{r}_\alpha+\lambda\boldsymbol{n}_\alpha$, 而 $\boldsymbol{n}_\alpha$ 沿切平面方向 (Weingarten 变换), 故 $\boldsymbol{r}_{\lambda\alpha}$ 仍在原切平面内, 两切平面平行.

(2) 平行曲面的主曲率为 $k_i^{(\lambda)}=k_i/(1-\lambda k_i)$: 沿主方向, 法向变化 $\boldsymbol{n}_\alpha=-k_i\boldsymbol{r}_\alpha$, 代入 $\boldsymbol{r}_{\lambda\alpha}$ 得缩放因子 $1-\lambda k_i$. 于是 $K_\lambda=k_1^{(\lambda)}k_2^{(\lambda)}=k_1k_2/[(1-\lambda k_1)(1-\lambda k_2)]$, $H_\lambda=\frac12(k_1^{(\lambda)}+k_2^{(\lambda)})$; 分母展开为 $1-2\lambda H+\lambda^{2}K$, 分子分别化简即题中两式. 无抛物点条件保证 $1-\lambda k_i\ne0$.

## 4.35 (Scherk 曲面的唯一性)

若曲面 $z=f(x)+g(y)$ 是极小曲面, 证明除相差一个常数外它可以写成 $\frac{1}{a}\ln\frac{\cos{}ay}{\cos{}ax}$, 这个曲面称为 Scherk 曲面.

## 思路

极小曲面方程 $H=0$ 对函数图化为 $(1+g'^{2})f''+(1+f'^{2})g''=0$. 代入 $z=f(x)+g(y)$, 方程拆为只含 $x$ 与只含 $y$ 的两项, 各自必须等于同一常数: $f''/(1+f'^{2})=-a^{2}$, $g''/(1+g'^{2})=a^{2}$. 积分得 $f'=-\tan ax$, $g'=\tan ay$, 再积出 $f=-\frac1a\ln\cos ax$, $g=\frac1a\ln\cos ay$, 相加即 Scherk 曲面; 常数 $a=0$ 时退化为平面.

## 4.36 (直纹极小曲面与正螺面)

证明正螺面 $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$ 是极小曲面; 并证明直纹极小曲面是平面或正螺面.

## 思路

先算正螺面的 $g_{\alpha\beta}$ 与 $b_{\alpha\beta}$, 得 $g_{11}=1$, $g_{12}=0$, $g_{22}=u^{2}+b^{2}$, $b_{11}=b_{22}=0$, $b_{12}=-b/\sqrt{u^{2}+b^{2}}$; 由 $H=\frac12 b_{\alpha\beta}g^{\alpha\beta}=0$ 得极小.

一般直纹面写成 $\boldsymbol{r}(u,v)=\boldsymbol{c}(v)+u\boldsymbol{l}(v)$, $|\boldsymbol{l}|=1$; 极小条件 $H=0$ 代入其度量与二阶形式, 沿直母线方向的法曲率要求 $b_{11}=0$, 余下条件迫使导线 $\boldsymbol{c}$ 的曲率方向与腰曲线条件成立. 分类: 母线方向不变时为平面; 母线方向转动且导线为螺旋线时为正螺面, 其余直纹面不满足极小方程.

## 5 (曲面的面积与 Gauss 曲率的面积比)

设 $S$ 是参数曲面片 $\boldsymbol{r}:D\to\mathbb{R}^{3}$, $(u,v)\mapsto\boldsymbol{r}(u,v)$.

(1) 定义参数曲面片 $S$ 的面积为 $\mathrm{Area}(S):=\int_{D}|\boldsymbol{r}_u\times\boldsymbol{r}_v|du\,dv=\int_{D}\sqrt{g_{11}g_{22}-g_{12}^{2}}\,du\,dv$. 试证明面积的定义与参数选取无关.

(2) 设 $p_0=\boldsymbol{r}(u_0,v_0)$ 是参数曲面片上的一点, 且 Gauss 曲率 $K(p_0)>0$. 考虑参数区域 $D$ 中 $(u_0,v_0)$ 的球形开邻域 $B_{\delta}(u_0,v_0):=\{(u,v)\mid\sqrt{(u-u_0)^{2}+(v-v_0)^{2}}<\delta\}$. 试证明当 $\delta$ 充分小时, $\tilde{\boldsymbol{r}}=g\circ\boldsymbol{r}:B_{\delta}(u_0,v_0)\to\mathbb{R}^{3}$, $(u,v)\mapsto\boldsymbol{n}(u,v)$ 是参数曲面片, 即单位球面 $S^{2}(1)$ 在点 $\boldsymbol{n}(u_0,v_0)$ 附近的参数化, 其中 $g$ 和 $\boldsymbol{n}$ 分别是参数曲面片 $S$ 的 Gauss 映射和单位法向量. 进一步证明 $K(p_0)=\lim_{\delta\to0}\frac{\mathrm{Area}(\tilde{\boldsymbol{r}}(B_{\delta}(u_0,v_0)))}{\mathrm{Area}(\boldsymbol{r}(B_{\delta}(u_0,v_0)))}$.

## 思路

(1) 作参数代换 $(u,v)\mapsto(\tilde u,\tilde v)$, 面积元按 Jacobi 行列式变换: $|\boldsymbol{r}_u\wedge\boldsymbol{r}_v|du\,dv=|\boldsymbol{r}_{\tilde u}\wedge\boldsymbol{r}_{\tilde v}|\,|\frac{\partial(\tilde u,\tilde v)}{\partial(u,v)}|d\tilde u\,d\tilde v$; 积分变量代换公式抵消行列式, 故面积与参数无关.

(2) Gauss 映射的切向量 $\boldsymbol{n}_\alpha=-b_\alpha^{\beta}\boldsymbol{r}_\beta$, 其外积模长 $|\boldsymbol{n}_u\wedge\boldsymbol{n}_v|=|K|\,|\boldsymbol{r}_u\wedge\boldsymbol{r}_v|$; $K(p_0)>0$ 时该外积非零, 故 Gauss 映射在邻近为局部微分同胚, 是球面参数化. 面积比的极限即两面积元之比, $\lim_{\delta\to0}\mathrm{Area}(\tilde r)/\mathrm{Area}(r)=|\boldsymbol{n}_u\wedge\boldsymbol{n}_v|/|\boldsymbol{r}_u\wedge\boldsymbol{r}_v|=K$.

