# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T14:07:33.657055+00:00`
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

- `news_risk_high->unknown_24h` score `926.3597` n `74` status `ready` deltaP `6.7708` edge `77.1515` maxDD `0.0`
- `market_context_high->unknown_4h` score `52.7932` n `125` status `ready` deltaP `4.6902` edge `4.3771` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.1403` n `52` status `ready` deltaP `26.2553` edge `0.9914` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.3073` n `52` status `ready` deltaP `15.7852` edge `0.8299` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2751` n `52` status `ready` deltaP `31.851` edge `0.6357` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.1126` n `74` status `ready` deltaP `-3.8072` edge `0.3957` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.8215` n `52` status `ready` deltaP `34.0412` edge `0.0487` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8905` n `52` status `ready` deltaP `15.625` edge `0.1474` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.8466` n `125` status `ready` deltaP `19.0634` edge `0.1351` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.5955` n `74` status `ready` deltaP `28.4628` edge `-0.0157` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0158` n `74` status `ready` deltaP `19.405` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.7406` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6748` n `74` status `ready` deltaP `12.0084` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6103` n `125` status `ready` deltaP `14.378` edge `0.0175` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5997` n `125` status `ready` deltaP `12.2463` edge `0.015` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.468` n `137` status `ready` deltaP `13.9539` edge `0.008` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.3778` n `52` status `ready` deltaP `15.7452` edge `0.0149` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `0.2696` n `125` status `ready` deltaP `8.5146` edge `0.0937` maxDD `-6.2396`
- `market_context_high->index_1h` score `0.1497` n `137` status `ready` deltaP `12.3246` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0792` n `74` status `ready` deltaP `5.4216` edge `-0.0024` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
