# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T02:22:26.196415+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_4h` score `375.455` n `105` status `ready` deltaP `1.7537` edge `31.2829` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `12.085` n `105` status `ready` deltaP `21.374` edge `2.1723` maxDD `-46.9011`
- `market_context_high->equity_24h` score `10.0545` n `105` status `ready` deltaP `20.2381` edge `0.7226` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.8649` n `105` status `ready` deltaP `40.8283` edge `0.3089` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `5.415` n `105` status `ready` deltaP `21.8147` edge `0.9247` maxDD `-19.4054`
- `market_context_high->index_24h` score `3.0753` n `105` status `ready` deltaP `23.874` edge `0.1015` maxDD `-0.0177`
- `market_context_high->fx_1h` score `0.4469` n `105` status `ready` deltaP `12.5449` edge `0.002` maxDD `-0.2674`
- `market_context_high->crypto_alt_4h` score `0.3012` n `105` status `ready` deltaP `9.9274` edge `0.586` maxDD `-37.7522`
- `market_context_high->crypto_major_1h` score `0.0184` n `105` status `ready` deltaP `2.8999` edge `0.1645` maxDD `-11.8508`
- `market_context_high->fx_24h` score `-0.2553` n `105` status `ready` deltaP `15.5655` edge `0.0432` maxDD `-5.0429`
- `market_context_high->equity_4h` score `-0.3101` n `105` status `ready` deltaP `1.3125` edge `0.1421` maxDD `-5.9147`
- `market_context_high->commodity_1h` score `-0.3593` n `105` status `ready` deltaP `1.3615` edge `0.001` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.4254` n `105` status `ready` deltaP `5.3165` edge `0.0001` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.6459` n `105` status `ready` deltaP `-4.7762` edge `0.0002` maxDD `-0.4267`
- `market_context_high->equity_1h` score `-0.9563` n `105` status `ready` deltaP `-3.3618` edge `-0.0074` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-1.0735` n `105` status `ready` deltaP `-1.862` edge `0.1015` maxDD `-14.4707`
- `market_context_high->commodity_4h` score `-1.2741` n `105` status `ready` deltaP `-3.0241` edge `0.0444` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.5216` n `105` status `ready` deltaP `-9.4309` edge `0.0199` maxDD `-0.8349`
- `market_context_high->metal_1h` score `-1.7168` n `105` status `ready` deltaP `-9.7419` edge `-0.0154` maxDD `-1.0176`
- `market_context_high->metal_4h` score `-2.7386` n `105` status `ready` deltaP `-14.6878` edge `-0.0371` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
