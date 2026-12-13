# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T23:22:36.243737+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10745`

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

- `news_risk_high->unknown_4h` score `713.5648` n `39` status `ready` deltaP `-0.8325` edge `59.4765` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `529.9704` n `52` status `ready` deltaP `2.4306` edge `44.148` maxDD `0.0`
- `market_context_high->unknown_4h` score `210.9243` n `57` status `ready` deltaP `5.1054` edge `17.5535` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `61.8213` n `57` status `ready` deltaP `3.9947` edge `5.1322` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6729` n `52` status `ready` deltaP `29.8611` edge `1.107` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.1978` n `52` status `ready` deltaP `31.5304` edge `0.999` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.9661` n `52` status `ready` deltaP `15.0774` edge `0.6433` maxDD `-16.7312`
- `market_context_high->metal_24h` score `2.9875` n `52` status `ready` deltaP `20.6063` edge `0.1586` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8629` n `57` status `ready` deltaP `12.393` edge `0.2424` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.3796` n `52` status `ready` deltaP `21.7548` edge `0.092` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.9295` n `57` status `ready` deltaP `6.5977` edge `0.4689` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.773` n `57` status `ready` deltaP `16.8191` edge `0.0604` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6832` n `39` status `ready` deltaP `21.9473` edge `0.0281` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5023` n `57` status `ready` deltaP `12.7928` edge `0.0825` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4381` n `57` status `ready` deltaP `20.0257` edge `0.0175` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1554` n `39` status `ready` deltaP `18.9103` edge `0.0552` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0903` n `52` status `ready` deltaP `23.2906` edge `0.0217` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8651` n `39` status `ready` deltaP `15.5723` edge `0.0029` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6224` n `57` status `ready` deltaP `3.5955` edge `0.1237` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4273` n `57` status `ready` deltaP `14.0745` edge `0.0015` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
