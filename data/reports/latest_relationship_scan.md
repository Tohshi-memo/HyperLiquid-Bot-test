# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T09:52:28.256298+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5579`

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

- `news_risk_high->unknown_4h` score `965.138` n `39` status `ready` deltaP `6.0272` edge `80.3952` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `499.2169` n `31` status `ready` deltaP `3.6458` edge `41.5771` maxDD `0.0`
- `news_risk_high->unknown_24h` score `450.2578` n `39` status `ready` deltaP `-4.0465` edge `37.5582` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.5218` n `36` status `ready` deltaP `5.1896` edge `21.3614` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.9849` n `39` status `ready` deltaP `9.0358` edge `3.4556` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5151` n `31` status `ready` deltaP `19.5788` edge `0.7284` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.4346` n `31` status `ready` deltaP `18.3635` edge `0.5754` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0963` n `31` status `ready` deltaP `35.4615` edge `0.1981` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.0897` n `31` status `ready` deltaP `24.7424` edge `0.1343` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.9734` n `36` status `ready` deltaP `29.7239` edge `0.0707` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7966` n `31` status `ready` deltaP `18.246` edge `0.1966` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4016` n `31` status `ready` deltaP `27.5202` edge `0.0412` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.5041` n `36` status `ready` deltaP `17.2655` edge `0.032` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4889` n `36` status `ready` deltaP `11.5684` edge `0.0791` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2678` n `39` status `ready` deltaP `18.8986` edge `0.0138` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.0767` n `39` status `ready` deltaP `17.7064` edge `0.0063` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9629` n `39` status `ready` deltaP `22.062` edge `0.0026` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.405` n `36` status `ready` deltaP `-8.7568` edge `0.1839` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.3153` n `39` status `ready` deltaP `9.4235` edge `0.0033` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1134` n `39` status `ready` deltaP `6.8676` edge `0.0019` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
