Welcome to the MyPythonLib wiki!

$E=m\cdot c^2$

$$
a^2+b^2=c^2
$$

$$
\begin{align*}
I^2 &=
\int\limits_{-\infty}^{\infty}
\int\limits_{-\infty}^{\infty}
e^{-a(x^2+y^2)}~dx~dy
= 
\int\limits_{0}^{2\pi}
\int\limits_{0}^{\infty}
e^{-a~r^2}~r~dr~d\phi
\\[2em]
&=
\int\limits_{0}^{2\pi}~d\phi
\cdot
\int\limits_{0}^{\infty}
e^{-a~r^2}~r~dr
= 2\pi\cdot\int\limits_{0}^{\infty}
r~e^{-a~r^2}~dr
=\frac{\pi}{a}~ \int\limits^{0}_{\infty}
\underbrace{(-2~a~r~
e^{-a~r^2})}_{f'(r)}~dr
\\[2em]
&= \frac{\pi}{a} ~ 
\big[e^{-a~r^2}\big]^0_\infty
= \frac{\pi}{a}~
\\[2em]
\Rightarrow~
I &= \bigg(\frac{\pi}{a}\bigg)^{1/2}
\end{align*}
$$