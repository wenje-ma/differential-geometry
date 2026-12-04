# week5

> **定义 2.1.1 (参数曲面)**
> 
> 设 $D\subset{}E^{2}$ 是平面区域, $\boldsymbol{r}:D\to{}E^{3}$, $\boldsymbol{r}(u^{1},u^{2})=(x(u^{1},u^{2}),y(u^{1},u^{2}),z(u^{1},u^{2}))$ 是 $C^{k}$ ($k\ge1$) 映射. 记坐标切向量 $\boldsymbol{r}_{\alpha}:=\frac{\partial\boldsymbol{r}}{\partial{}u^{\alpha}}$, $\alpha=1,2$. 若处处有 $\operatorname{rank}(\boldsymbol{r}_{1},\boldsymbol{r}_{2})=2$, 即 $\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\ne\boldsymbol0$, 则称 $\boldsymbol{r}(D)\subset{}E^{3}$ 是一张正则 $C^{k}$ 参数曲面, 记作 $S$.

> **定义 2.1.2 (单位法向与定向)**
> 
> 由正则性 $\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\ne\boldsymbol0$, 曲面上每点有确定的单位法向 $\boldsymbol{n}:=\frac{\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}}{\lvert\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\rvert}$. $\{\boldsymbol{r}_{1},\boldsymbol{r}_{2},\boldsymbol{n}\}$ 构成 $E^{3}$ 的一组正定向标架, 定向由参数化本身给出; 参数反向则 $\boldsymbol{n}$ 同时反向.

> **定义 2.3.1 (第一基本形式)**
> 
> 二次微分式 $\mathrm{I}:=\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{r}\rang=g_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第一基本形式 (即弧长平方 $\mathrm{d}s^{2}$), 其中 $g_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha},\boldsymbol{r}_{\beta}\rang$. 它给出切向量长度的平方: 对切向量 $\boldsymbol{w}=w^{\alpha}\boldsymbol{r}_{\alpha}\in{}T_{\boldsymbol{r}(u_{0})}S$, $\lang\boldsymbol{w},\boldsymbol{w}\rang=g_{\alpha\beta}w^{\alpha}w^{\beta}$.

> **命题 2.3.2 (第一基本形式与参数选取无关)**
> 
> 第一基本形式不依赖于曲面的参数选取.

> **定义 2.5.2 (第二基本形式)**
> 
> 二次微分式 $\mathrm{II}:=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang\mathrm{d}u^{\alpha}\mathrm{d}u^{\beta}=b_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}$ 称为曲面 $S$ 的第二基本形式, 其中 $b_{\alpha\beta}=\lang\boldsymbol{r}_{\alpha\beta},\boldsymbol{n}\rang$. 等价地 $\mathrm{II}=-\lang\mathrm{d}\boldsymbol{r},\mathrm{d}\boldsymbol{n}\rang$; 且 $b_{\alpha\beta}=b_{\beta\alpha}$, 故交叉项合并为 $2b_{12}\,\mathrm{d}u^{1}\mathrm{d}u^{2}$.

> **定义 2.6.1 (Weingarten 变换/形状算子)**
> 
> 设 $\boldsymbol{n}$ 是正则参数曲面 $\boldsymbol{r}:D\to{}S$ 的单位法向向量场. 由 $\partial_{\beta}\boldsymbol{n}$ 是切向量, 故 $\mathrm{d}\boldsymbol{n}$ 把切向量映到切向量: 对 $\boldsymbol{v}=v^{\alpha}\boldsymbol{r}_{\alpha}\in{}T_{\boldsymbol{r}(u_{0})}S$, $\mathrm{d}\boldsymbol{n}(\boldsymbol{v})=v^{\alpha}\partial_{\alpha}\boldsymbol{n}=-v^{\alpha}b^{\beta}{}_{\alpha}\boldsymbol{r}_{\beta}\in{}T_{\boldsymbol{r}(u_{0})}S$. 定义 $W:=-\mathrm{d}\boldsymbol{n}:T_{\boldsymbol{r}(u_{0})}S\to{}T_{\boldsymbol{r}(u_{0})}S$, 它是切空间到自身的线性映射, 称为曲面的 Weingarten 变换 (形状算子); 在自然基 $\{\boldsymbol{r}_{1},\boldsymbol{r}_{2}\}$ 下其系数矩阵为 $(b^{\beta}{}_{\alpha})=(b_{\alpha\gamma}g^{\gamma\beta})$.

