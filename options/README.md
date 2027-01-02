# Options Trading: Beginner-Friendly Strategy Guide

This guide introduces three multi-leg options strategies: **Long Straddles**, **Long Strangles**, and **Iron Condors**. The goal is to understand what market outlook each strategy expresses, how the legs work together, and where the risk sits.

> **Educational note:** Examples are hypothetical and use simplified expiration values. They are not trade recommendations. Options can expire worthless, and multi-leg strategies introduce execution, liquidity, assignment, and expiration risks. Contract multipliers are usually 100 shares, but always verify the contract specifications.

## Try it yourself: interactive payoff calculator

[Open the interactive options payoff calculator](payoff-calculator.html) to experiment with long straddles, long strangles, and iron condors. Change strikes, premiums, contract quantity, multiplier, and the stock price at expiration to see the payoff curve, breakevens, and estimated maximum profit/loss update instantly.

## The quick story: three different market opinions

Imagine a stock is trading around $100.

- **Long Straddle:** “I don't know which direction it will go, but I think a big move is coming.” Buy a call and a put at the same strike.
- **Long Strangle:** “I think an even bigger move may happen, but I want to spend less up front.” Buy an out-of-the-money call and an out-of-the-money put.
- **Iron Condor:** “I think the stock will stay in a range. I'll collect premium, but I need to define my risk.” Sell an out-of-the-money put spread and an out-of-the-money call spread.

The first two are generally **long-volatility** strategies. An iron condor is generally a **short-volatility / range-bound** strategy.


## Visual gallery: meet the three options personalities

Meet the three personalities in the options market:

- **Long Straddle — The Drama Queen:** “I don't care whether the stock goes up or down. Just give me a BIG move!” You buy a call and a put at the same strike. The catch? You paid for both tickets, so a small move may not be enough to cover the premium.
- **Long Strangle — The Budget Friend:** “I want the same drama, but I'm not paying premium-seat prices.” You buy an out-of-the-money put and call at different strikes. The entry debit is often lower, but the stock has to travel farther before the trade breaks even.
- **Iron Condor — The Peacekeeper:** “Everybody stay inside the lines, please.” You sell an out-of-the-money put spread and call spread, collecting a credit. You want the stock to stay in the middle range; if it breaks out, the protective wings cap the defined spread risk.

### Long straddle: the drama queen

![Long straddle payoff diagram](images/long-straddle-payoff-accurate.svg)

The V-shaped profile bottoms at a $1,000 loss at $100. Breakevens are $90 and $110.

### Long strangle: the budget friend

![Long strangle payoff diagram](images/long-strangle-payoff-accurate.svg)

The wider V-shaped profile has a $400 maximum loss between $95 and $105. Breakevens are $91 and $109.

### Iron condor: the peacekeeper

![Iron condor payoff diagram](images/iron-condor-payoff-accurate.svg)

The flat middle earns up to $100 between the short strikes. Maximum loss is $400 outside the protective wings.

### All three at the gossip table

![Options strategy comparison infographic](images/options-strategy-gossip-comparison.jpg)

**Chart assumptions:** These are expiration-only payoff charts for one contract per leg, using a 100-share multiplier and the premiums in the examples. They exclude fees, commissions, taxes, and execution slippage. The comparison infographic labels the strangle breakevens as $93/$107; the correct values for the $4 debit example are **$91/$109**.

## 1. Long Straddle

### When might someone use it?

A trader expects a substantial move before expiration but is uncertain about direction. A major earnings announcement, product event, or other catalyst may create this expectation. The market may already price in a large move, so the trader must compare the expected move with the options' cost.

### What are the legs?

At the same expiration, buy:
1. One call at the at-the-money strike.
2. One put at the same strike.

Both options are purchased, so the trader pays a net debit.

### Example

Assume the stock is $100:

| Leg | Action | Premium |
|---|---|---:|
| $100 call | Buy | $5.00 |
| $100 put | Buy | $5.00 |
| **Total debit** | | **$10.00/share** |

