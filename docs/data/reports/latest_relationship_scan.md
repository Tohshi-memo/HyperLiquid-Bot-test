# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T15:22:31.013313+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12460`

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

- `news_risk_high->unknown_24h` score `921.8866` n `74` status `ready` deltaP `6.5972` edge `76.7799` maxDD `0.0`
- `market_context_high->unknown_4h` score `37.202` n `130` status `ready` deltaP `4.8147` edge `3.077` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `9.3185` n `57` status `ready` deltaP `23.9127` edge `0.8552` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `7.5675` n `57` status `ready` deltaP `15.6981` edge `0.6855` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2688` n `57` status `ready` deltaP `33.0318` edge `0.6273` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.1774` n `74` status `ready` deltaP `-3.8072` edge `0.4011` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.9552` n `57` status `ready` deltaP `35.8918` edge `0.0475` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8237` n `57` status `ready` deltaP `16.9499` edge `0.133` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7311` n `130` status `ready` deltaP `18.2341` edge `0.131` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.5044` n `74` status `ready` deltaP `27.5947` edge `-0.0175` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9646` n `74` status `ready` deltaP `18.7953` edge `-0.0017` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8414` n `74` status `ready` deltaP `18.5028` edge `0.0047` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.724` n `74` status `ready` deltaP `12.6072` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6392` n `130` status `ready` deltaP `14.8452` edge `0.0168` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5149` n `130` status `ready` deltaP `11.2617` edge `0.0145` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5148` n `142` status `ready` deltaP `14.5842` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.1647` n `142` status `ready` deltaP `12.4821` edge `0.0021` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0542` n `74` status `ready` deltaP `4.9725` edge `-0.0026` maxDD `-0.221`
- `market_context_high->fx_24h` score `0.0318` n `57` status `ready` deltaP `9.841` edge `0.0099` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `-0.0804` n `130` status `ready` deltaP `6.2992` edge `0.0793` maxDD `-6.2396`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
