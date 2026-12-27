# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T09:22:27.165372+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11534`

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

- `news_risk_high->unknown_24h` score `980.7905` n `63` status `ready` deltaP `6.7708` edge `81.6874` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.3517` n `113` status `ready` deltaP `3.9256` edge `4.5954` maxDD `-0.3812`
- `market_context_high->equity_24h` score `7.8637` n `59` status `ready` deltaP `33.4481` edge `0.6741` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.343` n `74` status `ready` deltaP `-4.1066` edge `0.4169` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.0675` n `59` status `ready` deltaP `36.6054` edge `0.0521` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.1251` n `113` status `ready` deltaP `20.8343` edge `0.1465` maxDD `-5.9976`
- `market_context_high->crypto_alt_24h` score `1.8552` n `59` status `ready` deltaP `19.4503` edge `0.62` maxDD `-35.6121`
- `news_risk_high->metal_24h` score `1.6684` n `63` status `ready` deltaP `29.4643` edge `-0.0163` maxDD `-0.2877`
- `market_context_high->crypto_major_24h` score `1.5285` n `59` status `ready` deltaP `9.8929` edge `0.5024` maxDD `-24.4577`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.7728` n `59` status `ready` deltaP `11.5466` edge `0.1209` maxDD `-3.5707`
- `news_risk_high->fx_4h` score `0.7513` n `74` status `ready` deltaP `17.4357` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4586` n `113` status `ready` deltaP `12.1667` edge `0.0196` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.2402` n `113` status `ready` deltaP `7.7676` edge `0.0149` maxDD `-0.7333`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0493` n `125` status `ready` deltaP `11.0994` edge `0.0017` maxDD `-0.7271`
- `market_context_high->crypto_alt_4h` score `-0.044` n `113` status `ready` deltaP `6.6966` edge `0.0854` maxDD `-6.6969`
- `market_context_high->fx_24h` score `-0.1899` n `59` status `ready` deltaP `8.6276` edge `-0.0002` maxDD `-1.8661`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
