# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T00:52:29.990280+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8240`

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

- `market_context_high->equity_24h` score `2.5917` n `67` status `ready` deltaP `15.7702` edge `0.1305` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5572` n `67` status `ready` deltaP `31.7371` edge `0.0401` maxDD `-2.4199`
- `market_context_high->fx_1h` score `0.6782` n `86` status `ready` deltaP `11.513` edge `0.0019` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.619` n `67` status `ready` deltaP `14.5963` edge `0.0087` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5145` n `67` status `ready` deltaP `13.166` edge `0.0078` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0383` n `82` status `ready` deltaP `5.4878` edge `0.0062` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.4164` n `86` status `ready` deltaP `-1.9113` edge `0.0056` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.4325` n `86` status `ready` deltaP `0.0` edge `0.0004` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.7954` n `67` status `ready` deltaP `4.7341` edge `-0.0288` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.7973` n `86` status `ready` deltaP `-1.9113` edge `-0.0025` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-1.0376` n `82` status `ready` deltaP `-1.372` edge `-0.0037` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.4328` n `86` status `ready` deltaP `-2.0157` edge `-0.0129` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.0914` n `86` status `ready` deltaP `-7.5755` edge `-0.0188` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.1293` n `82` status `ready` deltaP `-23.1708` edge `0.016` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3438` n `82` status `ready` deltaP `-16.7682` edge `-0.0139` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7495` n `82` status `ready` deltaP `-10.5183` edge `-0.0787` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.384` n `82` status `ready` deltaP `-5.0305` edge `-0.0514` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3884` n `86` status `ready` deltaP `-12.836` edge `-0.1071` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.1404` n `82` status `ready` deltaP `-22.561` edge `-0.3953` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.357` n `67` status `ready` deltaP `-27.8192` edge `-0.4103` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
