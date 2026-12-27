# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T05:07:34.277330+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11668`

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

- `news_risk_high->unknown_24h` score `922.4491` n `51` status `ready` deltaP `6.7591` edge `76.8257` maxDD `0.0`
- `news_risk_high->unknown_1h` score `12.7622` n `74` status `ready` deltaP `-3.6575` edge `1.1155` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5737` n `76` status `ready` deltaP `36.0235` edge `0.7161` maxDD `-17.009`
- `market_context_high->index_24h` score `3.481` n `76` status `ready` deltaP `40.7096` edge `0.0592` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3077` n `51` status `ready` deltaP `26.2004` edge `-0.0246` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0937` n `74` status `ready` deltaP `20.3197` edge `-0.0011` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.9596` n `76` status `ready` deltaP `17.5317` edge `0.1056` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8941` n `51` status `ready` deltaP `16.0601` edge `0.0154` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7659` n `74` status `ready` deltaP `17.5882` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.4013` n `125` status `ready` deltaP `13.0599` edge `0.0084` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.3748` n `113` status `ready` deltaP `11.4343` edge `0.0175` maxDD `-2.3332`
- `news_risk_high->commodity_24h` score `0.277` n `51` status `ready` deltaP `13.2429` edge `0.0613` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1017` n `74` status `ready` deltaP `5.8707` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0666` n `125` status `ready` deltaP `11.7497` edge `0.0018` maxDD `-0.7271`
- `market_context_high->equity_4h` score `0.0381` n `113` status `ready` deltaP `9.8465` edge `0.1176` maxDD `-8.0722`
- `news_risk_high->crypto_alt_1h` score `-0.236` n `74` status `ready` deltaP `6.0002` edge `0.0283` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.3172` n `113` status `ready` deltaP `4.1051` edge `0.0137` maxDD `-0.7333`
- `news_risk_high->index_1h` score `-0.3566` n `74` status `ready` deltaP `-2.553` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.6414` n `113` status `ready` deltaP `5.2059` edge `0.0714` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
