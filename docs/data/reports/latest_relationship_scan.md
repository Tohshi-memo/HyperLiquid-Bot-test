# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T14:22:33.985596+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `968.0197` n `39` status `ready` deltaP `8.3138` edge `80.6201` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `644.4097` n `36` status `ready` deltaP `3.6458` edge `53.6765` maxDD `0.0`
- `news_risk_high->unknown_24h` score `346.6462` n `39` status `ready` deltaP `-4.0465` edge `28.9239` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `265.1725` n `36` status `ready` deltaP `5.9381` edge `22.0773` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `50.6355` n `39` status `ready` deltaP `9.7843` edge `4.1715` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2172` n `36` status `ready` deltaP `19.2708` edge `0.6223` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.1689` n `36` status `ready` deltaP `11.6319` edge `0.378` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9674` n `36` status `ready` deltaP `29.8736` edge `0.0692` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8539` n `36` status `ready` deltaP `20.3125` edge `0.1876` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7426` n `36` status `ready` deltaP `30.2083` edge `0.0517` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.671` n `36` status `ready` deltaP `22.5695` edge `0.1098` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.6618` n `36` status `ready` deltaP `14.9305` edge `0.0808` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3663` n `36` status `ready` deltaP `16.2176` edge `0.0275` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.3183` n `36` status `ready` deltaP `10.5013` edge `0.072` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2184` n `39` status `ready` deltaP `18.7461` edge `0.0107` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8967` n `39` status `ready` deltaP `15.8771` edge `0.0035` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.859` n `39` status `ready` deltaP `21.7148` edge `-0.0084` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2802` n `39` status `ready` deltaP `8.9744` edge `0.0018` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2726` n `36` status `ready` deltaP `-9.3666` edge `0.171` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0025` n `39` status `ready` deltaP `5.8005` edge `-0.0052` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
