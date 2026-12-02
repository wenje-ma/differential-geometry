# week2

> **定义 1.2.5 (弧长参数化)**
> 
> 设 $\boldsymbol{r}$ 是正则 $C^{k}$ 曲线, 取 $s(t):=\int_{a}^{t}|\boldsymbol{r}'(u)|\,\mathrm{d}u=\mathrm{len}(.\boldsymbol{r}|_{[a,t]})$, $s$ 称为从起点 $a$ 量起的弧长. 若 $s$ 可反解出 $t=t(s)$, 则 $s$ 可作为新的参数, 得到弧长参数化 $\boldsymbol{r}(s):=\boldsymbol{r}(t(s))$.

> **命题 1.2.7 (弧长参数的判别)**
> 
> 设 $\boldsymbol{r}=\boldsymbol{r}(t)$ 是正则 $C^{k}$ 曲线, 则 $t$ 是弧长参数当且仅当 $|\frac{\mathrm{d}\boldsymbol{r}}{\mathrm{d}t}|\equiv1$.

> **定义 1.5.3 (曲率与主法向量)**
> 
> 若 $\dot{\boldsymbol{t}}$ 在一段上处处非零, 定义主法向量与曲率 $\boldsymbol{n}(s):=\frac{\dot{\boldsymbol{t}}(s)}{|\dot{\boldsymbol{t}}(s)|}$, $\kappa(s):=|\dot{\boldsymbol{t}}(s)|$, 则 $\dot{\boldsymbol{t}}(s)=\kappa(s)\boldsymbol{n}(s)$.

> **定义 1.5.5 (副法向量与 Frenet 标架)**
> 
> 取副法向量 $\boldsymbol{b}(s):=\boldsymbol{t}(s)\wedge\boldsymbol{n}(s)$. 由 $\boldsymbol{t}\perp\boldsymbol{n}$ 且二者均为单位向量, $\boldsymbol{b}$ 与 $\boldsymbol{t}$, $\boldsymbol{n}$ 都垂直, 且 $|\boldsymbol{b}|=1$. 故 $\{\boldsymbol{t},\boldsymbol{n},\boldsymbol{b}\}$ 构成右手单位正交系, 称为 $\boldsymbol{r}$ 的 Frenet 标架.

> **定义 1.5.6 (空间 Frenet 方程)**
> 
> $\frac{\mathrm{d}}{\mathrm{d}s}\begin{bmatrix}\boldsymbol{t}\\\boldsymbol{n}\\\boldsymbol{b}\end{bmatrix}=\begin{bmatrix}0&\kappa&0\\-\kappa&0&\tau\\0&-\tau&0\end{bmatrix}\begin{bmatrix}\boldsymbol{t}\\\boldsymbol{n}\\\boldsymbol{b}\end{bmatrix}$, 即 $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $\dot{\boldsymbol{n}}=-\kappa\boldsymbol{t}+\tau\boldsymbol{b}$, $\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$.

> **定理 1.5.9 (空间曲线基本定理)**
> 
> 在 $E^{3}$ 上相差一个保向等距变换 (刚体运动) 的意义下, 给定 $\kappa\in{}C^{1}$ ($\kappa>0$) 与 $\tau\in{}C^{1}$, 存在唯一弧长参数曲线 $\boldsymbol{r}(s)$ 以 $\kappa$, $\tau$ 为曲率与挠率.

