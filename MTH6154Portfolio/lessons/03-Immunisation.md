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

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
