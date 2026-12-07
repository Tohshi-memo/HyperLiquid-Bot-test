# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T16:37:33.985013+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `88.833` n `53` status `ready` deltaP `55.1953` edge `7.2762` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.0686` n `53` status `ready` deltaP `57.534` edge `5.9193` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.2047` n `33` status `ready` deltaP `51.3904` edge `1.8462` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1094` n `33` status `ready` deltaP `49.2378` edge `1.5142` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.1527` n `53` status `ready` deltaP `42.4299` edge `1.3304` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5638` n `53` status `ready` deltaP `31.7792` edge `1.065` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9601` n `53` status `ready` deltaP `30.3699` edge `0.7905` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9998` n `33` status `ready` deltaP `18.8759` edge `0.4422` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5275` n `33` status `ready` deltaP `19.2116` edge `0.3799` maxDD `-1.7884`
- `news_risk_high->index_24h` score `5.0269` n `53` status `ready` deltaP `43.6681` edge `0.142` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.7452` n `33` status `ready` deltaP `22.7273` edge `0.2963` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2137` n `53` status `ready` deltaP `38.2594` edge `0.037` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0076` n `53` status `ready` deltaP `37.0398` edge `0.022` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6934` n `53` status `ready` deltaP `11.8433` edge `0.2739` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.5501` n `53` status `ready` deltaP `23.3064` edge `0.1075` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.4765` n `53` status `ready` deltaP `31.9674` edge `-0.0025` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.5028` n `53` status `ready` deltaP `2.8302` edge `0.1651` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.337` n `53` status `ready` deltaP `5.3751` edge `0.1719` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2593` n `53` status `ready` deltaP `20.0414` edge `0.0063` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9717` n `33` status `ready` deltaP `15.7705` edge `0.007` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
