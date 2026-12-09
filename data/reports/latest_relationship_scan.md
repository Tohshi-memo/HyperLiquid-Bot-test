# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T21:52:28.530776+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9100`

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

- `news_risk_high->crypto_major_24h` score `84.0346` n `50` status `ready` deltaP `50.1597` edge `6.8271` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.1728` n `50` status `ready` deltaP `45.3958` edge `5.6574` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.8983` n `31` status `ready` deltaP `52.439` edge `1.5586` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.2149` n `50` status `ready` deltaP `46.2569` edge `1.3934` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3198` n `50` status `ready` deltaP `30.439` edge `1.0494` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.3599` n `50` status `ready` deltaP `30.7622` edge `0.8212` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7827` n `31` status `ready` deltaP `31.4074` edge `0.7399` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1419` n `50` status `ready` deltaP `39.8819` edge `0.3782` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1959` n `50` status `ready` deltaP `52.4167` edge `0.1811` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0939` n `50` status `ready` deltaP `51.8194` edge `0.1666` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1524` n `31` status `ready` deltaP `17.5101` edge `0.3413` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1866` n `50` status `ready` deltaP `44.9756` edge `0.0733` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6951` n `50` status `ready` deltaP `10.994` edge `0.2797` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.2818` n `50` status `ready` deltaP `29.122` edge `0.0143` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.7749` n `31` status `ready` deltaP `22.5414` edge `0.0288` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7327` n `50` status `ready` deltaP `7.7425` edge `0.1891` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5529` n `31` status `ready` deltaP `19.4187` edge `0.0182` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.4374` n `50` status `ready` deltaP `21.4268` edge `0.0119` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.3128` n `31` status `ready` deltaP `-1.0962` edge `0.1538` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3115` n `50` status `ready` deltaP `17.7305` edge `0.018` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
