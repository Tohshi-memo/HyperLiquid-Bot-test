# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T15:37:51.542968+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9343`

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

- `news_risk_high->crypto_major_24h` score `89.1902` n `50` status `ready` deltaP `54.5` edge `7.2278` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.05` n `50` status `ready` deltaP `47.3056` edge `5.8011` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.1669` n `31` status `ready` deltaP `53.2012` edge `1.5759` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.8921` n `50` status `ready` deltaP `46.2569` edge `1.3665` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5883` n `50` status `ready` deltaP `31.2012` edge `1.0667` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.4639` n `50` status `ready` deltaP `31.372` edge `0.8258` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.8867` n `31` status `ready` deltaP `32.0172` edge `0.7445` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2091` n `50` status `ready` deltaP `39.8819` edge `0.3838` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0852` n `50` status `ready` deltaP `51.7222` edge `0.1765` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8991` n `50` status `ready` deltaP `51.125` edge `0.155` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0588` n `31` status `ready` deltaP `17.3604` edge `0.3345` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1212` n `50` status `ready` deltaP `44.5183` edge `0.0709` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6015` n `50` status `ready` deltaP `10.8443` edge `0.2729` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.333` n `50` status `ready` deltaP `29.7317` edge `0.0145` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8261` n `31` status `ready` deltaP `23.1511` edge `0.029` maxDD `-0.1598`
- `market_context_high->equity_4h` score `1.7997` n `31` status `ready` deltaP `16.1929` edge `0.0944` maxDD `-1.8569`
- `market_context_high->index_4h` score `1.6611` n `31` status `ready` deltaP `20.4858` edge `0.0201` maxDD `-0.1266`
- `news_risk_high->equity_4h` score `1.6145` n `50` status `ready` deltaP `7.6768` edge `0.1421` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5973` n `50` status `ready` deltaP `6.994` edge `0.1828` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4858` n `50` status `ready` deltaP `21.7317` edge `0.0139` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
