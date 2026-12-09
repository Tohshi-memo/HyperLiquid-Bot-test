# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T22:22:28.444709+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9064`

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

- `news_risk_high->crypto_major_24h` score `83.7068` n `50` status `ready` deltaP `49.8125` edge `6.8021` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.0347` n `50` status `ready` deltaP `45.0486` edge `5.6482` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9043` n `31` status `ready` deltaP `52.439` edge `1.5591` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.2197` n `50` status `ready` deltaP `46.2569` edge `1.3938` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3258` n `50` status `ready` deltaP `30.439` edge `1.0499` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.3453` n `50` status `ready` deltaP `30.6098` edge `0.821` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7681` n `31` status `ready` deltaP `31.255` edge `0.7397` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1347` n `50` status `ready` deltaP `39.8819` edge `0.3776` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1995` n `50` status `ready` deltaP `52.4167` edge `0.1814` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0819` n `50` status `ready` deltaP `51.8194` edge `0.1656` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1476` n `31` status `ready` deltaP `17.5101` edge `0.3409` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1866` n `50` status `ready` deltaP `44.9756` edge `0.0733` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6903` n `50` status `ready` deltaP `10.994` edge `0.2793` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.2794` n `50` status `ready` deltaP `29.122` edge `0.0141` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.7725` n `31` status `ready` deltaP `22.5414` edge `0.0286` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7124` n `50` status `ready` deltaP `7.5928` edge `0.1884` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5529` n `31` status `ready` deltaP `19.4187` edge `0.0182` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.4254` n `50` status `ready` deltaP `21.4268` edge `0.0109` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3139` n `50` status `ready` deltaP `17.7305` edge `0.0182` maxDD `-0.1532`
- `market_context_high->crypto_alt_1h` score `1.2924` n `31` status `ready` deltaP `-1.2459` edge `0.1531` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
