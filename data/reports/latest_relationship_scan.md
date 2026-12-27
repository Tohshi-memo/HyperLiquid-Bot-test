# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T19:37:34.573243+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12993`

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

- `news_risk_high->unknown_24h` score `873.8409` n `74` status `ready` deltaP `4.1667` edge `72.7923` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.5209` n `147` status `ready` deltaP `5.3105` edge `8.4336` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.9155` n `67` status `ready` deltaP `33.4758` edge `0.5949` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `6.6458` n `67` status `ready` deltaP `24.1035` edge `0.6312` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `5.224` n `67` status `ready` deltaP `16.6744` edge `0.4837` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0226` n `67` status `ready` deltaP `37.1243` edge `0.0449` maxDD `-1.2412`
- `risk_on_high->unknown_1h` score `2.2007` n `30` status `ready` deltaP `-2.1856` edge `0.2208` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `2.2007` n `30` status `ready` deltaP `-2.1856` edge `0.2208` maxDD `-1.1601`
- `market_context_high->metal_24h` score `1.6235` n `67` status `ready` deltaP `17.4026` edge `0.1133` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.503` n `147` status `ready` deltaP `16.9736` edge `0.1204` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.1579` n `74` status `ready` deltaP `24.6434` edge `-0.0267` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9024` n `74` status `ready` deltaP `19.265` edge `0.0047` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8794` n `74` status `ready` deltaP `17.8807` edge `-0.0027` maxDD `-0.4576`
- `risk_on_high->metal_1h` score `0.8388` n `30` status `ready` deltaP `17.1956` edge `0.0071` maxDD `-0.1355`
- `risk_on_and_context->metal_1h` score `0.8388` n `30` status `ready` deltaP `17.1956` edge `0.0071` maxDD `-0.1355`
- `market_context_high->metal_4h` score `0.838` n `147` status `ready` deltaP `17.0442` edge `0.0187` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.6013` n `159` status `ready` deltaP `15.5604` edge `0.0084` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.527` n `147` status `ready` deltaP `11.5771` edge `0.0134` maxDD `-0.7333`
- `risk_on_high->commodity_1h` score `0.4031` n `30` status `ready` deltaP `11.1577` edge `-0.0026` maxDD `-0.275`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
