# week2

> **定义 1.2.5 (弧长参数化)**
> 
> 设 $\bs{r}$ 是正则 $C^{k}$ 曲线, 取 $s(t):=\int_{a}^{t}|\bs{r}'(u)|\,\rm{d}u=\rm{len}(.\bs{r}|_{[a,t]})$, $s$ 称为从起点 $a$ 量起的弧长. 若 $s$ 可反解出 $t=t(s)$, 则 $s$ 可作为新的参数, 得到弧长参数化 $\bs{r}(s):=\bs{r}(t(s))$.

> **命题 1.2.7 (弧长参数的判别)**
> 
> 设 $\bs{r}=\bs{r}(t)$ 是正则 $C^{k}$ 曲线, 则 $t$ 是弧长参数当且仅当 $|\fr{\rm{d}\bs{r}}{\rm{d}t}|\equiv1$.

> **定义 1.5.3 (曲率与主法向量)**
> 
> 若 $\dot{\bs{t}}$ 在一段上处处非零, 定义主法向量与曲率 $\bs{n}(s):=\fr{\dot{\bs{t}}(s)}{|\dot{\bs{t}}(s)|}$, $\kappa(s):=|\dot{\bs{t}}(s)|$, 则 $\dot{\bs{t}}(s)=\kappa(s)\bs{n}(s)$.

> **定义 1.5.5 (副法向量与 Frenet 标架)**
> 
> 取副法向量 $\bs{b}(s):=\bs{t}(s)\wedge\bs{n}(s)$. 由 $\bs{t}\perp\bs{n}$ 且二者均为单位向量, $\bs{b}$ 与 $\bs{t}$, $\bs{n}$ 都垂直, 且 $|\bs{b}|=1$. 故 $\{\bs{t},\bs{n},\bs{b}\}$ 构成右手单位正交系, 称为 $\bs{r}$ 的 Frenet 标架.

> **定义 1.5.6 (空间 Frenet 方程)**
> 
> $\fr{\rm{d}}{\rm{d}s}\begin{bmatrix}\bs{t}\\\bs{n}\\\bs{b}\end{bmatrix}=\begin{bmatrix}0&\kappa&0\\-\kappa&0&\tau\\0&-\tau&0\end{bmatrix}\begin{bmatrix}\bs{t}\\\bs{n}\\\bs{b}\end{bmatrix}$, 即 $\dot{\bs{t}}=\kappa\bs{n}$, $\dot{\bs{n}}=-\kappa\bs{t}+\tau\bs{b}$, $\dot{\bs{b}}=-\tau\bs{n}$.

> **定理 1.5.9 (空间曲线基本定理)**
> 
> 在 $E^{3}$ 上相差一个保向等距变换 (刚体运动) 的意义下, 给定 $\kappa\in{}C^{1}$ ($\kappa>0$) 与 $\tau\in{}C^{1}$, 存在唯一弧长参数曲线 $\bs{r}(s)$ 以 $\kappa$, $\tau$ 为曲率与挠率.

> **命题 1.5.10 (一般参数下的曲率与挠率公式)**
> 
> 设 $\bs{r}=\bs{r}(t)$ 是一般参数 (非弧长) 的正则 $C^{3}$ 曲线, 记 $v:=|\bs{r}'|$, $w:=|\bs{r}'\wedge\bs{r}''|$, 则 $\kappa=\fr{w}{v^{3}}$, $\tau=\fr{(\bs{r}',\bs{r}'',\bs{r}''')}{w^{2}}$, 其中 $(\bs{a},\bs{b},\bs{c}):=\lang\bs{a}\wedge\bs{b},\bs{c}\rang=\det(\bs{a},\bs{b},\bs{c})$ 为混合积.

