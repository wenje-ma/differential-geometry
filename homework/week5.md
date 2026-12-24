# 1

设 $f:D\subset\mathbb{R}^{2}\to\mathbb{R}$ 是光滑函数, 而且正则曲面 $S:=\{(x,y,f(x,y))\vert(x,y)\in{}D\}$ 是 $f$ 的图. 试确定 $S$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

# 2

$S$ 由 $x^{2}+y^{2}-f(z)=0$ 给定, $f(0)=0$, $f'(0)\ne0$, 证明 $S$ 在 $(0,0,0)$ 的法曲率为常数.

# 3

试确定隐函数型曲面 $S:=\{(x,y,z)\vert{}F(x,y,z)=0\}$ 的 $I,II$, 平均曲率 $H$ 以及 Gauss 曲率 $K$.

# 4

设曲面 $S:r=r(u,v)$ 上没有抛物点, $n$ 是 $S$ 的法向量; 曲面

$$
S_{\lambda}:r_{\lambda}(u,v)=r(u,v)+\lambda{}n(u,v)\tag{3.27-1}
$$

(常数 $\lambda$ 充分小) 称为 $S$ 的平行曲面.

(1) 证明 $S$ 与 $S_{\lambda}$ 在对应点的切平面平行;

(2) 可以选取 $S_{\lambda}$ 的单位法向量 $n_{\lambda}$, 使得 $S_{\lambda}$ 的 Gauss 曲率与平均曲率分别为 $K_{\lambda}=\frac{K}{1-2\lambda{}H+\lambda^{2}K}$, $H_{\lambda}=\frac{H-\lambda{}K}{1-2\lambda{}H+\lambda^{2}K}$.

# 5

若曲面 $z=f(x)+g(y)$ 是极小曲面, 证明除相差一个常数外它可以写成 $\frac{1}{a}\ln\frac{\cos{}ay}{\cos{}ax}$, 这个曲面称为 Scherk 曲面.

# 6

证明正螺面 $r(u,v)=(u\cos{}v,u\sin{}v,bv)$ 是极小曲面; 并证明直纹极小曲面是平面或正螺面.

# 7

设 $S$ 是参数曲面片 $r:D\to\mathbb{R}^{3}$, $(u,v)\mapsto{}r(u,v)$.

(1) 定义参数曲面片 $S$ 的面积为 $\mathrm{Area}(S):=\int_{D}|r_u\times{}r_v|du\,dv=\int_{D}\sqrt{g_{11}g_{22}-g_{12}^{2}}\,du\,dv$. 试证明面积的定义与参数选取无关.

(2) 设 $p_0=r(u_0,v_0)$ 是参数曲面片上的一点, 且 Gauss 曲率 $K(p_0)>0$. 考虑参数区域 $D$ 中 $(u_0,v_0)$ 的球形开邻域 $B_{\delta}(u_0,v_0):=\{(u,v)\vert\sqrt{(u-u_0)^{2}+(v-v_0)^{2}}<\delta\}$. 试证明当 $\delta$ 充分小时, $\tilde{r}=g\circ{}r:B_{\delta}(u_0,v_0)\to\mathbb{R}^{3}$, $(u,v)\mapsto{}n(u,v)$ 是参数曲面片, 即单位球面 $S^{2}(1)$ 在点 $n(u_0,v_0)$ 附近的参数化, 其中 $g$ 和 $n$ 分别是参数曲面片 $S$ 的 Gauss 映射和单位法向量. 进一步证明 $K(p_0)=\lim_{\delta\to0}\frac{\mathrm{Area}(\tilde{r}(B_{\delta}(u_0,v_0)))}{\mathrm{Area}(r(B_{\delta}(u_0,v_0)))}$.
