# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T15:22:26.097056+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9330`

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

- `news_risk_high->crypto_major_24h` score `89.4345` n `50` status `ready` deltaP `54.6736` edge `7.247` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.1383` n `50` status `ready` deltaP `47.4792` edge `5.8073` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.2245` n `31` status `ready` deltaP `53.2012` edge `1.5807` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9065` n `50` status `ready` deltaP `46.2569` edge `1.3677` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6459` n `50` status `ready` deltaP `31.2012` edge `1.0715` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.5035` n `50` status `ready` deltaP `31.372` edge `0.8291` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.9263` n `31` status `ready` deltaP `32.0172` edge `0.7478` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2199` n `50` status `ready` deltaP `39.8819` edge `0.3847` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0864` n `50` status `ready` deltaP `51.7222` edge `0.1766` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8931` n `50` status `ready` deltaP `51.125` edge `0.1545` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0888` n `31` status `ready` deltaP `17.3604` edge `0.337` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1394` n `50` status `ready` deltaP `44.6707` edge `0.0714` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6315` n `50` status `ready` deltaP `10.8443` edge `0.2754` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3476` n `50` status `ready` deltaP `29.8841` edge `0.0147` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8407` n `31` status `ready` deltaP `23.3035` edge `0.0292` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.8345` n `31` status `ready` deltaP `16.1929` edge `0.0973` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.6635` n `31` status `ready` deltaP `20.4858` edge `0.0203` maxDD `-0.1266`
- `news_risk_high->equity_4h` score `1.6493` n `50` status `ready` deltaP `7.6768` edge `0.145` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.6296` n `50` status `ready` deltaP `7.1437` edge `0.1845` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.487` n `50` status `ready` deltaP `21.7317` edge `0.014` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
