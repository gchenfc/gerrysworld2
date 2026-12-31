---
title: "The Ultimate Investment Growth Equation"
postType: "random"
description: "For normal people, one equation that ties together return, volatility, beta slippage, and the Kelly criterion—giving better intuition than 'higher return is better' and 'volatility is confusing.'"
date: Dec 31, 2026
tags:
  - finance
  - math
  - investing
  - kelly-criterion
---

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js"
  onload="renderMathInElement(document.body, {
    delimiters: [
      {left: '$$', right: '$$', display: true},
      {left: '\\[', right: '\\]', display: true},
      {left: '$', right: '$', display: false},
      {left: '\\(', right: '\\)', display: false}
    ]
  });"></script>

<style>
  .blogPost { max-width: 920px; width: 92%; }
  .eq-box {
    background: #f8fafc;
    border-left: 4px solid #2563eb;
    padding: 12px 16px;
    margin: 16px 0;
    border-radius: 0 8px 8px 0;
    overflow-x: auto;
  }
  .chart-frame {
    width: 100%;
    height: 820px;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
    margin: 16px 0 8px 0;
    background: #fff;
  }
</style>

Have you ever watched a 2x or 3x leveraged single-stock ETF lose 90% of its value even when the underlying stock went nowhere? Or wondered why a 50% stock / 50% cash portfolio that constantly rebalances can actually *beat* 100% buy-and-hold on a volatile equity?

Both phenomena—**beta slippage** (volatility decay), **Shannon's Demon** (rebalancing bonus), and the **Kelly Criterion**—are all governed by a single master equation for the long-run compounded growth rate $g(\beta)$.

---

## 1. Interactive Explorer: $g(\beta)$ vs. Excess Annualized Return

Before diving into the derivation, play with the interactive chart below ([open it full-page](app.html)). Drag the volatility ($\sigma$) and risk-free rate ($r$) sliders, click the volatility presets, and toggle between **$\text{ARR} - r$** and **$\mu - r$** to see which leverage multiple $\beta$ maximizes long-run compounded growth.

<iframe class="chart-frame" src="app.html" title="Compounded Growth Rate g(beta) vs Excess Annualized Return"></iframe>

---

## 2. Why Leveraged ETFs Decay: Beta Slippage

A daily-resetting leveraged ETF with multiple $\beta$ (e.g., $\beta = 2$ or $\beta = -1$) does not promise $\beta$ times the underlying asset's *multi-day* return. It promises $\beta$ times each *single day's* return $r_t$.

Over $T = 2$ days, compare the naive $\beta$-scaled cumulative return to the actual daily-reset ETF:

- **Underlying asset:** $(1 + r_1)(1 + r_2) = 1 + r_1 + r_2 + r_1 r_2$
- **Naive $\beta$-scaled return:** $1 + \beta[(1+r_1)(1+r_2) - 1] = 1 + \beta r_1 + \beta r_2 + \beta r_1 r_2$
- **Actual daily-reset $\beta$x ETF:** $(1 + \beta r_1)(1 + \beta r_2) = 1 + \beta r_1 + \beta r_2 + \beta^2 r_1 r_2$

Subtracting the naive return from the actual ETF return cancels the linear terms and leaves the exact two-day **beta slippage**:

$$\text{Slippage}_2 = \beta(\beta - 1)\, r_1 r_2$$

- When the market chops back and forth ($r_1 r_2 < 0$), any leverage $\beta > 1$ or $\beta < 0$ has $\beta(\beta - 1) > 0$, so slippage is **negative**—the fund mechanically buys high and sells low on every reversal.
- When $0 < \beta < 1$ (e.g., a 50/50 rebalanced stock/cash mix, $\beta = 0.5$), $\beta(\beta - 1) = -0.25 < 0$, so choppy swings ($r_1 r_2 < 0$) produce a **positive** rebalancing bonus!

### The Log-Concavity Intuition

Over $T$ trading days, the log return of a $\beta$x daily-reset fund is $\sum_{t=1}^T \ln(1 + \beta r_t)$. Because $\ln(1 + x)$ is concave down ($\ln(1+x) \approx x - \frac{1}{2}x^2$), doubling a daily swing doubles the linear term but **quadruples** the quadratic curvature penalty:

