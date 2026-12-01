# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T15:52:33.152190+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8072`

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

- `market_context_high->unknown_4h` score `78.7724` n `116` status `ready` deltaP `0.41` edge `6.5683` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.6891` n `92` status `ready` deltaP `27.0607` edge `0.0527` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4355` n `116` status `ready` deltaP `12.3271` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1086` n `116` status `ready` deltaP `8.5313` edge `0.0002` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.6397` n `116` status `ready` deltaP `-2.5449` edge `-0.0089` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6447` n `116` status `ready` deltaP `-4.0419` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9071` n `116` status `ready` deltaP `-6.0706` edge `-0.0131` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.9081` n `92` status `ready` deltaP `8.8466` edge `0.0043` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.9767` n `92` status `ready` deltaP `0.1509` edge `-0.0297` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.0306` n `116` status `ready` deltaP `8.9834` edge `0.2851` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2739` n `116` status `ready` deltaP `-3.1747` edge `-0.0491` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4831` n `116` status `ready` deltaP `-11.1544` edge `0.0188` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6855` n `116` status `ready` deltaP `-5.5441` edge `0.0197` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8388` n `116` status `ready` deltaP `-9.1411` edge `0.0` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0214` n `116` status `ready` deltaP `-2.5021` edge `-0.0388` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5002` n `116` status `ready` deltaP `-11.2122` edge `-0.0404` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8627` n `116` status `ready` deltaP `-9.1834` edge `-0.0503` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.1424` n `92` status `ready` deltaP `-10.9677` edge `-0.2765` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.8765` n `116` status `ready` deltaP `-4.1579` edge `-0.0573` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.0319` n `92` status `ready` deltaP `2.7551` edge `-0.5847` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