For one call and one put contract, assuming a 100-share multiplier, the total premium paid is **$1,000**.

### Expiration outcomes

- **Maximum loss:** $1,000, if the stock finishes at $100 and both options expire worthless.
- **Upper breakeven:** $110 ($100 strike + $10 debit).
- **Lower breakeven:** $90 ($100 strike − $10 debit).
- **Profit potential:** Above $110, upside profit grows as the stock rises. Below $90, the put gains value; downside profit is substantial but capped because a stock cannot fall below zero.

| Stock at expiration | Call intrinsic value | Put intrinsic value | Net P/L per share |
|---:|---:|---:|---:|
| $80 | $0 | $20 | +$10 |
| $90 | $0 | $10 | $0 |
| $100 | $0 | $0 | -$10 |
| $110 | $10 | $0 | $0 |
| $120 | $20 | $0 | +$10 |

Values exclude commissions, fees, and execution costs.

### What can go wrong?

- The stock may not move far enough to overcome the premium paid.
- Time decay (theta) generally works against the position.
- Implied volatility may fall after an event (often called an IV crush), reducing both options' values even if the stock moves somewhat.
- Paying too much premium can make the required move unrealistic.

## 2. Long Strangle

### When might someone use it?

A trader expects a large move in either direction but wants a lower initial cost than a comparable at-the-money straddle. The trade-off is that the stock generally needs to move farther before the position becomes profitable at expiration.

### What are the legs?

At the same expiration, buy:
1. One out-of-the-money put below the current stock price.
2. One out-of-the-money call above the current stock price.

The strikes are different, leaving a gap in which both options can expire worthless.

### Example

Assume the stock is $100:

| Leg | Action | Premium |
|---|---|---:|
| $95 put | Buy | $2.00 |
| $105 call | Buy | $2.00 |
| **Total debit** | | **$4.00/share** |

For one contract of each option, the total premium paid is **$400**.

### Expiration outcomes

- **Maximum loss:** $400, if the stock finishes between $95 and $105 and both options expire worthless.
- **Lower breakeven:** $91 ($95 strike − $4 debit).
- **Upper breakeven:** $109 ($105 strike + $4 debit).
- **Profit potential:** Above $109, upside profit grows as the stock rises. Below $91, the put gains value, with downside profit limited by the stock's value not falling below zero.

| Stock at expiration | Put intrinsic value | Call intrinsic value | Net P/L per share |
|---:|---:|---:|---:|
| $80 | $15 | $0 | +$11 |
| $91 | $4 | $0 | $0 |
| $100 | $0 | $0 | -$4 |
| $109 | $0 | $4 | $0 |
| $120 | $0 | $15 | +$11 |

Values exclude commissions, fees, and execution costs.

### Straddle vs. strangle

| Feature | Long straddle | Long strangle |
|---|---|---|
| Strikes | Same, usually at-the-money | Different, both out-of-the-money |
| Initial cost | Usually higher | Usually lower |
| Move needed to profit | Generally smaller | Generally larger |
| Maximum loss | Premium paid | Premium paid |
| Market view | Large move in either direction | Larger move in either direction |

## 3. Iron Condor

### When might someone use it?

A trader expects the stock to remain within a range through expiration. The trader collects a net credit at entry and aims to keep some or all of it. The position has defined maximum risk when all four legs are opened as intended and held as a standard spread structure.

### What are the legs?

At the same expiration, build two credit spreads:
1. **Put side:** Sell a higher-strike put and buy a lower-strike put for protection.
2. **Call side:** Sell a lower-strike call and buy a higher-strike call for protection.

The short put and short call form the inside of the range. The long options define the risk on the outside.

### Example

Assume the stock is $100:

| Leg | Action | Premium |
|---|---|---:|
| $90 put | Buy | $0.50 |
| $95 put | Sell | $1.00 |
| $105 call | Sell | $1.00 |
| $110 call | Buy | $0.50 |
| **Net credit** | | **$1.00/share** |

