# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T09:37:58.773830+00:00`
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

- `news_risk_high->unknown_4h` score `965.1066` n `39` status `ready` deltaP `5.8748` edge `80.3936` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `504.9265` n `31` status `ready` deltaP `3.6458` edge `42.0529` maxDD `0.0`
- `news_risk_high->unknown_24h` score `455.9674` n `39` status `ready` deltaP `-4.0465` edge `38.034` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.481` n `36` status `ready` deltaP `5.0399` edge `21.359` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.9441` n `39` status `ready` deltaP `8.8861` edge `3.4532` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5187` n `31` status `ready` deltaP `19.5788` edge `0.7287` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.3895` n `31` status `ready` deltaP `18.1899` edge `0.5728` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1083` n `31` status `ready` deltaP `35.4615` edge `0.1991` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.0698` n `31` status `ready` deltaP `24.5688` edge `0.1338` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.9411` n `36` status `ready` deltaP `29.5742` edge `0.069` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.793` n `31` status `ready` deltaP `18.246` edge `0.1963` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4004` n `31` status `ready` deltaP `27.5202` edge `0.0411` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.5077` n `36` status `ready` deltaP `17.2655` edge `0.0323` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4877` n `36` status `ready` deltaP `11.5684` edge `0.079` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2654` n `39` status `ready` deltaP `18.8986` edge `0.0136` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.0913` n `39` status `ready` deltaP `17.8588` edge `0.0065` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9707` n `39` status `ready` deltaP `22.062` edge `0.0036` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.4058` n `36` status `ready` deltaP `-8.7568` edge `0.184` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.3044` n `39` status `ready` deltaP `9.2738` edge `0.0029` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1126` n `39` status `ready` deltaP `6.8676` edge `0.0018` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
