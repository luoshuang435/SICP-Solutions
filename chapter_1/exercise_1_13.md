# 用数学归纳法证明比内公式（斐波那契通项）

已知斐波那契数列定义：

$$
F_0=0,\ F_1=1,\quad F_{n}=F_{n-1}+F_{n-2}\quad(n\ge 2)
$$

求证：

$$
F_n=\frac{1}{\sqrt{5}}\left[\left(\frac{1+\sqrt{5}}{2}\right)^n-\left(\frac{1-\sqrt{5}}{2}\right)^n\right]
$$

记

$$
\varphi=\frac{1+\sqrt{5}}{2},\quad \psi=\frac{1-\sqrt{5}}{2}
$$

公式简写：

$$
F_n=\frac{\varphi^n-\psi^n}{\sqrt{5}}
$$

---
## 基例

当 $n=0$：

$$
\frac{\varphi^0-\psi^0}{\sqrt{5}}=\frac{1-1}{\sqrt{5}}=0=F_0
$$

当 $n=1$：

$$
\frac{\varphi^1-\psi^1}{\sqrt{5}}=\frac{\sqrt{5}}{\sqrt{5}}=1=F_1
$$

基例成立。

## 归纳假设

假设对于 $n=k$ 和 $n=k-1$（$k\ge 1$），公式成立：

$$
F_k=\frac{\varphi^k-\psi^k}{\sqrt{5}},\quad
F_{k-1}=\frac{\varphi^{k-1}-\psi^{k-1}}{\sqrt{5}}
$$

## 归纳递推

$\varphi,\psi$ 是方程 $r^2=r+1$ 的根，满足：

$$
\varphi^{k+1}=\varphi^{k}+\varphi^{k-1},\quad \psi^{k+1}=\psi^{k}+\psi^{k-1}
$$

由递推定义：

$$
\begin{aligned}
F_{k+1} &= F_k + F_{k-1} \\
&= \frac{\varphi^k-\psi^k}{\sqrt{5}} + \frac{\varphi^{k-1}-\psi^{k-1}}{\sqrt{5}} \\
&= \frac{(\varphi^k+\varphi^{k-1}) - (\psi^k+\psi^{k-1})}{\sqrt{5}} \\
&= \frac{\varphi^{k+1}-\psi^{k+1}}{\sqrt{5}}
\end{aligned}
$$

所以 $n=k+1$ 时公式也成立。

## 结论

由数学归纳法，对所有整数 $n\ge 0$，

$$
\boldsymbol{F_n=\frac{\varphi^n-\psi^n}{\sqrt{5}}}
$$

成立。
