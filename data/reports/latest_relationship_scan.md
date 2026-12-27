# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T20:37:29.643346+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12831`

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

- `news_risk_high->unknown_24h` score `859.8558` n `74` status `ready` deltaP `3.4722` edge `71.6315` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.0538` n `151` status `ready` deltaP `5.4726` edge `11.8936` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.7061` n `71` status `ready` deltaP `33.5436` edge `0.577` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `5.6481` n `71` status `ready` deltaP `23.1832` edge `0.5542` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `4.5757` n `71` status `ready` deltaP `17.2413` edge `0.4259` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0381` n `71` status `ready` deltaP `37.4389` edge `0.0441` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6194` n `71` status `ready` deltaP `17.8012` edge `0.1103` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.3086` n `151` status `ready` deltaP `15.2782` edge `0.1155` maxDD `-5.9976`
- `risk_on_high->metal_1h` score `1.1021` n `34` status `ready` deltaP `14.7499` edge `0.0077` maxDD `-0.1355`
- `risk_on_and_context->metal_1h` score `1.1021` n `34` status `ready` deltaP `14.7499` edge `0.0077` maxDD `-0.1355`
- `news_risk_high->metal_24h` score `1.07` n `74` status `ready` deltaP `23.9489` edge `-0.0294` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.893` n `151` status `ready` deltaP `17.5224` edge `0.0201` maxDD `-2.3332`
- `news_risk_high->metal_4h` score `0.8696` n `74` status `ready` deltaP `17.7282` edge `-0.0025` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8488` n `74` status `ready` deltaP `18.6552` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7228` n `74` status `ready` deltaP `12.6072` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5839` n `163` status `ready` deltaP `15.3273` edge `0.0085` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.5454` n `151` status `ready` deltaP `11.8519` edge `0.0131` maxDD `-0.7333`
- `market_context_high->index_1h` score `0.1351` n `163` status `ready` deltaP `12.1276` edge `0.002` maxDD `-0.7271`
- `risk_on_high->commodity_1h` score `0.0556` n `34` status `ready` deltaP `4.491` edge `-0.0052` maxDD `-0.275`
- `risk_on_and_context->commodity_1h` score `0.0556` n `34` status `ready` deltaP `4.491` edge `-0.0052` maxDD `-0.275`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