For one four-leg iron condor, the net credit is **$100**.

### Expiration outcomes

- **Maximum profit:** $100, if the stock finishes between $95 and $105 and all options expire with no intrinsic value.
- **Lower breakeven:** $94 ($95 short put − $1 credit).
- **Upper breakeven:** $106 ($105 short call + $1 credit).
- **Maximum loss:** $400. The spread width is $5; $5 − $1 credit = $4/share, or $400 per one-lot position.

| Stock at expiration | Result |
|---:|---|
| $90 or lower | Maximum loss: $400 |
| $94 | Lower breakeven |
| $95 to $105 | Maximum profit: $100 |
| $106 | Upper breakeven |
| $110 or higher | Maximum loss: $400 |

Between these levels, profit or loss changes linearly as the stock moves through a short spread.

### What can go wrong?

- A sharp move can push the stock through a short strike and create a loss.
- The maximum loss can be much larger than the maximum credit received.
- Early assignment can occur on American-style short options, especially around dividends or when an option is deep in the money.
- Expiration near a short strike can create uncertainty about exercise and assignment. Understand broker cutoffs and manage expiration risk.
- Wide bid-ask spreads or poor fills can materially reduce the credit.

## Comparing the three strategies

| Strategy | Market expectation | Entry cash flow | Maximum loss |
|---|---|---|---|
| Long straddle | Large move either way | Pay debit | Premium paid |
| Long strangle | Very large move either way | Pay debit | Premium paid |
| Iron condor | Price stays in a range | Receive credit | Spread width less credit, for equal-width wings |

## The role of implied volatility and time

- **Long straddles and strangles** generally benefit from rising implied volatility (all else equal) and are generally hurt by time decay.
- **Iron condors** generally benefit from time passing and implied volatility falling (all else equal), provided the underlying does not move too far.
- These are tendencies, not guarantees. Delta, gamma, vega, theta, interest rates, dividends, skew, and the underlying price all affect option values.
- A volatility drop can offset a favorable stock move in a long-volatility trade. A volatility increase can make an iron condor more expensive to close.

## Before considering a trade

1. Identify the market thesis: directional, large move, or range-bound?
2. Check the expiration date and the event calendar (earnings, economic releases, dividends).
3. Compare implied volatility and the options' implied move with the move you believe is plausible.
4. Calculate the maximum profit, maximum loss, and breakeven prices before entering.
5. Check bid-ask spreads, open interest, and volume; use limit orders where appropriate.
6. Understand contract multiplier, exercise style, settlement, and broker expiration procedures.
7. Decide in advance how and when you would adjust, close, or accept the defined loss.
8. Do not assume a spread is risk-free just because its risk is defined.

## Quick knowledge check

**1. Which strategy buys a call and a put at the same strike?**

A. Iron condor  
B. Long straddle  
C. Long strangle  

**Answer:** B. A long straddle buys both options at the same strike and expiration.

**2. Why might a trader choose a long strangle instead of a long straddle?**

A. It generally costs less up front, but usually needs a larger move  
B. It has no time decay  
C. It guarantees a profit if the stock moves  

**Answer:** A. The out-of-the-money options are often cheaper, but the breakevens are farther away.

**3. What is the general goal of an iron condor?**

A. Profit from an unlimited upward move  
B. Profit if the stock stays within a range  
C. Buy shares at a discount  

**Answer:** B. The trader receives a net credit and hopes the underlying stays between the short strikes, subject to the defined risk.

**4. In the example iron condor, what is the maximum loss per one-lot position?**

A. $100  
B. $400  
C. $500  

**Answer:** B. The $5 wing width less the $1 credit equals $4 per share, or $400 for a 100-share multiplier.

## Important reminder

All payoff examples above describe the position **at expiration** and assume the quoted premiums are executable. Before expiration, option values are also affected by time, implied volatility, and other pricing factors. Multi-leg orders may not fill at the displayed midpoint. Assignment, pin risk, liquidity, fees, taxes, and broker-specific procedures can change the realized outcome. Learn the mechanics and practice calculating risk before placing a live trade.


