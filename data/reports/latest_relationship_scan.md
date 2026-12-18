# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T11:07:32.776878+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5570`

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

- `news_risk_high->unknown_4h` score `966.111` n `39` status `ready` deltaP `6.7894` edge `80.4712` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `470.6041` n `31` status `ready` deltaP `3.6458` edge `39.1927` maxDD `0.0`
- `news_risk_high->unknown_24h` score `421.645` n `39` status `ready` deltaP `-4.0465` edge `35.1738` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.5722` n `36` status `ready` deltaP `5.489` edge `21.3636` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `42.0352` n `39` status `ready` deltaP `9.3352` edge `3.4578` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.4309` n `31` status `ready` deltaP `19.2316` edge `0.7237` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.7033` n `31` status `ready` deltaP `19.2316` edge `0.592` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0567` n `31` status `ready` deltaP `35.4615` edge `0.1948` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.1554` n `31` status `ready` deltaP `25.2633` edge `0.1363` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.9986` n `36` status `ready` deltaP `29.8736` edge `0.0718` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7522` n `31` status `ready` deltaP `18.246` edge `0.1929` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3992` n `31` status `ready` deltaP `27.5202` edge `0.041` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4769` n `36` status `ready` deltaP `11.5684` edge `0.0781` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4693` n `36` status `ready` deltaP `16.9661` edge `0.0311` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2787` n `39` status `ready` deltaP `19.051` edge `0.0137` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.0025` n `39` status `ready` deltaP `16.9442` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9371` n `39` status `ready` deltaP `22.062` edge `-0.0007` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.3457` n `39` status `ready` deltaP `9.8726` edge `0.0042` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.3165` n `36` status `ready` deltaP `-9.2141` edge `0.1756` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.1056` n `39` status `ready` deltaP `6.8676` edge `0.0009` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