> **定义 3.1.3 (主曲率与主方向)**
> 
> $k_{1}(u),k_{2}(u)$ (即 $W$ 的两个特征值) 称为曲面 $S$ 在 $\boldsymbol{r}(u)$ 点的主曲率; $W$ 的单位特征向量 $\boldsymbol{e}_{1},\boldsymbol{e}_{2}$ 称为该点的主方向.

> **例 3.2.2 (法曲率的定义式)**
> 
> 沿弧长参数曲线 $\boldsymbol{c}(s)$, 把 $\ddot{\boldsymbol{c}}$ 的法向部分系数定义为法曲率 $k_{n}:=b_{\alpha\beta}\dot{u}^{\alpha}\dot{u}^{\beta}$. 若参数 $u^{\alpha}=u^{\alpha}(t)$ 不必是弧长, 则 $k_{n}=\left.\frac{b_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}}{g_{\alpha\beta}\,\mathrm{d}u^{\alpha}\,\mathrm{d}u^{\beta}}\right|_{u=u(t)}=\left.\frac{\mathrm{II}}{\mathrm{I}}\right|_{u=u(t)}$.

> **命题 3.3.1 (在一点同时对角化 $g$ 与 $b$)**
> 
> 在任一固定点 $u_{0}\in{}D$, 存在该点处的线性参数变换, 使得新参数基恰为单位正交主方向: 即 $\boldsymbol{r}_{\alpha}(u_{0})=\boldsymbol{e}_{\alpha}$, 从而在 $u_{0}$ 处 $g_{\alpha\beta}(u_{0})=\delta_{\alpha\beta}$, $b_{\alpha\beta}(u_{0})=k_{\alpha}\delta_{\alpha\beta}$ ($\alpha$ 不求和).

> **命题 3.3.3 (Euler 公式)**
> 
> 设 $\boldsymbol{e}_{1},\boldsymbol{e}_{2}$ 是 $S$ 在 $\boldsymbol{r}(u_{0})$ 的单位正交主方向, $k_{1},k_{2}$ 是对应主曲率. 对任意单位切向量 $\boldsymbol{v}\in{}T_{\boldsymbol{r}(u_{0})}S$, 设 $\theta$ 为 $\boldsymbol{v}$ 与 $\boldsymbol{e}_{1}$ 的夹角, 则沿 $\boldsymbol{v}$ 的法曲率为 $k_{n}(\boldsymbol{v})=k_{1}\cos^{2}\theta+k_{2}\sin^{2}\theta$.

> **定义 3.6.1 (平均曲率与总曲率)**
> 
> 设曲面 $S$ 在一点的主曲率为 $k_{1},k_{2}$. 称 $H:=\frac{k_{1}+k_{2}}{2}$ 为曲面在该点的平均曲率, 称 $K:=k_{1}k_{2}$ 为曲面在该点的总曲率 (Gauss 曲率).

> **命题 3.6.2 (特征方程与 $H,K$)**
> 
> 主曲率 $k_{1},k_{2}$ 是方程 $\det(b_{\alpha\beta}-kg_{\alpha\beta})=0$ 的根, 该方程等价于 $k^{2}-2Hk+K=0$. 则 $\det(g^{-1}b)=K$, $\operatorname{tr}(g^{-1}b)=2H$.

> **定义 3.8.2 (椭圆点, 双曲点, 抛物点与平点)**
> 
> 设 $\boldsymbol{r}(u_{0})\in{}S$, 主曲率 $k_{1}(u_{0})\le{}k_{2}(u_{0})$. 若 $k_{1}k_{2}>0$ (即 $K>0$), 称 $\boldsymbol{r}(u_{0})$ 为椭圆点; 若 $k_{1}k_{2}<0$ (即 $K<0$), 称它为双曲点; 若 $k_{1}k_{2}=0$ (即 $K=0$), 称它为抛物点, 若更有 $k_{1}=k_{2}=0$ (即 $b_{\alpha\beta}(u_{0})=0$), 称它为平点.

> **定义 5.4.1 (直纹面)**
> 
> 设 $\boldsymbol{c},\boldsymbol{l}$ 是区间 $I$ 上的光滑向量值函数, $\lvert\boldsymbol{l}(t)\rvert\equiv1$, 且 $\boldsymbol{c}'(t)$ 与 $\boldsymbol{l}(t)$ 处处线性无关. 由一族直线生成的曲面 $\boldsymbol{r}(t,u)=\boldsymbol{c}(t)+u\,\boldsymbol{l}(t)$ 称为直纹面; 对固定的 $t$, 直线 $u\mapsto\boldsymbol{r}(t,u)$ 称为直线 (直母线), $\boldsymbol{c}(t)$ 称为准线.

