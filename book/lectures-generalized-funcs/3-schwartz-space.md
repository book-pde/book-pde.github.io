---
authors:
  - masha
---
# 2. Пространство быстроубывающих функций S

*По [видео 3](https://vkvideo.ru/video-160125480_456239045?pl=-160125480_4)*

### 2.1. Определение пространства $\mathcal{S}$

**Пространство быстроубывающих функций:**

$\mathcal{S}$ — множество всех $f \in C^\infty(\mathbb{R}^n)$ таких, что $f(x) \to 0$ при $|x| \to \infty$, причём вместе со всеми производными, **быстрее любой степени** $\dfrac{1}{|x|}$.

$$
\mathcal{S} = \left\{f \in C^\infty \;\middle|\; \forall \alpha = (\alpha_1, \ldots, \alpha_n),\ \forall \beta = (\beta_1, \ldots, \beta_n):\ x^\beta D^\alpha f(x) \xrightarrow{|x| \to \infty} 0\right\}
$$

где $x^\beta = x_1^{\beta_1} x_2^{\beta_2} \cdots x_n^{\beta_n}$.

> Функция и все её производные стремятся к нулю **быстрее любой степени** $\dfrac{1}{|x|}$.

### 2.2. Примеры

1) $f(x) \equiv 1 \notin \mathcal{S}$ — не стремится к 0 на бесконечности.

2) $e^{-|x|^2} \in \mathcal{S}$ — быстро убывает.

3) $e^{|x|} \notin \mathcal{S}$ — не стремится к 0.

4) $e^{-|x|} \notin \mathcal{S}$ — т.к. не гладкая (в нуле излом).


### 2.3. Утверждение о вложении пространств $\mathcal{D}$ и $\mathcal{S}$

$$
\mathcal{D} \subset \mathcal{S}
$$


### 2.4. Топология на $\mathcal{S}$

$\mathcal{S}$ — векторное пространство (**упражнение** - доказать это).

Далее, хотим наделить $\mathcal{S}$ топологией.

**Определение.** Последовательность $\{\varphi_k\} \subset \mathcal{S}$ **сходится** к $\varphi \in \mathcal{S}$, если:

$$
\forall \alpha = (\alpha_1, \ldots, \alpha_n),\ \forall \beta = (\beta_1, \ldots, \beta_n): \quad x^\beta D^\alpha \varphi_k \to x^\beta D^\alpha \varphi \quad \text{равномерно в } \mathbb{R}^n
$$

**Пространство $\mathcal{S}$ с такой топологией** называется **основным пространством $\mathcal{S}$** (**пространство Лорана Шварца**).


### 2.5. Согласованность со сходимостью в $\mathcal{D}$ (согласованность топологий)
**Утв.** Пусть $\varphi_k \to \varphi$ в $\mathcal{D}$. Тогда$\varphi_k \to \varphi$ в $\mathcal{S}$.

**Доказательство**. Пусть $\varphi_k \to \varphi$ в $\mathcal{D}$, тогда:

1) $\exists K, \  \exists  R > 0$: $\operatorname{supp} \varphi_k \subset B_R(p)$ $\forall k > K$

2) $\forall \alpha = (\alpha_1, \ldots, \alpha_n)$: $D^\alpha \varphi_k \to D^\alpha \varphi$ равномерно в $B_R(p)$

$$
\Rightarrow \max_{B_R(p)} |D^\alpha \varphi_k - D^\alpha \varphi| \to 0
$$

$$
\Rightarrow \forall \alpha = (\alpha_1, \ldots, \alpha_n),\ \beta = (\beta_1, \ldots, \beta_n):
$$

$$
\max_{\mathbb{R}^n} |x^\beta D^\alpha \varphi_k(x) - x^\beta D^\alpha \varphi(x)| = \max_{B_R(p)} |x^\beta D^\alpha \varphi_k - x^\beta D^\alpha \varphi| \leq
$$

$$
\leq \underbrace{\max_{B_R(p)} |x^\beta|}_{\text{огранич.}} \cdot \max_{B_R(p)} |D^\alpha \varphi_k(x) - D^\alpha \varphi(x)| \to 0
$$

Это и значит, что 
$$
x^\beta D^\alpha \varphi_k \to x^\beta D^\alpha \varphi \text{ равномерно} \iff \varphi_k \to \varphi \text{ в } \mathcal{S} 
$$

$\square$


### 2.4. Утверждение о плотности вложения $\mathcal{D} \subset \mathcal{S}$

**Утверждение**. $\mathcal{D} \subset \mathcal{S}$ плотно (относительно топологии в $\mathcal{S}$)

$$
\overline{\mathcal{D}} = \mathcal{S} \quad (\overline{\mathcal{D}} \text{ - замыкание } \mathcal{D} \text{ в } \mathcal{S}\text{)}
$$


