### 证明（数学归纳法）
**步骤1：基例验证**
- 当 $n = 0$：
$$\frac{1}{\sqrt{5}}\big(\varphi^0-\psi^0\big)=\frac{1}{\sqrt{5}}(1-1)=0=F_0$$
- 当 $n = 1$：
$$\frac{1}{\sqrt{5}}\big(\varphi^1-\psi^1\big)
=\frac{1}{\sqrt{5}}\left(\frac{1+\sqrt{5}}{2}-\frac{1-\sqrt{5}}{2}\right)
=\frac{1}{\sqrt{5}}\cdot\frac{2\sqrt{5}}{2}=1=F_1$$
$n=0,1$ 公式成立。

**步骤2：归纳假设**
假设对于 $n=k$ 和 $n=k+1$，公式都成立：
$$F_k=\frac{1}{\sqrt{5}}\big(\varphi^k-\psi^k\big),\quad
F_{k+1}=\frac{1}{\sqrt{5}}\big(\varphi^{k+1}-\psi^{k+1}\big)$$

**步骤3：归纳递推，证明 $n=k+2$ 成立**
由斐波那契递推：$F_{k+2}=F_{k+1}+F_k$
$$
\begin{aligned}
F_{k+2}
&= \frac{1}{\sqrt{5}}\big(\varphi^{k+1}-\psi^{k+1}\big)
+\frac{1}{\sqrt{5}}\big(\varphi^{k}-\psi^{k}\big) \\
&= \frac{1}{\sqrt{5}}\Big[
\varphi^{k}(\varphi+1)
-\psi^{k}(\psi+1)
\Big]
\end{aligned}
$$
代入 $\varphi+1=\varphi^2,\ \psi+1=\psi^2$：
$$
\begin{aligned}
F_{k+2}
&= \frac{1}{\sqrt{5}}\big(\varphi^{k}\cdot\varphi^2-\psi^{k}\cdot\psi^2\big) \\
&= \frac{1}{\sqrt{5}}\big(\varphi^{k+2}-\psi^{k+2}\big)
\end{aligned}
$$
所以 $n=k+2$ 时通项公式也成立。

**步骤4：归纳结论**
由数学归纳法，对所有非负整数 $n\ge 0$，
$$
\boldsymbol{F_n=\frac{1}{\sqrt{5}}\left[\left(\frac{1+\sqrt{5}}{2}\right)^n-\left(\frac{1-\sqrt{5}}{2}\right)^n\right]}
$$
成立。