> **例 5.4.2 (直纹面的特殊类型)**
> 
> (1) 若 $\boldsymbol{l}\equiv$ 常向量, 直母线互相平行, 曲面是柱面; (2) 若 $\boldsymbol{c}\equiv$ 常向量, 所有直母线过同一固定点, 曲面是锥面; (3) 若 $\boldsymbol{l}=\frac{\boldsymbol{c}'}{\lvert\boldsymbol{c}'\rvert}$, 直母线沿准线的切线方向, 曲面是切线面.

## 1 (函数图的 $\mathrm{I},\mathrm{II}$ 与平均, Gauss 曲率)

设 $f:D\subset\mathbb{R}^{2}\to\mathbb{R}$ 是光滑函数, 而且正则曲面 $S:=\{(x,y,f(x,y))\mid(x,y)\in{}D\}$ 是 $f$ 的图. 试确定 $S$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

### 解答 1

取参数化 $\boldsymbol{r}(x,y)=(x,y,f(x,y))$. 坐标切向量 $\boldsymbol{r}_{x}=(1,0,f_{x})$, $\boldsymbol{r}_{y}=(0,1,f_{y})$, 由**定义 2.3.1 (第一基本形式)**, $g_{11}=1+f_{x}^{2}$, $g_{12}=f_{x}f_{y}$, $g_{22}=1+f_{y}^{2}$, $\mathrm{I}=(1+f_{x}^{2})\mathrm{d}x^{2}+2f_{x}f_{y}\,\mathrm{d}x\,\mathrm{d}y+(1+f_{y}^{2})\mathrm{d}y^{2}$. $\blacksquare$ 又 $\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}=(-f_{x},-f_{y},1)$, $\lvert\boldsymbol{r}_{x}\wedge\boldsymbol{r}_{y}\rvert=\sqrt{1+f_{x}^{2}+f_{y}^{2}}=:W$, 由**定义 2.1.2 (单位法向与定向)** $\boldsymbol{n}=\frac{(-f_{x},-f_{y},1)}{W}$. 二阶偏导 $\boldsymbol{r}_{xx}=(0,0,f_{xx})$, $\boldsymbol{r}_{xy}=(0,0,f_{xy})$, $\boldsymbol{r}_{yy}=(0,0,f_{yy})$, 由**定义 2.5.2 (第二基本形式)** $b_{11}=\frac{f_{xx}}{W}$, $b_{12}=\frac{f_{xy}}{W}$, $b_{22}=\frac{f_{yy}}{W}$, $\mathrm{II}=\frac{f_{xx}\,\mathrm{d}x^{2}+2f_{xy}\,\mathrm{d}x\,\mathrm{d}y+f_{yy}\,\mathrm{d}y^{2}}{W}$. $\blacksquare$ 已知 $g^{-1}b=\begin{bmatrix}g_{11}&g_{12}\\g_{21}&g_{22}\end{bmatrix}^{-1}\begin{bmatrix}b_{11}&b_{12}\\b_{21}&b_{22}\end{bmatrix}=\frac1{\det(g_{\alpha\beta})}\begin{bmatrix}g_{22}&-g_{12}\\-g_{21}&g_{11}\end{bmatrix}\begin{bmatrix}b_{11}&b_{12}\\b_{21}&b_{22}\end{bmatrix}=\frac1{\det(g_{\alpha\beta})}\begin{bmatrix}g_{22}b_{11}-g_{12}b_{21}&g_{11}b_{12}-g_{12}b_{22}\\-g_{21}b_{11}+g_{11}b_{21}&-g_{21}b_{12}+g_{11}b_{22}\end{bmatrix}$, 则由**命题 3.6.2 (特征方程与 $H,K$)**, $K=\det(g^{-1}b)=\frac{f_{xx}f_{yy}-f_{xy}^{2}}{(1+f_{x}^{2}+f_{y}^{2})^{2}}$, $H=\frac{1}{2}\operatorname{tr}(g^{-1}b)=\frac{(1+f_{y}^{2})f_{xx}-2f_{x}f_{y}f_{xy}+(1+f_{x}^{2})f_{yy}}{2(1+f_{x}^{2}+f_{y}^{2})^{3/2}}$. $\blacksquare$

