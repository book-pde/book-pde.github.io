---
authors:
  - masha
---
# 4. Преобразование Фурье

## 4.1. Преобразование Фурье классических функций

### 4.1.1. Определение пр.Фурье классических функций
Пусть $f \in L^1(\mathbb{R}^n)$. Её **преобразование Фурье** - это:
$$
F[f](\xi) = \hat{f}(\xi) = \int_{\mathbb{R}^n} f(x) e^{i\langle \xi, x \rangle}\,dx
$$

### 4.1.2. Свойства пр.Фурье классических функций
<!-- todo: проверить -->
1. $F[f] \in C^{\infty}(\mathbb{R}^n)$, $|F[f](\xi)| \leq \|f\|_{L^1}$.
   (Следовательно, $F[f(x)](\xi)$ порождает регулярную ОФ на $\mathcal{S}(\mathbb{R}^n)$)
2. Дифференцирование: $F[D^\alpha f](\xi) = (-i\xi)^\alpha F[f](\xi)$
3. Сдвиг: $F[f(x-x_0)] = e^{i\langle x_0, \xi \rangle} F[f]$
4. Свёртка: $F[f * g] = F[f] \cdot F[g]$

### 4.1.3. Примеры пр.Фурье классических функций
- $F[e^{-x^2/2}] = \sqrt{2\pi}\,e^{-\xi^2/2}$
- $F[e^{iax}] = 2\pi\delta(\xi-a)$

---

## 4.2. Преобразование Фурье обобщённых функций

### 4.2.1. Определение пр.Фурье обобщённых функций
**Преобразование Фурье** для $f \in \mathcal{S}'$: 
$$
\langle F[f], \varphi \rangle = \langle f, F[\varphi] \rangle \quad \forall \varphi \in \mathcal{S}
$$
**Обратное преобразование Фурье** для $f \in \mathcal{S}'$:
$$
F^{-1}[f] = \frac{1}{(2\pi)^n} F[f(-x)]
$$

**Замечание.** $F: \mathcal{S}' \to \mathcal{S}'$ — изоморфизм.


### 4.2.2. Свойства пр.Фурье обобщённых функций
$$
D^\alpha F[f] &= F[(ix)^\alpha f], 
$$
$$
F[D^\alpha f] &= (-i\xi)^\alpha F[f], 
$$
$$
F[f(x - x_0)] &= e^{i(x_0, \xi)} F[f], 
$$
$$
F[f](\xi + \xi_0) &= F\!\left[f(x)\, e^{i(x, \xi_0)}\right]\!(\xi), 
$$
$$
F[f(cx)] &= \frac{1}{|c|^n}\, F[f]\!\left(\frac{\xi}{c}\right), \quad c \neq 0,
$$
$$
F[f(x) \otimes g(y)] &= F[f](\xi) \otimes F[g](\eta),
$$
$$
F[f * g] &= F[f] F[g], \text{если $f$ или $g$ финитна} \\
$$


---

### 4.3. Таблица основных преобразований

| $f(x)$ | $F[f](\xi)$ |
|--------|-------------|
| $\delta(x)$ | $1$ |
| $1$ | $(2\pi)^n \delta(\xi)$ |
| $\delta^{(k)}(x)$ | $(-i\xi)^k$ |
| $\text{sign}\,x$ | $2i\,\text{v.p.}\frac{1}{\xi}$ |