> **例 1.8.1 (切线像)**
> 
> 设 $\bs{r}=\bs{r}(s)$ 是以弧长 $s$ 为参数的正则曲线, 且 $\kappa(s)>0$ 对一切 $s$ 成立, Frenet 标架为 $\{\bs{t},\bs{n},\bs{b}\}$. 单位切向量 $\bs{t}(s)$ 可视作单位球面 $S^{2}(1)$ 上的一条曲线 $\tilde{\bs{r}}(s):=\bs{t}(s)$, 称为 $\bs{r}$ 的切线像. 以 $\sigma$ 记切线像的弧长参数, 则 $\rm{d}\sigma=\kappa\,\rm{d}s$, 且切线像的曲率与挠率为 $\kappa=\sqrt{1+(\fr{\tau}{\kappa})^{2}}$, $\tau=\fr{1}{\kappa}\cdot\fr{(\fr{\tau}{\kappa})'}{1+(\fr{\tau}{\kappa})^{2}}$.

## 1.11 (副法向量积分曲线与曲率挠率互换)

设弧长参数曲线 $C:\bs{r}=\bs{r}(s)$ 的曲率 $\kappa>0$, 挠率 $\tau>0$, $\bs{b}(s)$ 是 $\bs{r}$ 的副法向量, 定义曲线 $\tilde{C}$: $\tilde{\bs{r}}(s)=\int_0^s\bs{b}(u)\rm{d}u$. 证明: $s$ 是曲线 $\tilde{C}$ 的弧长参数且 $\tilde\kappa=\tau$, $\tilde\tau=\kappa$;

### 解答 1.11

(1) 由微积分基本定理, $\tilde{\bs{r}}'(s)=\bs{b}(s)$, 由**定义 1.5.5 (副法向量与 Frenet 标架)** 知 $\bs{b}$ 是单位向量, 故 $|\tilde{\bs{r}}'|\equiv1$, 由**命题 1.2.7 (弧长参数的判别)**, $s$ 是 $\tilde{C}$ 的弧长参数. $\bq$ 于是 $\tilde{C}$ 的单位切向量为 $\tilde{\bs{t}}=\tilde{\bs{r}}'=\bs{b}$. 对它求导得 $\dot{\tilde{\bs{t}}}=\dot{\bs{b}}=-\tau\bs{n}$. 由 $\tau>0$ 得 $|\dot{\tilde{\bs{t}}}|=\tau>0$, 故 $\tilde{\kappa}=|\dot{\tilde{\bs{t}}}|=\tau$, $\bq$ $\tilde{\bs{n}}=\fr{\dot{\tilde{\bs{t}}}}{\tilde{\kappa}}=-\bs{n}$. 而 $\tilde{C}$ 的副法向量为 $\tilde{\bs{b}}=\tilde{\bs{t}}\wedge\tilde{\bs{n}}=\bs{b}\wedge(-\bs{n})=-(\bs{b}\wedge\bs{n})=\bs{t}$. 对它求导, $\dot{\tilde{\bs{b}}}=\dot{\bs{t}}=\kappa\bs{n}$; 而 $\tilde{C}$ 的 Frenet 方程给出 $\dot{\tilde{\bs{b}}}=-\tilde{\tau}\,\tilde{\bs{n}}=\tilde{\tau}\,\bs{n}$. 比较两式得 $\tilde{\tau}=\kappa$. $\bq$

## 1.12 (切线像的曲率与挠率)

给定曲线 $\bs{r}(s)$, 它的曲率和挠率分别是 $\kappa,\tau$; $\bs{r}(s)$ 的单位切向量 $\bs{t}(s)$ 可视作单位球面 $S^{2}$ 上的一条曲线, 称为曲线 $\bs{r}(s)$ 的切线像. 证明: 曲线 $\tilde{\bs{r}}(s)=\bs{t}(s)$ 的曲率, 挠率分别为 $\tilde\kappa=\sqrt{1+(\fr{\tau}{\kappa})^2}$, $\tilde\tau=\fr{1}{\kappa}\cdot\fr{(\fr{\tau}{\kappa})'}{1+(\fr{\tau}{\kappa})^{2}}$.

### 解答 1.12

由**定义 1.5.6 (空间 Frenet 方程)**, $\fr{\rm{d}\tilde{\bs{r}}}{\rm{d}s}=\dot{\bs{t}}=\kappa\bs{n}$, 故依据**定义 1.2.5 (弧长参数化)**, 切线像的弧长参数 $\tilde{s}$ 满足 $\fr{\rm{d}\tilde{s}}{\rm{d}s}=|\fr{\rm{d}\tilde{\bs{r}}}{\rm{d}s}|=\kappa$, 则 $\tilde{\bs{t}}=\fr{\rm{d}\tilde{\bs{r}}}{\rm{d}\tilde{s}}=\fr1\kappa\fr{\rm{d}\tilde{\bs{r}}}{\rm{d}s}=\bs{n}$. 定义 $\lambda=\fr\tau\kappa$, 进而 $\fr{\rm{d}\tilde{\bs{t}}}{\rm{d}\tilde{s}}=\fr{1}{\kappa}(-\kappa\bs{t}+\tau\bs{b})=-\bs{t}+\lambda\bs{b}$. 则 $\tilde{\kappa}=|\fr{\rm{d}\tilde{\bs{t}}}{\rm{d}\tilde{s}}|=\sqrt{1+\lambda^{2}}$, $\bq$ 且 $\tilde{\bs{n}}=\fr{\rm{d}\tilde{\bs{t}}}{\rm{d}\tilde{s}}/|\fr{\rm{d}\tilde{\bs{t}}}{\rm{d}\tilde{s}}|=\fr{-\bs{t}+\lambda\bs{b}}{\sqrt{1+\lambda^{2}}}$, $\tilde{\bs{b}}=\tilde{\bs{t}}\wedge\tilde{\bs{n}}=\fr{\bs{b}+\lambda\bs{t}}{\sqrt{1+\lambda^{2}}}$. 对 $\tilde{\bs{b}}$ 求导, 记 $\lambda'=\fr{\rm{d}\lambda}{\rm{d}s}$, $\fr{\rm{d}\tilde{\bs{b}}}{\rm{d}s}=\fr{(-\tau\bs{n}+\lambda'\bs{t}+\lambda\kappa\bs{n})(1+\lambda^{2})-\lambda\lambda'(\bs{b}+\lambda\bs{t})}{(1+\lambda^{2})^{3/2}}=\fr{\lambda'(\bs{t}-\lambda\bs{b})}{(1+\lambda^{2})^{3/2}}=\fr{-\lambda'\sqrt{1+\lambda^{2}}\,\tilde{\bs{n}}}{(1+\lambda^{2})^{3/2}}=-\fr{\lambda'}{1+\lambda^{2}}\tilde{\bs{n}}$. 则 $\fr{\rm{d}\tilde{\bs{b}}}{\rm{d}\tilde{s}}=-\fr{1}{\kappa}\cdot\fr{\lambda'}{1+\lambda^{2}}\tilde{\bs{n}}$, 与 $\fr{\rm{d}\tilde{\bs{b}}}{\rm{d}\tilde{s}}=-\tilde{\tau}\,\tilde{\bs{n}}$ 比较, 由 $\tilde{\bs{n}}\ne\bs0$ 得 $\tilde\tau=\fr{1}{\kappa}\cdot\fr{\lambda'}{1+\lambda^{2}}$. $\bq$

