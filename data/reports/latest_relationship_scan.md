# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T10:37:33.579895+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8036`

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

- `market_context_high->unknown_4h` score `26.681` n `116` status `ready` deltaP `0.8674` edge `2.2243` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.6196` n `92` status `ready` deltaP `26.1926` edge `0.0527` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.318` n `116` status `ready` deltaP `10.2313` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.228` n `116` status `ready` deltaP `6.5496` edge `-0.0019` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.3874` n `92` status `ready` deltaP `3.7968` edge `-0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5711` n `116` status `ready` deltaP `-1.9461` edge `-0.0041` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6034` n `116` status `ready` deltaP `-3.4431` edge `-0.0032` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.7628` n `116` status `ready` deltaP `10.2029` edge `0.3113` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.7692` n `92` status `ready` deltaP `11.2772` edge `0.0059` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9265` n `116` status `ready` deltaP `-6.6694` edge `-0.0116` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0752` n `116` status `ready` deltaP `-2.1268` edge `-0.0306` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.3595` n `116` status `ready` deltaP `-0.0631` edge `0.0298` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.4672` n `116` status `ready` deltaP `-11.7641` edge `0.0249` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.659` n `116` status `ready` deltaP `-5.5441` edge `0.0231` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.7338` n `116` status `ready` deltaP `-7.6167` edge `0.0033` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.2066` n `116` status `ready` deltaP `-9.6878` edge `-0.0261` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7448` n `116` status `ready` deltaP `-8.1355` edge `-0.0413` maxDD `-16.8423`
- `market_context_high->equity_24h` score `-3.1967` n `92` status `ready` deltaP `6.4009` edge `-0.2894` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-3.6063` n `92` status `ready` deltaP `-7.8427` edge `-0.2286` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.5939` n `116` status `ready` deltaP `-2.481` edge `-0.0295` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
