# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T10:07:29.524971+00:00`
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

- `news_risk_high->unknown_4h` score `965.1706` n `39` status `ready` deltaP `6.1797` edge `80.3969` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `493.4989` n `31` status `ready` deltaP `3.6458` edge `41.1006` maxDD `0.0`
- `news_risk_high->unknown_24h` score `444.5398` n `39` status `ready` deltaP `-4.0465` edge `37.0817` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.5242` n `36` status `ready` deltaP `5.1896` edge `21.3616` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.9873` n `39` status `ready` deltaP `9.0358` edge `3.4558` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5079` n `31` status `ready` deltaP `19.5788` edge `0.7278` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.4809` n `31` status `ready` deltaP `18.5371` edge `0.5781` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0843` n `31` status `ready` deltaP `35.4615` edge `0.1971` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.1096` n `31` status `ready` deltaP `24.916` edge `0.1348` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.9974` n `36` status `ready` deltaP `29.8736` edge `0.0717` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7978` n `31` status `ready` deltaP `18.246` edge `0.1967` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4028` n `31` status `ready` deltaP `27.5202` edge `0.0413` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4889` n `36` status `ready` deltaP `11.5684` edge `0.0791` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4861` n `36` status `ready` deltaP `17.1158` edge `0.0315` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.269` n `39` status `ready` deltaP `18.8986` edge `0.0139` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.0621` n `39` status `ready` deltaP `17.554` edge `0.0061` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9551` n `39` status `ready` deltaP `22.062` edge `0.0016` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.4026` n `36` status `ready` deltaP `-8.7568` edge `0.1836` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.3254` n `39` status `ready` deltaP `9.5732` edge `0.0036` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1134` n `39` status `ready` deltaP `6.8676` edge `0.0019` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
