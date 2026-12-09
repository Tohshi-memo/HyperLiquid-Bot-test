# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T19:37:27.755996+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9523`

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

- `news_risk_high->crypto_major_24h` score `85.8432` n `50` status `ready` deltaP `51.7222` edge `6.9674` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.8402` n `50` status `ready` deltaP `45.7431` edge `5.7107` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9681` n `31` status `ready` deltaP `52.5915` edge `1.5634` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.1273` n `50` status `ready` deltaP `46.2569` edge `1.3861` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3896` n `50` status `ready` deltaP `30.5915` edge `1.0542` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.3783` n `50` status `ready` deltaP `31.0671` edge `0.8207` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.8011` n `31` status `ready` deltaP `31.7123` edge `0.7394` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1815` n `50` status `ready` deltaP `39.8819` edge `0.3815` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1442` n `50` status `ready` deltaP `52.0694` edge `0.1791` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0788` n `50` status `ready` deltaP `51.6458` edge `0.1665` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.3718` n `31` status `ready` deltaP `18.558` edge `0.3526` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2158` n `50` status `ready` deltaP `45.2805` edge `0.0737` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9145` n `50` status `ready` deltaP `12.0419` edge `0.291` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3634` n `50` status `ready` deltaP `30.0366` edge `0.015` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8565` n `31` status `ready` deltaP `23.456` edge `0.0295` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.8395` n `50` status `ready` deltaP `8.0419` edge `0.196` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5833` n `31` status `ready` deltaP `19.7236` edge `0.0187` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5669` n `50` status `ready` deltaP `22.3415` edge `0.0166` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4195` n `31` status `ready` deltaP `-0.7968` edge `0.1607` maxDD `-1.6343`
- `market_context_high->equity_4h` score `1.4145` n `31` status `ready` deltaP `15.2783` edge `0.0684` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