> **命题 1.5.10 (一般参数下的曲率与挠率公式)**
> 
> 设 $\boldsymbol{r}=\boldsymbol{r}(t)$ 是一般参数 (非弧长) 的正则 $C^{3}$ 曲线, 记 $v:=|\boldsymbol{r}'|$, $w:=|\boldsymbol{r}'\wedge\boldsymbol{r}''|$, 则 $\kappa=\frac{w}{v^{3}}$, $\tau=\frac{(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')}{w^{2}}$, 其中 $(\boldsymbol{a},\boldsymbol{b},\boldsymbol{c}):=\lang\boldsymbol{a}\wedge\boldsymbol{b},\boldsymbol{c}\rang=\det(\boldsymbol{a},\boldsymbol{b},\boldsymbol{c})$ 为混合积.

> **例 1.8.1 (切线像)**
> 
> 设 $\boldsymbol{r}=\boldsymbol{r}(s)$ 是以弧长 $s$ 为参数的正则曲线, 且 $\kappa(s)>0$ 对一切 $s$ 成立, Frenet 标架为 $\{\boldsymbol{t},\boldsymbol{n},\boldsymbol{b}\}$. 单位切向量 $\boldsymbol{t}(s)$ 可视作单位球面 $S^{2}(1)$ 上的一条曲线 $\widetilde{\boldsymbol{r}}(s):=\boldsymbol{t}(s)$, 称为 $\boldsymbol{r}$ 的切线像. 以 $\sigma$ 记切线像的弧长参数, 则 $\mathrm{d}\sigma=\kappa\,\mathrm{d}s$, 且切线像的曲率与挠率为 $\kappa=\sqrt{1+(\frac{\tau}{\kappa})^{2}}$, $\tau=\frac{1}{\kappa}\cdot\frac{(\frac{\tau}{\kappa})'}{1+(\frac{\tau}{\kappa})^{2}}$.

## 1.11 (副法向量积分曲线与曲率挠率互换)

设弧长参数曲线 $C:\boldsymbol{r}=\boldsymbol{r}(s)$ 的曲率 $\kappa>0$, 挠率 $\tau>0$, $\boldsymbol{b}(s)$ 是 $\boldsymbol{r}$ 的副法向量, 定义曲线 $\widetilde{C}$: $\widetilde{\boldsymbol{r}}(s)=\int_0^s\boldsymbol{b}(u)\mathrm{d}u$. 证明: $s$ 是曲线 $\widetilde{C}$ 的弧长参数且 $\widetilde\kappa=\tau$, $\widetilde\tau=\kappa$;

### 解答 1.11

(1) 由微积分基本定理, $\widetilde{\boldsymbol{r}}'(s)=\boldsymbol{b}(s)$, 由**定义 1.5.5 (副法向量与 Frenet 标架)** 知 $\boldsymbol{b}$ 是单位向量, 故 $|\widetilde{\boldsymbol{r}}'|\equiv1$, 由**命题 1.2.7 (弧长参数的判别)**, $s$ 是 $\widetilde{C}$ 的弧长参数. $\blacksquare$ 于是 $\widetilde{C}$ 的单位切向量为 $\widetilde{\boldsymbol{t}}=\widetilde{\boldsymbol{r}}'=\boldsymbol{b}$. 对它求导得 $\dot{\widetilde{\boldsymbol{t}}}=\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$. 由 $\tau>0$ 得 $|\dot{\widetilde{\boldsymbol{t}}}|=\tau>0$, 故 $\widetilde{\kappa}=|\dot{\widetilde{\boldsymbol{t}}}|=\tau$, $\blacksquare$ $\widetilde{\boldsymbol{n}}=\frac{\dot{\widetilde{\boldsymbol{t}}}}{\widetilde{\kappa}}=-\boldsymbol{n}$. 而 $\widetilde{C}$ 的副法向量为 $\widetilde{\boldsymbol{b}}=\widetilde{\boldsymbol{t}}\wedge\widetilde{\boldsymbol{n}}=\boldsymbol{b}\wedge(-\boldsymbol{n})=-(\boldsymbol{b}\wedge\boldsymbol{n})=\boldsymbol{t}$. 对它求导, $\dot{\widetilde{\boldsymbol{b}}}=\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$; 而 $\widetilde{C}$ 的 Frenet 方程给出 $\dot{\widetilde{\boldsymbol{b}}}=-\widetilde{\tau}\,\widetilde{\boldsymbol{n}}=\widetilde{\tau}\,\boldsymbol{n}$. 比较两式得 $\widetilde{\tau}=\kappa$. $\blacksquare$

## 1.12 (切线像的曲率与挠率)

给定曲线 $\boldsymbol{r}(s)$, 它的曲率和挠率分别是 $\kappa,\tau$; $\boldsymbol{r}(s)$ 的单位切向量 $\boldsymbol{t}(s)$ 可视作单位球面 $S^{2}$ 上的一条曲线, 称为曲线 $\boldsymbol{r}(s)$ 的切线像. 证明: 曲线 $\widetilde{\boldsymbol{r}}(s)=\boldsymbol{t}(s)$ 的曲率, 挠率分别为 $\widetilde\kappa=\sqrt{1+(\frac{\tau}{\kappa})^2}$, $\widetilde\tau=\frac{1}{\kappa}\cdot\frac{(\frac{\tau}{\kappa})'}{1+(\frac{\tau}{\kappa})^{2}}$.

### 解答 1.12

由**定义 1.5.6 (空间 Frenet 方程)**, $\frac{\mathrm{d}\widetilde{\boldsymbol{r}}}{\mathrm{d}s}=\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, 故依据**定义 1.2.5 (弧长参数化)**, 切线像的弧长参数 $\widetilde{s}$ 满足 $\frac{\mathrm{d}\widetilde{s}}{\mathrm{d}s}=|\frac{\mathrm{d}\widetilde{\boldsymbol{r}}}{\mathrm{d}s}|=\kappa$, 则 $\widetilde{\boldsymbol{t}}=\frac{\mathrm{d}\widetilde{\boldsymbol{r}}}{\mathrm{d}\widetilde{s}}=\frac1\kappa\frac{\mathrm{d}\widetilde{\boldsymbol{r}}}{\mathrm{d}s}=\boldsymbol{n}$. 定义 $\lambda=\frac\tau\kappa$, 进而 $\frac{\mathrm{d}\widetilde{\boldsymbol{t}}}{\mathrm{d}\widetilde{s}}=\frac{1}{\kappa}(-\kappa\boldsymbol{t}+\tau\boldsymbol{b})=-\boldsymbol{t}+\lambda\boldsymbol{b}$. 则 $\widetilde{\kappa}=|\frac{\mathrm{d}\widetilde{\boldsymbol{t}}}{\mathrm{d}\widetilde{s}}|=\sqrt{1+\lambda^{2}}$, $\blacksquare$ 且 $\widetilde{\boldsymbol{n}}=\frac{\mathrm{d}\widetilde{\boldsymbol{t}}}{\mathrm{d}\widetilde{s}}/|\frac{\mathrm{d}\widetilde{\boldsymbol{t}}}{\mathrm{d}\widetilde{s}}|=\frac{-\boldsymbol{t}+\lambda\boldsymbol{b}}{\sqrt{1+\lambda^{2}}}$, $\widetilde{\boldsymbol{b}}=\widetilde{\boldsymbol{t}}\wedge\widetilde{\boldsymbol{n}}=\frac{\boldsymbol{b}+\lambda\boldsymbol{t}}{\sqrt{1+\lambda^{2}}}$. 对 $\widetilde{\boldsymbol{b}}$ 求导, 记 $\lambda'=\frac{\mathrm{d}\lambda}{\mathrm{d}s}$, $\frac{\mathrm{d}\widetilde{\boldsymbol{b}}}{\mathrm{d}s}=\frac{(-\tau\boldsymbol{n}+\lambda'\boldsymbol{t}+\lambda\kappa\boldsymbol{n})(1+\lambda^{2})-\lambda\lambda'(\boldsymbol{b}+\lambda\boldsymbol{t})}{(1+\lambda^{2})^{3/2}}=\frac{\lambda'(\boldsymbol{t}-\lambda\boldsymbol{b})}{(1+\lambda^{2})^{3/2}}=\frac{-\lambda'\sqrt{1+\lambda^{2}}\,\widetilde{\boldsymbol{n}}}{(1+\lambda^{2})^{3/2}}=-\frac{\lambda'}{1+\lambda^{2}}\widetilde{\boldsymbol{n}}$. 则 $\frac{\mathrm{d}\widetilde{\boldsymbol{b}}}{\mathrm{d}\widetilde{s}}=-\frac{1}{\kappa}\cdot\frac{\lambda'}{1+\lambda^{2}}\widetilde{\boldsymbol{n}}$, 与 $\frac{\mathrm{d}\widetilde{\boldsymbol{b}}}{\mathrm{d}\widetilde{s}}=-\widetilde{\tau}\,\widetilde{\boldsymbol{n}}$ 比较, 由 $\widetilde{\boldsymbol{n}}\ne\boldsymbol0$ 得 $\widetilde\tau=\frac{1}{\kappa}\cdot\frac{\lambda'}{1+\lambda^{2}}$. $\blacksquare$

## 1.16 (曲率作为切线距离的二阶逼近)

设 $P_0$ 是 $E^{3}$ 的曲线 $\widetilde{C}$ 上一点, $P$ 是 $\widetilde{C}$ 上 $P_0$ 的邻近点, $l$ 是 $P_0$ 处的切线; 证明: $\lim_{P\to{}P_0}\frac{2d(P,l)}{d^2(P_0,P)}=\kappa(P_0)$, 这里 $d$ 表示 $E^{3}$ 的距离.

### 解答 1.16

设 $\boldsymbol{r}=\boldsymbol{r}(s)$ 以弧长为参数, $P_0=\boldsymbol{r}(0)$, $P=\boldsymbol{r}(s)$, $s\to0$; $l$ 是过 $P_0$, 方向为 $\boldsymbol{t}(0)$ 的直线. 点到直线的距离为

$$
d(P,l)=|(\boldsymbol{r}(s)-\boldsymbol{r}(0))\wedge\boldsymbol{t}(0)|.
$$

由 $\dot{\boldsymbol{r}}=\boldsymbol{t}$ 与 $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$ (**定义 1.5.3 (曲率与主法向量)**, **定义 1.5.6 (空间 Frenet 方程)**) 作 Taylor 展开,

$$
\boldsymbol{r}(s)=\boldsymbol{r}(0)+s\boldsymbol{t}(0)+\frac{s^{2}}{2}\kappa(0)\boldsymbol{n}(0)+O(s^{3}).
$$

代入上式, 用 $\boldsymbol{t}\wedge\boldsymbol{t}=\boldsymbol0$ 与 $\boldsymbol{n}\wedge\boldsymbol{t}=-\boldsymbol{b}$ (**定义 1.5.5 (副法向量与 Frenet 标架)**),

$$
(\boldsymbol{r}(s)-\boldsymbol{r}(0))\wedge\boldsymbol{t}(0)
=\frac{s^{2}}{2}\kappa(0)(-\boldsymbol{b}(0))+O(s^{3}),
$$

由 $|\boldsymbol{b}|=1$ 得 $d(P,l)=\frac{s^{2}}{2}\kappa(0)+O(s^{3})$. 又 $|\boldsymbol{t}|=1$, 故

$$
d(P_0,P)=|\boldsymbol{r}(s)-\boldsymbol{r}(0)|=|s\boldsymbol{t}(0)+O(s^{2})|=s+O(s^{2}),
$$

即 $d^{2}(P_0,P)=s^{2}+O(s^{3})$. 于是

$$
\frac{2d(P,l)}{d^{2}(P_0,P)}
=\frac{s^{2}\kappa(0)+O(s^{3})}{s^{2}+O(s^{3})}
=\kappa(0)(1+O(s))\longrightarrow\kappa(0)=\kappa(P_0).
$$

$\blacksquare$

## 1.17 (满足 $\tau=c\kappa$ 的一般螺旋线)

求满足 $\tau=c\kappa$ ($c$ 为常数, $\kappa>0$) 的曲线.

### 解答 1.17

设 $\{\boldsymbol{t},\boldsymbol{n},\boldsymbol{b}\}$ 为 Frenet 标架 (**定义 1.5.5 (副法向量与 Frenet 标架)**), $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$ (**定义 1.5.6 (空间 Frenet 方程)**). 令

$$
\boldsymbol{v}:=\frac{c\boldsymbol{t}+\boldsymbol{b}}{\sqrt{1+c^{2}}},
$$

它是单位向量. 沿弧长求导, 代入 $\tau=c\kappa$,

$$
\dot{\boldsymbol{v}}=\frac{c\kappa\boldsymbol{n}-\tau\boldsymbol{n}}{\sqrt{1+c^{2}}}
=\frac{(c\kappa-\tau)\boldsymbol{n}}{\sqrt{1+c^{2}}}=\boldsymbol0,
$$

故 $\boldsymbol{v}$ 是常向量. 又

$$
\lang\boldsymbol{t},\boldsymbol{v}\rang
=\frac{c\lang\boldsymbol{t},\boldsymbol{t}\rang+\lang\boldsymbol{t},\boldsymbol{b}\rang}{\sqrt{1+c^{2}}}
=\frac{c}{\sqrt{1+c^{2}}},
$$

即切向量 $\boldsymbol{t}$ 与固定方向 $\boldsymbol{v}$ 的夹角恒定.

反之, 设 $\boldsymbol{t}$ 与某个定常单位向量 $\boldsymbol{v}$ 的夹角 $\alpha$ 恒定. 由 $\lang\boldsymbol{t},\boldsymbol{v}\rang\equiv\cos\alpha$ 求导得 $\lang\kappa\boldsymbol{n},\boldsymbol{v}\rang=0$, 即 $\boldsymbol{v}\perp\boldsymbol{n}$, 故 $\boldsymbol{v}$ 落在 $\mathrm{span}\{\boldsymbol{t},\boldsymbol{b}\}$ 内, 可写为 $\boldsymbol{v}=\lambda\boldsymbol{t}+\mu\boldsymbol{b}$, $\lambda$, $\mu$ 为常数. 求导并用 $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$,

$$
\boldsymbol0=\dot{\boldsymbol{v}}=\lambda\kappa\boldsymbol{n}-\mu\tau\boldsymbol{n}
=(\lambda\kappa-\mu\tau)\boldsymbol{n},
$$

由 $\boldsymbol{n}\ne\boldsymbol0$ 得 $\lambda\kappa=\mu\tau$. 若 $\mu\ne0$, 则 $\tau=\frac{\lambda}{\mu}\kappa$, 即 $\frac{\tau}{\kappa}$ 为常数 $c=\frac{\lambda}{\mu}$; 若 $\mu=0$, 则 $\lambda\ne0$ 且 $\kappa\equiv0$, 与 $\kappa>0$ 矛盾.

故满足 $\tau=c\kappa$ 的曲线恰为切向量与固定方向成定角的一般螺旋线, 常数 $c=\frac{\tau}{\kappa}$.

$\blacksquare$

## 1.19 (旋转向量)

求沿曲线的向量场 $\boldsymbol{v}(s)$, 使其同时满足: $\dot{\boldsymbol{t}}(s)=\boldsymbol{v}(s)\wedge\boldsymbol{t}(s)$, $\dot{\boldsymbol{n}}(s)=\boldsymbol{v}(s)\wedge\boldsymbol{n}(s)$, $\dot{\boldsymbol{b}}(s)=\boldsymbol{v}(s)\wedge\boldsymbol{b}(s)$.

### 解答 1.19

设 $\{\boldsymbol{t},\boldsymbol{n},\boldsymbol{b}\}$ 为 Frenet 标架 (**定义 1.5.5 (副法向量与 Frenet 标架)**), $\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$, $\dot{\boldsymbol{n}}=-\kappa\boldsymbol{t}+\tau\boldsymbol{b}$, $\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$ (**定义 1.5.6 (空间 Frenet 方程)**). 断言

$$
\boldsymbol{v}(s)=\tau(s)\boldsymbol{t}(s)+\kappa(s)\boldsymbol{b}(s).
$$

逐式验证. 用 $\boldsymbol{t}\wedge\boldsymbol{t}=\boldsymbol0$, $\boldsymbol{b}\wedge\boldsymbol{t}=\boldsymbol{n}$, $\boldsymbol{t}\wedge\boldsymbol{b}=-\boldsymbol{n}$, $\boldsymbol{b}\wedge\boldsymbol{n}=-\boldsymbol{t}$:

$$
\boldsymbol{v}\wedge\boldsymbol{t}=(\tau\boldsymbol{t}+\kappa\boldsymbol{b})\wedge\boldsymbol{t}=\kappa(\boldsymbol{b}\wedge\boldsymbol{t})=\kappa\boldsymbol{n}=\dot{\boldsymbol{t}},
$$

$$
\boldsymbol{v}\wedge\boldsymbol{n}=\tau(\boldsymbol{t}\wedge\boldsymbol{n})+\kappa(\boldsymbol{b}\wedge\boldsymbol{n})=\tau\boldsymbol{b}-\kappa\boldsymbol{t}=\dot{\boldsymbol{n}},
$$

$$
\boldsymbol{v}\wedge\boldsymbol{b}=\tau(\boldsymbol{t}\wedge\boldsymbol{b})=\tau(-\boldsymbol{n})=-\tau\boldsymbol{n}=\dot{\boldsymbol{b}}.
$$

三式全部成立.

唯一性. 设 $\boldsymbol{v}=\alpha\boldsymbol{t}+\beta\boldsymbol{n}+\gamma\boldsymbol{b}$ 也满足三式. 由 $\boldsymbol{v}\wedge\boldsymbol{t}=\dot{\boldsymbol{t}}=\kappa\boldsymbol{n}$ 与 $\boldsymbol{t}\wedge\boldsymbol{t}=\boldsymbol0$, $\boldsymbol{n}\wedge\boldsymbol{t}=-\boldsymbol{b}$, $\boldsymbol{b}\wedge\boldsymbol{t}=\boldsymbol{n}$,

$$
\boldsymbol{v}\wedge\boldsymbol{t}=\alpha\boldsymbol0+\beta(-\boldsymbol{b})+\gamma\boldsymbol{n}=-\beta\boldsymbol{b}+\gamma\boldsymbol{n}=\kappa\boldsymbol{n},
$$

故 $\beta=0$, $\gamma=\kappa$. 再由 $\boldsymbol{v}\wedge\boldsymbol{b}=\dot{\boldsymbol{b}}=-\tau\boldsymbol{n}$ 与 $\boldsymbol{t}\wedge\boldsymbol{b}=-\boldsymbol{n}$ 得 $-\alpha\boldsymbol{n}=-\tau\boldsymbol{n}$, 故 $\alpha=\tau$. 于是 $\boldsymbol{v}=\tau\boldsymbol{t}+\kappa\boldsymbol{b}$, 唯一.

$\blacksquare$

## 1.20 (两条曲线合同的判定)

证明: 曲线 $\boldsymbol{r}(t)=(t+\sqrt3\sin{}t,2\cos{}t,\sqrt3t-\sin{}t)$ 与曲线 $\widetilde{\boldsymbol{r}}(t)=(2\cos\frac{t}{2},2\sin\frac{t}{2},-t)$ 是合同的.

### 解答 1.20

两曲线合同即相差 $E^{3}$ 的一个等距变换. 由**定理 1.5.9 (空间曲线基本定理)**, 只需二者有相同的曲率与挠率; 曲率与挠率按**命题 1.5.10 (一般参数下的曲率与挠率公式)** 计算. 曲线 $\boldsymbol{r}$. 求导: $\boldsymbol{r}'=(1+\sqrt3\cos{}t,-2\sin{}t,\sqrt3-\cos{}t)$, $\boldsymbol{r}''=(-\sqrt3\sin{}t,-2\cos{}t,\sin{}t)$, $\boldsymbol{r}'''=(-\sqrt3\cos{}t,2\sin{}t,\cos{}t)$. 于是 $v^{2}=(1+\sqrt3\cos{}t)^{2}+4\sin^{2}t+(\sqrt3-\cos{}t)^{2}=8$, $v=2\sqrt2$, $\boldsymbol{r}'\wedge\boldsymbol{r}''=(-2+2\sqrt3\cos{}t,-4\sin{}t,-2\cos{}t-2\sqrt3)$, $w^{2}=(-2+2\sqrt3\cos{}t)^{2}+16\sin^{2}t+(-2\cos{}t-2\sqrt3)^{2}=32$, $w=4\sqrt2$, $(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')=\det\begin{bmatrix}1+\sqrt3\cos{}t&-2\sin{}t&\sqrt3-\cos{}t\\-\sqrt3\sin{}t&-2\cos{}t&\sin{}t\\-\sqrt3\cos{}t&2\sin{}t&\cos{}t\end{bmatrix}=-8$. 故 $\kappa=\frac{w}{v^{3}}=\frac{4\sqrt2}{16\sqrt2}=\frac{1}{4}$, $\tau=\frac{(\boldsymbol{r}',\boldsymbol{r}'',\boldsymbol{r}''')}{w^{2}}=\frac{-8}{32}=-\frac{1}{4}$. $\blacksquare$ 曲线 $\widetilde{\boldsymbol{r}}$. 求导: $\widetilde{\boldsymbol{r}}'=(-\sin\frac{t}{2},\cos\frac{t}{2},-1)$, $\widetilde{\boldsymbol{r}}''=(-\frac{1}{2}\cos\frac{t}{2},-\frac{1}{2}\sin\frac{t}{2},0)$, $\widetilde{\boldsymbol{r}}'''=(\frac{1}{4}\sin\frac{t}{2},-\frac{1}{4}\cos\frac{t}{2},0)$. 于是 $\widetilde{v}^{2}=\sin^{2}\frac{t}{2}+\cos^{2}\frac{t}{2}+1=2$, $\widetilde{v}=\sqrt2$, $\widetilde{\boldsymbol{r}}'\wedge\widetilde{\boldsymbol{r}}''=(-\frac{1}{2}\sin\frac{t}{2},\frac{1}{2}\cos\frac{t}{2},\frac{1}{2})$, $\widetilde{w}^{2}=\frac{1}{4}(\sin^{2}\frac{t}{2}+\cos^{2}\frac{t}{2})+\frac{1}{4}=\frac{1}{2}$, $\widetilde{w}=\frac{1}{\sqrt2}$, $(\widetilde{\boldsymbol{r}}',\widetilde{\boldsymbol{r}}'',\widetilde{\boldsymbol{r}}''')=\lang\widetilde{\boldsymbol{r}}'\wedge\widetilde{\boldsymbol{r}}'',\widetilde{\boldsymbol{r}}'''\rang=-\frac{1}{8}$. 故 $\widetilde{\kappa}=\frac{\widetilde{w}}{\widetilde{v}^{3}}=\frac{1/\sqrt2}{2\sqrt2}=\frac{1}{4}$, $\widetilde{\tau}=\frac{-1/8}{1/2}=-\frac{1}{4}$. $\blacksquare$

## 2 (非平凡纽结全曲率的下确界)

回忆 Fáry-Milnor 定理: 设 $\gamma:[0,L]\to{}E^{3}$ 是一条光滑弧长参数简单闭曲线. 如果 $\gamma$ 是一个非平凡纽结, 则其全曲率积分满足 $\int_\gamma\kappa(s)\mathrm{d}s>4\pi$. 思考: 是否存在 $\varepsilon>0$, 对任何非平凡纽结 $\gamma$, 满足 $\int_\gamma\kappa(s)\mathrm{d}s\ge4\pi+\varepsilon$? 若存在, 请证明; 若不存在, 请说明理由.

### 解答 2

不存在这样的 $\varepsilon>0$; 全体非平凡纽结的全曲率的下确界恰为 $4\pi$. 若存在 $\varepsilon>0$ 使一切非平凡纽结满足 $\int_{\gamma}\kappa\,\mathrm{d}s\ge4\pi+\varepsilon$, 则存在一个 $\delta<\varepsilon$ 的纽结, 得 $\int_{\gamma}\kappa\,\mathrm{d}s<4\pi+\delta<4\pi+\varepsilon$, 矛盾. 故不存在这样的 $\varepsilon$, 下确界 $4\pi$ 被任意接近而不被取到. $\blacksquare$
