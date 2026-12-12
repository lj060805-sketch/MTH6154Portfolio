# 6 Equities and derivatives

[Back to contents](../README.md)

## Summary
A **share** (equity) is part-ownership of a company. The future price of it $S(T)$ is random. A derivative is a contract thats payoff depends on the price of something else.
### Forwards.
A forward contract is an agreement made today to buy (long) or sell (short) the asset at a future time $T$ for a price $F$ fixed today- nothing paid upfront. Payoff at $T$ is $S(T)-F$ for the buyer and $F-S(T)$ for the seller.
### Fair forward price. 
Compare two portfolios: (A) buy the share now for $S(0)$; (B) enter the forward and put $F,D(T)$ in the bank. At time $T$ both are worth one share, so by the law of one price they must cost the same today:
$S(0) = F,D(T) \quad\Longleftrightarrow\quad F = \frac{S(0)}{D(T)} = S(0),e^{rT}.$
If asset pays income (dividends, or a foreign interest rate in FX), the forward price is lower.
- For example, for a currency $F=S(0),e^{(r_\pounds - r_\text{€})T}$.
#### Options. 
An option gives the holder the right but not the obligation to trade at the strike $K$, so it costs a premium.
- European call: right to buy at $K$ at time $T$. Payoff $(S(T)-K)^+=\max(S(T)-K,0)$.
- European put: right to sell at $K$ at time $T$. Payoff $(K-S(T))^+$.
- American options can be exercised at any time up to $T$, so they are worth at least as much as the European ones.
### Put–call parity. 
Portfolio A is one share plus one put, and portfolio B is one call plus $K,D(T)$ in cash. At $T$ both are worth $\max(S(T),K)$, so
$P + S(0) = C + K,D(T) \qquad\left(= C+Ke^{-rT}\ \text{with continuous compounding}\right).$
*Holds for any model of the share price ("model-independent"). Pricing $C$ and $P$ on their own needs a model, such as the binomial and Black–Scholes models later in module.
### Profit vs payoff. 
Profit = payoff − premium, with the premium grown to time $T$ (premium $/D(T)$), because the premium was paid at time 0.
## My example
A share trades at £100, $r=5%$ (continuous) and $T=1$ year. A call with $K=100$ costs £10.45, a put with $K=100$ costs £5.57, and a call with $K=120$ costs £3.25. What is the fair forward price, are the option prices consistent, and what do a straddle and a bull spread look like?
1. $D(1)=e^{-0.05}=0.95123$. Forward price: $F=100/0.95123$ = £105.13.
2. Put–call parity: $P+S(0)$ = £105.57 and $C+K,D(1) = 10.45+95.12$ = £105.57. They agree, so there is no arbitrage.
3. Long straddle (buy the call and the put at 100): it costs $(10.45+5.57)/0.95123$ = £16.84 in time-$T$ money. It profits if the share moves more than £16.84 either way, i.e. if $S(T)<83.16$ or $S(T)>116.84$. It is a bet on volatility, not on direction.
4. Bull call spread (buy 100 call, sell 120 call): net cost is £7.20, or £7.57 at time $T$. The maximum profit is $20-7.57$ = £12.43 if $S(T)\ge 120$, and maximum loss is £7.57 if $S(T)\le 100$. It is a cheaper bet that the price goes up, upside capped.


## Solved exercises

### Exercise 2 (Sheet 6): payoff functions
(a) Call on 3 shares, strike £40: payoff $3,(S(T)-40)^+$. It is 0 below 40, then rises with slope 3.
(b) Put to sell 2 shares, strike £100: payoff $2,(100-S(T))^+$. It falls from 200 at $S(T)=0$ to 0 at $S(T)=100$, then stays at 0.
(c) Forward to sell 2 shares at $F=80$: payoff $2,(80-S(T))$. It is a straight line with slope −2, crossing zero at 80, and unlike the option it can be negative.
### Exercise 4 (Sheet 6): interest rate from put–call parity
We have $S(0)=12$, $C=12.5$, $P=14.5$, $K=30$, $T=10$. Put–call parity gives $14.5+12 = 12.5+30e^{-10r}$, so
$e^{-10r}=\frac{14}{30}\ \Rightarrow\ r=\frac{\ln(30/14)}{10} = 7.62% .$


## Spreadsheet

[06-Payoffs](https://github.com/lj060805-sketch/MTH6154Portfolio/blob/main/MTH6154Portfolio/spreadsheets/week%206%20payoffs.xlsx): 
- Inputs: share price, rate, expiry, strike, call and put premiums, and a second strike and premium for the spread.
- Outputs: discount factor, fair forward price, both sides of put–call parity and the put price that parity implies, break-even prices for the call, put and straddle, maximum profit of the bull spread.
The table runs $S(T)$ from 0 to 200 and gives the payoffs of a call, a put and a forward, and the profits of a call, a put, a straddle and a bull call spread. Try raising put premium above the parity value to see the parity check fail.
