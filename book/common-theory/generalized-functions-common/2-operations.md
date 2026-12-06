---
authors:
  - masha
---
# 2. Операции над обобщенными функциями

## 2.1. Умножение на гладкую функцию
Для $f \in \mathcal{D}'$, $\alpha(x) \in C^\infty(\mathbb{R}^n)$:
$$
\langle \alpha f, \varphi \rangle = \langle f, \alpha\varphi \rangle
$$
**Примеры:**
- $\alpha(x)\delta(x) = \alpha(0)\delta(x)$
- $x \cdot \text{v.p.}\frac{1}{x^2} = \text{v.p.}\frac{1}{x}$

## 2.2. Производная ОФ 
Производной обобщённой функци $f \in \mathcal{D}'(\mathbb{R}^n)$ называется функцонал, действующий по формуле
$$
\langle D^\alpha f, \varphi \rangle = (-1)^{|\alpha|} \langle f, D^\alpha \varphi \rangle,
$$
где $\alpha$ - мультииндекс.

**Свойства:**
1. Линейность: $\langle D^\alpha f, \alpha \varphi + \beta \psi\rangle = \alpha \langle D^\alpha f, \varphi \rangle + \beta \langle D^\alpha f, \psi\rangle$
2. Непрерывность: $\langle D^\alpha f, \varphi \rangle  = \langle f, D^\alpha \varphi \rangle$

(из 1 и 2 понятно, что $D^\alpha : \mathcal{D}'(\mathbb{R}^n) \to \mathcal{D}(\mathbb{R}^n)$ - линейное непрерывное отображение)

3. Всякая ОФ дифференцируема, причём бесконечное число раз.
4. Коммутативность: $D^\alpha D^\beta f = D^\beta D^\alpha f$
5.  $\operatorname{supp} D^\alpha f \subset \operatorname{supp} f$
6. Формула Лейбница:  $\forall f \in \mathcal{D}'(\mathbb{R}^n), g \in C^{\infty}(\mathbb{R}^n): \quad (gf)' = g'f + gf'$

**Примеры производных:**
- $\theta' = \delta$
- $\delta'(\varphi) = -\varphi'(0)$
- $g(x)\delta'(x) = -g'(0)\delta(x) + g(0)\delta'(x)$
- $(\text{v.p.}\frac{1}{x})' = -\text{v.p.}\frac{1}{x^2}$
- $(\ln|x|)' = \text{v.p.}\frac{1}{x}$

## 2.3. Связь с классической производной
Для кусочно-гладкой $f \in \mathcal{D}'(\mathbb{R}^n)$:
$$
f'_{\text{об}} = f'_{кл} + \sum_k [f]_{x_k} \delta(x - x_k)
$$
где $[f]_{x_k} = f(x_k+0) - f(x_k-0)$ — скачок.
