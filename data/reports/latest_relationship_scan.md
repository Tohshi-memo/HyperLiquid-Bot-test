# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T19:37:31.586542+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10012`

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

- `market_context_high->commodity_24h` score `3.297` n `43` status `ready` deltaP `37.3463` edge `0.0689` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.6223` n `43` status `ready` deltaP `20.6481` edge `-0.0156` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.2188` n `100` status `ready` deltaP `8.6408` edge `0.0153` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2201` n `100` status `ready` deltaP `1.58` edge `0.0072` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6595` n `100` status `ready` deltaP `-1.2706` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.848` n `100` status `ready` deltaP `3.2055` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9385` n `100` status `ready` deltaP `0.0747` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.2234` n `43` status `ready` deltaP `-16.3154` edge `0.0416` maxDD `-2.1738`
- `market_context_high->crypto_alt_1h` score `-1.3656` n `100` status `ready` deltaP `-2.2242` edge `-0.0579` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3783` n `100` status `ready` deltaP `-10.207` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5884` n `100` status `ready` deltaP `-11.2706` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0336` n `100` status `ready` deltaP `-5.5982` edge `-0.0064` maxDD `-1.7265`
- `market_context_high->index_24h` score `-2.531` n `43` status `ready` deltaP `-25.7466` edge `-0.0172` maxDD `-0.8515`
- `market_context_high->crypto_major_1h` score `-2.5775` n `100` status `ready` deltaP `-3.1211` edge `-0.0634` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2701` n `100` status `ready` deltaP `-14.6622` edge `-0.0662` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3798` n `100` status `ready` deltaP `-16.4247` edge `-0.1191` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1876` n `100` status `ready` deltaP `-5.7504` edge `-0.1958` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.3204` n `43` status `ready` deltaP `-0.8021` edge `-0.3854` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-5.8597` n `100` status `ready` deltaP `1.6408` edge `-0.1574` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-9.2042` n `43` status `ready` deltaP `-34.0655` edge `-0.6517` maxDD `-14.0976`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
