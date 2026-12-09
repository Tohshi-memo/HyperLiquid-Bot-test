# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T10:37:27.193171+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `7580`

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

- `news_risk_high->crypto_major_24h` score `93.8756` n `50` status `ready` deltaP `57.9722` edge `7.5951` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.7904` n `50` status `ready` deltaP `48.0` edge `5.9415` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.1228` n `50` status `ready` deltaP `43.8264` edge `1.3186` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5826` n `50` status `ready` deltaP `33.6402` edge `1.1333` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8599` n `50` status `ready` deltaP `32.2866` edge `0.8527` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4266` n `50` status `ready` deltaP `40.5764` edge `0.3973` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.9326` n `50` status `ready` deltaP `50.1597` edge `0.1742` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.523` n `50` status `ready` deltaP `50.0833` edge `0.1306` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.4258` n `31` status `ready` deltaP `18.4083` edge `0.3581` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2836` n `50` status `ready` deltaP `45.7378` edge `0.0763` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9685` n `50` status `ready` deltaP `11.8922` edge `0.2965` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.6249` n `50` status `ready` deltaP `32.7805` edge `0.0185` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7796` n `50` status `ready` deltaP `7.4431` edge `0.195` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.6139` n `50` status `ready` deltaP `7.2195` edge `0.1451` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4318` n `50` status `ready` deltaP `21.7317` edge `0.0094` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.3596` n `31` status `ready` deltaP `-1.3956` edge `0.1597` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3462` n `50` status `ready` deltaP `17.8802` edge `0.0199` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.4152` n `31` status `ready` deltaP `13.0867` edge `0.0051` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2145` n `31` status `ready` deltaP `11.4931` edge `-0.0035` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.207` n `50` status `ready` deltaP `5.7964` edge `0.0055` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
