# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T09:22:31.418742+00:00`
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

- `news_risk_high->unknown_4h` score `965.0802` n `39` status `ready` deltaP `5.8748` edge `80.3914` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `510.7357` n `31` status `ready` deltaP `3.6458` edge `42.537` maxDD `0.0`
- `news_risk_high->unknown_24h` score `461.7766` n `39` status `ready` deltaP `-4.0465` edge `38.5181` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.4331` n `36` status `ready` deltaP `4.8902` edge `21.356` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.8961` n `39` status `ready` deltaP `8.7364` edge `3.4502` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5187` n `31` status `ready` deltaP `19.5788` edge `0.7287` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.3468` n `31` status `ready` deltaP `18.0163` edge `0.5704` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1203` n `31` status `ready` deltaP `35.4615` edge `0.2001` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.0475` n `31` status `ready` deltaP `24.3952` edge `0.1331` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.9147` n `36` status `ready` deltaP `29.4245` edge `0.0678` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7798` n `31` status `ready` deltaP `18.246` edge `0.1952` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3992` n `31` status `ready` deltaP `27.5202` edge `0.041` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.5089` n `36` status `ready` deltaP `17.2655` edge `0.0324` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4853` n `36` status `ready` deltaP `11.5684` edge `0.0788` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.246` n `39` status `ready` deltaP `18.7461` edge `0.013` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1047` n `39` status `ready` deltaP `18.0113` edge `0.0066` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9785` n `39` status `ready` deltaP `22.062` edge `0.0046` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.3987` n `36` status `ready` deltaP `-8.7568` edge `0.1831` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2935` n `39` status `ready` deltaP `9.1241` edge `0.0025` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1111` n `39` status `ready` deltaP `6.8676` edge `0.0016` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
