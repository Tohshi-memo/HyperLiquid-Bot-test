# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T07:52:26.963802+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8996`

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

- `market_context_high->equity_24h` score `3.3111` n `68` status `ready` deltaP `16.0335` edge `0.1887` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.7388` n `68` status `ready` deltaP `31.25` edge `0.0199` maxDD `0.0`
- `market_context_high->fx_24h` score `0.7843` n `68` status `ready` deltaP `12.98` edge `0.0034` maxDD `-0.2991`
- `market_context_high->index_24h` score `0.6736` n `68` status `ready` deltaP `13.4293` edge `0.0193` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3017` n `92` status `ready` deltaP `9.366` edge `0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4026` n `92` status `ready` deltaP `-1.9461` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6205` n `92` status `ready` deltaP `-1.8745` edge `-0.0088` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6768` n `92` status `ready` deltaP `-4.4194` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9256` n `92` status `ready` deltaP `-4.9576` edge `-0.012` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9263` n `92` status `ready` deltaP `-0.6893` edge `-0.0058` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9824` n `68` status `ready` deltaP `3.3293` edge `-0.0434` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.4995` n `92` status `ready` deltaP `-15.065` edge `0.0427` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9232` n `92` status `ready` deltaP `-10.1802` edge `-0.0039` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9445` n `92` status `ready` deltaP `-4.0231` edge `-0.0188` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.1372` n `92` status `ready` deltaP `-4.491` edge `-0.0551` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3828` n `92` status `ready` deltaP `-9.2945` edge `-0.0447` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.1092` n `92` status `ready` deltaP `1.425` edge `0.069` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6118` n `92` status `ready` deltaP `-13.6488` edge `-0.1203` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2214` n `92` status `ready` deltaP `-13.9051` edge `-0.2902` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.6649` n `68` status `ready` deltaP `-28.0229` edge `-0.4346` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
