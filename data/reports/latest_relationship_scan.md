# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T12:22:30.852679+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `market_context_high->unknown_24h` score `991.5457` n `32` status `ready` deltaP `3.6458` edge `82.6045` maxDD `0.0`
- `news_risk_high->unknown_4h` score `853.8336` n `39` status `ready` deltaP `4.5028` edge `71.13` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `632.9194` n `39` status `ready` deltaP `-4.0465` edge `52.78` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `301.0528` n `33` status `ready` deltaP `9.1648` edge `25.0329` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8512` n `33` status `ready` deltaP `5.6569` edge `18.0524` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.2066` n `32` status `ready` deltaP `27.0833` edge `1.236` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.0106` n `32` status `ready` deltaP `25.1736` edge `1.078` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.1081` n `32` status `ready` deltaP `23.7847` edge `0.6023` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.2056` n `32` status `ready` deltaP `27.9514` edge `0.2059` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.1093` n `32` status `ready` deltaP `39.5833` edge `0.298` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.3075` n `32` status `ready` deltaP `31.9444` edge `0.0872` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.0519` n `39` status `ready` deltaP `32.1314` edge `0.2033` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6104` n `33` status `ready` deltaP `26.3201` edge `0.0651` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4391` n `39` status `ready` deltaP `19.6608` edge `0.023` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.27` n `33` status `ready` deltaP `16.6852` edge `0.0919` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1766` n `39` status `ready` deltaP `18.9259` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0589` n `33` status `ready` deltaP `18.4631` edge `0.0351` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.5983` n `33` status `ready` deltaP `11.5023` edge `0.0294` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3995` n `39` status `ready` deltaP `9.4591` edge `0.0213` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3278` n `39` status `ready` deltaP `9.2738` edge `0.0059` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
