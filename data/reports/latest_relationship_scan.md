# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T07:37:33.199750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6065`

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

- `news_risk_high->unknown_4h` score `966.5394` n `39` status `ready` deltaP `5.8748` edge `80.513` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `539.5194` n `31` status `ready` deltaP `3.4722` edge `44.9368` maxDD `0.0`
- `news_risk_high->unknown_24h` score `490.5603` n `39` status `ready` deltaP `-4.2201` edge `40.9179` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `255.0568` n `36` status `ready` deltaP `4.2914` edge `21.2453` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `40.5198` n `39` status `ready` deltaP `8.1376` edge `3.3395` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5151` n `31` status `ready` deltaP `19.5788` edge `0.7284` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.9832` n `31` status `ready` deltaP `16.801` edge `0.5482` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.2067` n `31` status `ready` deltaP `35.4615` edge `0.2073` maxDD `-0.1186`
- `market_context_high->metal_24h` score `2.9373` n `31` status `ready` deltaP `23.5271` edge `0.1297` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.79` n `36` status `ready` deltaP `28.8257` edge `0.0614` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6742` n `31` status `ready` deltaP `18.246` edge `0.1864` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3848` n `31` status `ready` deltaP `27.5202` edge `0.0398` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4707` n `36` status `ready` deltaP `11.416` edge `0.0786` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4059` n `36` status `ready` deltaP `16.2176` edge `0.0308` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1418` n `39` status `ready` deltaP `17.9839` edge `0.0094` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1339` n `39` status `ready` deltaP `18.3162` edge `0.007` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0346` n `39` status `ready` deltaP `22.062` edge `0.0118` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2577` n `39` status `ready` deltaP `8.675` edge `0.0009` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2434` n `36` status `ready` deltaP `-8.9093` edge `0.1642` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.1016` n `39` status `ready` deltaP `6.7152` edge `0.0014` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
