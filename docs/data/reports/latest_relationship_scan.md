# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T13:52:33.266129+00:00`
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

- `news_risk_high->unknown_24h` score `929.5385` n `74` status `ready` deltaP `6.7708` edge `77.4164` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.2266` n `124` status `ready` deltaP `4.6321` edge `4.6636` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.1991` n `52` status `ready` deltaP `26.2553` edge `0.9963` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.3613` n `52` status `ready` deltaP `15.7852` edge `0.8344` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2703` n `52` status `ready` deltaP `31.851` edge `0.6353` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.115` n `74` status `ready` deltaP `-3.8072` edge `0.3959` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.8191` n `52` status `ready` deltaP `34.0412` edge `0.0485` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.9068` n `52` status `ready` deltaP `15.7986` edge `0.1476` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.9025` n `124` status `ready` deltaP `19.5368` edge `0.1366` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.6118` n `74` status `ready` deltaP `28.6364` edge `-0.0155` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0146` n `74` status `ready` deltaP `19.405` edge `-0.0016` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6617` n `74` status `ready` deltaP `11.8587` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6444` n `124` status `ready` deltaP `12.7753` edge `0.0152` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.5922` n `124` status `ready` deltaP `14.1522` edge `0.0175` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.4487` n `136` status `ready` deltaP `13.7284` edge `0.0079` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.3786` n `52` status `ready` deltaP `15.7452` edge `0.015` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `0.3452` n `124` status `ready` deltaP `8.9791` edge `0.0969` maxDD `-6.2396`
- `market_context_high->index_1h` score `0.1759` n `136` status `ready` deltaP `12.6365` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0784` n `74` status `ready` deltaP `5.4216` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
