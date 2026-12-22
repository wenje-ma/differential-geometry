# week9

## 1.10 (球面上曲线的测地曲率)

在球面 $\boldsymbol{r}=(a\cos{}u\cos{}v,a\cos{}u\sin{}v,a\sin{}u)$ 上,

(1) 证明: 曲线的测地曲率可以表示为 $k_g=\frac{d\theta}{ds}-\sin{}u\frac{dv}{ds}$, 其中 $s$ 是曲线 $(u(s),v(s))$ 的弧长参数, $\theta$ 是曲线与经线 ($u$ 线) 的夹角; (2) 求球面纬圆的测地曲率.

## 思路

(1) 球面经纬度度量为 $I=du^{2}+\cos^{2}u\,dv^{2}$ (注意题中 $u$ 为余纬), 取正交标架 $\boldsymbol{e}_1=\boldsymbol{r}_u$, $\boldsymbol{e}_2=\boldsymbol{r}_v/\cos u$. 用 Liouville 公式 $k_g=d\theta/ds+\frac{\partial_2 g_{11}}{2g_{11}\sqrt{g_{22}}}\sin\theta-\frac{\partial_1 g_{22}}{2g_{22}\sqrt{g_{11}}}\cos\theta$; 经线方向项为零, 纬线方向项化简为 $-\sin u\,dv/ds$, 即题式.

(2) 纬圆为 $u=$ 常数, 与经线夹角 $\theta=\pi/2$, $\theta'=0$; 代入 (1) 得 $k_g=-\sin u\,dv/ds$. 纬圆速度 $ds=\cos u\,dv$, 故 $|k_g|=\tan u$; 符号由法向取向决定, 北极小圆测地曲率为 $\tan u$.

## 1.11 (旋转面上纬线的测地曲率)

求旋转曲面上纬线的测地曲率.

## 思路

旋转面参数 $\boldsymbol{r}(u,v)=(f(u)\cos v,f(u)\sin v,g(u))$, 度量 $E=f'^{2}+g'^{2}$, $G=f^{2}$. 纬线为 $u=$ 常数, 与经线夹角 $\theta=\pi/2$, 代入 Liouville 公式; 经线项 ($\cos\theta$) 为零, 只剩纬线项 $k_g=-\frac{E_u}{2E\sqrt G}\sin\theta$ 类项, 化简得 $|k_g|=|f'|/(f\sqrt{f'^{2}+g'^{2}})$; 几何上即纬圆的平面曲率 $1/f$ 乘以曲面切平面与该平面夹角的正弦, 符号由法向取向定.

## 1.12 (沿曲线的正交标架与测地挠率)

沿曲面 $S$ 上弧长参数曲线 $C:\boldsymbol{r}=\boldsymbol{r}(s)$ 有正交标架 $\{\boldsymbol{e}_1=\frac{d\boldsymbol{r}}{ds},\boldsymbol{e}_2,\boldsymbol{e}_3=\boldsymbol{n}\}$, 设 $\frac{d}{ds}\begin{bmatrix}\boldsymbol{e}_1\\\boldsymbol{e}_2\\\boldsymbol{e}_3\end{bmatrix}=\begin{bmatrix}0&\lambda_1&\lambda_2\\-\lambda_1&0&\lambda_3\\-\lambda_2&-\lambda_3&0\end{bmatrix}\begin{bmatrix}\boldsymbol{e}_1\\\boldsymbol{e}_2\\\boldsymbol{e}_3\end{bmatrix}$, (1) 证明: $\lambda_1=k_g$, $\lambda_2=k_n$; (2) $\tau_g=\lambda_3$ 称为曲线 $C$ 的测地挠率, 证明: $\tau_g=(\boldsymbol{e}_3,\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1)=(\boldsymbol{n},\dot{\boldsymbol{n}},\dot{\boldsymbol{r}})$.

## 思路

(1) $\dot{\boldsymbol{e}}_1=\lambda_1\boldsymbol{e}_2+\lambda_2\boldsymbol{e}_3$; 曲线曲率向量 $\dot{\boldsymbol{t}}$ 分解为切平面内分量 (沿 $\boldsymbol{e}_2$) 与法向分量 (沿 $\boldsymbol{n}=\boldsymbol{e}_3$), 前者即测地曲率 $k_g$, 后者即法曲率 $k_n$, 比较系数得 $\lambda_1=k_g$, $\lambda_2=k_n$.

(2) 由第三行 $\dot{\boldsymbol{e}}_3=-\lambda_2\boldsymbol{e}_1-\lambda_3\boldsymbol{e}_2$; 混合积 $(\boldsymbol{e}_3,\dot{\boldsymbol{e}}_3,\boldsymbol{e}_1)=\boldsymbol{e}_3\cdot(\dot{\boldsymbol{e}}_3\wedge\boldsymbol{e}_1)$, 代入 $\dot{\boldsymbol{e}}_3$ 展开, $\boldsymbol{e}_3$ 与 $\boldsymbol{e}_1$ 项叉乘后只剩 $\lambda_3$, 即 $\tau_g=\lambda_3$; 把 $\boldsymbol{e}_1=\dot{\boldsymbol{r}}$ 代回即 $(\boldsymbol{n},\dot{\boldsymbol{n}},\dot{\boldsymbol{r}})$.

