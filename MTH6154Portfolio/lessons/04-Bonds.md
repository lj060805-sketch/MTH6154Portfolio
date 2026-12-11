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
1- Imagine you find someone who thinks the fair price is £$P_0<e^{-rT}P$, so we BUY. At $t=0$: we loan £$P_0$ from the bank and buy the bond for $£P_0$. Net position: we have the bond and owe £$P_0$ to the bank. At $t=T$: the bond pays £$P$ and we have a debt of $e^{rT}P_0$. Net position: $P-e^{rT}P_0=e^{rT}(e^{-rT}P-P_0)>0$. So we make cash with no risk.
2- Imagine someone thinks the bond value is $P_0>e^{-rT}P$, so we SELL. At $t=0$: we sell a home-made bond to this counterparty for $P£_0$, we get $£P_0$ and deposit it in the bank. At $t=T$: we need to pay $£P$ to the bondholder, and we have $£P_0e^{rT}$ in the bank. Net position: $P_0e^{rT}-P=e^{rT}(P_0-e^{-rT}P)>0$.

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
