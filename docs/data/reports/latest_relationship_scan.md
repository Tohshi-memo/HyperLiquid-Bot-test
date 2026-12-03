# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T08:37:25.040188+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8762`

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

- `market_context_high->unknown_4h` score `293.302` n `116` status `ready` deltaP `1.0198` edge `24.4417` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.2728` n `116` status `ready` deltaP `34.9677` edge `0.2153` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.6236` n `116` status `ready` deltaP `13.4041` edge `0.4677` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.434` n `116` status `ready` deltaP `12.1774` edge `0.0028` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.2642` n `116` status `ready` deltaP `8.2316` edge `-0.0132` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.1` n `116` status `ready` deltaP `22.1744` edge `0.0447` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0938` n `116` status `ready` deltaP `11.7325` edge `0.0048` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.2371` n `116` status `ready` deltaP `3.8913` edge `0.007` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5602` n `116` status `ready` deltaP `-1.6467` edge `-0.0047` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6851` n `116` status `ready` deltaP `-4.7904` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9795` n `116` status `ready` deltaP `-6.9688` edge `-0.0164` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.1078` n `116` status `ready` deltaP `-2.2507` edge `0.0718` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3238` n `116` status `ready` deltaP `-4.0729` edge `-0.0495` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.3392` n `116` status `ready` deltaP `-8.8678` edge `0.022` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.141` n `116` status `ready` deltaP `-14.324` edge `-0.0042` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3512` n `116` status `ready` deltaP `-5.0935` edge `-0.0638` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.4525` n `116` status `ready` deltaP `-8.2852` edge `-0.0037` maxDD `-16.7721`
- `market_context_high->crypto_major_24h` score `-2.796` n `116` status `ready` deltaP `7.615` edge `0.6081` maxDD `-63.3858`
- `market_context_high->metal_4h` score `-2.9664` n `116` status `ready` deltaP `-15.4805` edge `-0.0508` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-5.0531` n `116` status `ready` deltaP `-1.4667` edge `-0.2281` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
