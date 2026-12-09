# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T15:07:42.573399+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.71` n `50` status `ready` deltaP `54.8472` edge `7.2688` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.2554` n `50` status `ready` deltaP `47.6528` edge `5.8159` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.2905` n `31` status `ready` deltaP `53.2012` edge `1.5862` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9473` n `50` status `ready` deltaP `46.2569` edge `1.3711` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.7119` n `50` status `ready` deltaP `31.2012` edge `1.077` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.5649` n `50` status `ready` deltaP `31.5244` edge `0.8332` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.9877` n `31` status `ready` deltaP `32.1696` edge `0.7519` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2494` n `50` status `ready` deltaP `40.0556` edge `0.386` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0876` n `50` status `ready` deltaP `51.7222` edge `0.1767` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8919` n `50` status `ready` deltaP `51.125` edge `0.1544` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1212` n `31` status `ready` deltaP `17.3604` edge `0.3397` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1588` n `50` status `ready` deltaP `44.8232` edge `0.072` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6639` n `50` status `ready` deltaP `10.8443` edge `0.2781` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3622` n `50` status `ready` deltaP `30.0366` edge `0.0149` maxDD `-0.1304`
- `market_context_high->equity_4h` score `1.8825` n `31` status `ready` deltaP `16.1929` edge `0.1013` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.8553` n `31` status `ready` deltaP `23.456` edge `0.0294` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.6973` n `50` status `ready` deltaP `7.6768` edge `0.149` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.6716` n `50` status `ready` deltaP `7.2934` edge `0.187` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6671` n `31` status `ready` deltaP `20.4858` edge `0.0206` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5064` n `50` status `ready` deltaP `21.8841` edge `0.0146` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
