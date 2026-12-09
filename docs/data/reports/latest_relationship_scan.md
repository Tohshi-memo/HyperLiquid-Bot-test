# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T22:37:31.378727+00:00`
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

- `news_risk_high->crypto_major_24h` score `83.549` n `50` status `ready` deltaP `49.6389` edge `6.7901` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `70.968` n `50` status `ready` deltaP `44.875` edge `5.6438` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.8911` n `31` status `ready` deltaP `52.439` edge `1.558` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.2185` n `50` status `ready` deltaP `46.2569` edge `1.3937` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3125` n `50` status `ready` deltaP `30.439` edge `1.0488` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.3175` n `50` status `ready` deltaP `30.4573` edge `0.8197` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7403` n `31` status `ready` deltaP `31.1025` edge `0.7384` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1299` n `50` status `ready` deltaP `39.8819` edge `0.3772` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2007` n `50` status `ready` deltaP `52.4167` edge `0.1815` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0771` n `50` status `ready` deltaP `51.8194` edge `0.1652` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1104` n `31` status `ready` deltaP `17.3604` edge `0.3388` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1854` n `50` status `ready` deltaP `44.9756` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6531` n `50` status `ready` deltaP `10.8443` edge `0.2772` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.277` n `50` status `ready` deltaP `29.122` edge `0.0139` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.7701` n `31` status `ready` deltaP `22.5414` edge `0.0284` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.6716` n `50` status `ready` deltaP `7.4431` edge `0.186` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5517` n `31` status `ready` deltaP `19.4187` edge `0.0181` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.4194` n `50` status `ready` deltaP `21.4268` edge `0.0104` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3151` n `50` status `ready` deltaP `17.7305` edge `0.0183` maxDD `-0.1532`
- `market_context_high->crypto_alt_1h` score `1.2516` n `31` status `ready` deltaP `-1.3956` edge `0.1507` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
