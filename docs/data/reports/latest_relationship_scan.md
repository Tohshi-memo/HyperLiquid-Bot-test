# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T16:37:43.574974+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12738`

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

- `news_risk_high->unknown_24h` score `1066.4279` n `32` status `ready` deltaP `9.3588` edge `88.8066` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8153` n `74` status `ready` deltaP `-3.3581` edge `1.7846` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5942` n `32` status `ready` deltaP `42.7968` edge `0.1098` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2578` n `32` status `ready` deltaP `42.8076` edge `-0.0139` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6015` n `32` status `ready` deltaP `32.8964` edge `0.0228` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.2033` n `74` status `ready` deltaP `21.5392` edge `-0.0001` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6879` n `74` status `ready` deltaP `16.6735` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_24h` score `0.4243` n `126` status `ready` deltaP `14.4356` edge `0.0338` maxDD `-1.2412`
- `market_context_high->metal_24h` score `0.2259` n `126` status `ready` deltaP `7.887` edge `0.0657` maxDD `-3.6233`
- `market_context_high->equity_24h` score `0.1917` n `126` status `ready` deltaP `9.1635` edge `0.3636` maxDD `-17.009`
- `news_risk_high->metal_1h` score `0.1905` n `74` status `ready` deltaP `7.5174` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2375` n `74` status `ready` deltaP `5.5511` edge `0.0311` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2547` n `74` status `ready` deltaP `-0.6069` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3829` n `132` status `ready` deltaP `3.5248` edge `0.0061` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4066` n `132` status `ready` deltaP `2.8534` edge `0.0008` maxDD `-0.7561`
- `market_context_high->commodity_4h` score `-0.5841` n `126` status `ready` deltaP `8.81` edge `-0.0027` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6489` n `74` status `ready` deltaP `2.108` edge `-0.0022` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.6735` n `126` status `ready` deltaP `1.2824` edge `0.0108` maxDD `-0.7887`
- `market_context_high->fx_1h` score `-0.7529` n `132` status `ready` deltaP `-1.3655` edge `-0.0025` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