## 1.16 (曲率作为切线距离的二阶逼近)

设 $P_0$ 是 $E^{3}$ 的曲线 $\tilde{C}$ 上一点, $P$ 是 $\tilde{C}$ 上 $P_0$ 的邻近点, $l$ 是 $P_0$ 处的切线; 证明: $\lim_{P\to{}P_0}\fr{2d(P,l)}{d^2(P_0,P)}=\kappa(P_0)$, 这里 $d$ 表示 $E^{3}$ 的距离.

### 解答 1.16

设 $\bs{r}=\bs{r}(s)$ 以弧长为参数, $P_0=\bs{r}(0)$, $P=\bs{r}(s)$, $s\to0$; $l$ 是过 $P_0$, 方向为 $\bs{t}(0)$ 的直线. 点到直线的距离为

$$
d(P,l)=|(\bs{r}(s)-\bs{r}(0))\wedge\bs{t}(0)|.\tag{1.16-1}
$$

由**定义 1.5.6 (空间 Frenet 方程)** 有 $\dot{\bs{r}}=\bs{t}$ 与 $\dot{\bs{t}}=\kappa\bs{n}$. 作 Taylor 展开, $\bs{r}(s)=\bs{r}(0)+s\bs{t}(0)+\fr{s^{2}}{2}\kappa(0)\bs{n}(0)+O(s^{3})$. 代入式 (1.16-1), 依据**定义 1.5.5 (副法向量与 Frenet 标架)**, 有 $\bs{t}\wedge\bs{t}=\bs0$ 与 $\bs{n}\wedge\bs{t}=-\bs{b}$. 则 $(\bs{r}(s)-\bs{r}(0))\wedge\bs{t}(0)=\fr{s^{2}}{2}\kappa(0)(-\bs{b}(0))+O(s^{3})$, 由 $|\bs{b}|=1$ 得 $d(P,l)=\fr{s^{2}}{2}\kappa(0)+O(s^{3})$. 又 $|\bs{t}|=1$, 故 $d(P_0,P)=|\bs{r}(s)-\bs{r}(0)|=|s\bs{t}(0)+O(s^{2})|=s+O(s^{2})$, 即 $d^{2}(P_0,P)=s^{2}+O(s^{3})$. 于是 $\fr{2d(P,l)}{d^{2}(P_0,P)}=\fr{s^{2}\kappa(0)+O(s^{3})}{s^{2}+O(s^{3})}=\kappa(0)(1+O(s))\longrightarrow\kappa(0)=\kappa(P_0)$. $\bq$

