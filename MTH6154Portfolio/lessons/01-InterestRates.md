

# 1. Interest rates

[Back to contents](../README.md)

## Summary
### Simple interest.
If I deposit $P_0$ for $T$ years at rate $r$, I get back 
$$P_1= (1+rT)P_0 .$$
The return is $P_1-P_0$, the percentage return is $R=(P_1-P_0)/P_0$ and the annualised return is $R/T$

### Deposits for other maturities: compounding SONIA.
Banks deposit overnight at SONIA, which follows the Bank of England base rate. What about deposits for other maturities? 1 idea is compounding:
$$P \to P\left(1+\tfrac{\text{SONIA}}{365}\right) \text{ (day 1)} \to P\left(1+\tfrac{\text{SONIA}}{365}\right)^2 \text{ (day 2)} \to \cdots \to P\left(1+\tfrac{\text{SONIA}}{365}\right)^{10}.$$
For a 10-day deposit, if SONIA = 3.73%, then we get $£P\times 1.001022$, so return is $£P\times 0.001022$ and the % return is $R=0.1022%$. Annualised return is $r=R/T=R/(10/365)=3.7317%$. This is the 10-day deposit rate.
BUT this is not what actually happens; if base rate changes, SONIA changes and also deposits for different dates have different supply and demand.
In a healthy economy: there are plenty of 1W and 1M deposits from salaries and economic activity- so short-end interest rates go down. Companies invest in capital and individuals invest in mortgages, so long-end rates go up. In an unhealthy economy its the other way around. Plotting rate against maturity (1W, 1M, 1Y, 5Y, 10Y, 20Y) gives the yield curve. We only know a few values of the curve, and the rest are interpolated.
### How is the 1M rate found?
 If you invest £$P$ = £1m for 1M you get $P\left(1+\frac{\text{SONIA}_1}{365}\right)\left(1+\frac{\text{SONIA}_2}{365}\right)\cdots$, but we do not know these future SONIA rates. 
 We can use something called an Overnight Index Swap: the 1M depo rate ≈ the expected annualised return of the uncertain SONIA payments. There are several yield curves, e.g. the OIS curve.
### Modelling the yield curve 
This means developing some maths to understand the shape of the yield curve and how it changes from day to day.
### Compounding
This means reinvesting the principal together with interest. Compounding $n$ times a year at a nominal rate $r$ for $T$ years gives
$P_0\left(1+\frac{r}{n}\right)^{nT}.$
We compare nominal rates with different compounding frequencies using the effective rate (also called the APR or AER), which is the actual percentage growth over one year:
$r_\text{eff} = \left(1+\frac{r}{n}\right)^n - 1 .$
### Continuously compounded rates
 Here we assume interest is paid continuously, not at the end of the day. Break $[0,t]$ into $n$ smaller parts of size $\delta t=t/n$: $£P(1+\delta t\cdot r)^n=$ $£P\left(1+\tfrac{t}{n},r\right)^n$. If $n\to\infty$, from calculus this is £$P,e^{rt}$. This rate $r$, compounded every millisecond, is the continuous rate, and $r_\text{eff}=e^r-1$.
### Variable rates and the yield curve
We break $[0,t]$ into $n$ chunks, but now rate changes: $r(t)$ = a given function = the interest rate valid in $(t,t+\delta t)$.
So $£P$ becomes $£P,e^{r(0)\delta t}e^{r(\delta t)\delta t}\cdots$, a Riemann sum in the exponent, so it grows to $P\exp\left(\int_0^T r(t),dt\right)$. The yield curve $\bar r(T)$ is the constant rate that would give the same result:
$\bar r(T) = \frac{1}{T}\int_0^T r(t),dt .$
### Inflation
If prices rise by $i$ in a year, £1 plus interest buys what $(1+r)/(1+i)$ pounds buys today.
Gives the real rate:
$1+r_\text{real} = \frac{1+r}{1+i}, \qquad r_\text{real}\approx r-i .$


## My example

I have £8,000 to put away for 10 years. Bank A pays 4.5% compounded annually, Bank B pays 4.5% compounded monthly, and Bank C pays 4.5% compounded continuously. How much more does B or C pay than A, and how long until my money doubles?
Bank A (annual): $8000(1.045)^{10}$ = £12,423.76.
Bank B (monthly): $8000\left(1+\frac{0.045}{12}\right)^{120}$ = £12,535.94.
Bank C (continuous): $8000,e^{0.045\times 10} = 8000,e^{0.45}$ = £12,546.50.
So monthly compounding earns £112.18 more than annual compounding, and continuous compounding adds only another £10.56. The effective rates are 4.5000%, 4.5940% and 4.6028%. As $n$ grows, the extra gain gets smaller and smaller.
Doubling time with Bank C: $T=\ln 2/0.045 = 15.40$ years. The rule of 72 gives $72/4.5 = 16$ years, which is a decent mental estimate.
With inflation of 2%: the real rate for Bank A is $1.045/1.02-1 = 2.45%$, close to the approximation $4.5%-2% = 2.5%$.


## Solved exercises
### Exercise 1 (Sheet 1): £700 at a nominal 3% for three years
(a) After three years:
Compounding	Amount after 3 years
(i) annually	$700(1.03)^3$ = £764.91 ≈ £765
(ii) monthly	$700(1+0.03/12)^{36}$ = £765.84 ≈ £766
(iii) semi-annually	$700(1.015)^{6}$ = £765.41 ≈ £765
(iv) continuously	$700e^{0.09}$ = £765.92 ≈ £766
(b) The effective rates are $r_\text{eff}=(1+r/n)^n-1$:
(i) $3.000%$, (ii) $3.042%$, (iii) $3.023%$, (iv) $e^{0.03}-1=3.046%$.
(c) With $i=2%$, the real rate is $(1+r_\text{eff})/1.02-1$:
(i) $0.980%$, (ii) $1.021%$, (iii) $1.003%$, (iv) $1.025%$.
(d) With semi-annual compounding, we need $700(1.015)^{k}\ge 1000$, where $k$ is the number of half-years:
$k \ge \frac{\ln(1000/700)}{\ln 1.015} = 23.96 .$
Interest is only added every six months, so it takes $k=24$ half-years, i.e. 12 years.
### Exercise 6 (Sheet 1): which credit card is cheapest?
We compare effective rates. As borrowers, we want the lowest one.
A: $\left(1+\frac{0.234}{365}\right)^{365}-1 = 26.35%$
B: $\left(1+\frac{0.235}{12}\right)^{12}-1 = 26.20%$
C: compounded annually, so $r_\text{eff}=24.20%$
Company C offers the best deal.


## Spreadsheet

(https://github.com/lj060805-sketch/MTH6154Portfolio/blob/main/MTH6154Portfolio/spreadsheets/week%201.xlsx)
(Growth of £1,000 under four compounding conventions)
 Growth sheet: change the principal, the nominal rate and the number of compounding periods (the cells `P`, `Rate`, `CompPyear`). The table and chart show the value over 30 years under simple, annual, $n$-times and continuous compounding. On the right are the effective rates and three doubling times (exact continuous, exact annual, rule of 72).
