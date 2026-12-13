# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T23:52:31.280969+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `715.9336` n `39` status `ready` deltaP `-0.8325` edge `59.6739` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `537.1584` n `52` status `ready` deltaP `2.4306` edge `44.747` maxDD `0.0`
- `market_context_high->unknown_4h` score `213.2931` n `57` status `ready` deltaP `5.1054` edge `17.7509` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `64.6197` n `57` status `ready` deltaP `4.1444` edge `5.3644` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6295` n `52` status `ready` deltaP `29.5139` edge `1.1057` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.2266` n `52` status `ready` deltaP `31.5304` edge `1.0014` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.9042` n `52` status `ready` deltaP `14.9038` edge `0.6393` maxDD `-16.7312`
- `market_context_high->metal_24h` score `2.9453` n `52` status `ready` deltaP `20.2591` edge `0.1574` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.9389` n `57` status `ready` deltaP `12.6979` edge `0.2467` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.3386` n `52` status `ready` deltaP `21.4076` edge `0.0909` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.9773` n `57` status `ready` deltaP `6.9026` edge `0.473` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7584` n `57` status `ready` deltaP `16.6667` edge `0.0602` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6687` n `39` status `ready` deltaP `21.7949` edge `0.0279` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5251` n `57` status `ready` deltaP `12.9425` edge `0.0834` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4259` n `57` status `ready` deltaP `19.8732` edge `0.0175` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1703` n `39` status `ready` deltaP `19.0627` edge `0.0561` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0707` n `52` status `ready` deltaP `22.9434` edge `0.0215` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8529` n `39` status `ready` deltaP `15.4198` edge `0.0029` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6513` n `57` status `ready` deltaP `3.8949` edge `0.1254` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4261` n `57` status `ready` deltaP `14.0745` edge `0.0014` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
