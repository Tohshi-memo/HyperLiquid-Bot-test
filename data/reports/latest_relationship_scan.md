# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T13:22:33.827928+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12225`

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

- `news_risk_high->unknown_24h` score `935.8673` n `74` status `ready` deltaP `6.7708` edge `77.9438` maxDD `0.0`
- `market_context_high->unknown_4h` score `59.0047` n `122` status `ready` deltaP `4.5132` edge `4.8959` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.2939` n `52` status `ready` deltaP `26.2553` edge `1.0042` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.4489` n `52` status `ready` deltaP `15.7852` edge `0.8417` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2595` n `52` status `ready` deltaP `31.851` edge `0.6344` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2722` n `74` status `ready` deltaP `-3.8072` edge `0.409` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.8016` n `52` status `ready` deltaP `33.8675` edge `0.0482` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.0361` n `122` status `ready` deltaP `20.6667` edge `0.1402` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.9393` n `52` status `ready` deltaP `16.1458` edge `0.148` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.6443` n `74` status `ready` deltaP `28.9836` edge `-0.0151` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0146` n `74` status `ready` deltaP `19.405` edge `-0.0016` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7403` n `74` status `ready` deltaP `17.2833` edge `0.0044` maxDD `-0.3012`
- `market_context_high->index_4h` score `0.6546` n `122` status `ready` deltaP `12.8873` edge `0.0153` maxDD `-0.7333`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.56` n `122` status `ready` deltaP `13.6895` edge `0.0179` maxDD `-2.3332`
- `market_context_high->crypto_alt_4h` score `0.5387` n `122` status `ready` deltaP `9.7786` edge `0.1077` maxDD `-6.2396`
- `market_context_high->metal_1h` score `0.5097` n `134` status `ready` deltaP `14.4607` edge `0.0081` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.3802` n `52` status `ready` deltaP `15.7452` edge `0.0152` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.2286` n `134` status `ready` deltaP `13.2809` edge `0.0021` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.062` n `74` status `ready` deltaP `5.1222` edge `-0.0026` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
