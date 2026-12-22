# week7

## 1.6 (正交曲率线网下 Codazzi 方程的化简)

证明: 当 $(u,v)$ 是曲面的正交曲率线网时, Codazzi 方程可简化为 $\partial_2b_{11}=H\partial_2g_{11}$, $\partial_1b_{22}=H\partial_1g_{22}$.

## 思路

正交曲率线网下 $g_{12}=0$, $b_{12}=0$, 主曲率 $k_1=b_{11}/g_{11}$, $k_2=b_{22}/g_{22}$, $H=(k_1+k_2)/2$. 取 Codazzi 方程的分量 $(\alpha=1,\beta=1,\gamma=2)$: $\partial_2 b_{11}-\partial_1 b_{12}+\Gamma^\xi_{11}b_{\xi2}-\Gamma^\xi_{12}b_{\xi1}=0$; 由 $b_{12}=0$ 消去交叉项, 代入正交网 Christoffel 符号并把 $b_{11}=k_1g_{11}$, $b_{22}=k_2g_{22}$ 展开, 利用 $H$ 定义整理即得 $\partial_2b_{11}=H\partial_2g_{11}$. 另一式由分量 $(1,2,2)$ 对称得到.

## 1.7 (常平均曲率曲面的两种可能)

证明: 平均曲率为常数的曲面, 或是全脐点曲面, 或者它的第一, 第二基本形式可以表示为 $\mathrm{I}=\lambda(u,v) (du^{2}+dv^{2})\,(\lambda>0)$, $\mathrm{II}=(1+\lambda{}H)du^{2}-(1-\lambda{}H)dv^{2}$.

## 思路

非全脐点处两主曲率 $k_1\ne k_2$, 可取曲率线网为参数网, 由上题 Codazzi 化简式与 $H$ 为常数展开; 从 $\partial_2 b_{11}=H\partial_2 g_{11}$ 写出 $k_1\partial_2g_{11}=H\partial_2g_{11}$, 即 $(k_1-H)\partial_2g_{11}=0$, 结合 $k_1+k_2=2H$ 推得 $g_{11}=g_{22}=\lambda$, 度量成共形形式. 主曲率写为 $k_1=H+1/\lambda$, $k_2=H-1/\lambda$, 于是 $b_{11}=\lambda k_1=1+\lambda H$, $b_{22}=\lambda k_2=-(1-\lambda H)$, $b_{12}=0$, 即题中 II. 全脐情形是 $k_1=k_2=H$ 的退化分支.

## 1.8 (第一, 第二基本形式系数全为常数的曲面)

证明: 第一, 第二基本形式的系数 $g_{11},g_{12},g_{22},b_{11},b_{12},b_{12}$ 均为常数的曲面是平面或圆柱面.

## 思路

度量系数为常数时 Christoffel 符号全为零; Gauss 方程给出 $K=0$ (绝妙定理下度量平直), 故曲面为可展曲面. Codazzi 方程中 $\partial_\gamma b_{\alpha\beta}=0$ 自动满足, 余下 Weingarten 变换为常矩阵: 若 $b_{\alpha\beta}\equiv0$, 法向恒定, 曲面为平面; 若二阶形式秩为 $1$, 一个主曲率为零, 对应直母线方向在曲面上平行移动且方向不变, 直母线沿另一曲线平移, 即柱面; 秩为 $2$ 时 $K\ne0$, 与 $K=0$ 矛盾, 排除.

## 1.9 (两个二次微分式能否作为第一, 第二基本形式)

问是否存在曲面, 以 $\phi$ 和 $\psi$ 为第一, 第二基本形式?

(1) $\phi=du^{2}+dv^{2}$, $\psi=du^{2}-dv^{2}$;

(2) $\phi=du^{2}+\cos^{2}u\,dv^{2}$, $\psi=\cos^{2}u\,du^{2}+dv^{2}$.

## 思路

判定依据是 Gauss 方程与 Codazzi 方程两组相容性条件: 先由度量算 Christoffel 符号与 $K$, 再由 $K=\det(b)/\det(g)$ 核对 Gauss 方程, 逐分量核对 Codazzi 方程.

