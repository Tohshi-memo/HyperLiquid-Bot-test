# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T11:22:31.391165+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11542`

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

- `news_risk_high->unknown_24h` score `981.6689` n `71` status `ready` deltaP `6.7708` edge `81.7606` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.2849` n `114` status `ready` deltaP `3.9955` edge `4.4227` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.927` n `52` status `ready` deltaP `27.6442` edge `1.0477` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `10.0232` n `52` status `ready` deltaP `17.1741` edge `0.8803` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.1587` n `52` status `ready` deltaP `31.851` edge `0.626` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2626` n `74` status `ready` deltaP `-3.9569` edge `0.4092` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7836` n `52` status `ready` deltaP `33.8675` edge `0.0467` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.2592` n `114` status `ready` deltaP `21.7453` edge `0.1516` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0636` n `52` status `ready` deltaP `17.5347` edge `0.1491` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.7167` n `71` status `ready` deltaP `29.8586` edge `-0.0149` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.6674` n `114` status `ready` deltaP `9.9914` edge `0.117` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6138` n `74` status `ready` deltaP `11.2599` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5597` n `114` status `ready` deltaP `11.5961` edge `0.016` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.4767` n `114` status `ready` deltaP `12.4384` edge `0.0193` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.4647` n `126` status `ready` deltaP `13.8081` edge `0.0087` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.4363` n `52` status `ready` deltaP `16.6133` edge `0.0166` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3785` n `126` status `ready` deltaP `15.1245` edge `0.0023` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
