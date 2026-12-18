# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T13:07:41.600031+00:00`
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

- `news_risk_high->unknown_4h` score `967.5581` n `39` status `ready` deltaP `7.704` edge `80.5857` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `629.3833` n `35` status `ready` deltaP `3.6458` edge `52.4243` maxDD `0.0`
- `news_risk_high->unknown_24h` score `375.5302` n `39` status `ready` deltaP `-4.0465` edge `31.3309` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.3025` n `36` status `ready` deltaP `5.9381` edge `22.0048` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.7655` n `39` status `ready` deltaP `9.7843` edge `4.099` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.702` n `35` status `ready` deltaP `21.1607` edge `0.6501` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.8326` n `35` status `ready` deltaP `12.5099` edge `0.4059` maxDD `-5.2597`
- `market_context_high->commodity_24h` score `3.2004` n `35` status `ready` deltaP `25.1389` edge `0.1288` maxDD `-1.0418`
- `market_context_high->crypto_alt_1h` score `2.9962` n `36` status `ready` deltaP `29.8736` edge `0.0716` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.9026` n `35` status `ready` deltaP `19.9157` edge `0.1943` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6865` n `35` status `ready` deltaP `29.7321` edge `0.0502` maxDD `-0.2963`
- `market_context_high->metal_24h` score `1.8938` n `35` status `ready` deltaP `16.3939` edge `0.0903` maxDD `-1.6753`
- `market_context_high->commodity_1h` score `1.4693` n `36` status `ready` deltaP `16.9661` edge `0.0311` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4189` n `36` status `ready` deltaP `11.2635` edge `0.0753` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2511` n `39` status `ready` deltaP `19.051` edge `0.0114` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.9098` n `39` status `ready` deltaP `22.062` edge `-0.0042` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.9015` n `39` status `ready` deltaP `15.8771` edge `0.0039` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2966` n `39` status `ready` deltaP `9.1241` edge `0.0029` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2247` n `36` status `ready` deltaP `-9.8239` edge `0.1679` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0679` n `39` status `ready` deltaP `6.5627` edge `-0.0019` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
