# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T19:07:30.243767+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9493`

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

- `news_risk_high->crypto_major_24h` score `86.2238` n `50` status `ready` deltaP `52.0694` edge `6.9968` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `71.9638` n `50` status `ready` deltaP `45.7431` edge `5.721` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.9129` n `31` status `ready` deltaP `52.5915` edge `1.5588` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.0829` n `50` status `ready` deltaP `46.2569` edge `1.3824` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3344` n `50` status `ready` deltaP `30.5915` edge `1.0496` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.3255` n `50` status `ready` deltaP `31.0671` edge `0.8163` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7483` n `31` status `ready` deltaP `31.7123` edge `0.735` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1887` n `50` status `ready` deltaP `39.8819` edge `0.3821` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1231` n `50` status `ready` deltaP `51.8958` edge `0.1785` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0198` n `50` status `ready` deltaP `51.2986` edge `0.1639` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2782` n `31` status `ready` deltaP `18.2586` edge `0.3468` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2134` n `50` status `ready` deltaP `45.2805` edge `0.0735` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.821` n `50` status `ready` deltaP `11.7425` edge `0.2852` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3354` n `50` status `ready` deltaP `29.7317` edge `0.0147` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8285` n `31` status `ready` deltaP `23.1511` edge `0.0292` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7831` n `50` status `ready` deltaP `7.8922` edge `0.1923` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5821` n `31` status `ready` deltaP `19.7236` edge `0.0186` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5513` n `50` status `ready` deltaP `22.3415` edge `0.0153` maxDD `-0.1305`
- `market_context_high->equity_4h` score `1.4061` n `31` status `ready` deltaP `15.2783` edge `0.0677` maxDD `-1.8569`
- `market_context_high->crypto_alt_1h` score `1.3631` n `31` status `ready` deltaP `-0.9465` edge `0.157` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
