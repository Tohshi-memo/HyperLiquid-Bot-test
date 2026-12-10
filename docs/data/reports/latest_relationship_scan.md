# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T02:52:26.285261+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9295`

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

- `news_risk_high->crypto_major_24h` score `83.7831` n `49` status `ready` deltaP `48.5651` edge `6.7698` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `71.8013` n `49` status `ready` deltaP `44.2708` edge `5.6883` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.5413` n `31` status `ready` deltaP `51.9817` edge `1.5319` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.7671` n `49` status `ready` deltaP `46.1345` edge `1.3569` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.376` n `49` status `ready` deltaP `31.5735` edge `1.041` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `11.0399` n `49` status `ready` deltaP `29.8967` edge `0.8003` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.4726` n `31` status `ready` deltaP `30.9501` edge `0.7171` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3182` n `49` status `ready` deltaP `41.3513` edge `0.3831` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1884` n `49` status `ready` deltaP `52.427` edge `0.1804` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9941` n `49` status `ready` deltaP `51.9523` edge `0.1574` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2531` n `31` status `ready` deltaP `18.1089` edge `0.3457` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3372` n `49` status `ready` deltaP `45.9277` edge `0.0742` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.702` n `49` status `ready` deltaP `10.7357` edge `0.282` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3457` n `49` status `ready` deltaP `29.9216` edge `0.0141` maxDD `-0.1146`
- `market_context_high->index_4h` score `1.6851` n `31` status `ready` deltaP `20.4858` edge `0.0221` maxDD `-0.1266`
- `market_context_high->fx_4h` score `1.6646` n `31` status `ready` deltaP `21.6267` edge `0.0257` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.648` n `49` status `ready` deltaP `6.9534` edge `0.1873` maxDD `-6.039`
- `market_context_high->equity_4h` score `1.5907` n `31` status `ready` deltaP `16.0405` edge `0.078` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.4789` n `49` status `ready` deltaP `22.1565` edge `0.0105` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.356` n `49` status `ready` deltaP `18.1657` edge `0.0187` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
