# 4. Bonds

[Back to contents](../README.md)

## Summary
A **bond** is a loan that is traded. The issuer (a government or a company) makes 2 types of payment:
- small, regular, fixed amounts = **coupons**
- a large sum at the end = the **face value**
- there is a coupon also on the last date.
Interest rates go up, the value of the bond goes down. Interest rates go down, the value of the bond goes up.
### Value of a bond.
There are zero-coupon bonds (US/UK Treasury bills) and bonds with coupons.
### Proposition
The fair value of a zero-coupon bond paying $£P$ at time $t=T$ is $D(T)\cdot P$. $D(T)$ (the discount factor) is the real thing. Use $r$ = the instantaneous rate, so $D(T)=e^{-rT}$.
*Proof.* We want to see that the fair price is $e^{-rT}P$. (An arbitrage is a strategy that costs nothing today, can never lose money, and makes money in at least one outcome. We assume none exists.)
1. Imagine you find someone who thinks the fair price is $£P_0<e^{-rT}P$, so we BUY. At $t=0$: we loan $£P_0$ from the bank and buy the bond for $£P_0$. Net position: we have the bond and owe £$P_0$ to the bank. At $t=T$: the bond pays $£P$ and we have a debt of $e^{rT}P_0$. Net position: $P-e^{rT}P_0=e^{rT}(e^{-rT}P-P_0)>0$. So we make cash with no risk.
2. Imagine someone thinks the bond value is $P_0>e^{-rT}P$, so we SELL. At $t=0$: we sell a home-made bond to this counterparty for $P£_0$, we get $£P_0$ and deposit it in the bank. At $t=T$: we need to pay $£P$ to the bondholder, and we have $£P_0e^{rT}$ in the bank. Net position: $P_0e^{rT}-P=e^{rT}(P_0-e^{-rT}P)>0$.
So the only price without arbitrage is $P_0=e^{-rT}P$. In particular, the price of a unit zero-coupon bond is the discount factor $D(T)$.
### Bonds with coupons. 
$F$ = face value, $C$ = coupon payment, $R$ = redemption rate (typically 100%). Coupons are specified by giving the periodicity (annual, semi-annual, quarterly) and are expressed as a % of $F$. If $c=3%$ is the coupon rate with semi-annual coupons, then $C=\frac{3%}{2}\times F$ is the cash coupon amount. The value of the bond is the NPV of all the cash flows, $\sum_{i=1}^{nT}e^{-r\frac{i}{n}},C+e^{-rT}F$. A coupon bond is just a bundle of zero-coupon bonds, so in general
$\text{Price} = \sum_{i=1}^n C,D(t_i) + F,D(t_n).$
#### Yield. 
The **yield to maturity** $y$ is the single rate that makes the discounted cash flows equal the market price, i.e. the IRR of buying the bond. For $m$ coupons a year and $N$ periods,
$P = \sum_{k=1}^{N}\frac{C}{(1+y/m)^k}+\frac{F}{(1+y/m)^N} = C,\frac{1-(1+y/m)^{-N}}{y/m}+\frac{F}{(1+y/m)^N}.$
#### Spot and forward rates. 
The spot rate $s_t$ is the yield on a zero-coupon bond maturing at $t$, so $D(t)=(1+s_t)^{-t}$. The forward rate $f_{t_1,t_2}$ is the rate we can lock in today for borrowing or lending between $t_1$ and $t_2$:
$(1+f_{t_1,t_2})^{t_2-t_1}=\frac{(1+s_{t_2})^{t_2}}{(1+s_{t_1})^{t_1}} = \frac{D(t_1)}{D(t_2)} .$
Any other forward rate would allow arbitrage.

## My example

A 10-year UK gilt-style bond has face value £100 and pays a 4.5% coupon semi-annually. The market yield is 5%. What is its price? And if it trades at £96.50, what yield is the market using?
- Coupon per half-year: $C = 100\times 4.5%/2$ = £2.25. Number of periods: $N=20$. Yield per period: $j=2.5%$.
$P = 2.25,\frac{1-1.025^{-20}}{0.025}+\frac{100}{1.025^{20}} = 35.075 + 61.027 = 96.10 .$
So the price is £96.10. This is below par because the coupon (4.5%) is less than the yield (5%).
-The Macaulay duration is 8.12 years, which is less than 10 because the coupons pay back some of the value early.
-At market price of £96.50, solving for $y$ (with `YIELD` or Goal Seek) gives $y=$ 4.948%. Higher price means a lower yield.


## Solved exercises

### Exercise 6 (Sheet 4): spot rates from zero-coupon prices
1,000 unit zero-coupon bonds cost £931 (1 year) and £785 (3 years), so $D(1)=0.931$ and $D(3)=0.785$.
(a) $s_1 = 1/0.931 - 1 = 7.41%$ and $s_3 = (1/0.785)^{1/3}-1 = 8.40%$.
(b) $(1+f_{1,3})^2 = D(1)/D(3) = 0.931/0.785$, so $f_{1,3} = 8.90%$.
### Exercise 7 (Sheet 4): pricing from broker quotes
The prices $(0.95, 0.92, 0.86, 0.84)$ of unit zero-coupon bonds are the discount factors $D(0.5),\dots,D(2)$. The bond has face value £500,000, a 4% semi-annual coupon and no redemption payment, so it pays $500000\times 2%$ = £10,000 every half-year:
$\text{Price} = 10000,(0.95+0.92+0.86+0.84) = 35{,}700 .$
The price is £35,700.


## Spreadsheet

https://github.com/lj060805-sketch/MTH6154Portfolio/blob/main/MTH6154Portfolio/spreadsheets/week%204.xlsx type in a spot curve. This produces the discount factors, the one-year forward rate, the price of the coupon bond based on the curve, and the yield to maturity of the coupon bond (`RATE()’). Graph is comparing the two curves. The forward curve is above the spot curve when the spot curve rises.
