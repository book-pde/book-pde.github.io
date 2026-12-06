---
authors:
  - masha
---
# 6. Фундаментальные решения дифференциальных операторов

### 6.1. Определение
$\mathscr{E} \in \mathcal{D}'$ — **фундаментальное решение** (функция влияния) линейного дифференциального оператора 
$$
L(D) = \sum_{|\alpha|=0}^{m} a_\alpha D^\alpha
$$
с постоянными коэффициентам $a_\alpha(x) = a_\alpha$, если в $\mathbb{R}^n$ выполняется:
$$
L(D)\,\mathscr{E} = \delta(x).
$$

### 6.2. Теорема Мальгранжа-Эренпрейса
Всякое уравнение $L(D)\mathscr{E} = \delta$ имеет решение в $\mathcal{D}'(\mathbb{R}^n)$.

### 6.3. Решение уравнений через ФР
Если $L(D)u = f$ и свёртка $\mathscr{E} * f$ существует, то:
$$
u = \mathscr{E} * f
$$

### 6.4. ФР для ОДУ с постоянными коэффициентами
*(Владимиров, задача 8.26) [@vladimirov-problems]*

**Утверждение.** Решением уравнения $Lu = \delta$, где
$$
L = \frac{d^m}{dx^m} + a_1(x)\,\frac{d^{m-1}}{dx^{m-1}} + \ldots + a_{m-1}(x)\,\frac{d}{dx} + a_m(x),
$$
$a_k \in C^\infty(\mathbb{R}^1)$, в $\mathcal{D}'(\mathbb{R}^1)$ является $u(x) = \theta(x)\,Z(x)$, $Z(x) \in C^m(\mathbb{R}^1)$ --- решение задачи
$$
LZ = 0, \qquad Z(0) = Z'(0) = \ldots = Z^{(m-2)}(0) = 0, \qquad Z^{(m-1)}(0) = 1.
$$

**Пример:** $L = \frac{d}{dx}$: 
$$
\mathscr{E}(x) = \theta(x)
$$

### 6.5. ФР оператора Коши-Римана
$$
\frac{\partial}{\partial \bar{z}} = \frac{1}{2}\left(\frac{\partial}{\partial x} + i\frac{\partial}{\partial y}\right)
$$
$$
\mathscr{E}(z) = \frac{1}{\pi z} = \frac{1}{\pi(x+iy)}
$$

### 6.6. Метод Фурье для нахождения ФР
**Пример:** $L = \frac{d}{dx}$, $L\mathscr{E} = \delta$
$$
F[L\mathscr{E}] = 1 
$$
$$
-i\xi F[\mathscr{E}] = 1 
$$
$$
F[\mathscr{E}] = \frac{i}{\xi} 
$$
$$
\mathscr{E} = F^{-1}\left[\pi\delta + i\,\text{v.p.}\frac{1}{\xi}\right] = \theta(x)
$$
