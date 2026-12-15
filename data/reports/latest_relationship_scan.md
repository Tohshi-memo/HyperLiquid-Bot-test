# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T04:52:39.627330+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8820`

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

- `market_context_high->unknown_24h` score `800.5924` n `48` status `ready` deltaP `4.3403` edge `66.6871` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.6817` n `39` status `ready` deltaP `2.6736` edge `62.5462` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.1481` n `48` status `ready` deltaP `10.3659` edge `32.1099` maxDD `0.0`
- `market_context_high->unknown_1h` score `163.5493` n `48` status `ready` deltaP `2.9192` edge `13.6167` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `42.1122` n `39` status `ready` deltaP `-3.352` edge `3.5414` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.9821` n `48` status `ready` deltaP `38.5417` edge `1.3909` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7219` n `48` status `ready` deltaP `34.2014` edge `1.3606` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.753` n `48` status `ready` deltaP `24.6527` edge `1.0361` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.7371` n `39` status `ready` deltaP `42.5481` edge `0.3499` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6842` n `48` status `ready` deltaP `36.8056` edge `0.1233` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.6357` n `48` status `ready` deltaP `11.3821` edge `0.2302` maxDD `-3.5821`
- `market_context_high->fx_4h` score `2.6253` n `48` status `ready` deltaP `31.9613` edge `0.027` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.5009` n `48` status `ready` deltaP `23.6111` edge `0.2175` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.3384` n `48` status `ready` deltaP `20.8841` edge `0.0779` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0108` n `48` status `ready` deltaP `24.6528` edge `0.0404` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.9798` n `39` status `ready` deltaP `23.929` edge `0.0396` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.7973` n `48` status `ready` deltaP `16.1053` edge `0.085` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `1.0954` n `48` status `ready` deltaP `2.9472` edge `0.3863` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0817` n `39` status `ready` deltaP `17.8588` edge `0.0057` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.0041` n `39` status `ready` deltaP `17.9957` edge `0.0419` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
