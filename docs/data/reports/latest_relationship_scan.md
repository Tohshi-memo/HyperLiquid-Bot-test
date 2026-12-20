# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T14:37:27.388211+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10040`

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

- `market_context_high->commodity_4h` score `-0.2111` n `100` status `ready` deltaP `8.7134` edge `0.0158` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2163` n `100` status `ready` deltaP `1.6527` edge `0.0072` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6177` n `100` status `ready` deltaP `-0.7485` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8372` n `100` status `ready` deltaP `3.4268` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9576` n `100` status `ready` deltaP `-0.1497` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3586` n `100` status `ready` deltaP `-1.7006` edge `-0.0605` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.407` n `100` status `ready` deltaP `-10.7439` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5933` n `100` status `ready` deltaP `-11.3473` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0375` n `100` status `ready` deltaP `-5.6768` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5153` n `100` status `ready` deltaP `-2.4491` edge `-0.0627` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.207` n `100` status `ready` deltaP `-13.994` edge `-0.0654` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4046` n `100` status `ready` deltaP `-16.811` edge `-0.1197` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2857` n `100` status `ready` deltaP `-6.2866` edge `-0.2048` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0605` n `100` status `ready` deltaP `0.6463` edge `-0.1675` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.2842` n `100` status `ready` deltaP `4.7066` edge `-4.6255` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-164.3253` n `100` status `ready` deltaP `-11.8598` edge `-13.5405` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `304.1727` n `18` status `thin_sample` deltaP `12.5846` edge `42.1693` maxDD `-0.2256`
- `market_context_high->commodity_24h` score `2.7469` n `23` status `thin_sample` deltaP `26.8644` edge `0.1626` maxDD `-1.45`
- `news_risk_high->fx_4h` score `1.9607` n `18` status `thin_sample` deltaP `39.8712` edge `0.0107` maxDD `-0.002`
- `news_risk_high->crypto_major_4h` score `0.6853` n `18` status `thin_sample` deltaP `18.8685` edge `0.032` maxDD `-0.2427`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