## 2.18 (法曲率为常数的旋转面)

$S$ 由 $x^{2}+y^{2}-f(z)=0$ 给定, $f(0)=0$, $f'(0)\ne0$, 证明 $S$ 在 $(0,0,0)$ 的法曲率为常数.

### 解答 2.18

记 $\Phi(x,y,z):=x^{2}+y^{2}-f(z)$, 则 $S=\{\Phi=0\}$ 在原点邻近正则, $\nabla\Phi(0,0,0)=\left.(2x,2y,-f'(z))\right|_{(0,0,0)}=(0,0,-f'(0))\ne\boldsymbol0$. 由 $f'(0)\ne0$ 与隐函数定理, $S$ 在原点邻近是图 $z=f^{-1}(x^2+y^2)$. 则 $z_x=\frac{2x}{f'(z)}$, $z_y=\frac{2y}{f'(z)}$, $z_{xx}=\frac{2}{f'(z)}-\frac{4x^{2}f''(z)}{f'(z)^{3}}$, $z_{yy}=\frac{2}{f'(z)}-\frac{4y^{2}f''(z)}{f'(z)^{3}}$, $z_{xy}=-\frac{4xyf''(z)}{f'(z)^{3}}$. 由 **1 (函数图的 $\mathrm{I},\mathrm{II}$ 与平均, Gauss 曲率)**, 代入 $\mathrm{I}=(1+z_{x}^{2})\mathrm{d}x^{2}+2z_{x}z_{y}\,\mathrm{d}x\,\mathrm{d}y+(1+z_{y}^{2})\mathrm{d}y^{2}$, $\mathrm{II}=\frac{1}{W}(z_{xx}\,\mathrm{d}x^{2}+2z_{xy}\,\mathrm{d}x\,\mathrm{d}y+z_{yy}\,\mathrm{d}y^{2})$ 中: 在 $(0,0,0)$ 处, $\mathrm{I}=\mathrm{d}x^{2}+\mathrm{d}y^{2},\mathrm{II}=\frac{2}{f'(0)}\left(\mathrm{d}x^{2}+\mathrm{d}y^{2}\right)=\frac{2}{f'(0)}\,\mathrm{I}$. 由**例 3.2.2 (法曲率的定义式)**, $k_{n}=\frac{\mathrm{II}}{\mathrm{I}}=\frac{2}{f'(0)}$ 与切方向无关, 故 $S$ 在 $(0,0,0)$ 的法曲率为常数. $\blacksquare$

## 2.2 (隐函数型曲面的基本量与曲率)

试确定隐函数型曲面 $S:=\{(x,y,z)\mid{}F(x,y,z)=0\}$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

### 解答 2.2

在 $F_{z}\ne0$ 的邻域, 由隐函数定理, $S$ 是图 $z=z(x,y)$, 满足 $F(x,y,z(x,y))\equiv0$, 则 $z_{x}=-\frac{F_{x}}{F_{z}}$, $z_{y}=-\frac{F_{y}}{F_{z}}$, $z_{ij}=-\frac{1}{F_z}(F_{ij}+F_{zi}\,z_j+F_{zj}\,z_i+F_{zz}\,z_i z_j)$, 其中 $i,j=\{1,2\}$. 由 **1 (函数图的 $\mathrm{I},\mathrm{II}$ 与平均, Gauss 曲率)**, 代入 $\mathrm{I}=(1+z_{x}^{2})\mathrm{d}x^{2}+2z_{x}z_{y}\,\mathrm{d}x\,\mathrm{d}y+(1+z_{y}^{2})\mathrm{d}y^{2}$, $\mathrm{II}=\frac{1}{W}(z_{xx}\,\mathrm{d}x^{2}+2z_{xy}\,\mathrm{d}x\,\mathrm{d}y+z_{yy}\,\mathrm{d}y^{2})$, $K=\det(g^{-1}b)=\frac{z_{xx}z_{yy}-z_{xy}^{2}}{(1+z_{x}^{2}+z_{y}^{2})^{2}}$, $H=\frac{1}{2}\operatorname{tr}(g^{-1}b)=\frac{(1+z_{y}^{2})z_{xx}-2z_{x}z_{y}z_{xy}+(1+z_{x}^{2})z_{yy}}{2(1+z_{x}^{2}+z_{y}^{2})^{3/2}}$ 即可. $\blacksquare$

## 3.27 (平行曲面的曲率)

设曲面 $S:\boldsymbol{r}=\boldsymbol{r}(u,v)$ 上没有抛物点, $\boldsymbol{n}$ 是 $S$ 的法向量; 曲面

$$
S_{\lambda}:\boldsymbol{r}_{\lambda}(u,v)=\boldsymbol{r}(u,v)+\lambda\boldsymbol{n}(u,v)\tag{3.27-1}
$$

(常数 $\lambda$ 充分小) 称为 $S$ 的平行曲面.

(1) 证明 $S$ 与 $S_{\lambda}$ 在对应点的切平面平行;

(2) 可以选取 $S_{\lambda}$ 的单位法向量 $\boldsymbol{n}_{\lambda}$, 使得 $S_{\lambda}$ 的 Gauss 曲率与平均曲率分别为 $K_{\lambda}=\frac{K}{1-2\lambda{}H+\lambda^{2}K}$, $H_{\lambda}=\frac{H-\lambda{}K}{1-2\lambda{}H+\lambda^{2}K}$.

### 解答 3.27

(1) 只需证明 $S$ 与 $S_{\lambda}$ 的切空间相同. 由**定义 2.6.1 (Weingarten 变换/形状算子)**, $\boldsymbol{n}_{\alpha}=-\mathrm{d}\boldsymbol{n}(\boldsymbol{r}_{\alpha})$ 知 $\boldsymbol{n}_{\alpha}$ 也是切向量, 故 (3.27-1) 两侧同时对 $\alpha$ 求导得 $\boldsymbol{r}_{\lambda,\alpha}=\boldsymbol{r}_{\alpha}+\lambda\boldsymbol{n}_{\alpha}$, 两端都是切向量. 由于 $\boldsymbol{r}$ 任意, 则二者的切空间相同.  $\blacksquare$

(2) 断言: 取单位正交切向量 $\boldsymbol{r}_u$, $\boldsymbol{r}_v$ 即可算出. 这是便有 $g_{\alpha\beta}=\delta_{\alpha\beta}$, $b_{\alpha\beta}=k_{\alpha}\delta_{\alpha\beta}$; 由**定义 3.1.3 (主曲率与主方向)**, $\boldsymbol{r}_{\alpha}$ 是 $W$ 的特征向量, $W(\boldsymbol{r}_{\alpha})=k_{\alpha}\boldsymbol{r}_{\alpha}$, 故 $\boldsymbol{n}_{\alpha}=-k_{\alpha}\boldsymbol{r}_{\alpha}$, 从而 $\boldsymbol{r}_{\lambda,\alpha}=\boldsymbol{r}_{\alpha}+\lambda\boldsymbol{n}_{\alpha}=(1-\lambda{}k_{\alpha})\boldsymbol{r}_{\alpha}$. 由**定义 2.3.1 (第一基本形式)**, $\mathrm{I}_{\lambda}=(1-\lambda{}k_{1})^{2}\mathrm{d}u^{2}+(1-\lambda{}k_{2})^{2}\mathrm{d}v^{2}$; 由 $\boldsymbol{n}_{1}=-k_{1}\boldsymbol{r}_{1}$ 对 $u$ 求导得 $0=\lang\boldsymbol{n}_{11},\boldsymbol{n}\rang+\lang\boldsymbol{n}_{1},\boldsymbol{n}_{1}\rang$, 即 $\lang\boldsymbol{n}_{11},\boldsymbol{n}\rang=-\lvert\boldsymbol{n}_{1}\rvert^{2}=-k_{1}^{2}$; 同理 $\lang\boldsymbol{n}_{22},\boldsymbol{n}\rang=-k_{2}^{2}$. 于是由**定义 2.5.2 (第二基本形式)**, $b_{11,\lambda}=\lang\boldsymbol{r}_{\lambda,11},\boldsymbol{n}\rang=\lang\boldsymbol{r}_{11}+\lambda\boldsymbol{n}_{11},\boldsymbol{n}\rang=b_{11}-\lambda{}k_{1}^{2}=k_{1}-\lambda{}k_{1}^{2}=k_{1}(1-\lambda{}k_{1})$, $b_{22,\lambda}=k_{2}(1-\lambda{}k_{2})$, $b_{12,\lambda}=\lang\boldsymbol{r}_{\lambda,12},\boldsymbol{n}\rang=b_{12}-\lambda\lang\boldsymbol{n}_{1},\boldsymbol{n}_{2}\rang=0$, 最后一式因 $\boldsymbol{n}_{1}\parallel\boldsymbol{r}_{1}$, $\boldsymbol{n}_{2}\parallel\boldsymbol{r}_{2}$ 而 $\boldsymbol{r}_{1}\perp\boldsymbol{r}_{2}$; 且 $b_{12}=0$ (同时对角化). 故 $\mathrm{II}_{\lambda}=k_{1}(1-\lambda{}k_{1})\mathrm{d}u^{2}+k_{2}(1-\lambda{}k_{2})\mathrm{d}v^{2}$. 计算 ${g_\lambda}^{-1}{b_\lambda}=\frac{k_{\alpha}}{1-\lambda{}k_{\alpha}}I$, 其中 $\alpha=1,2$. 则由**定义 3.6.1 (平均曲率与总曲率)**, $K_{\lambda}=k_{1}^{\lambda}k_{2}^{\lambda}=\frac{k_{1}k_{2}}{(1-\lambda{}k_{1})(1-\lambda{}k_{2})}=\frac{K}{1-\lambda(k_{1}+k_{2})+\lambda^{2}k_{1}k_{2}}=\frac{K}{1-2\lambda{}H+\lambda^{2}K}$, $H_{\lambda}=\frac{k_{1}^{\lambda}+k_{2}^{\lambda}}{2}=\frac{k_{1}(1-\lambda{}k_{2})+k_{2}(1-\lambda{}k_{1})}{2(1-\lambda{}k_{1})(1-\lambda{}k_{2})}=\frac{H-\lambda{}K}{1-2\lambda{}H+\lambda^{2}K}$. $\blacksquare$

## 4.35 (Scherk 曲面的唯一性)

若曲面 $z=f(x)+g(y)$ 是极小曲面, 证明除相差一个常数外它可以写成 $\frac{1}{a}\ln\frac{\cos{}ay}{\cos{}ax}$, 这个曲面称为 Scherk 曲面.

### 解答 4.35

设 $h(x,y):=f(x)+g(y)$, $S$ 是 $h$ 的图. 计算得 $F_{x}=-f'$, $F_{y}=-g'$, $F_{z}=1$, $F_{xx}=-f''$, $F_{yy}=-g''$, $F_{xy}=0$, $F_{xz}=F_{yz}=F_{zz}=0$, $W_{F}=\sqrt{1+f'^{2}+g'^{2}}$. 代入 **1 (函数图的 $\mathrm{I},\mathrm{II}$ 与平均, Gauss 曲率)** 的 $H$ 式: $2H=\frac{(1+g'^{2})f''+(1+f'^{2})g''}{W^{3}}$. 由**定义 3.6.1 (平均曲率与总曲率)**, 极小曲面即 $(1+g'^{2})f''+(1+f'^{2})g''\equiv0$. 把含 $x$ 与含 $y$ 的项分离: $\frac{f''}{1+(f')^{2}}=-\frac{g''}{1+(g')^{2}}$. 左端只依赖 $x$, 右端只依赖 $y$, 故二者同为常数, 记为 $c$: $\frac{f''}{1+(f')^{2}}=c$, $\frac{g''}{1+(g')^{2}}=-c$. 由 $\frac{\mathrm{d}}{\mathrm{d}x}\arctan(f')=\frac{f''}{1+(f')^{2}}$, 第一式积分得 $\arctan(f')=cx+\alpha$, 即 $f'=\tan(cx+\alpha)$, 故 $f(x)=-\frac{1}{c}\ln\lvert\cos(cx+\alpha)\rvert+C_{1}$, 同理 $\frac{\mathrm{d}}{\mathrm{d}y}\arctan(g')=-c$ 给出 $g'=\tan(-cy+\beta)$, 故 $g(y)=\frac{1}{c}\ln\lvert\cos(cy-\beta)\rvert+C_{2}$. 于是 $z=-\frac{1}{c}\ln\lvert\cos(cx+\alpha)\rvert+\frac{1}{c}\ln\lvert\cos(cy-\beta)\rvert+C=\frac{1}{c}\ln\frac{\cos(cy-\beta)}{\cos(cx+\alpha)}+C$, 其中 $C=C_{1}+C_{2}$. 作自变量平移 $\bar{x}=x+\frac{\alpha}{c}$, $\bar{y}=y-\frac{\beta}{c}$, 则上式成为 $\frac{1}{c}\ln\frac{\cos{c\bar{y}}}{\cos{c\bar{x}}}+C$. $\blacksquare$

## 4.36 (直纹极小曲面与正螺面)

证明正螺面 $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$ 是极小曲面; 并证明直纹极小曲面是平面或正螺面.

### 解答 4.36

(i) $\boldsymbol{r}_{u}=(\cos{}v,\sin{}v,0)$, $\boldsymbol{r}_{v}=(-u\sin{}v,u\cos{}v,b)$, 由**定义 2.3.1 (第一基本形式)**, $g_{11}=1$, $g_{12}=0$, $g_{22}=u^{2}+b^{2}$. 又 $\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}=(b\sin{}v,-b\cos{}v,u)$, $\lvert\boldsymbol{r}_{u}\wedge\boldsymbol{r}_{v}\rvert=\sqrt{b^{2}+u^{2}}$, 故由**定义 2.1.2 (单位法向与定向)** $\boldsymbol{n}=\frac{(b\sin{}v,-b\cos{}v,u)}{\sqrt{b^{2}+u^{2}}}$. 二阶偏导 $\boldsymbol{r}_{uu}=\boldsymbol0$, $\boldsymbol{r}_{uv}=(-\sin{}v,\cos{}v,0)$, $\boldsymbol{r}_{vv}=(-u\cos{}v,-u\sin{}v,0)$, 由**定义 2.5.2 (第二基本形式)** $b_{11}=0$, $b_{12}=\frac{-b\sin^{2}v-b\cos^{2}v}{\sqrt{b^{2}+u^{2}}}=-\frac{b}{\sqrt{b^{2}+u^{2}}}$, $b_{22}=\frac{-bu\sin{}v\cos{}v+bu\cos{}v\sin{}v}{\sqrt{b^{2}+u^{2}}}=0$. 由**命题 3.6.2 (特征方程与 $H,K$)**, $2H=\operatorname{tr}(g^{-1}b)=\frac{b_{11}g_{22}-2b_{12}g_{12}+b_{22}g_{11}}{\det(g_{\alpha\beta})}=\frac{0-0+0}{u^{2}+b^{2}}=0$, 故 $H\equiv0$, 正螺面是极小曲面. $\blacksquare$

(ii) 设直纹面 $\boldsymbol{r}(t,u)=\boldsymbol{c}(t)+u\,\boldsymbol{l}(t)$, $\lvert\boldsymbol{l}\rvert\equiv1$, $\boldsymbol{c}'$ 与 $\boldsymbol{l}$ 线性无关 (**定义 5.4.1 (直纹面)**). 故可设 $\lang\boldsymbol{c}',\boldsymbol{l}\rang=0$. $\blacksquare$ 柱面情形 $\boldsymbol{l}'\equiv\boldsymbol0$. 此时 $\boldsymbol{l}$ 为常向量, 由**例 5.4.2 (直纹面的特殊类型)** (1), 曲面是柱面. 由 $H\equiv0$ ... 得知 $S$ 是平面的一部分. $\blacksquare$ 非柱面情形 $\boldsymbol{l}'\not\equiv\boldsymbol0$. 由 $H\equiv0$ ..., 若 $\beta\equiv0$: 则退化为平面, 否则正是正螺面 $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,bv)$ 的方程. $\blacksquare$

