# 5. Stochastic interest rate

[Back to contents](../README.md)

## Summary

### Forward Rate Agreements (FRAs). 
**Example:** you are a company receiving £1m from a customer in 1M. In 2M you need to pay the builders of a new factory, so you need to plan today what you can pay them. A FRA is a contract in which counterparty 1 pays $P$ at $t_1$ and counterparty 2 pays back $P(1+f_{t_1,t_2})^{t_2-t_1}$ at $t_2$. All cash flows are known now, so the FRA locks in a future rate and removes the company's interest rate risk (the bank now carries it). 
#### Definition: 
the forward rate for $t_1,t_2$ is the fair rate for a FRA, denoted $f_{t_1,t_2}$:
$(1+f_{t_1,t_2})^{t_2-t_1}=\frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}}=\frac{D(t_1)}{D(t_2)} .$
Any other rate gives an arbitrage. If $f$ is too high, deposit through the FRA and fund it with a loan to $t_2$. If $f$ is too low, borrow through the FRA and deposit to $t_2$.
##### Example from class: 
take $P$ = £1, $t_1$ = 1Y and $t_2$ = 1Y + 1M, so $t_2-t_1$ = 1M, and assume we know $D(t_1)=0.99$ and $D(t_2)=0.98$. Substituting, $f_{1Y,1Y+1M}=\frac{1}{1/12}\left(\frac{0.99}{0.98}-1\right)\approx 12.24%$ (as a simple annual rate). This is the one-month depo rate that the bank would guarantee in 1 year.
### Random rates.
$R(t,t+\Delta T)$ = the interest rate valid at time $t$ for a deposit of length $\Delta T$. We do not know it today, so we assume $R(t,t+\Delta T)$ **is a normal random variable**, e.g. $R\sim\mathcal N(3%,0.1^2)$. Then $£P$ at $t=t$ becomes $£P\cdot e^{R(t,t+\Delta T)\cdot\Delta T}$ at $t=t+\Delta T$. On average, how much do we make? That is $\mathbb E\left(P,e^{R,\Delta T}\right)$. If $Y=e^X$ with $X\sim\mathcal N(\mu,\sigma^2)$, i.e. $Y\sim\text{lognormal}(\mu,\sigma^2)$, then $\mathbb E(Y)=e^{\mu+\sigma^2/2}$.
### The log-normal distribution.
$X\sim\text{LogNormal}(\mu,\sigma^2)$ means $X=e^Y$ with $Y\sim\mathcal N(\mu,\sigma^2)$. Then $X>0$ always, which is good for modelling prices and growth factors (a normal variable could go negative), and
$\mathbb E(X)=e^{\mu+\sigma^2/2}, \qquad \text{Var}(X)=\left(e^{\sigma^2}-1\right)e^{2\mu+\sigma^2}.$
The products of independent log-normals are log-normal, because the exponents add.
#### Rolling a deposit for $n$ years. 
If the yearly rates $R_1,\dots,R_n$ are i.i.d. and continuously compounded with $R_i\sim\mathcal N(\mu,\sigma^2)$, then
$A_n = P,e^{R_1+\cdots+R_n}, \qquad \ln(A_n/P)\sim\mathcal N(n\mu,,n\sigma^2),$
so
$\mathbb E(A_n)=P,e^{n\mu+n\sigma^2/2}, \qquad \mathbb P(A_n>x) = 1-\Phi!\left(\frac{\ln(x/P)-n\mu}{\sigma\sqrt n}\right).$
Assuming $1+R_i\sim\text{LogNormal}(\mu,\sigma^2)$ for effective rates gives exactly the same distribution. For any i.i.d. rates with mean $j$ and variance $s^2$ (not necessarily log-normal), independence still gives $\mathbb E(A_n)=P(1+j)^n$ and $\text{Var}(A_n)=P^2\left[\left((1+j)^2+s^2\right)^n-(1+j)^{2n}\right]$.
### Jensen's inequality. 
Because $e^x$ is convex, $\mathbb E(e^R)\ge e^{\mathbb E(R)}$. Randomness in rates increases the expected growth slightly, even if the expected rate is unchanged.


## My example

I save £1,000 for 5 years. Each year's continuously compounded rate is independent and $\mathcal N(6%, 3%^2)$. On average what will I have, what is the chance of beating £1,400, and what is the likely range?
$\ln(A_5/1000)\sim\mathcal N(0.30,\ 5\times 0.0009 = 0.0045)$, so the standard deviation is $\sqrt{0.0045}=0.0671$.
Median: $1000e^{0.30}$ = £1,349.86. Mean: $1000e^{0.30+0.00225}$ = £1,352.90, slightly higher (Jensen).
$\mathbb P(A_5>1400) = 1-\Phi\left(\frac{\ln 1.4-0.30}{0.0671}\right)=1-\Phi(0.544)$ = 29.3%.
Quartiles: $1000,e^{0.30\pm 0.6745\times 0.0671}$, so £1,290.14 and £1,412.34. Half the time I end up between these two values.
My spreadsheet simulates this 2,000 times with `RAND()`. The simulated values match the formulas to within about 1%:


## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
