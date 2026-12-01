# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T01:07:37.575020+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->unknown_4h` score `12.1851` n `107` status `ready` deltaP `1.4845` edge `1.0122` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.5975` n `89` status `ready` deltaP `12.5586` edge `0.1524` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.266` n `89` status `ready` deltaP `22.7001` edge `0.0221` maxDD `-2.4349`
- `market_context_high->index_24h` score `0.6152` n `89` status `ready` deltaP `9.9544` edge `0.0376` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3425` n `114` status `ready` deltaP `10.718` edge `0.0008` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.4389` n `107` status `ready` deltaP `3.0188` edge `-0.0054` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.533` n `114` status `ready` deltaP `-2.3742` edge `-0.0013` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7248` n `114` status `ready` deltaP `-4.0656` edge `-0.0031` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8331` n `114` status `ready` deltaP `-1.497` edge `-0.0033` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.8651` n `114` status `ready` deltaP `-1.1319` edge `-0.0103` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-0.8762` n `89` status `ready` deltaP `6.9132` edge `-0.0017` maxDD `-4.2041`
- `market_context_high->crypto_major_4h` score `-1.0332` n `107` status `ready` deltaP `9.0239` edge `0.2845` maxDD `-24.836`
- `market_context_high->equity_4h` score `-1.0545` n `107` status `ready` deltaP `-0.4075` edge `0.0712` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-1.5458` n `107` status `ready` deltaP `-5.8098` edge `-0.0065` maxDD `-1.3533`
- `market_context_high->commodity_4h` score `-1.5742` n `107` status `ready` deltaP `-13.5514` edge `0.0231` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5783` n `114` status `ready` deltaP `-5.4339` edge `0.0327` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.7977` n `107` status `ready` deltaP `-9.2959` edge `0.0063` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.6947` n `114` status `ready` deltaP `-7.8317` edge `-0.0369` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-2.7409` n `89` status `ready` deltaP `-5.0327` edge `-0.1625` maxDD `-5.4278`
- `market_context_high->crypto_alt_4h` score `-7.1045` n `107` status `ready` deltaP `-5.22` edge `-0.0767` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