## 1.13 (两个单位切向量场的夹角导数)

设 $S$ 是 $E^3$ 中的曲面, $\boldsymbol{n}$ 是 $S$ 的单位法向量场, $\boldsymbol{r}(t)$ 是曲面 $S$ 上的正则曲线. 若 $\boldsymbol{v}=\boldsymbol{v}(t)$, $\boldsymbol{w}=\boldsymbol{w}(t)$ 是沿曲线 $\boldsymbol{r}(t)$ 的曲面的单位切向量场, $\theta$ 是 $\boldsymbol{v}$ 和 $\boldsymbol{w}$ 的夹角, 证明: $\lang\frac{D\boldsymbol{w}}{dt},\boldsymbol{n}\wedge\boldsymbol{w}\rang-\lang\frac{D\boldsymbol{v}}{dt},\boldsymbol{n}\wedge\boldsymbol{v}\rang=\frac{d\theta}{dt}$.

## 思路

在切平面内取单位正交基 $\{\boldsymbol{e},\boldsymbol{n}\wedge\boldsymbol{e}\}$, 记 $\boldsymbol{w}=\cos\theta\,\boldsymbol{v}+\sin\theta\,\boldsymbol{n}\wedge\boldsymbol{v}$ (夹角 $\theta$). 对 $\lang\boldsymbol{w},\boldsymbol{v}\rang=\cos\theta$ 求导, 共变导数与普通导数的切向投影一致; 分别把 $D\boldsymbol{w}/dt$, $D\boldsymbol{v}/dt$ 投影到各自的 $\boldsymbol{n}\wedge\boldsymbol{w}$, $\boldsymbol{n}\wedge\boldsymbol{v}$ 方向, 利用 $\boldsymbol{v},\boldsymbol{w},\boldsymbol{n}\wedge\boldsymbol{v}$ 的正交关系展开, 两投影之差正好等于 $\dot\theta$; 法向分量不进入切平面内积.

## 1.14 (旋转面测地线的克莱罗关系)

设曲线 $C$ 是旋转曲面 $\boldsymbol{r}(u,v)=(f(u)\cos{}v,f(u)\sin{}v,g(u))$ 上的一条测地线, $\theta$ 是曲线 $C$ 与经线的夹角, 证明: 沿 $C$ 有 $f(u)\sin\theta=$ 常数.

## 思路

旋转面度量为 $I=(f'^{2}+g'^{2})du^{2}+f^{2}dv^{2}$, 经线为 $v=$ 常数. 测地线方程的 $v$ 分量是循环坐标 (度量不含 $v$), 对应的首次积分为 $g_{22}\dot v=f^{2}\dot v=$ 常数. 曲线与经线夹角 $\theta$ 满足 $\sin\theta=f\dot v/|\dot{\boldsymbol{r}}|$, 弧长参数下 $|\dot{\boldsymbol{r}}|=1$, 故 $f\sin\theta=f^{2}\dot v=$ 常数, 即 Clairaut 关系.

## 1.15 (旋转面的测地线)

求旋转曲面 $\boldsymbol{r}(u,v)=(u\cos{}v,u\sin{}v,f(u))$ 的测地线.

## 思路

度量 $I=(1+f'^{2})du^{2}+u^{2}dv^{2}$, $v$ 为循环坐标, 首次积分 $u^{2}\dot v=$ 常数, 结合弧长参数 $ (1+f'^{2})\dot u^{2}+u^{2}\dot v^{2}=1$. 消去 $\dot v$ 得 $du/dv$ 的一阶方程, 写成 $dv/du=\frac{c}{u\sqrt{u^{2}(1+f'^{2})-c^{2}}}$ 类形式; 积分给出 $v=v(u)$ 的隐式关系. 常数 $c=0$ 对应经线 ($v=$ 常数), 其余测地线按 Clairaut 关系 $u\sin\theta=c$ 振荡上升, 具体积分结果由 $f(u)$ 的形式决定.

## 2 (圆柱面的和乐群)

试确定圆柱面 $\{(x,y,z)\mid{}x^2+y^2=1\}$ 的和乐群.

## 思路

圆柱面度量为 $du^{2}+dv^{2}$, 可展开为平面长方形, Christoffel 符号全为零, 平行移动即分量保持常数. 沿闭曲线平行一周后, 切向量在平面直角坐标下分量不变; 圆柱面整体可展为平面, 曲率 $K=0$, 和乐群由平行移动绕闭曲线的转角构成. 展开平面上闭合回路平移回到原位向量不变, 但柱面卷绕一周后, 切空间在展开图中重合, 转角恒为零, 故和乐群为平凡群 (恒等变换); 若考虑轴向与环向分量, 两者均保持, 无旋转.

