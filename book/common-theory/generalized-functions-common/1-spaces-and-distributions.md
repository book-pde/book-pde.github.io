---
authors:
  - masha
---
# 1. Пространства основных и обобщённых функций
## 1.1. Пространства основных функций
### 1.1.1 Пространство $\mathcal{D}$  основных функций
**Пространство $\mathcal{D} \equiv \mathcal{D}(\mathbb{R}^n)$ — пространство финитных бесконечно дифференцируемых функций.**
$$
\mathcal{D}(\mathbb{R}^n) = \{\varphi \in C^\infty(\mathbb{R}^n) \mid \operatorname{supp} \varphi \text{ — компакт}\}
$$
**Носитель (классической функции):** $\operatorname{supp} \varphi = \overline{\{x \mid \varphi(x) \neq 0\}}$

**Сходимость в $\mathcal{D}$:**  $\ \varphi_k \to \varphi$ при $k \to \infty$ , если:
- $\exists R > 0$:  $\quad \forall k:$  $\operatorname{supp} \varphi_k \subset B_R$ 

    (существует шарик $B_R$, в который укладываются носители всех функций из последовательности $\varphi_k$ )
- $\forall \alpha$: $\quad D^\alpha \varphi_k \rightrightarrows D^\alpha \varphi$ равномерно по $x$, $\quad$  где $\alpha -$ мультииндекс.

    (сама функция и все её произвозные сходятся равномерно к предельной функции и её производным соответственно)

    ("$\rightrightarrows$" здесь и далее означает равномерную сходимость)

### 1.1.2. Пространство $\mathcal{S}$ основных функций
**Пространство $\mathcal{S} \equiv \mathcal{S}(\mathbb{R}^n)$ — пространство быстроубывающих функций (пространство Шварца).**
$$
\mathcal{S(\mathbb{R}^n)} = \left\{    \varphi \in C^\infty(\mathbb{R}^n)  \mid \forall \alpha, \beta:\ \sup_{x} |x^\beta D^\alpha f(x)| < \infty\right\},
$$
то есть, это множество бесконечно гладких в $\mathbb{R}^n$  функций, убывающих при $|x| \to \infty$ вместе со всеми производными быстрее любой степени $|x|^{-1}$.

**Сходимость в $\mathcal{S}$:**  $\ \varphi_k \to \varphi$ при $k \to \infty$ , если: 
- $\forall \alpha, \beta$: $\quad x^\beta D^\alpha \varphi_k \rightrightarrows x^\beta D^\alpha \varphi$ равномерно по $x$

### 1.1.3. Пространство $\mathcal{E}$ основных функций
**Пространство $\mathcal{E} \equiv \mathcal{E}(\mathbb{R}^n) = C^\infty(\mathbb{R}^n)$ — пространство бесконечно дифференцируемых функцй**

**Сходимость в $\mathcal{E}$:** $\ \varphi_k \to \varphi$ при $k \to \infty$ , если для любого компактного множества $K \subset \mathbb{R}^n$ выполняется:
- $\forall \alpha$: $\quad D^\alpha \varphi_k \rightrightarrows D^\alpha \varphi$ равномерно по $x \in K$,$\quad$ где $\alpha -$ мультииндекс.

### 1.1.4. Вложения пространств основых функций
$$
\mathcal{D} \subset \mathcal{S} \subset \mathcal{E}
$$

---

## 1.2. Обобщённые функции 

### 1.2.1. Определение ОФ
**Обобщённая функция** на $\mathcal{F}$ $(\mathcal{F} = \mathcal{D}, \mathcal{S}, \mathcal{E}$) — это линейный непрерывный функционал $f: \mathcal{F} \to \mathbb{R}$.

Обозначение действия ОФ $f$ на $\varphi$: $\langle f, \varphi \rangle$ или $(f, \varphi)$.

Пространства обобщенных функций обозначаются соответственно: $\mathcal{D}', \mathcal{S}', \mathcal{E}'$.

**Вложения пространств ОФ:** $\mathcal{E}' \subset \mathcal{S}' \subset \mathcal{D}'$ (все вложения плотные).


### 1.2.2. Сходимость ОФ
$f_k \to f$ в $\mathcal{F}'$ (последовательность обобщенных функций $f_k$ сходится к обобщенной функции $f$), если $\langle f_k, \varphi \rangle \to \langle f, \varphi \rangle$ при $k \to \infty$  для любых $\varphi \in \mathcal{F}$, где $\mathcal{F} = \mathcal{D}, \mathcal{S}, \mathcal{E}$.


### 1.2.3. Равенство ОФ
$f = 0$ в области $\Omega$, если $\langle f, \varphi \rangle = 0 \quad \forall \varphi \in \mathcal{D}$ таких, что $\operatorname{supp}\varphi = \Omega$.

$f = g$ в области $\Omega$, если $\langle f - g, \varphi \rangle = 0$ $\forall \varphi \in \mathcal{D}$ таких, что $\operatorname{supp} \varphi = \Omega$.

$f = g$, если $\langle f - g, \varphi \rangle = 0$ $\forall \varphi \in \mathcal{D}$.

### 1.2.4. Носитель ОФ
**Нулевым множеством** $O_f$ обобщенной функции $f$ называется объединение всех областей $\Omega \subset \mathbb{R}^n$, таких, что $f = 0$ в $\Omega$.

**Носителем** обобщенной функции называется множество 

$$
\operatorname{supp} f = \mathbb{R}^n \setminus O_f.
$$

Если $\operatorname{supp} f$ - ограниченное множество, то $f$ называется **финитной ОФ**.

**Примеры носителей:**
- $\operatorname{supp} \delta = \{0\}$
- $\operatorname{supp} \theta = [0, +\infty)$
  
### 1.2.5. Регулярные и сингулярные ОФ
- **$f$ - регулярная ОФ**, если она представима в виде: $\langle f, \varphi \rangle = \int f(x)\varphi(x)\,dx$, где $f \in L^1_{\text{loc}}$
- **сингулярная,** если не представима в таком виде (например, $\delta$)
