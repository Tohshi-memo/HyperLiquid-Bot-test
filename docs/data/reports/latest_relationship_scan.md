# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T21:22:26.687471+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9851`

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

- `market_context_high->unknown_24h` score `927.6114` n `33` status `ready` deltaP `2.2569` edge `77.2859` maxDD `0.0`
- `news_risk_high->unknown_24h` score `242.3406` n `30` status `ready` deltaP `2.2569` edge `20.18` maxDD `0.0`
- `news_risk_high->unknown_1h` score `176.3174` n `30` status `ready` deltaP `5.459` edge `14.6721` maxDD `-0.5632`
- `market_context_high->unknown_4h` score `160.941` n `52` status `ready` deltaP `4.4793` edge `13.3924` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `67.3464` n `30` status `ready` deltaP `48.0903` edge `5.2916` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `48.0518` n `30` status `ready` deltaP `37.8472` edge `3.752` maxDD `0.0`
- `market_context_high->equity_24h` score `28.2945` n `33` status `ready` deltaP `40.4514` edge `2.0882` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.0147` n `30` status `ready` deltaP `34.5326` edge `0.9766` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `13.5274` n `33` status `ready` deltaP `34.8169` edge `0.9022` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `11.4492` n `30` status `ready` deltaP `30.4514` edge `0.7683` maxDD `-0.7099`
- `news_risk_high->metal_24h` score `8.3265` n `30` status `ready` deltaP `57.257` edge `0.3164` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.2332` n `30` status `ready` deltaP `41.4931` edge `0.4584` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.9643` n `30` status `ready` deltaP `51.2805` edge `0.0846` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8123` n `30` status `ready` deltaP `39.2014` edge `0.1445` maxDD `-0.0523`
- `market_context_high->crypto_major_24h` score `3.7853` n `33` status `ready` deltaP `14.757` edge `0.4637` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1247` n `52` status `ready` deltaP `14.9273` edge `0.2116` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.062` n `33` status `ready` deltaP `37.0423` edge `0.0454` maxDD `-0.3081`
- `news_risk_high->crypto_major_1h` score `2.7136` n `30` status `ready` deltaP `14.5709` edge `0.2268` maxDD `-5.8243`
- `market_context_high->index_24h` score `2.5886` n `33` status `ready` deltaP `18.2923` edge `0.1325` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.3364` n `52` status `ready` deltaP `9.4044` edge `0.4434` maxDD `-10.5245`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
