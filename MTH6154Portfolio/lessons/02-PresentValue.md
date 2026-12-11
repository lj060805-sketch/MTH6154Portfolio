# 2. Present Value

[Back to contents](../README.md)

## Summary
### Present value and discount factors. 
The present value of $£P$ at time $t$ is the amount you must deposit now, so that at time $t$ you have $£P$. Def: the discount factor to time $t$ is the PV of £1, $D(t)$. The present value of £$P$ at time $t$ is $£P\cdot D(t)$. We have many ways of quoting rates, and these are just conventions. $D(t)$ is the real thing:
$D(t) = (1+r)^{-t}\ \text{(annual compounding)}, \qquad D(t)=e^{-rt}\ \text{(continuous compounding)}.$
$\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i$
### Net Present Value (NPV)
For a stream of cash flows $C_0, C_1,\dots,C_n$ at times $t_0,\dots,t_n$ (negative for money paid out, positive for money received):
$\text{NPV}(r) = \sum_{i=0}^{n} C_i,D(t_i) = \sum_{i=0}^{n}\frac{C_i}{(1+r)^{t_i}} .$
We assume the rate is always the same. What is $C_1+C_2+C_3$? Nonsense: cash paid at different times can't be added. We have to discount it first.
If NPV > 0, the present value of future cash flows is more than $-C_0$, so it is a good trade. If NPV < 0, it is a bad trade.
### Useful closed forms. 
These come from the geometric series $\sum_{i=1}^n x^i = x\frac{1-x^n}{1-x}$:
#### Annuity 
(payment $C$ at the end of each period for $n$ periods): $\displaystyle PV = C,\frac{1-(1+r)^{-n}}{r}$.
#### Perpetuity
(payment $C$ every year forever, starting in one year): $\displaystyle PV = \frac{C}{r}$. With $\beta=\frac{1}{1+r}$, $\sum_{i\ge1}\beta^i=\frac{\beta}{1-\beta}$ is true only if $|\beta|<1 \iff |1+r|>1$, which is true if the interest rate is positive.
#### Loan:
$n$ equal instalments $X$ have PV equal to the loan $L$, so $X = \frac{L,r}{1-(1+r)^{-n}}$.
### Internal rate of return (IRR). 
If we invest $£P_0$ now and get $£P_1$ in 1 year, then to see how well we did we use the annualised rate of return $r=\frac{P_1-P_0}{P_0}\cdot\frac1t$. If $r\le$ the bank depo rate, it is a poor investment. If $r>$ the bank depo rate, it is a good investment if there is no risk. NPV is an amount in £, but people prefer a return on investment (ROI). An interesting number is the "fake interest rate" that makes NPV = 0.
#### Def: 
If you have cash flows $C_0, C_1,\dots,C_n$ at times $t_0=0, t_1,\dots,t_n$, then the IRR is the number $r$ such that $C_0+\frac{C_1}{(1+r)^{t_1}}+\cdots+\frac{C_n}{(1+r)^{t_n}}=0$, i.e. the rate such that NPV = 0. The IRR is an ROI measure: a replacement for the annualised % return when there is more than one cash flow. If the IRR is higher than the prevailing rate, the investment is a good one. If the signs of the cash flows change more than once, there can be several IRRs 
### Theorem (proof will be on the exam). 
Let $C_0<0$ and $C_1,\dots,C_n>0$ at times $0<t_1<\dots<t_n$, and
$f(r) = C_0 + \sum_{i=1}^n C_i(1+r)^{-t_i}, \qquad r\in(-1,\infty).$
Existence (normally $r>0$, but it can be negative; the lowest it can be is −100%): as $r\to\infty$, $f(r)\to C_0<0$; as $r\to -1^+$, $f(r)\to+\infty$. By continuity there is an $r$ with $f(r)=0$.
Uniqueness: if we show $f(r)$ is decreasing, then there is only one solution. $f'(r) = -\sum_{i=1}^n t_iC_i(1+r)^{-t_i-1}<0$, because every term is positive. So $f'(r)<0$, $f$ is decreasing, and $f(r)=0$ has only one solution.
Market risk. The NPV depends on $r$: when $r$ goes up, the NPV goes down, and when $r$ goes down, the NPV goes up. Market risk management means using tools to limit this exposure.


## My example

A car loan
I borrow £15,000 for a car over 5 years at 6.9% APR, repaid monthly. What is my monthly payment?
The APR is an effective annual rate, so the monthly rate is $i=(1.069)^{1/12}-1 = 0.5576%$.
There are $n=60$ payments, so
$X=\frac{15000\times 0.005576}{1-(1.005576)^{-60}} \approx 294.84 .$
The monthly payment is £294.84. In total I pay £17,690.14, of which £2,690.14 is interest.


## Solved exercises

### Exercise 1 (Sheet 2): IRR with a closed form
We pay £1000 now and receive £500 at year 2 and £750 at year 4. With $\beta=(1+r)^{-1}$, the IRR solves $1000 = 500\beta^2+750\beta^4$. Put $x=\beta^2$:
$750x^2+500x-1000=0 \ \Rightarrow\ x=\frac{-500+\sqrt{500^2+4\cdot 750\cdot 1000}}{1500}=0.86852 .$
(The other root is negative, so we reject it.) Then $\beta=\sqrt{x}=0.93195$ and $r = 1/\beta - 1$ = 7.30%.
### Exercise 2 (Sheet 2): two job offers at 3.75%
Company A: £65,000, £75,000 and £115,000 at the end of years 1, 2 and 3.
Company B: £15,000 now, plus £79,000 at the end of each year.
(i) Annual compounding, $D(t)=1.0375^{-t}$:
$PV_A = 65000,D(1)+75000,D(2)+115000,D(3)$ = £235,302.31, and
$PV_B = 15000 + 79000,(D(1)+D(2)+D(3))$ = £235,276.57.
A is better.
(ii) Continuous compounding, $D(t)=e^{-0.0375t}$:
$PV_A$ = £234,952.09 and $PV_B$ = £234,978.28. Now B is better.
The two offers are so close that the compounding convention changes the answer. A's money arrives later, so A is hurt more by the slightly higher effective rate under continuous compounding ($e^{0.0375}-1=3.82%$).



## Spreadsheet
### Loan Repayment Schedule

https://github.com/lj060805-sketch/MTH6154Portfolio/blob/main/MTH6154Portfolio/spreadsheets/WEEK%202%20.xlsx:change the amount, APR, term and payments per year. Shows the periodic rate, the payment (checked against `PMT()`), the total interest, and a full repayment schedule that splits each payment into interest and capital. The final balance is 0, which checks the formula. Terms of up to 30 years (360 payments) work, so it can also be used as a mortgage calculator.
