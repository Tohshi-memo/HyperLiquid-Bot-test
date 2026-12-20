# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T15:07:30.914872+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10042`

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

- `market_context_high->commodity_1h` score `-0.2085` n `100` status `ready` deltaP `1.8024` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.2293` n `100` status `ready` deltaP `8.4085` edge `0.0155` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6297` n `100` status `ready` deltaP `-0.8982` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8372` n `100` status `ready` deltaP `3.4268` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9325` n `100` status `ready` deltaP `0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3329` n `100` status `ready` deltaP `-1.7006` edge `-0.0572` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3991` n `100` status `ready` deltaP `-10.5915` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5933` n `100` status `ready` deltaP `-11.3473` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0253` n `100` status `ready` deltaP `-5.5244` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.4481` n `100` status `ready` deltaP `-2.2994` edge `-0.0581` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.1986` n `100` status `ready` deltaP `-13.994` edge `-0.0647` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.403` n `100` status `ready` deltaP `-16.811` edge `-0.1195` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.27` n `100` status `ready` deltaP `-6.1341` edge `-0.2038` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0037` n `100` status `ready` deltaP `0.9512` edge `-0.1648` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.4126` n `100` status `ready` deltaP `4.5569` edge `-4.6352` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-160.6461` n `100` status `ready` deltaP `-11.8598` edge `-13.2339` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `241.3624` n `16` status `thin_sample` deltaP `11.8902` edge `37.6406` maxDD `-0.2256`
- `market_context_high->commodity_24h` score `2.9648` n `25` status `thin_sample` deltaP `28.9514` edge `0.1466` maxDD `-1.45`
- `news_risk_high->fx_4h` score `1.717` n `16` status `thin_sample` deltaP `39.1768` edge `0.0113` maxDD `-0.002`
- `news_risk_high->commodity_4h` score `0.7015` n `16` status `thin_sample` deltaP `28.6585` edge `-0.0079` maxDD `-0.163`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
