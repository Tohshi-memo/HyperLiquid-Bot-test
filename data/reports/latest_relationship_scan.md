# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T21:22:27.049321+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8312`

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

- `market_context_high->unknown_4h` score `17.488` n `92` status `ready` deltaP `1.4846` edge `1.4541` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.8499` n `80` status `ready` deltaP `30.2083` edge `0.0361` maxDD `0.0`
- `market_context_high->equity_24h` score `2.6821` n `80` status `ready` deltaP `13.6458` edge `0.1522` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6866` n `80` status `ready` deltaP `11.0417` edge `0.0363` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2472` n `104` status `ready` deltaP `7.4159` edge `-0.0005` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1059` n `80` status `ready` deltaP `9.6181` edge `0.0109` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.6071` n `104` status `ready` deltaP `-2.7579` edge `-0.0033` maxDD `-1.1581`
- `market_context_high->metal_4h` score `-0.6606` n `92` status `ready` deltaP `-2.3661` edge `0.0047` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6864` n `104` status `ready` deltaP `-4.9804` edge `-0.0036` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.796` n `104` status `ready` deltaP `-5.3201` edge `-0.0059` maxDD `-0.8547`
- `market_context_high->fx_4h` score `-0.9489` n `92` status `ready` deltaP `-0.5368` edge `-0.0087` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.37` n `92` status `ready` deltaP `-4.4804` edge `0.0579` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4198` n `80` status `ready` deltaP `1.6667` edge `-0.0884` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.495` n `92` status `ready` deltaP `-14.3028` edge `0.0382` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8398` n `92` status `ready` deltaP `-10.1802` edge `0.0068` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.8912` n `104` status `ready` deltaP `-4.7904` edge `-0.0326` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3339` n `104` status `ready` deltaP `-10.3639` edge `-0.0313` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.6198` n `92` status `ready` deltaP `3.7115` edge `0.1165` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3612` n `104` status `ready` deltaP `-13.8013` edge `-0.0984` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1332` n `92` status `ready` deltaP `-13.9051` edge `-0.2789` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