---

## Visual diagrams

The diagrams below show how the option legs are assembled and the **general expiration payoff shape**. They are conceptual, not to scale; use the numerical tables above for the exact example values.

### 1. Long straddle — buy call + buy put at the same strike

**Position construction**

```mermaid
flowchart TB
    U["Underlying stock ≈ $100"]
    U --> C["BUY $100 CALL"]
    U --> P["BUY $100 PUT"]
    C --> C1["Benefits from a strong rise"]
    P --> P1["Benefits from a strong fall"]
    C1 --> R["Combined position: long volatility"]
    P1 --> R
```

**Expiration payoff shape**

The position has its largest loss at the strike ($100 in the example). Profit potential increases as the stock moves sufficiently far in either direction.

```mermaid
flowchart LR
    A["Stock falls a lot<br/>Below $90"] --> B["PROFIT"]
    B --> C["Lower breakeven<br/>$90"]
    C --> D["LOSS ZONE"]
    D --> E["Maximum loss<br/>at $100"]
    E --> F["LOSS ZONE"]
    F --> G["Upper breakeven<br/>$110"]
    G --> H["PROFIT"]
    H --> I["Stock rises a lot<br/>Above $110"]
```

### 2. Long strangle — buy an OTM put + buy an OTM call

**Position construction**

```mermaid
flowchart TB
    U["Underlying stock ≈ $100"]
    U --> P["BUY $95 PUT"]
    U --> C["BUY $105 CALL"]
    P --> P1["Benefits from a large fall"]
    C --> C1["Benefits from a large rise"]
    P1 --> R["Combined position: lower debit, wider breakevens"]
    C1 --> R
```

**Expiration payoff shape**

The stock can finish between $95 and $105 and both options can expire worthless. In this example, the position breaks even at $91 and $109.

```mermaid
flowchart LR
    A["Below $91"] --> B["PROFIT"]
    B --> C["$91 lower breakeven"]
    C --> D["LOSS"]
    D --> E["$95–$105<br/>Maximum loss zone"]
    E --> F["LOSS"]
    F --> G["$109 upper breakeven"]
    G --> H["PROFIT<br/>Above $109"]
```

### 3. Iron condor — sell an inner put/call and buy protective outer wings

**Position construction**

```mermaid
flowchart TB
    U["Underlying stock ≈ $100"]
    U --> LP["BUY $90 PUT<br/>Protective lower wing"]
    U --> SP["SELL $95 PUT<br/>Short put"]
    U --> SC["SELL $105 CALL<br/>Short call"]
    U --> LC["BUY $110 CALL<br/>Protective upper wing"]
    LP --> P["Put credit spread"]
    SP --> P
    SC --> C["Call credit spread"]
    LC --> C
    P --> IC["IRON CONDOR<br/>Net credit = $1/share"]
    C --> IC
```

**Expiration payoff shape**

The maximum-profit region is between the short strikes ($95 and $105). The protective long options cap the loss beyond the outer strikes ($90 and $110).

```mermaid
flowchart LR
    A["$90 or lower"] --> B["MAX LOSS<br/>$400"]
    B --> C["$94<br/>Lower breakeven"]
    C --> D["Partial loss"]
    D --> E["$95 to $105<br/>MAX PROFIT $100"]
    E --> F["Partial loss"]
    F --> G["$106<br/>Upper breakeven"]
    G --> H["$110 or higher<br/>MAX LOSS $400"]
```

### At-a-glance payoff comparison

| Strategy | What the expiration profile looks like | Best-case market behavior |
|---|---|---|
| Long straddle | A wide **V** shape, with the lowest point at the strike | A sufficiently large move up or down |
| Long strangle | A wider, flatter-bottomed **V** shape | A very large move beyond either breakeven |
| Iron condor | A flat-topped **hill** between the short strikes, sloping down toward capped losses | Price remains in the profitable middle range |

---