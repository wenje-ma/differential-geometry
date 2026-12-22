# week8

## 1 (链式法则)

设 $S$, $S'$ 和 $S''$ 为曲面片, 且 $\phi:S\to{}S'$ 和 $\psi:S'\to{}S''$ 为光滑映射. 证明: 对于任意 $p\in{}S$, $d(\psi\circ\phi)_p=d\psi_{\phi(p)}\circ{}d\phi_p$.

## 思路

取局部参数后, $\phi$ 与 $\psi$ 均表示为光滑函数; 复合映射的偏导由多元链式法则给出, 其 Jacobi 矩阵为两 Jacobi 矩阵之积. 切向量的像即 Jacobi 矩阵作用, 故复合映射的切映射等于切映射的复合, 与欧氏空间链式法则一致.

## 2.1 (由第一基本形式求 Gauss 曲率)

已知曲面的第一基本形式, 求 Gauss 曲率:

(1) $\mathrm{I}=dudu+u^{2}dvdv$;

(2) $\mathrm{I}=dudu+\sin^{2}u\,dvdv$;

(3) $\mathrm{I}=\frac{dudu+dvdv}{(c+u^{2}+v^{2})^{2}}$;

(4) $\mathrm{I}=dudu+2\cos\theta\,dudv+dvdv$ ($\theta$ 是常数).

## 思路

用正交网 (或一般网) 的 Gauss 曲率公式: 先算 Christoffel 符号, 代入绝妙定理 $K=-\frac{1}{\sqrt g}\left[\partial_1\left(\frac{\partial_1\sqrt g}{\sqrt g}\right)+\partial_2\left(\frac{\partial_2\sqrt g}{\sqrt g}\right)\right]$ 类公式, 或对正交网用 $K=-\frac{1}{\sqrt{EG}}\left[\partial_u(\frac{E_u}{\sqrt{EG}})+\partial_v(\frac{G_v}{\sqrt{EG}})\right]$.

(1) $E=1$, $G=u^{2}$, 代入得 $K=0$ (柱面度量); (2) $E=1$, $G=\sin^{2}u$, 得 $K=1$ (单位球面); (3) 共形度量 $\lambda^{-2}(du^{2}+dv^{2})$, 用共形公式 $K=-\lambda^{2}\Delta\ln\lambda$, $\lambda=c+u^{2}+v^{2}$ 直接算; (4) 度量系数均为常数, $\Gamma=0$, 得 $K=0$.

## 2.2 (第一基本形式成比例的两个曲面)

设两个曲面 $S$ 和 $\tilde{S}$ 的第一基本形式满足 $\mathrm{I}=\lambda\tilde{\mathrm{I}}$ ($\lambda>0$, 常数), 证明: $K=\frac{1}{\lambda}\tilde{K}$.

## 思路

度量差常数比例时, Christoffel 符号不变 (比例常数在求导中消去), Gauss 方程的曲率张量 $R^\alpha{}_{\beta\gamma\delta}$ 作为张量保持; 但 Gauss 曲率是两个截面量之比, 面积元比例为 $\lambda$, 二维下 $K$ 作为 $R_{1212}/\det g$ 中分子不变、分母乘 $\lambda$, 故 $K=\tilde K/\lambda$. 也可用共形公式核对: 常数伸缩 $\lambda$ 对应 $\ln\lambda$ 为常数, 曲率按比例缩放.

## 2.3 (两张抛物面的 Gauss 曲率与等距)

设曲面 $S:\boldsymbol{r}(u,v)=(au,bv,\frac{au^{2}+bv^{2}}{2})$ 与 $\tilde{S}:\tilde{\boldsymbol{r}}(\tilde{u},\tilde{v})=(\tilde{a}\tilde{u},\tilde{b}\tilde{v},\frac{\tilde{a}\tilde{u}^{2}+\tilde{b}\tilde{v}^{2}}{2})$.

(1) 证明: 当 $ab=\tilde{a}\tilde{b}$ 时, 在对应 $(u,v)=(\tilde{u},\tilde{v})$ 下, $S$ 与 $\tilde{S}$ 的 Gauss 曲率相等;

(2) $(a,b)$ 与 $(\tilde{a},\tilde{b})$ 满足什么关系时, $S$ 与 $\tilde{S}$ 有等距变换?

## 思路

(1) 先算 $S$ 的度量与二阶形式, 由抛物面 $z=(au^{2}+bv^{2})/2$ 的函数图公式代入 $f_x=au$, $f_y=bv$, 算 $K$; 化简后 $K=ab/[1+a^{2}u^{2}+b^{2}v^{2}]^{2}$ 类形式, 其分子为 $ab$. 两曲面在对应点 $ab=\tilde a\tilde b$ 时分母结构经参数缩放可对齐, $K$ 相等.