(1) 度量平直, $\Gamma=0$, 故 Gauss 方程要求 $\det b=0$; 但 $\det b=1\cdot(-1)-0=-1\ne0$, 不相容, 不存在.

(2) 度量为球面经纬度形式, $K=1$; 算 $\det b/\det g=(\cos^{2}u\cdot1)/\cos^{2}u=1$, Gauss 方程成立. 再核对 Codazzi 两分量: $b_{11}=\cos^{2}u$, $b_{22}=1$, 按正交网化简式 $\partial_2b_{11}=0=H\partial_2g_{11}$, $\partial_1b_{22}=0$, 与 $\partial_1g_{22}=-\cos u\sin u$ 对照需检查第二式是否成立; 若不满足 Codazzi 即不存在, 逐分量代入定论.

## 1.10 (隐式曲面 $F(x,y,z)=0$ 的 Gauss 曲率)

求曲面 $F(x,y,z)=0$ 的 Gauss 曲率.

## 思路

取局部参数 $(x,y)$, 由 $F(x,y,z)=0$ 解出 $z=z(x,y)$; 隐函数求导得 $z_x=-F_x/F_z$, $z_y=-F_y/F_z$, 二阶偏导用 $F$ 的一阶、二阶偏导表示. 代入函数图 $K=(z_{xx}z_{yy}-z_{xy}^{2})/[1+z_x^{2}+z_y^{2}]^{2}$ 化简, 即 $K$ 为 $F$ 的 Hessian 在切平面上限制的行列式与 $|\nabla F|^{4}$ 之比; 也可直接用隐式曲面的 $b_{\alpha\beta}$ 公式与 $g^{\alpha\beta}$ 缩并得到.

## 1.11 (由第一, 第二基本形式求曲面)

求曲面, 它的第一, 第二基本形式分别为 $\mathrm{I}=(1+u^{2})du^{2}+u^{2}dv^{2}$, $\mathrm{II}=\frac{1}{\sqrt{1+u^{2}}}(du^{2}+u^{2}dv^{2})$.

## 思路

先核对相容性: $b_{11}/g_{11}=b_{22}/g_{22}=1/\sqrt{1+u^{2}}$, 两主曲率相等, 曲面全脐; 由 Gauss 方程算 $K=k^{2}=1/(1+u^{2})^{2}$, 再用度量经绝妙定理复核一致. 全脐曲面局部为平面或球面; 这里 $K>0$ 且非常数半径, 实际为某半径球面的一部分, 或旋转曲面. 下一步按基本定理: 由 Frenet 型标架方程 $\boldsymbol{r}_\alpha$, $\boldsymbol{n}$ 的导数关系积分, 定出位置向量与法向, 相差刚体运动写出曲面参数式.

## 1.12 ($\phi=E\,du^{2}+G\,dv^{2}$ 与 $\psi=\lambda\phi$ 作为基本形式的条件)

已知两个微分式 $\phi=E\,du^{2}+G\,dv^{2}\,(E,G>0)$, $\psi=\lambda(u,v)\phi$.

(1) $E,G,\lambda$ 满足什么条件时 $\phi,\psi$ 可作为曲面的第一, 第二基本形式?

(2) $E=G$ 时, 求解 $E,G$ 和 $\lambda$.

## 思路

(1) 正交网下 $g_{11}=E$, $g_{22}=G$, $b_{11}=\lambda E$, $b_{22}=\lambda G$, $b_{12}=0$, 即曲面全脐. 先写正交网 Christoffel 符号, Gauss 方程给出 $K=\lambda^{2}$ (因 $\det b/\det g=\lambda^{2}$), 而 $K$ 由度量经绝妙定理单独决定, 这是第一组方程; Codazzi 两分量化简为 $\partial_2(\lambda E)=H\partial_2E$, $\partial_1(\lambda G)=H\partial_1G$, 其中 $H=\lambda$ (全脐主曲率相等), 由此得到 $E,G,\lambda$ 须满足的偏微分方程组.

(2) $E=G$ 时度量为共形形式, 绝妙定理给出的 $K$ 表达式简化; 代入 $\lambda^{2}=K$ 与 Codazzi 条件, 方程化为 $E$ 的一元常微分方程, 解出 $E$ 及相应 $\lambda$; 常见解为平面或球面的度量形式.

