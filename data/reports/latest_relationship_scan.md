# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T00:22:30.188000+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11950`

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

- `news_risk_high->unknown_24h` score `981.3133` n `42` status `ready` deltaP `6.5858` edge `81.7322` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6609` n `74` status `ready` deltaP `-3.2084` edge `1.6874` maxDD `-1.2083`
- `market_context_high->equity_24h` score `5.5695` n `95` status `ready` deltaP `25.555` edge `0.5647` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.3875` n `42` status `ready` deltaP `30.3458` edge `0.022` maxDD `-0.0279`
- `market_context_high->index_24h` score `2.305` n `95` status `ready` deltaP `30.8893` edge `0.0475` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.9153` n `95` status `ready` deltaP `22.7949` edge `0.1071` maxDD `-3.6233`
- `news_risk_high->commodity_24h` score `1.3597` n `42` status `ready` deltaP `24.2882` edge `0.0787` maxDD `-1.304`
- `news_risk_high->metal_4h` score `1.2765` n `74` status `ready` deltaP `22.4538` edge `-0.0001` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.9608` n `42` status `ready` deltaP `22.4189` edge `-0.0283` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6269` n `74` status `ready` deltaP `11.4096` edge `0.002` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2294` n `74` status `ready` deltaP `8.2659` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2086` n `125` status `ready` deltaP `6.5473` edge `0.0012` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2181` n `74` status `ready` deltaP `5.8505` edge `0.0316` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.2528` n `113` status `ready` deltaP `3.3725` edge `0.0126` maxDD `-0.7333`
- `news_risk_high->index_1h` score `-0.2936` n `74` status `ready` deltaP `-1.3554` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.4235` n `125` status `ready` deltaP `2.6551` edge `0.0067` maxDD `-0.9622`
- `market_context_high->metal_4h` score `-0.5538` n `113` status `ready` deltaP `1.179` edge `0.0128` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.606` n `74` status `ready` deltaP `2.8565` edge `-0.0017` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.736` n `113` status `ready` deltaP `4.0039` edge `-0.0068` maxDD `-2.8067`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
