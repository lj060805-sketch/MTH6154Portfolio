# 3. Immunisation

[Back to contents](../README.md)

## Summary
A firm with assets (cash inflows) and liabilities (cash outflows) faces the risk of interest rate changes since the present value of both will be affected, although not in the same way. The process of immunisation (also known as hedging in investment banking) is the structuring of assets such that even small rate changes will not hurt us.
### Calculus approach. 
If NPV = 0 today, then if rates change, the NPV can change: we have to think of it as a function $\text{NPV}(r)$. Example: if a mortgage is fair with rate $r_0=3.5%$, this means $\text{NPV}(3.5%)=0$. If $r$ goes up, the PV of the future negative cash flows decreases. If $r$ goes down, the PV of the future cash flows increases. The NPV depends on $r$, so if $r$ changes we will make or lose money. This is market risk.
#### Definition: a sequence of cash flows is immune
- to 0-order if $\text{NPV}(r_0)=0$ for $r_0$ = the current rate;
- to first order if also $\text{NPV}'(r_0)=0$ (the NPV is flat at $r_0$);
-Redington immune if also $\text{NPV}''(r_0)\ge 0$. If $\text{NPV}''(r_0)>0$ the curve is a smile: $r_0$ is a minimum, so moving the rate either way can only make us money. If $\text{NPV}''(r_0)<0$ it is a frown: any move loses money.
We use the continuously compounded rate $r$, so $D(t)=e^{-rt}$. For a stream of cash flows $C_i$ at times $t_i$, define the present value $V(r)=\sum_i C_i e^{-rt_i}$ and:
-the duration, the average payment time weighted by present value:
  
$\tau = \frac{\sum_i t_i,C_i,e^{-rt_i}}{\sum_i C_i,e^{-rt_i}} = -\frac{V'(r)}{V(r)} ;$
  
-*the convexity $c = \frac{V''(r)}{V(r)} = \frac{\sum_i t_i^2 C_i e^{-rt_i}}{\sum_i C_i e^{-rt_i}}$.
With $n$-times compounding, the effective duration $\nu=-V'(r)/V(r)=(1+r/n)^{-1}\tau$.
### Why these matter.
A Taylor expansion gives
$V(r_0+\varepsilon)\approx V(r_0)\left(1-\tau\varepsilon+\tfrac12 c,\varepsilon^2\right).$
Duration measures how sensitive the value is to rates (to first order), and convexity is the second-order correction.
### Redington immunisation 
Write $V_A$, $V_L$ for the present values of the assets and liabilities. We are Redington immune at $r_0$ if
$V_A(r_0)=V_L(r_0)$ (zero order: present values match),
$\tau_A=\tau_L$ (first order: the net value has zero slope),
$c_A\ge c_L$ (second order: the net value has a minimum at $r_0$).
Then for small $\varepsilon$, $V_A(r_0+\varepsilon)-V_L(r_0+\varepsilon)\approx \tfrac12 V_L(c_A-c_L)\varepsilon^2\ge 0$, so any small movement in interest rates is not harmful to our position. We construct the bonds out of **zero coupon bonds** to make sure that the durations match. The maturity dates of the bonds should be distributed on either side of $\tau_L$. However, the Silicon Valley Bank (2023) did it in reverse order and thus became vulnerable to increasing rates.
## My example

An insurer must pay £30,000 in 5 years and £25,000 in 8 years. The rate is $r_0=6%$ (continuous). It wants to immunise using 3-year and 10-year zero-coupon bonds. How much face value of each should it buy?
Let $\beta=e^{-0.06}=0.94176$.
#### Liabilities.
$V_L = 30000\beta^5 + 25000\beta^8 \approx 37{,}694.13$
$\tau_L = \frac{5\cdot 30000\beta^5 + 8\cdot 25000\beta^8}{V_L} = 6.2312 \text{ years}, \qquad c_L = \frac{25\cdot 30000\beta^5+64\cdot 25000\beta^8}{V_L} = 41.006 .$
So $V_L$ = £37,694.13.
#### Assets.
Let $x$ and $y$ be the amounts invested today (present values) in the 3-year and 10-year bonds. Matching the PV and the duration gives two linear equations:
$x+y = V_L, \qquad 3x+10y = \tau_L V_L .$
So $y = V_L\frac{\tau_L-3}{10-3}$ = £17,399.57 and $x$ = £20,294.56. The face values are
$P = x/\beta^3 \approx 24{,}297.00, \qquad Q = y/\beta^{10} \approx 31{,}704.09,$
i.e. £24,297.00 of 3-year bonds and £31,704.09 of 10-year bonds.
Convexity check. $c_A = (9x+100y)/V_L = 51.006 \ge c_L = 41.006$, so the insurer is Redington immune. 
## Solved exercises

### Exercise 2 (Sheet 3): PV, duration, effective duration and convexity at 4%
Here $r=4%$ (continuous), $\nu=\tau/(1+r_\text{eff})=\tau e^{-0.04}$.
(a) £1,000 at year 2 and £500 at year 3:
$V = 1000e^{-0.08}+500e^{-0.12} \approx 1366.58,$
$\tau = \frac{2\cdot 1000e^{-0.08}+3\cdot 500e^{-0.12}}{V}=2.3245,\quad \nu = 2.2334,\quad c=\frac{4\cdot1000e^{-0.08}+9\cdot500e^{-0.12}}{V}=5.6225 .$
So $V$ = £1,366.58.
(b) £1,500 at years 3 and 4:
$V = 1500(e^{-0.12}+e^{-0.16}) \approx 2608.60,\quad \tau=3.4900,\quad \nu=3.3532,\quad c=12.4300 .$
So $V$ = £2,608.60.
### Exercise 3 (Sheet 3): pension fund
The liabilities are £20m at 10 years and £40m at 15 years, with $r=7%$. The assets are $£P$m of 25-year zero-coupon bonds plus $£Q$m in the bank (time 0, so duration 0).
(a) In £m:
$V_L = 20e^{-0.7}+40e^{-1.05} = 23.929, \qquad \tau_L = \frac{200e^{-0.7}+600e^{-1.05}}{V_L} = 12.925 .$
Matching durations gives $25,Pe^{-1.75} = \tau_L V_L = 309.28$, so $Pe^{-1.75}=12.371$ and $P=71.19$. Matching PVs gives $Q = V_L - Pe^{-1.75}$, so $Q=11.56$.
(b) $c_A = \frac{625\cdot Pe^{-1.75}}{V_L} = 323.12$ and $c_L = \frac{2000e^{-0.7}+9000e^{-1.05}}{V_L} = 173.12$. Since $c_A\ge c_L$, the fund is Redington immune.
(c) Cash in the bank has duration 0 and a 5-year bond has duration 5, so any mix of them has duration between 0 and 5. That can never equal $\tau_L = 12.9$, so first-order immunisation is impossible.


## Spreadsheet

(https://github.com/lj060805-sketch/MTH6154Portfolio/blob/main/MTH6154Portfolio/spreadsheets/Week%203.xlsx): enter up to ten cash flows and a rate. Sheet gives $V$, $\tau$ and $c$, then shows how well the approximations work. Take default 5-year, 6% coupon bond at $r=5%$ and a 1% rate rise: the exact new value is 99.23, the duration-only estimate is 99.12, and duration plus convexity gives 99.23. Convexity fixes almost all of the error.