$$\ln(1 + \beta r_t) \approx \beta r_t - \frac{1}{2}\beta^2 r_t^2$$

Comparing this to $\beta$ times the asset's own log return, $\beta \ln(1 + r_t) \approx \beta r_t - \frac{1}{2}\beta r_t^2$, gives the per-period beta slippage in log space:

$$\ln(1 + \beta r_t) - \beta \ln(1 + r_t) \approx -\frac{1}{2}\beta(\beta - 1)\, r_t^2$$

---

## 3. Deriving the Master $g(\beta)$ Equation

In continuous time, model the underlying asset as Geometric Brownian Motion (GBM) with expected arithmetic drift $\mu$ and annualized volatility $\sigma$, alongside a risk-free asset earning rate $r$:

$$\frac{dS_t}{S_t} = \mu\, dt + \sigma\, dW_t$$

If a portfolio continuously maintains a constant leverage fraction $\beta$ in the risky asset and $(1 - \beta)$ in cash (borrowing at rate $r$ when $\beta > 1$, or earning $r$ on idle cash when $\beta < 1$), its value $V_t$ evolves as:

$$\frac{dV_t}{V_t} = \big[r + \beta(\mu - r)\big]\, dt + \beta\sigma\, dW_t$$

Applying **Itô's Lemma** to $\ln V_t$:

$$d(\ln V_t) = \frac{dV_t}{V_t} - \frac{1}{2}\left(\frac{dV_t}{V_t}\right)^2 = \left[r + \beta(\mu - r) - \frac{1}{2}\beta^2 \sigma^2\right] dt + \beta\sigma\, dW_t$$

Taking the expectation (since $\mathbb{E}[dW_t] = 0$) yields the **master continuous compounded growth rate equation**:

<div class="eq-box">
$$g(\beta) = \frac{\mathbb{E}[\ln(V_T / V_0)]}{T} = r + \beta(\mu - r) - \frac{1}{2}\beta^2 \sigma^2$$
</div>

*(Including an ETF expense ratio $f$ simply subtracts $f$ from the right-hand side.)*

### Separating Variance Drag from Beta Slippage

Notice that $-\frac{1}{2}\beta^2 \sigma^2$ splits cleanly into two distinct effects:

| Effect | Formula | Value at $\beta = 1$ | Cause |
| :--- | :---: | :---: | :--- |
| **Inherent Variance Drag** | $-\frac{1}{2}\beta\sigma^2$ | $-\frac{1}{2}\sigma^2$ | Multiplicative compounding (AM $\ge$ GM) |
| **Beta Slippage** | $-\frac{1}{2}\beta(\beta - 1)\sigma^2$ | $0$ | Daily leverage resetting / rebalancing |
| **Total Quadratic Drag** | $-\frac{1}{2}\beta^2\sigma^2$ | $-\frac{1}{2}\sigma^2$ | Sum of both |

### The Kelly Criterion & the $0.5\text{x}$ vs. $1\text{x}$ Threshold

Because $g(\beta)$ is a concave-down parabola in $\beta$, taking the derivative and setting it to zero gives the **continuous-time Kelly Criterion** optimal leverage:

$$\frac{dg}{d\beta} = (\mu - r) - \beta\sigma^2 = 0 \implies \beta^* = \frac{\mu - r}{\sigma^2}$$

By symmetry of the parabola around $\beta^\ast$, a $0.5\text{x}$ rebalanced portfolio (50% stock / 50% cash) beats $1\text{x}$ buy-and-hold whenever $\beta^\ast$ is closer to $0.5$ than to $1.0$:

$$g(0.5) > g(1.0) \iff \beta^* < 0.75 \iff \mu - r < 0.75\,\sigma^2$$

---

## 4. Expressing ARR (Annualized Rate of Return)

In everyday investing, nobody quotes the instantaneous arithmetic drift $\mu$. People quote **ARR** (Annualized Rate of Return, or CAGR)—the effective discrete geometric growth rate over $T$ years:

