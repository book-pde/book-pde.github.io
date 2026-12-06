---
authors:
  - masha
---
# 5. Уравнения в пространстве обобщённых функций

## 5.1. Решение дифференциальных уравнений в ОФ

### 5.1.1. Уравнения вида $x^m y = 0$
**Теорема:** Общее решение при $x,y \in \mathcal{D}'$:
$$
y = \sum_{k=0}^{m-1} c_k \delta^{(k)}(x), \quad c_k \in \mathbb{R}
$$

**Примеры:**
- $xy = 0 \Rightarrow y = C\delta(x)$
- $x^2 y = 0 \Rightarrow y = C_0 \delta(x) + C_1 \delta'(x)$
- $(x-1)y = 0 \Rightarrow y = C\delta(x-1)$
- $x(x-1)y = 0 \Rightarrow y = C_1\delta(x) + C_2\delta(x-1)$

### 5.1.2. Уравнения с правой частью
**Пример:** $xy = 1 \Rightarrow y = \text{v.p.}\frac{1}{x} + C\delta(x)$

**Пример:** $x^2 y''' = 0 \Rightarrow y = c_0 \frac{x^2}{2}\theta(x) + c_1 x\theta(x) + c_2\frac{x^2}{2} + c_3 x + c_4$
