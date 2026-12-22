# week2

## 1.11 (副法向量积分曲线与曲率挠率互换)

设弧长参数曲线 $C:\boldsymbol{r}=\boldsymbol{r}(s)$ 的曲率 $\kappa>0$, 挠率 $\tau>0$, $\boldsymbol{b}(s)$ 是 $\boldsymbol{r}$ 的副法向量, 定义曲线 $\tilde{C}$: $\tilde{\boldsymbol{r}}(s)=\int_0^s\boldsymbol{b}(u)du$. 证明: $s$ 是曲线 $\tilde{C}$ 的弧长参数且 $\tilde\kappa=\tau$, $\tilde\tau=\kappa$;

## 思路

$\tilde{\boldsymbol{r}}'=\boldsymbol{b}$, 而 $|\boldsymbol{b}|=1$, 故 $s$ 为弧长参数. 代入 Frenet 方程: $\tilde{\boldsymbol{t}}=\boldsymbol{b}$, $\tilde{\boldsymbol{t}}'=-\tau\boldsymbol{n}$, 得 $\tilde{\kappa}=|\tilde{\boldsymbol{t}}'|=\tau$, $\tilde{\boldsymbol{n}}=-\boldsymbol{n}$; 再求导 $\tilde{\boldsymbol{n}}'=\kappa\boldsymbol{t}-\tau\boldsymbol{b}$, 比较 Frenet 标架分量, 得 $\tilde{\tau}=\kappa$; 副法向 $\tilde{\boldsymbol{b}}=\tilde{\boldsymbol{t}}\wedge\tilde{\boldsymbol{n}}=\boldsymbol{b}\wedge(-\boldsymbol{n})=\boldsymbol{t}$.

## 1.12 (切线像的曲率与挠率)