## 1.17 (满足 $\tau=c\kappa$ 的一般螺旋线)

求满足 $\tau=c\kappa$ ($c$ 为常数, $\kappa>0$) 的曲线.

### 解答 1.17

已知满足 $\tau=c\kappa$ ($c$ 为常数, $\kappa>0$) 的曲线为一般螺旋线, 故只需证明曲线的切向量 $\bs{t}$ 与一个固定方向 $\bs{v}$ 的夹角恒定. 令 $\bs{v}=c\bs{t}+\bs{b}$. 沿弧长求导, 代入 $\tau=c\kappa$: $\dot{\bs{v}}=c\kappa\bs{n}-\tau\bs{n}=\bs0$, 故 $\bs{v}$ 是常向量. 又 $\lang\bs{t},\bs{v}\rang=c\lang\bs{t},\bs{t}\rang+\lang\bs{t},\bs{b}\rang=c$, 即切向量 $\bs{t}$ 与固定方向 $\bs{v}$ 的夹角恒定. $\bq$

## 1.19 (旋转向量)

求沿曲线的向量场 $\bs{v}(s)$, 使其同时满足: $\dot{\bs{t}}(s)=\bs{v}(s)\wedge\bs{t}(s)$, $\dot{\bs{n}}(s)=\bs{v}(s)\wedge\bs{n}(s)$, $\dot{\bs{b}}(s)=\bs{v}(s)\wedge\bs{b}(s)$.

### 解答 1.19

设 $\bs{v}=\alpha\bs{t}+\beta\bs{n}+\gamma\bs{b}$ 满足三式. 由**定义 1.5.6 (空间 Frenet 方程)** 有 $\bs{v}\wedge\bs{t}=\dot{\bs{t}}=\kappa\bs{n}$, 则 $\bs{v}\wedge\bs{t}=\alpha\bs0+\beta(-\bs{b})+\gamma\bs{n}=-\beta\bs{b}+\gamma\bs{n}=\kappa\bs{n}$, 故 $\beta=0$, $\gamma=\kappa$. 再由 $\bs{v}\wedge\bs{b}=\dot{\bs{b}}=-\tau\bs{n}$ 得 $-\alpha\bs{n}=-\tau\bs{n}$, 故 $\alpha=\tau$. 于是 $\bs{v}=\tau\bs{t}+\kappa\bs{b}$. $\bq$

## 1.20 (两条曲线合同的判定)

证明: 曲线 $\bs{r}(t)=(t+\sqrt3\sin{}t,2\cos{}t,\sqrt3t-\sin{}t)$ 与曲线 $\tilde{\bs{r}}(t)=(2\cos\fr{t}{2},2\sin\fr{t}{2},-t)$ 是合同的.

