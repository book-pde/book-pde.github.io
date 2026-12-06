---
authors:
  - masha
---
# 1.Носитель. Пространство D основных функций. 
*По [видео 1](https://vkvideo.ru/video-160125480_456239027?pl=-160125480_4).*

**Уравнение Навье–Стокса:**


$$
\frac{\partial \vec{v}}{\partial t} = -(\vec{v} \cdot \nabla)\vec{v} + \nu \Delta \vec{v} - \frac{1}{\rho}\nabla p + \vec{f}
$$

### 1.1. Носитель (классической) функции

**Определение.** **Носитель** (классической) функции $\varphi$:

$$
\operatorname{supp} \varphi = \overline{\{x \in \mathbb{R}^n \mid \varphi(x) \neq 0\}}
$$

**Определение.** **Нулевое множество** функции $\varphi$:

$$
O_\varphi = \mathbb{R}^n \setminus \operatorname{supp} \varphi \quad \text{(открытое множество)}
$$

**Пример**

Возьмем функцию-шапочку ш(x) (обозначим русской буквой **ш**) с центром в точке х.

```{figure} ../images/generalized-funcs/supp_and_o.png
:label: fig-supp-and-o
:alt: носитель и нулевое множество функции-шапочки
:width: 60%
```
$\operatorname{supp} ш = \overline{B_R(x)}$ — носитель функции "ш" сосредоточен в шарике $\overline{B_R(x)}$.

$O_ш = \mathbb{R}^n \setminus \operatorname{supp} ш \quad \text{(открытое множество)}$ - нулевое множество функции "ш".


### 1.2. Пространство $\mathcal{D}(\mathbb{R}^n)$

$\mathcal{D}(\mathbb{R}^n)$ — совокупность всех бесконечно дифференцируемых **финитных** функций в $\mathbb{R}^n$, т.е.

$$
\mathcal{D}(\mathbb{R}^n) = \{\varphi \mid \varphi \in C^\infty(\mathbb{R}^n),\ \operatorname{supp} \varphi \subseteq B_R(x) \text{ для некоторого } R\}
$$

### 1.3. Структура линейного пр-ва на мн-ве $\mathcal{D}(\mathbb{R}^n)$

**Утв.** $\mathcal{D}(\mathbb{R}^n)$ - **линейное (векторное)  пространство**:

$\forall \varphi, \psi \in \mathcal{D}(\mathbb{R}^n)$, $\forall \alpha, \beta \in \mathbb{R}$: 

1) $\alpha\varphi + \beta\psi$ — гладкая, т.е. $\in C^\infty(\mathbb{R}^n)$, т.к. $\varphi, \psi \in C^\infty$

2) $\alpha\varphi + \beta\psi$ — финитная, т.к. носитель $\alpha\varphi + \beta\psi$ содержится в $B_R \supset B_{R_1} \cup B_{R_2}$, где $B_{R_1}, B_{R_2}$ — носители $\varphi$ и $\psi$ соответственно.

То есть, $\alpha\varphi + \beta\psi \in \mathcal{D}(\mathbb{R}^n)$

### 1.4. Топология на $\mathcal{D}(\mathbb{R}^n)$ через сходимость

Хотим ввести топологию. Введём её через сходимость последовательностей.

**Определение.** Последовательность $\varphi_k \in \mathcal{D}(\mathbb{R}^n)$ называется **сходящейся** к $\varphi \in \mathcal{D}(\mathbb{R}^n)$, если:

1) $\exists R > 0: \forall k \in \N \quad \operatorname{supp} \varphi_k \subset B_R$ (носители равномерно ограничены)

2) $\forall$ мультииндекса $\alpha = (\alpha_1, \ldots, \alpha_n)$:

$$
D^\alpha \varphi_k \to D^\alpha \varphi \quad \text{равномерно в } \mathbb{R}^n
$$

**Примечание.**
Пространство $\mathcal{D}(\mathbb{R}^n)$ - векторное пространство с этой топологией.

---

### 1.5. (Д/з) Задача 6.2 (Владимиров)
**(условие и примечание)**

Пусть

$$
\chi(x) = \begin{cases} 1, & \text{при } -2\varepsilon \leq x \leq 2\varepsilon \\ 0, & \text{при } |x| > 2\varepsilon \end{cases}
$$

```{figure} ../images/generalized-funcs/chi-2eps.png
:label: fig-chi-of-2eps
:alt: [График: ступенчатая функция, равная 1 на $[-2\varepsilon, 2\varepsilon]$ и 0 вне этого интервала]
:width: 60%
```
Возьмём $w_\varepsilon(x) \in \mathcal{D}(\mathbb{R}^1)$ — «шапочку»:
гладкую финитную функцию со свойствами

$$
w_\varepsilon(x) \ge 0,\qquad \operatorname{supp} w_\varepsilon \subseteq [-\varepsilon,\varepsilon],\qquad \int_{-\infty}^{\infty} w_\varepsilon(x)\,dx = 1.
$$

(нормировка $\int w_\varepsilon\,dx = 1$ входит в определение шапочки как
усредняющего ядра, поэтому в условии задачи 6.2 она не повторяется.)


```{figure} ../images/generalized-funcs/bump-eps.png
:label: fig-supp-of-hat
:alt: [График: гладкий «колокол» с носителем в $[-\varepsilon, \varepsilon]$, максимум в нуле]
:width: 60%
```

Определим свёртку:

$$
y(x) = \int_{-\infty}^{\infty} \chi(y)\, w_\varepsilon(x - y)\, dy
$$

**Доказать:**

1) $y(x)$ — основная функция из $\mathcal{D}(\mathbb{R}^1)$

2) $0 \leq y(x) \leq 1$

3) $y(x) \equiv 1$ при $-\varepsilon \leq x \leq \varepsilon$

4) $y(x) \equiv 0$ при $|x| > 3\varepsilon$


**Примечание.** Для доказательства "1" нужно показать, что:

1.1) $y(x)$ — бесконечно дифференцируема

1.2) $y(x)$ — финитная (следует из условия 4)



**Прим. На 2 лекции**
- был разбор задач 6.2, 6.3 Владимирова; 
- Д/з: 6.1с, 6.6, 6.7