给定曲线 $\boldsymbol{r}(s)$, 它的曲率和挠率分别是 $\kappa,\tau$; $\boldsymbol{r}(s)$ 的单位切向量 $\boldsymbol{t}(s)$ 可视作单位球面 $S^{2}$ 上的一条曲线, 称为曲线 $\boldsymbol{r}(s)$ 的切线像. 证明: 曲线 $\tilde{\boldsymbol{r}}(s)=\boldsymbol{t}(s)$ 的曲率, 挠率分别为 $\tilde\kappa=\sqrt{1+(\frac{\tau}{\kappa})^2}$, $\tilde\tau=\frac{1}{\kappa}\cdot\frac{(\frac{\tau}{\kappa})'}{1+(\frac{\tau}{\kappa})^{2}}$.

## 思路

记 $\tilde{\boldsymbol{r}}=\boldsymbol{t}$, 求导得 $\tilde{\boldsymbol{r}}'=\kappa\boldsymbol{n}$, 速度 $|\tilde{\boldsymbol{r}}'|=\kappa$, 故切线像的弧长微分 $d\tilde{s}=\kappa ds$. 换用 $\tilde{s}$ 为参数, 对 $\boldsymbol{n}$ 方向再求导, 代入 Frenet 方程得到 $\tilde{\boldsymbol{t}}$, $\tilde{\boldsymbol{n}}$, 其模长给出 $\tilde{\kappa}$; 三阶导数与前两阶的混合积给出挠率, 计算时把 $\tau/\kappa$ 作为整体求导, 即得题中两式.

## 1.16 (曲率作为切线距离的二阶逼近)

设 $P_0$ 是 $E^{3}$ 的曲线 $\tilde{C}$ 上一点, $P$ 是 $\tilde{C}$ 上 $P_0$ 的邻近点, $l$ 是 $P_0$ 处的切线; 证明: $\lim_{P\to{}P_0}\frac{2d(P,l)}{d^2(P_0,P)}=\kappa(P_0)$, 这里 $d$ 表示 $E^{3}$ 的距离.

## 思路

取 $P_0$ 为原点, 弧长参数 $s=0$, 切线为 $\boldsymbol{t}$ 方向. 曲线在 $P_0$ 处作 Taylor 展开: $\boldsymbol{\alpha}(s)=s\boldsymbol{t}+\frac{\kappa}{2}s^{2}\boldsymbol{n}+o(s^{2})$. 到切线 $l$ 的距离即垂直于 $\boldsymbol{t}$ 的分量模长, $d(P,l)=\frac{\kappa}{2}s^{2}+o(s^{2})$; 而 $d(P_0,P)=|\boldsymbol{\alpha}(s)|=s+o(s)$, 代入比值并令 $s\to0$, 极限为 $\kappa$.

## 1.17 (满足 $\tau=c\kappa$ 的一般螺旋线)

求满足 $\tau=c\kappa$ ($c$ 为常数, $\kappa>0$) 的曲线.

## 思路

一般螺旋线的刻画是存在固定方向 $\boldsymbol{u}$, 使 $\lang\boldsymbol{t},\boldsymbol{u}\rang$ 为常数; 对该常数求导, 得 $\lang\kappa\boldsymbol{n},\boldsymbol{u}\rang=0$, 即 $\boldsymbol{u}$ 在 $\boldsymbol{n}$ 方向分量为零, 故 $\boldsymbol{u}$ 可分解为 $\cos\theta\,\boldsymbol{t}+\sin\theta\,\boldsymbol{b}$. 再对该分解式求导并代入 Frenet 方程, 比较 $\boldsymbol{n}$ 方向分量, 得 $\tau=c\kappa$ ($c=\tan\theta$ 为常数). 反之, $\tau/\kappa$ 为常数时该固定方向存在, 曲线为一般螺旋线; 相差刚体运动下可由给定的 $\kappa(s)$ 经 Frenet 方程积分得到.

## 1.19 (旋转向量)

求沿曲线的向量场 $\boldsymbol{v}(s)$, 使其同时满足: $\dot{\boldsymbol{t}}(s)=\boldsymbol{v}(s)\wedge\boldsymbol{t}(s)$, $\dot{\boldsymbol{n}}(s)=\boldsymbol{v}(s)\wedge\boldsymbol{n}(s)$, $\dot{\boldsymbol{b}}(s)=\boldsymbol{v}(s)\wedge\boldsymbol{b}(s)$.

## 思路

Frenet 标架的转动角速度向量可设为 $\boldsymbol{v}=a\boldsymbol{t}+b\boldsymbol{n}+c\boldsymbol{b}$; 分别代入三个叉乘方程并与 Frenet 方程 $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $\dot{\boldsymbol{n}}=-\kappa\boldsymbol{t}+\tau\boldsymbol{b}$, $\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$ 比较分量: 第一式给出 $b=0$, $c=\kappa$, 第二式给出 $a=0$, $c=\tau$ 对应关系需对齐, 解得 $\boldsymbol{v}=\tau\boldsymbol{t}+\kappa\boldsymbol{b}$; 该向量是标架转动的瞬时角速度, 沿曲线由 Frenet 量唯一确定.

## 1.20 (两条曲线合同的判定)

证明: 曲线 $\boldsymbol{r}(t)=(t+\sqrt3\sin{}t,2\cos{}t,\sqrt3t-\sin{}t)$ 与曲线 $\tilde{\boldsymbol{r}}(t)=(2\cos\frac{t}{2},2\sin\frac{t}{2},-t)$ 是合同的.

## 思路

曲线合同的充要条件是弧长参数下曲率与挠率对应相等 (空间曲线基本定理). 分别对两条曲线求一阶、二阶、三阶导, 按一般参数公式算 $\kappa(t)$ 与 $\tau(t)$; 两组曲率、挠率在参数代换后完全一致, 故相差一个刚体运动合同. 也可先把第一条曲线的分量作正交分解, 直接看出其平面投影与轴向运动分别对应第二条曲线的两部分.

## 2 (非平凡纽结全曲率的下确界)

回忆 Fáry-Milnor 定理: 设 $\gamma:[0,L]\to{}E^{3}$ 是一条光滑弧长参数简单闭曲线. 如果 $\gamma$ 是一个非平凡纽结, 则其全曲率积分满足 $\int_\gamma\kappa(s)ds>4\pi$. 思考: 是否存在 $\epsilon>0$, 对任何非平凡纽结 $\gamma$, 满足 $\int_\gamma\kappa(s)ds\ge4\pi+\epsilon$? 若存在, 请证明; 若不存在, 请说明理由.

## 思路

不存在一致的正下界. 取紧纽结 (如三叶结) 沿某一方向不断拉长、压扁成细带状, 使纽结的交叉部分集中在很小的邻域内, 其余长直段曲率近似为零; 全曲率由交叉扭转部分贡献, 通过让带宽趋于零、扭转半径趋于零, 可使全曲率任意逼近 $4\pi$ 而不离开纽结类. 族中曲线始终是非平凡纽结, 但全曲率的下确界为 $4\pi$, 故找不到统一的 $\epsilon>0$.