### 解答 1.20

两曲线合同即相差 $E^{3}$ 的一个等距变换. 由**定理 1.5.9 (空间曲线基本定理)**, 只需二者有相同的曲率与挠率; 曲率与挠率按**命题 1.5.10 (一般参数下的曲率与挠率公式)** 计算. 曲线 $\bs{r}$. 求导: $\bs{r}'=(1+\sqrt3\cos{}t,-2\sin{}t,\sqrt3-\cos{}t)$, $\bs{r}''=(-\sqrt3\sin{}t,-2\cos{}t,\sin{}t)$, $\bs{r}'''=(-\sqrt3\cos{}t,2\sin{}t,\cos{}t)$. 于是 $v^{2}=8$, $v=2\sqrt2$, $\bs{r}'\wedge\bs{r}''=(-2+2\sqrt3\cos{}t,-4\sin{}t,-2\cos{}t-2\sqrt3)$, $w^{2}=32$, $w=4\sqrt2$, $(\bs{r}',\bs{r}'',\bs{r}''')=-8$. 故 $\kappa=\fr{w}{v^{3}}=\fr{1}{4}$, $\tau=\fr{(\bs{r}',\bs{r}'',\bs{r}''')}{w^{2}}=-\fr{1}{4}$. $\bq$ 曲线 $\tilde{\bs{r}}$. 求导: $\tilde{\bs{r}}'=(-\sin\fr{t}{2},\cos\fr{t}{2},-1)$, $\tilde{\bs{r}}''=(-\fr{1}{2}\cos\fr{t}{2},-\fr{1}{2}\sin\fr{t}{2},0)$, $\tilde{\bs{r}}'''=(\fr{1}{4}\sin\fr{t}{2},-\fr{1}{4}\cos\fr{t}{2},0)$. 于是 $\tilde{v}^{2}=2$, $\tilde{v}=\sqrt2$, $\tilde{\bs{r}}'\wedge\tilde{\bs{r}}''=(-\fr{1}{2}\sin\fr{t}{2},\fr{1}{2}\cos\fr{t}{2},\fr{1}{2})$, $\tilde{w}^{2}=\fr{1}{2}$, $\tilde{w}=\fr{1}{\sqrt2}$, $(\tilde{\bs{r}}',\tilde{\bs{r}}'',\tilde{\bs{r}}''')=-\fr{1}{8}$. 故 $\tilde{\kappa}=\fr{\tilde{w}}{\tilde{v}^{3}}=\fr{1/\sqrt2}{2\sqrt2}=\fr{1}{4}$, $\tilde{\tau}=\fr{(\tilde{\bs{r}}',\tilde{\bs{r}}'',\tilde{\bs{r}}''')}{\tilde{w}^{2}}=-\fr{1}{4}$. $\bq$

## 2 (非平凡纽结全曲率的下确界)

回忆 Fáry-Milnor 定理: 设 $\gamma:[0,L]\to{}E^{3}$ 是一条光滑弧长参数简单闭曲线. 如果 $\gamma$ 是一个非平凡纽结, 则其全曲率积分满足 $\int_\gamma\kappa(s)\rm{d}s>4\pi$. 思考: 是否存在 $\ep>0$, 对任何非平凡纽结 $\gamma$, 满足 $\int_\gamma\kappa(s)\rm{d}s\ge4\pi+\ep$? 若存在, 请证明; 若不存在, 请说明理由.

### 解答 2

不存在这样的 $\ep>0$; 全体非平凡纽结的全曲率的下确界恰为 $4\pi$. 若存在 $\ep>0$ 使一切非平凡纽结满足 $\int_{\gamma}\kappa\,\rm{d}s\ge4\pi+\ep$, 则存在一个 $\delta<\ep$ 的纽结, 得 $\int_{\gamma}\kappa\,\rm{d}s<4\pi+\delta<4\pi+\ep$, 矛盾. 故不存在这样的 $\ep$, 下确界 $4\pi$ 被任意接近而不被取到. $\bq$