## 5 (曲面的面积与 Gauss 曲率的面积比)

设 $S$ 是参数曲面片 $\boldsymbol{r}:D\to\mathbb{R}^{3}$, $(u,v)\mapsto\boldsymbol{r}(u,v)$.

(1) 定义参数曲面片 $S$ 的面积为 $\mathrm{Area}(S):=\int_{D}\lvert\boldsymbol{r}_u\times\boldsymbol{r}_v\rvert\mathrm{d}u\,\mathrm{d}v=\int_{D}\sqrt{g_{11}g_{22}-g_{12}^{2}}\,\mathrm{d}u\,\mathrm{d}v$. 试证明面积的定义与参数选取无关.

(2) 设 $p_0=\boldsymbol{r}(u_0,v_0)$ 是参数曲面片上的一点, 且 Gauss 曲率 $K(p_0)>0$. 考虑参数区域 $D$ 中 $(u_0,v_0)$ 的球形开邻域 $B_{\delta}(u_0,v_0):=\{(u,v)\mid\sqrt{(u-u_0)^{2}+(v-v_0)^{2}}<\delta\}$. 试证明当 $\delta$ 充分小时, $\tilde{\boldsymbol{r}}=g\circ\boldsymbol{r}:B_{\delta}(u_0,v_0)\to\mathbb{R}^{3}$, $(u,v)\mapsto\boldsymbol{n}(u,v)$ 是参数曲面片, 即单位球面 $S^{2}(1)$ 在点 $\boldsymbol{n}(u_0,v_0)$ 附近的参数化, 其中 $g$ 和 $\boldsymbol{n}$ 分别是参数曲面片 $S$ 的 Gauss 映射和单位法向量. 进一步证明 $K(p_0)=\lim_{\delta\to0}\frac{\mathrm{Area}(\tilde{\boldsymbol{r}}(B_{\delta}(u_0,v_0)))}{\mathrm{Area}(\boldsymbol{r}(B_{\delta}(u_0,v_0)))}$.

