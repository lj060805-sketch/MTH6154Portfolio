# MTH6154Portfolio
Online study portfolio for the module "Financial Mathematics"
[01-InterestRates.md](https://github.com/user-attachments/files/36184066/01-InterestRates.md)
# 1. Interest rates

[Back to contents](../README.md)

## Summary
### Simple interest.
If I deposit $P_0$ for $T$ years at rate $r$, I get back 
$$P_1= (1+rT)P_0 .$$
The return is $P_1-P_0$, the percentage return is $R=(P_1-P_0)/P_0$ and the annualised return is $R/T$

### Deposits for other maturities: compounding SONIA.
Banks deposit overnight at SONIA, which follows the Bank of England base rate. What about deposits for other maturities? 1 idea is compounding:
$$
P \to P\left(1+\tfrac{\text{SONIA}}{365}\right) \text{ (day 1)} \to P\left(1+\tfrac{\text{SONIA}}{365}\right)^2 \text{ (day 2)} \to \cdots \to P\left(1+\tfrac{\text{SONIA}}{365}\right)^{10}.
$$
For a 10-day deposit, if SONIA = 3.73%, then we get £$P\times 1.001022$, so return is £$P\times 0.001022$ and the % return is $R=0.1022%$. Annualised return is $r=R/T=R/(10/365)=3.7317%$. This is the 10-day deposit rate.
BUT this is not what actually happens; if base rate changes, SONIA changes and also deposits for different dates have different supply and demand.
In a healthy economy: there are plenty of 1W and 1M deposits from salaries and economic activity- so short-end interest rates go down. Companies invest in capital and individuals invest in mortgages, so long-end rates go up. In an unhealthy economy its the other way around. Plotting rate against maturity (1W, 1M, 1Y, 5Y, 10Y, 20Y) gives the yield curve. We only know a few values of the curve, and the rest are interpolated.
### How is the 1M rate found?
 If you invest £$P$ = £1m for 1M you get $P\left(1+\frac{\text{SONIA}_1}{365}\right)\left(1+\frac{\text{SONIA}_2}{365}\right)\cdots$, but we do not know these future SONIA rates. We can use something called an Overnight Index Swap: the 1M depo rate ≈ the expected annualised return of the uncertain SONIA payments. There are several yield curves, e.g. the OIS curve.
### Modelling the yield curve 
This means developing some maths to understand the shape of the yield curve and how it changes from day to day.
### Compounding
This means reinvesting the rincipal together eith interesrt. Compounding $n$ times a year at a nominal rate $r$ for $T$ years gives
$$P_0\left(1+\frac{r}{n}\right)^{nT}.$$






Maths is written between dollar signs. For example `$A = P(1+i)^n$` shows
as $A = P(1+i)^n$, and a displayed formula uses double dollars:

$$
\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i
$$

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
