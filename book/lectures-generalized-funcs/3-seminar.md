---
authors:
  - masha
---
# 3. Семинар
*По второй половине [видео 3](https://vkvideo.ru/video-160125480_456239045?pl=-160125480_4)*

### 3.1. Утверждения об умножении на гладкую функцию

- **Для $\mathcal{D}$:** $\varphi \in \mathcal{D}$, $a \in C^\infty \Rightarrow a\varphi \in \mathcal{D}$
- **Для $\mathcal{S}$:** $\varphi \in \mathcal{S}$, $a \in C^\infty \not\Rightarrow a\varphi \in \mathcal{S}$

**Контрпример для $\mathcal{S}$:**

$$
\varphi = e^{-|x|^2}, \quad a(x) = e^{|x|^2}
$$

$$
a\varphi \equiv 1 \notin \mathcal{S}
$$


### 3.2. Упражнение 6.11 (Владимиров)

**Условие:** $\varphi \in \mathcal{S}$, $p$ — многочлен $\Rightarrow \varphi \cdot p \in \mathcal{S}$

**Решение:**

1) $\varphi \cdot p \in C^\infty$ (как произведение двух гладких функций)

2) $\forall \alpha = (\alpha_1, \ldots, \alpha_n)$, $\beta = (\beta_1, \ldots, \beta_n)$:

$$
x^\beta D^\alpha(\varphi \cdot p(x)) \xrightarrow{|x| \to \infty} 0
$$

Пусть $p(x) = \displaystyle\sum_{|\gamma| \leq m} a_\gamma x^\gamma$, $\deg p = m$, где:

- $|\gamma| = \gamma_1 + \ldots + \gamma_n$ — длина мультииндекса
- $x^\gamma = x_1^{\gamma_1} \cdot x_2^{\gamma_2} \cdots x_n^{\gamma_n}$

Тогда:

$$
D^\alpha(\varphi(x) p(x)) = D^\alpha\!\left(\sum_{|\gamma| \leq m} a_\gamma x^\gamma \varphi(x)\right) = \sum_{|\gamma| \leq m} a_\gamma D^\alpha(x^\gamma \varphi(x)) \quad (*)
$$

По формуле Лейбница:

$$
D^\alpha(x^\gamma \varphi(x)) = \sum_{|\xi| \leq |\alpha|} C^{|\xi|+|\eta|} D^\xi \varphi(x) \cdot D^\eta x^\gamma
$$

Подставляя в $(*)$:

$$
(*) = \sum_{|\gamma| \leq m} a_\gamma \sum_{|\xi| \leq |\alpha|} C^{|\xi|+|\eta|} D^\xi \varphi(x) \cdot D^\eta x^\gamma = \sum_{|\xi| \leq |\alpha|; \  |\gamma| \leq m} b_\gamma q(x) D^\xi \varphi(x) = \sum_{|\xi| \leq |\alpha|} r_\xi(x) D^\xi \varphi(x),
$$

где $q(x) = D^\eta x^\gamma$ - многочлен;

$r_\xi(x)$ — многочлен.

Следовательно:

$$
x^\beta D^\alpha(\varphi(x) p(x)) = x^\beta \sum_{|\xi| \leq |\alpha|} r_\xi(x) D^\xi \varphi(x) = \sum_{|\xi| \leq |\alpha|} S_\xi(x) D^\xi \varphi(x) \xrightarrow{|x| \to \infty} 0
$$

т.к. $\varphi(x) \in \mathcal{S}$.

$\square$

### 3.3. Утверждение об условии, когда при умножении быстроубывающей функции на гладкую получается быстроубывающая.
**Утв. (упражнение со звёздочкой * ).** Пусть $a \in C^\infty(\mathbb{R}^n)$ и

$$
|D^\alpha a(x)| \leq C(1+|x|^m)^{|\alpha|}
$$

Тогда $\varphi \in \mathcal{S}(\mathbb{R}^n) \Rightarrow a\varphi \in \mathcal{S}(\mathbb{R}^n)$.

### 3.4. Упражнение 6.12 (Владимиров)

**Дано:** $\varphi \in C^\infty(\mathbb{R})$, $\varphi = 0$ при $x < a$, $\varphi$ ограничена вместе со всеми своими производными.

**Доказать:** $\varphi(x) e^{-\sigma x} \in \mathcal{S}$, где $\sigma > 0$, $\sigma \in \mathbb{R}$.

```{figure} ../images/generalized-funcs/3-limited-func.jpg
:label: fig-limited-func
:alt: График: функция, равная нулю при $x < a$, затем плавно возрастающая, но ограниченная
:width: 60%
```

**Доказательство:**

1) $\varphi(x) e^{-\sigma x} \in C^\infty(\mathbb{R})$ — очевидно (произведение гладких функций).

2) $\forall \alpha, \beta \in \mathbb{N}$:

$$
x^\beta D^\alpha(\varphi(x) e^{-\sigma x}) \xrightarrow{|x| \to \infty} 0
$$

По обобщённой формуле Лейбница:

$$
(\varphi(x) e^{-\sigma x})^{(\alpha)} = \sum_{i \leq \alpha} C_\alpha^i \, \varphi^{(i)}(x) \, (e^{-\sigma x})^{(\alpha-i)} =
$$

( *используем, что* $(e^{-\sigma x})^{(\alpha-i)} = (-1)^{\alpha-i} \sigma^{\alpha-i} e^{-\sigma x}$. )

$$
= \sum_{i \leq \alpha} [(-\sigma)^{\alpha-i} C_\alpha^i] \, \varphi^{(i)}(x) e^{-\sigma x}
$$

где коэффициенты — константы.

Следовательно:

$$
x^\beta D^\alpha(\varphi(x) e^{-\sigma x}) = \sum_{i \leq \alpha} c_i \, \varphi^{(i)}(x) \, x^\beta e^{-\sigma x}
$$

Так как $\exists M_i > 0$: $|\varphi^{(i)}(x)| \leq M_i$ $\forall i \in \mathbb{N} \cup \{0\}$, то:

$$
|x^\beta (\varphi(x) e^{-\sigma x})^{(\alpha)}| = \left|\sum_{i \leq \alpha} c_i \, \varphi^{(i)}(x) e^{-\sigma x}\right| \leq 
$$

$$
\leq \sum_{i \leq \alpha} |c_i| \, |\varphi^{(i)}(x)| \, |e^{-\sigma x}| \leq \sum_{i \leq \alpha} |c_i| |M_i| |e^{-\sigma x}|
$$

где $M_i = \sup |\varphi^{(i)}|$, $N_i = |c_i||M_i| = \text{const}$.

Тогда:

$$
= \sum_{i \leq \alpha} N_i |x|^\beta e^{-\sigma x}
$$

**При** $x \to -\infty$:

$\varphi^{(i)}(x) = 0 \Rightarrow x^\beta \varphi^{(i)}(x) e^{-\sigma x} = 0$ при $x \to -\infty$.

**При** $x \to +\infty$:

$$
|x^\beta (\varphi(x) e^{-\sigma x})^{(\alpha)}| \leq \sum_{i \leq \alpha} N_i |x|^\beta e^{-\sigma x}
$$

Сумма стремится к 0 при $x \to +\infty$ (экспонента убывает быстрее любого многочлена).

$\square$

### 3.5. Домашнее задание

- **Владимиров**, **6.1 пункт 3**
- **Владимиров**, **6.10**
- **Вопрос:** $\operatorname{supp} D^\alpha \varphi \stackrel{?}{(= | \supseteq | \subseteq)} \operatorname{supp} \varphi$ 