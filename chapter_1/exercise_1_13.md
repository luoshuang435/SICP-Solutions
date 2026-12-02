### 用数学归纳法证明斐波那契通项

已知斐波那契数列定义：

$$
F_0=0,\ F_1=1,\quad F_{n}=F_{n-1}+F_{n-2}\quad(n\ge 2)
$$

已知：

$$
\varphi=\frac{1+\sqrt{5}}{2},\quad \psi=\frac{1-\sqrt{5}}{2}
$$

求证：

$$
F_n=\frac{\varphi^n-\psi^n}{\sqrt{5}}
$$

---
### 基例

当 $n=0$：

$$
\frac{\varphi^0-\psi^0}{\sqrt{5}}=\frac{1-1}{\sqrt{5}}=0=F_0
$$

当 $n=1$：

$$
\frac{\varphi^1-\psi^1}{\sqrt{5}}=\frac{\sqrt{5}}{\sqrt{5}}=1=F_1
$$

基例成立。

### 归纳假设

假设对于 $n=k$ 和 $n=k-1$，公式成立：

$$
F_k=\frac{\varphi^k-\psi^k}{\sqrt{5}},\quad
F_{k-1}=\frac{\varphi^{k-1}-\psi^{k-1}}{\sqrt{5}}
$$

又 $\varphi,\psi$ 满足 $r^2=r+1$ ，所以：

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

所以 $n=k+1$ 时公式也成立。归纳完成。

### 最后证明

下一步我们注意到，由于 $-1 < \psi < 0$，于是：

$$
-1 < \psi^n < 1
$$

又因为 $\sqrt{5} > 2$，可得：

$$
-\frac12 < -\frac{1}{\sqrt{5}} < \frac{\psi^n}{\sqrt{5}} < \frac{1}{\sqrt{5}} < \frac12
$$

现在我们可以把 $\text{Fib}(n)$ 拆成两项：

$$
\text{Fib}(n) = \frac{\varphi^n - \psi^n}{\sqrt{5}} = \frac{\varphi^n}{\sqrt{5}} - \frac{\psi^n}{\sqrt{5}}
$$

该式可以改写为：

$$
\frac{\varphi^n}{\sqrt{5}} = \text{Fib}(n) + \frac{\psi^n}{\sqrt{5}}
$$

对不等式

$$
-\frac12 < \frac{\psi^n}{\sqrt{5}} < \frac12
$$

的两侧同时加上 $\text{Fib}(n)$，得到：

$$
\text{Fib}(n)-\frac12 < \text{Fib}(n) + \frac{\psi^n}{\sqrt{5}} < \text{Fib}(n)+\frac12
$$

也就是：

$$
\text{Fib}(n)-\frac12 < \frac{\varphi^n}{\sqrt{5}} < \text{Fib}(n)+\frac12
$$

这说明 $\dfrac{\varphi^n}{\sqrt{5}}$ 和 $\text{Fib}(n)$ 的差值永远小于 $\dfrac12$。
由此证明： $\boldsymbol{\text{Fib}(n)}$ 是离 $\boldsymbol{\dfrac{\varphi^n}{\sqrt{5}}}$ 最近的整数。