### 解答 5

(1) 由**命题 2.3.2 (第一基本形式与参数选取无关)**, $g_{\alpha\beta}$ 均为 $\mathrm{I}$ 中元素, 故面积与参数选取无关. $\blacksquare$

(2) 由**定义 2.6.1 (Weingarten 变换/形状算子)**, $\boldsymbol{n}_{\alpha}=-\mathrm{d}\boldsymbol{n}(\boldsymbol{r}_{\alpha})=-W(\boldsymbol{r}_{\alpha})=-b^{\beta}{}_{\alpha}\boldsymbol{r}_{\beta}$, 故 $\boldsymbol{n}_{\alpha}$ 在基 $\{\boldsymbol{r}_{1},\boldsymbol{r}_{2}\}$ 下的系数矩阵为 $(-b^{\beta}{}_{\alpha})$, 由**定义 3.6.1 (平均曲率与总曲率)** 与**命题 3.6.2 (特征方程与 $H,K$)** 得 $\boldsymbol{n}_{1}\wedge\boldsymbol{n}_{2}=(b^{1}{}_{1}b^{2}{}_{2}-b^{2}{}_{1}b^{1}{}_{2})\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}=\det(g^{-1}b)\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}=K\,\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}$. $\blacksquare$ 在 $(u_{0},v_{0})$ 邻域内 $\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\ne\boldsymbol0$ 且 $K\ne0$, 故 $\boldsymbol{n}_{1}\wedge\boldsymbol{n}_{2}\ne\boldsymbol0$, 即 $\boldsymbol{n}_{1},\boldsymbol{n}_{2}$ 线性无关; 由**定义 2.1.1 (参数曲面)**, $\tilde{\boldsymbol{r}}:(u,v)\mapsto\boldsymbol{n}(u,v)$ 是正则参数曲面片. 又 $\lvert\boldsymbol{n}\rvert=1$, 故 $\tilde{\boldsymbol{r}}$ 取值于 $S^{2}(1)$, 是单位球面在 $\boldsymbol{n}(u_{0},v_{0})$ 附近的参数化. $\blacksquare$ 再证极限公式. 由 $\boldsymbol{n}_{1}\wedge\boldsymbol{n}_{2}=K\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}$ 与 (1) 中面积微元, 像 $\tilde{\boldsymbol{r}}(B_{\delta})$ 的面积为 $\mathrm{Area}(\tilde{\boldsymbol{r}}(B_{\delta}))=\int_{B_{\delta}}\lvert\boldsymbol{n}_{1}\wedge\boldsymbol{n}_{2}\rvert\mathrm{d}u\,\mathrm{d}v=\int_{B_{\delta}}K\lvert\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\rvert\mathrm{d}u\,\mathrm{d}v$, 其中 $K>0$ 于 $B_{\delta}$ 已取 $\delta<\delta_{0}$. 原像的面积为 $\mathrm{Area}(\boldsymbol{r}(B_{\delta}))=\int_{B_{\delta}}\lvert\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\rvert\mathrm{d}u\,\mathrm{d}v$, 故 $\frac{\mathrm{Area}(\tilde{\boldsymbol{r}}(B_{\delta}))}{\mathrm{Area}(\boldsymbol{r}(B_{\delta}))}=\frac{\int_{B_{\delta}}K\lvert\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\rvert\mathrm{d}u\,\mathrm{d}v}{\int_{B_{\delta}}\lvert\boldsymbol{r}_{1}\wedge\boldsymbol{r}_{2}\rvert\mathrm{d}u\,\mathrm{d}v}\to{}K$. $\blacksquare$