$$1 + \text{ARR} = \left(\frac{S_T}{S_0}\right)^{1/T}$$

In GBM, the arithmetic *mean* across all universes is $\mathbb{E}[S_T] = S_0 e^{\mu T}$, but because compounding is right-skewed (log-normal), the **median** (typical) path grows at the continuous compounded rate $g_{1\text{x}} = \mu - \frac{1}{2}\sigma^2$:

$$\text{Median}(S_T) = S_0\, e^{(\mu - \frac{1}{2}\sigma^2)T}$$

Equating $(1 + \text{ARR})^T = e^{g_{1\text{x}} T}$ connects $\text{ARR}$, $g_{1\text{x}}$, $\mu$, and $\sigma$:

<div class="eq-box">
$$\text{ARR} = e^{\mu - \frac{1}{2}\sigma^2} - 1 \qquad \Longleftrightarrow \qquad \mu = \ln(1 + \text{ARR}) + \frac{1}{2}\sigma^2$$
</div>

For example, a volatile stock with $\mu = 20\%$ and $\sigma = 50\%$ only compounds at $g_{1\text{x}} = 0.20 - \frac{1}{2}(0.50)^2 = 7.5\%$, which is a geometric $\text{ARR} = e^{0.075} - 1 \approx 7.79\%$—nowhere near $20\%$.

---

## 5. Re-Expressing $g(\beta)$ in Terms of $\text{ARR}$, $\sigma$, and $\beta$

Now substitute $\mu = \ln(1 + \text{ARR}) + \frac{1}{2}\sigma^2$ (and continuous risk-free rate $r_c = \ln(1 + r)$) directly into the master equation $g(\beta) = r_c + \beta(\mu - r_c) - \frac{1}{2}\beta^2\sigma^2$:

$$g(\beta) = r_c + \beta\left(\ln(1 + \text{ARR}) + \frac{1}{2}\sigma^2 - r_c\right) - \frac{1}{2}\beta^2\sigma^2$$

Combining the $\sigma^2$ terms collapses the equation into its most intuitive form:

<div class="eq-box">
$$g(\beta) = r_c + \beta\big(\ln(1 + \text{ARR}) - r_c\big) - \frac{1}{2}\beta(\beta - 1)\sigma^2$$
</div>

For moderate rates where $\ln(1 + \text{ARR}) \approx \text{ARR}$ and $r_c \approx r$, this simplifies to the clean rule of thumb:

$$g(\beta) \approx r + \beta(\text{ARR} - r) - \frac{1}{2}\beta(\beta - 1)\sigma^2$$

### Why This Form Is So Clean

1. **At $\beta = 1$ (buy-and-hold):** The $-\frac{1}{2}\beta(\beta - 1)\sigma^2$ term vanishes identically, leaving $g(1) = \ln(1 + \text{ARR})$. Because inherent variance drag is already baked into $\text{ARR}$, the remaining quadratic term is **pure beta slippage**.
2. **At $\beta = 2$ or $3$ (leveraged ETFs):** You pay $-\sigma^2$ (for 2x) or $-3\sigma^2$ (for 3x) of pure beta slippage every year on top of financing costs and expense ratios. At $\sigma = 60\%$, a 2x ETF suffers $-36\%/\text{yr}$ of pure log drag.
3. **At $\beta = 0.5$ (50/50 constant-mix rebalancing):** The quadratic term flips positive to $+\frac{1}{8}\sigma^2$ (**Shannon's Demon**). Setting $g(0.5) > g(1.0)$ gives the exact crossover threshold in terms of $\text{ARR}$:
   $$\ln(1 + \text{ARR}) - r_c < \frac{1}{4}\sigma^2 \iff \text{ARR} < (1 + r)\,e^{\frac{1}{4}\sigma^2} - 1$$
   At $50\%$ annual volatility and a $4\%$ risk-free rate, a single stock needs an annualized return of over **$10.7\%/\text{yr}$** just for $1\text{x}$ buy-and-hold to tie a continuously rebalanced $50/50$ stock-and-cash portfolio!
