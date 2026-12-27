# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T17:37:46.641192+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13074`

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

- `news_risk_high->unknown_24h` score `901.6` n `74` status `ready` deltaP `5.5556` edge `75.0963` maxDD `0.0`
- `market_context_high->unknown_4h` score `30.9195` n `139` status `ready` deltaP `4.9581` edge `2.5525` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.0067` n `61` status `ready` deltaP `23.7307` edge `0.7471` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.0809` n `61` status `ready` deltaP `33.1427` edge `0.6109` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.3361` n `61` status `ready` deltaP `15.8612` edge `0.5818` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0143` n `61` status `ready` deltaP `36.7515` edge `0.0467` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.6961` n `139` status `ready` deltaP `18.4418` edge `0.1267` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.6851` n `61` status `ready` deltaP `16.8829` edge `0.1219` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.3254` n `74` status `ready` deltaP `26.0322` edge `-0.022` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9548` n `74` status `ready` deltaP `19.8747` edge `0.005` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9488` n `74` status `ready` deltaP `18.6429` edge `-0.002` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.7725` n `139` status `ready` deltaP `16.436` edge `0.0173` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.724` n `74` status `ready` deltaP `12.6072` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6015` n `139` status `ready` deltaP `12.4188` edge `0.014` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.4969` n `151` status `ready` deltaP `14.3604` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0669` n `151` status `ready` deltaP `11.29` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0535` n `74` status `ready` deltaP `4.9725` edge `-0.0027` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.1413` n `139` status `ready` deltaP `6.0483` edge `0.0759` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.2103` n `61` status `ready` deltaP `5.8145` edge `0.0057` maxDD `-1.0474`
- `news_risk_high->crypto_alt_1h` score `-0.3801` n `74` status `ready` deltaP `4.2038` edge `0.0218` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
