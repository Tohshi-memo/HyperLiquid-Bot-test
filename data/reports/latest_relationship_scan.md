# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T19:22:26.608883+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9155`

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

- `news_risk_high->unknown_4h` score `775.901` n `46` status `ready` deltaP `8.5698` edge `64.6085` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `232.0082` n `39` status `ready` deltaP `-1.6264` edge `19.3546` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.2906` n `46` status `ready` deltaP `8.9625` edge `4.0649` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `17.8656` n `43` status `ready` deltaP `8.0525` edge `1.4543` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0767` n `39` status `ready` deltaP `25.7966` edge `-0.0077` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `0.8864` n `43` status `ready` deltaP `11.7428` edge `0.0207` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7316` n `46` status `ready` deltaP `12.5944` edge `0.0027` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.7226` n `31` status `ready` deltaP `-4.1798` edge `0.1495` maxDD `-1.5802`
- `market_context_high->commodity_4h` score `0.5168` n `31` status `ready` deltaP `3.4667` edge `0.0671` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3723` n `46` status `ready` deltaP `9.0403` edge `0.0091` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2735` n `46` status `ready` deltaP `11.6715` edge `-0.0096` maxDD `-0.3182`
- `market_context_high->fx_4h` score `-0.1601` n `31` status `ready` deltaP `4.406` edge `-0.003` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.226` n `43` status `ready` deltaP `3.6381` edge `-0.0068` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->crypto_alt_1h` score `-0.7171` n `43` status `ready` deltaP `7.9898` edge `-0.0741` maxDD `-3.3549`
- `market_context_high->index_4h` score `-0.7806` n `31` status `ready` deltaP `-5.4239` edge `0.0195` maxDD `-0.2043`
- `market_context_high->metal_1h` score `-1.2926` n `43` status `ready` deltaP `-8.5886` edge `-0.0098` maxDD `-0.5858`
- `news_risk_high->index_1h` score `-1.6057` n `46` status `ready` deltaP `-11.8394` edge `-0.0067` maxDD `-0.1878`
- `news_risk_high->commodity_1h` score `-2.0029` n `46` status `ready` deltaP `-16.2653` edge `-0.0057` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
