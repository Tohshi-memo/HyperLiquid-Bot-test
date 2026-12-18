# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T12:07:33.720920+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5570`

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

- `news_risk_high->unknown_4h` score `966.9864` n `39` status `ready` deltaP `7.2467` edge `80.5411` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `447.5401` n `31` status `ready` deltaP `3.6458` edge `37.2707` maxDD `0.0`
- `news_risk_high->unknown_24h` score `398.581` n `39` status `ready` deltaP `-4.0465` edge `33.2518` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.1741` n `36` status `ready` deltaP `5.7884` edge `21.9951` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.6372` n `39` status `ready` deltaP `9.6346` edge `4.0893` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.3309` n `31` status `ready` deltaP `18.5371` edge `0.72` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.9472` n `31` status `ready` deltaP `19.926` edge `0.6077` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0375` n `31` status `ready` deltaP `35.4615` edge `0.1932` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.1638` n `31` status `ready` deltaP `25.2633` edge `0.137` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `3.0214` n `36` status `ready` deltaP `30.0233` edge `0.0727` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6555` n `31` status `ready` deltaP `18.0724` edge `0.186` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3908` n `31` status `ready` deltaP `27.5202` edge `0.0403` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4613` n `36` status `ready` deltaP `11.5684` edge `0.0768` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4382` n `36` status `ready` deltaP `16.6667` edge `0.0305` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2583` n `39` status `ready` deltaP `19.051` edge `0.012` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9453` n `39` status `ready` deltaP `16.3345` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9247` n `39` status `ready` deltaP `22.062` edge `-0.0023` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.3246` n `39` status `ready` deltaP `9.5732` edge `0.0035` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2301` n `36` status `ready` deltaP `-9.8239` edge `0.1686` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0955` n `39` status `ready` deltaP `6.8676` edge `-0.0004` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
