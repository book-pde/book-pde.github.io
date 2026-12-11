---
authors:
  - masha
---
# 3. Тензорное произведение и свёртка
## 3.1. Тензорное произведение 
### 3.1.1. Определение
Для $f \in \mathcal{D}'(\mathbb{R}^n)$, $g \in \mathcal{D}'(\mathbb{R}^m)$:
$$
\langle f \otimes g, \varphi(x,y) \rangle = \langle f(x), \langle g(y), \varphi(x,y) \rangle \rangle, \quad \varphi \in \mathcal{D}(\mathbb{R}^{n+m})
$$

### 3.1.2. Свойства
1. Коммутативность: $f \otimes g = g \otimes f$
2. Билинейность:$(\alpha f + \beta g)\otimes h = \alpha (f\otimes h) + \beta (g\otimes h)$
3. Бинепрерывность.
4. Ассоциативность: $(f \otimes g) \otimes h = f \otimes (g \otimes h)$
5. $\forall \alpha:\quad D_x^\alpha(f \otimes g) = D^\alpha f \otimes g$
6. $\forall a \in C^{\infty}(\mathbb{R}^{n}):$
   $$
   a(x)(f(x)\otimes g(y)) = (a(x)f(x))\otimes g(y)
   $$
7. $\operatorname{supp}(f \otimes g) = \operatorname{supp} f \times \operatorname{supp} g$

### 3.1.3. Примеры
- $\delta(x) \otimes \delta(y) = \delta(x,y)$
- $1 \otimes f(x) = f(x)$ (не зависит от второй переменной)
- $\delta(at - |x|) = \theta(t) \otimes \delta(at+x) + \theta(t) \otimes \delta(at-x)$

---

## 3.2. Свёртка классических функций

### 3.2.1. Определение
Пусть $f, g \in L^1_{loc}(\mathbb{R}^n)$. Тогда их **свёртка**:
$$
(f * g)(x) = \int_{\mathbb{R}^n} f(t)g(x-t)\ dt = \int_{\mathbb{R}^n} g(t)f(x-t)\ dt,
$$
если эти интегралы существуют.

### 3.2.2. Условия существования
Случаи, когда для функций из 5.1 выполняется $f * g \in L^1_{loc}$:
1. $f$ финитна или $g$ финитна
2. $f, g \in  L^1(\mathbb{R}^n)$
3. $f \in  L^1(\mathbb{R}^n)$, $g$ - ограничена на $\mathbb{R}^n$ (или наоборот)


## 3.3. Свёртка ОФ
### 3.3.1. Определение
Пусть  $f, g \in \mathcal{D}'(\mathbb{R}^n)$. Тогда их **свёртка**:
$$
\langle f * g, \varphi \rangle = \langle f(x) \otimes g(y), \varphi(x+y) \rangle
$$

### 3.3.2. Условия существования в $\mathcal{D}'$ 
Свёртка $f * g$ определена, если:
1. $f$ и $g$ финитны
2. $\operatorname{supp} f$ и $\operatorname{supp} g$ ограничены с одной стороны (на $\mathbb{R}$)
3. Более общие условия (Владимиров §8)


### 3.3.3. Свойства
1. Коммутативность: $f * g = g * f$
2. Билинейность
3. $D^\alpha(f * g) = D^\alpha f * g = f * D^\alpha g$
4. **Не ассоциативна!** (скобки важны)
5. $f * \delta = f$

### 3.3.4. Примеры
- $\theta(x) * \theta(x) = x\theta(x)$
- $\theta(x-a) * \theta(x-b) = (x-a-b)\theta(x-a-b)$
