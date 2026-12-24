# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T04:37:33.203673+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10813`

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

- `market_context_high->metal_24h` score `0.1779` n `116` status `ready` deltaP `9.5546` edge `0.0669` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4118` n `141` status `ready` deltaP `1.5522` edge `-0.0019` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4566` n `141` status `ready` deltaP `3.2233` edge `0.0016` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7189` n `141` status `ready` deltaP `-1.9227` edge `-0.0045` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0184` n `141` status `ready` deltaP `-0.0033` edge `0.0034` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1226` n `141` status `ready` deltaP `5.4845` edge `-0.0061` maxDD `-2.2545`
- `market_context_high->index_4h` score `-1.7255` n `141` status `ready` deltaP `-5.7894` edge `0.0025` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.754` n `141` status `ready` deltaP `-3.9644` edge `-0.0127` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8544` n `141` status `ready` deltaP `-2.8401` edge `-0.0013` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.9008` n `116` status `ready` deltaP `-10.7519` edge `-0.0199` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.8776` n `141` status `ready` deltaP `5.7635` edge `-0.1` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.3044` n `141` status `ready` deltaP `3.7018` edge `-0.0969` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.5488` n `141` status `ready` deltaP `-7.4542` edge `-0.0496` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.6721` n `116` status `ready` deltaP `-0.1856` edge `-0.0947` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.7651` n `141` status `ready` deltaP `-8.3679` edge `0.0001` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.3756` n `116` status `ready` deltaP `-5.789` edge `-0.0242` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6577` n `141` status `ready` deltaP `-5.1694` edge `-0.0869` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.9351` n `141` status `ready` deltaP `-8.0849` edge `-0.1178` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.3659` n `116` status `ready` deltaP `-11.2428` edge `-0.21` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.4358` n `116` status `ready` deltaP `-22.7251` edge `-1.3097` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
