# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T15:45:08.174477+00:00`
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

- `news_risk_high->unknown_24h` score `917.45` n `74` status `ready` deltaP `6.25` edge `76.4125` maxDD `0.0`
- `market_context_high->unknown_4h` score `31.348` n `132` status `ready` deltaP `4.6147` edge `2.5905` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.8258` n `59` status `ready` deltaP `24.2791` edge `0.8117` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.2601` n `59` status `ready` deltaP `33.4481` edge `0.6238` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `7.0831` n `59` status `ready` deltaP `16.243` edge `0.6415` maxDD `-9.7624`
- `news_risk_high->unknown_1h` score `4.1966` n `74` status `ready` deltaP `-3.6575` edge `0.4017` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.0111` n `59` status `ready` deltaP `36.6054` edge `0.0474` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8013` n `59` status `ready` deltaP `17.3758` edge `0.1283` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7397` n `132` status `ready` deltaP `18.4312` edge `0.1304` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.4646` n `74` status `ready` deltaP `27.2475` edge `-0.0185` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9512` n `74` status `ready` deltaP `18.6429` edge `-0.0018` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8658` n `74` status `ready` deltaP `18.8077` edge `0.0047` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7479` n `74` status `ready` deltaP `12.9066` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6597` n `132` status `ready` deltaP `15.1007` edge `0.0168` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5566` n `132` status `ready` deltaP `11.7978` edge `0.0144` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5249` n `144` status `ready` deltaP `14.6956` edge `0.0078` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.1814` n `144` status `ready` deltaP `12.6913` edge `0.0021` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0379` n `74` status `ready` deltaP `4.6731` edge `-0.0027` maxDD `-0.221`
- `market_context_high->fx_24h` score `-0.0912` n `59` status `ready` deltaP `7.7595` edge `0.008` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `-0.1483` n `132` status `ready` deltaP `6.0652` edge `0.0752` maxDD `-6.2396`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
