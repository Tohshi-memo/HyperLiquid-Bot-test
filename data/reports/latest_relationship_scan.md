# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T20:13:42.422019+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12903`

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

- `news_risk_high->unknown_24h` score `866.8628` n `74` status `ready` deltaP `3.8194` edge `72.2131` maxDD `0.0`
- `market_context_high->unknown_4h` score `122.4386` n `149` status `ready` deltaP `5.3926` edge `10.1762` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.8503` n `69` status `ready` deltaP `33.6051` edge `0.5886` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `6.2167` n `69` status `ready` deltaP `24.2754` edge `0.5943` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `4.8977` n `69` status `ready` deltaP `16.9762` edge `0.4545` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0327` n `69` status `ready` deltaP `37.2962` edge `0.0446` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6251` n `69` status `ready` deltaP `17.6177` edge `0.112` maxDD `-3.1889`
- `risk_on_high->metal_1h` score `1.4623` n `32` status `ready` deltaP `18.8623` edge `0.0103` maxDD `-0.1355`
- `risk_on_and_context->metal_1h` score `1.4623` n `32` status `ready` deltaP `18.8623` edge `0.0103` maxDD `-0.1355`
- `market_context_high->equity_4h` score `1.4042` n `149` status `ready` deltaP `16.1125` edge `0.1179` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.1133` n `74` status `ready` deltaP `24.2961` edge `-0.0281` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.8756` n `74` status `ready` deltaP `18.9601` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.866` n `74` status `ready` deltaP `17.7282` edge `-0.0028` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8585` n `149` status `ready` deltaP `17.2113` edge `0.0193` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.6366` n `161` status `ready` deltaP `15.912` edge `0.009` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.5089` n `149` status `ready` deltaP `11.3807` edge `0.0132` maxDD `-0.7333`
- `risk_on_high->commodity_1h` score `0.3152` n `32` status `ready` deltaP `7.616` edge `-0.0044` maxDD `-0.275`
- `risk_on_and_context->commodity_1h` score `0.3152` n `32` status `ready` deltaP `7.616` edge `-0.0044` maxDD `-0.275`
- `market_context_high->index_1h` score `0.1357` n `161` status `ready` deltaP `12.1341` edge `0.002` maxDD `-0.7271`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
