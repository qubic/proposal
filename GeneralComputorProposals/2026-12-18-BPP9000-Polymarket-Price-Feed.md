# BPP9000: Use Polymarket's Price Source for the Hourly BTC Target

## Proposal
Do you (the Computors) want BPP9000 to take its hourly BTC price from the same source that Polymarket's hourly "Bitcoin Up or Down" market settles on (the Chainlink BTC/USD data stream), instead of Binance BTC/USDT?

### Available Options:
> Option 0: No, keep Binance BTC/USDT

> Option 1: Yes, switch to the Chainlink BTC/USD data stream that Polymarket settles on

## Details

### Why
BPP9000 calls each hour of bitcoin up or down. The natural place to use these calls is Polymarket's hourly "Bitcoin Up or Down" market. But the two measure the hour with different prices, so a call can be right for Qubic and wrong for the market.

Two hours in a row on 18 December 2026 show it:

| Hour (UTC) | Binance BTC/USDT | Polymarket settled |
|---|---|---|
| 06:00–07:00 | about +$15, **up** | **down** |
| 07:00–08:00 | about −$20, **down** | **up** |

The BPP9000 call matched Binance both times and lost on Polymarket both times. On small moves the two sources disagree, and that is where a trader following BPP9000 loses money even when the network was right.

Come-from-Beyond, #price-discussion, 18 Dec 2026: "Somebody should write proposal for computors to switch from Binance to Polymarket data feed".

### How it works today
- The core asks the Price oracle for **Binance BTC/USDT** at the start of every hour ([price_feed.h, `btcFeedMakeQuery`](https://github.com/qubic/core/blob/c0ee814850bbd6f9ffb183ee4bd443ad77ecf16f/src/mining/price_feed.h#L142-L150)).
- The oracle machine returns the close of the 1-minute Binance candle that ends at that moment ([exchange_provider.cpp](https://github.com/qubic/oracle-machine/blob/72192dae250cfc4a647d35710db422c49b0d430b/oracles/price/src/exchange_provider.cpp#L93-L96)).
- An hour is "up" when its price, **rounded to whole USDT**, is not below the hour before ([price_feed.h, line 540](https://github.com/qubic/core/blob/c0ee814850bbd6f9ffb183ee4bd443ad77ecf16f/src/mining/price_feed.h#L540)).

### How Polymarket settles
- Polymarket's hourly BTC market resolves "Up" if the price at the end of the hour is **greater than or equal to** the price at its start, otherwise "Down".
- The resolution source is the **Chainlink BTC/USD data stream** (https://data.chain.link/streams/btc-usd-twap-60s-streams), "not according to other sources or spot markets".

So there are two differences: the source (Binance spot vs Chainlink's aggregated stream) and the rounding (whole USDT vs the exact price).

### What would change if Option 1 wins
1. The Price oracle gets a provider for the Chainlink BTC/USD data stream, next to the existing Binance, MEXC and Gate providers.
2. `btcFeedMakeQuery` asks that provider instead of Binance, for the same moment: the start of each hour.
3. An hour is "up" when the price at its end is greater than or equal to the price at its start, as Polymarket counts it. The core team decides whether the whole-dollar rounding stays.
4. It starts at an epoch boundary that the core team announces, after testing.

What does **not** change: the networks, the mining, the scoring rule, the hourly rhythm, the 60-minute deadline before each result.

### Open questions for the core and oracle teams
- **Access.** Chainlink Data Streams may need access credentials. Every computor running the oracle machine would need to read the same stream. If this is not practical, an alternative with the same goal is to read the settled result of each Polymarket hourly market from its public API.
- **The training year.** The networks are scored on the past year of hours. That year can either be rebuilt from the new source, or kept from Binance with new hours added from the new source. Most hours have the same direction on both; only the smallest moves differ.
- **A missing hour.** Today a missing price is replaced by the previous one and flagged. The same rule would apply to the new source.

## Risks
- A new external dependency. Binance is one exchange with a public API; Chainlink's stream aggregates many exchanges, but access and uptime must be confirmed before the switch.
- Polymarket's hourly BTC market is thin (around $10,000 traded per hour). Matching its source helps anyone who trades BPP9000's calls there, but it does not make that market deeper.
- If Polymarket ever changes its resolution source, this question comes back.

## Disclaimer
This proposal changes only where BPP9000 reads the hourly BTC price. It is not financial advice and says nothing about the accuracy of BPP9000.
