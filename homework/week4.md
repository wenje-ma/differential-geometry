# week4

## 1.1 (二次曲面的参数表达式)

求下列曲面的参数表达式:

(1) $\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1$ (椭球面);

(2) $\frac{x^2}{a^2}+\frac{y^2}{b^2}-\frac{z^2}{c^2}=1$ (单叶双曲面);

(4) $z=\frac{x^2}{a^2}+\frac{y^2}{b^2}$ (椭圆抛物面).

## 思路

按二次曲面的标准三角参数化: 椭球面用球面坐标推广, $\boldsymbol{r}(u,v)=(a\sin u\cos v,b\sin u\sin v,c\cos u)$; 单叶双曲面把横向两项写成双曲参数 $a\cosh u\cos v$, $b\cosh u\sin v$, 轴向 $c\sinh u$; 抛物面直接取 $x=au$, $y=bv$, $z=u^{2}+v^{2}$. 代入方程验证恒等, 并检查参数切向量外积在定义域内非零.

## 1.7 (椭球面的第一基本形式)

求椭球面 $\boldsymbol{r}(u,v)=(a\sin{}u\cos{}v,b\sin{}u\sin{}v,c\cos{}u)$, $u\in(0,\pi),v\in[0,2\pi)$ 的第一基本形式.

## 思路

先求 $\boldsymbol{r}_u$, $\boldsymbol{r}_v$, 按 $g_{11}=\lang\boldsymbol{r}_u,\boldsymbol{r}_u\rang$, $g_{12}=\lang\boldsymbol{r}_u,\boldsymbol{r}_v\rang$, $g_{22}=\lang\boldsymbol{r}_v,\boldsymbol{r}_v\rang$ 逐项计算; 交叉项含 $\cos u\sin u$ 与 $\sin u\cos v\sin v$ 类项, 化简后 $g_{12}$ 一般不为零, 最终写成 $\mathrm{I}=g_{11}du^{2}+2g_{12}du\,dv+g_{22}dv^{2}$.

## 1.8 (第一基本形式的计算)

求下列曲面的第一基本形式:

(1) $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$;

(2) $\boldsymbol{r}(u,v)=(a(u+v),b(u-v),u^2+v^2)$.

## 思路

分别求 $\boldsymbol{r}_u$, $\boldsymbol{r}_v$, 按内积公式算 $g_{11},g_{12},g_{22}$. 第 (1) 题正螺面的 $g_{11}=1$, $g_{12}=0$, $g_{22}=u^{2}+b^{2}$; 第 (2) 题切向量为线性分量, 内积只含常数与二次项, 直接合并同类项即可.

## 1.9 (函数图的第一基本形式)

求曲面 $z=f(x,y)$ 的第一基本形式.

## 思路

取参数 $(x,y)$, 位置向量 $\boldsymbol{r}(x,y)=(x,y,f(x,y))$, 切向量 $\boldsymbol{r}_x=(1,0,f_x)$, $\boldsymbol{r}_y=(0,1,f_y)$; 内积给出 $g_{11}=1+f_x^{2}$, $g_{12}=f_xf_y$, $g_{22}=1+f_y^{2}$, 即 $\mathrm{I}=(1+f_x^{2})dx^{2}+2f_xf_y\,dx\,dy+(1+f_y^{2})dy^{2}$.

## 1.11 (参数变换下法向的指向)

设 $(x,y)$ 是曲面 $\boldsymbol{r}(u,v)$ 的另一组参数, 问: $\boldsymbol{r}_u\wedge\boldsymbol{r}_v$ 与 $\boldsymbol{r}_x\wedge\boldsymbol{r}_y$ 的指向是否相同?

## 思路

由参数变换的链式法则, $\boldsymbol{r}_x=\boldsymbol{r}_u u_x+\boldsymbol{r}_v v_x$, $\boldsymbol{r}_y=\boldsymbol{r}_u u_y+\boldsymbol{r}_v v_y$, 外积展开后 $\boldsymbol{r}_x\wedge\boldsymbol{r}_y=(u_xv_y-u_yv_x)\,\boldsymbol{r}_u\wedge\boldsymbol{r}_v=\frac{\partial(u,v)}{\partial(x,y)}\,\boldsymbol{r}_u\wedge\boldsymbol{r}_v$. 两外积同向与否取决于 Jacobi 行列式的符号: 行列式为正指向相同, 为负指向相反; 正则性保证行列式非零.

## 1.14 (第二基本形式的计算)

求下列曲面的第二基本形式:

(1) $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$;

(2) $\boldsymbol{r}(u,v)=(a(u+v),b(u-v),u^2+v^2)$.

## 思路

先求二阶偏导 $\boldsymbol{r}_{uu},\boldsymbol{r}_{uv},\boldsymbol{r}_{vv}$ 与单位法向 $\boldsymbol{n}=(\boldsymbol{r}_u\wedge\boldsymbol{r}_v)/|\boldsymbol{r}_u\wedge\boldsymbol{r}_v|$, 按 $b_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang$ 计算. 第 (1) 题正螺面只有 $b_{uv}$ 非零; 第 (2) 题二阶偏导为常向量, 内积直接与法向点乘即可.

## 1.15 (函数图的第二基本形式)

求曲面 $z=f(x,y)$ 的第二基本形式.

## 思路

沿用上题参数, 法向 $\boldsymbol{n}=(-f_x,-f_y,1)/\sqrt{1+f_x^{2}+f_y^{2}}$; 二阶偏导 $\boldsymbol{r}_{xx}=(0,0,f_{xx})$, $\boldsymbol{r}_{xy}=(0,0,f_{xy})$, $\boldsymbol{r}_{yy}=(0,0,f_{yy})$, 与 $\boldsymbol{n}$ 点乘后 $b_{\alpha\beta}=f_{\alpha\beta}/\sqrt{1+f_x^{2}+f_y^{2}}$, 代入 $\mathrm{II}=b_{11}dx^{2}+2b_{12}dx\,dy+b_{22}dy^{2}$.

## 2 (单位球面的三种参数化与基本形式)

对于曲面 $S^{2}(1)=\{(x,y,z)\mid{}x^{2}+y^{2}+z^{2}=1\}$, 利用三种参数表示, 分别确定其切空间和法线; 计算第一基本形式和第二基本形式.

## 思路

三种常见参数: 经纬度参数 $(a\cos u\cos v,a\cos u\sin v,a\sin u)$, 球极投影参数, 以及函数图参数 $z=\pm\sqrt{1-x^{2}-y^{2}}$. 每种参数下先求切向量, 切空间为两切向量张成的平面, 法向为外积方向 (单位球面处即位置向量方向); 再按内积算 I, 按法向与二阶偏导点乘算 II. 球面的 II 与 I 成比例 (全脐), 三种参数形式虽表达式不同, 比例关系一致.

