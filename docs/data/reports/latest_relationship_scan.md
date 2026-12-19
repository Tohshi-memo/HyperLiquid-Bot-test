# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T03:52:28.520725+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5381`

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

- `news_risk_high->unknown_4h` score `934.027` n `39` status `ready` deltaP `7.0943` edge `77.7955` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `526.7969` n `36` status `ready` deltaP `6.0659` edge `43.8593` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.1589` n `37` status `ready` deltaP `6.3886` edge `21.4065` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `229.0334` n `39` status `ready` deltaP `-1.6264` edge `19.1067` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.0555` n `39` status `ready` deltaP `9.7843` edge `4.2065` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.8929` n `36` status `ready` deltaP `16.9362` edge `0.5275` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.4749` n `36` status `ready` deltaP `15.8771` edge `0.3752` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5625` n `36` status `ready` deltaP `22.304` edge `0.1067` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.5137` n `37` status `ready` deltaP `27.3224` edge `0.0484` maxDD `-0.6858`
- `market_context_high->commodity_24h` score `2.4134` n `36` status `ready` deltaP `21.1054` edge `0.0981` maxDD `-1.348`
- `market_context_high->index_24h` score `2.0118` n `36` status `ready` deltaP `23.368` edge `0.0364` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3078` n `37` status `ready` deltaP `15.6215` edge `0.0266` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1916` n `39` status `ready` deltaP `18.4412` edge `0.0105` maxDD `-0.0649`
- `market_context_high->equity_24h` score `1.181` n `36` status `ready` deltaP `19.9066` edge `0.0509` maxDD `-5.1486`
- `news_risk_high->fx_4h` score `0.8064` n `39` status `ready` deltaP `14.6576` edge `0.0041` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7616` n `37` status `ready` deltaP `5.6485` edge `0.0581` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.6916` n `39` status `ready` deltaP `20.2507` edge `-0.0201` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2585` n `39` status `ready` deltaP `8.5253` edge `0.002` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1806` n `36` status `ready` deltaP `9.4598` edge `-0.0173` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.1944` n `37` status `ready` deltaP `-10.609` edge `0.1194` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
