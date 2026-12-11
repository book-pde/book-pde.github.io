---
authors:
  - masha
---
# 7. Важные формулы и тождества

### 7.1. Основные тождества с $\delta$
- $\delta(ax) = \frac{1}{|a|}\delta(x)$
- $x^k \delta^{(m)}(x) = (-1)^k \frac{m!}{(m-k)!} \delta^{(m-k)}(x)$ при $m \geq k$
- $x^m \delta^{(m)}(x) = (-1)^m m!\,\delta(x)$

### 7.2. Производные v.p.
- $\left(\text{v.p.}\frac{1}{x}\right)' = -\text{v.p.}\frac{1}{x^2}$


### 7.3. Интегральные тождества
- $\langle \text{v.p.}\frac{1}{x}, \varphi \rangle = \text{v.p.}\int \frac{\varphi(x)}{x}\,dx = \lim_{\varepsilon \to 0} \int_{|x|>\varepsilon} \frac{\varphi(x)}{x}\,dx$
- $\langle \text{pf}\frac{1}{x^2+y^2}, \varphi \rangle = \int_{x^2+y^2<1} \frac{\varphi(x,y)-\varphi(0,0)}{x^2+y^2}\,dxdy + \int_{x^2+y^2>1} \frac{\varphi(x,y)}{x^2+y^2}\,dxdy$