(2) 等距要求存在参数代换使两第一基本形式恒等, 即度量系数逐项相等. 由 (1) 的度量表达式, 等距条件归结为两组系数的平方关系: $a^{2}=\tilde a^{2}$, $b^{2}=\tilde b^{2}$ (或经参数互换 $a\leftrightarrow b$), 即 $|a|=|\tilde a|$, $|b|=|\tilde b|$ 或交换后相等; 仅凭 $K$ 相等不能推出等距.

## 2.8 (沿球面赤道的平行移动)

求沿着球面的赤道, 切向量的平行移动.

## 思路

赤道是大圆, 即测地线, 其切向量沿自身平行. 取球面经纬度参数, 赤道为 $u=0$ (或 $v=\pi/2$), 平行移动方程为 $D\boldsymbol{v}/dt=0$; 沿赤道代入 Christoffel 符号, 切空间由赤道切向与经线方向 (赤道处指向南北) 张成. 平行移动保持向量长度与夹角: 赤道切向分量不变, 经线方向分量在绕行一周后, 因球面曲率 $K=1$, 向量绕极轴转过角度 $2\pi$; 具体分量按平行方程组积分给出.

## 2.9 (切向量场沿曲线平行的充要条件)

设曲面 $S$ 的参数表示为 $\boldsymbol{r}=\boldsymbol{r}(u^{1},u^{2})$, 证明: 切向量场 $\boldsymbol{v}=\frac{\boldsymbol{r}_1}{\sqrt{E}}$ 沿曲线 $C:(u^{1}(t),u^{2}(t))$ 平行的充要条件是: 沿着 $C$ 有 $\Gamma^{2}_{1\alpha}\frac{du^{\alpha}}{dt}=0$.

## 思路

设 $\boldsymbol{v}=v^\alpha\boldsymbol{r}_\alpha$, 共变导数分量为 $(D\boldsymbol{v}/dt)^\beta=\dot v^\beta+\Gamma^\beta_{\alpha\gamma}v^\alpha\dot u^\gamma$. 这里 $v^{1}=1/\sqrt{E}$, $v^{2}=0$; 平行条件要求两个分量同时为零. 沿曲线把 $\boldsymbol{v}$ 的长度归一化条件代入, 第一分量给出 $v^{1}$ 满足的方程, 第二分量只剩 $\Gamma^{2}_{1\alpha}v^{1}\dot u^\alpha=0$; $v^{1}\ne0$, 即题中充要条件 $\Gamma^{2}_{1\alpha}\dot u^\alpha=0$, 第一分量方程由单位向量场沿 $u^{1}$ 方向的归一化自动配套.

## 3.1 (由 Gauss 绝妙定理判定不等距)

利用 Gauss 绝妙定理证明下列正则曲面或其一部分都不等距:

(1) $S^{2}(1)$; (2) 圆柱面 $C$; (3) $z=x^{2}-y^{2}$.

## 思路

等距变换保持第一基本形式, 由绝妙定理 Gauss 曲率在等距下不变; 故只需比较三曲面的 $K$ 分布. 单位球面 $K\equiv1>0$; 圆柱面为可展曲面, $K\equiv0$; 双曲抛物面 $z=x^{2}-y^{2}$ 代入函数图公式, $K=-4/[1+4x^{2}+4y^{2}]^{2}<0$. 三者曲率符号与恒值情况各不相同, 两两不可能等距.

## 3.2 (Gauss 曲率相同而互不等距的一对曲面)

给定参数曲面片 $S_1:\boldsymbol{r}_1(u,v)=(u\cos{}v,u\sin{}v,\log{}u)$ 与 $S_2:\boldsymbol{r}_2(u,v)=(u\cos{}v,u\sin{}v,v)$. 证明: $S_1$ 在点 $\boldsymbol{r}_1(u,v)$ 和 $S_2$ 在相应点 $\boldsymbol{r}_2(u,v)$ 处的 Gauss 曲率相同, 但是 $S_1$ 和 $S_2$ 不等距.

## 思路

分别算两曲面的度量与 $K$: $S_2$ 为正螺面, $g_{11}=1$, $g_{22}=u^{2}+1$; $S_1$ 轴向为 $\log u$, 切向 $z$ 分量 $1/u$, 算得 $g_{11}=1+1/u^{2}$, $g_{22}=u^{2}$. 代入 $K=\det b/\det g$, 两式化简后均为 $K=-1/(u^{2}+1)^{2}$ 类同一表达式, 对应点曲率相等.

不等距由度量本身判断: 等距要求存在参数代换使两 I 恒等; 两曲面度量分别为 $(1+u^{-2})du^{2}+u^{2}dv^{2}$ 与 $du^{2}+(u^{2}+1)dv^{2}$, 其度量系数沿径向的变化规律不同, 第一基本形式无法经参数代换对齐 (例如 $g_{11}$ 与 $g_{22}$ 的乘积或比值结构不同), 故不等距; 绝妙定理只保证曲率必要条件, 不充分.

