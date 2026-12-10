# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T07:22:29.433325+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10149`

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

- `news_risk_high->crypto_major_24h` score `80.8775` n `49` status `ready` deltaP `45.4401` edge `6.5485` maxDD `-7.9314`
- `news_risk_high->unknown_24h` score `71.2463` n `49` status `ready` deltaP `3.2986` edge `5.9152` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `69.7357` n `49` status `ready` deltaP `41.1458` edge `5.537` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.446` n `31` status `ready` deltaP `51.2195` edge `1.4457` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.0226` n `49` status `ready` deltaP `43.1832` edge `1.2312` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.2806` n `49` status `ready` deltaP `30.8113` edge `0.9548` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.7675` n `49` status `ready` deltaP `27.7625` edge `0.7085` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.2002` n `31` status `ready` deltaP `28.8159` edge `0.6253` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2654` n `49` status `ready` deltaP `41.3513` edge `0.3787` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7764` n `49` status `ready` deltaP `49.302` edge `0.1669` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4933` n `49` status `ready` deltaP `48.8273` edge `0.1365` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8165` n `31` status `ready` deltaP `16.6119` edge `0.3193` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2946` n `49` status `ready` deltaP `45.4704` edge `0.0737` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3737` n `49` status `ready` deltaP `30.2265` edge `0.0144` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2655` n `49` status `ready` deltaP `9.2387` edge `0.2556` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6926` n `31` status `ready` deltaP `21.9316` edge `0.026` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.6393` n `31` status `ready` deltaP `15.5832` edge `0.0851` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.5951` n `31` status `ready` deltaP `19.5712` edge `0.0207` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5575` n `49` status `ready` deltaP `22.6139` edge `0.014` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3453` n `49` status `ready` deltaP `18.016` edge `0.0188` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
