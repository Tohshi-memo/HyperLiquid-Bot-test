# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T20:37:31.408262+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10845`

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

- `market_context_high->unknown_24h` score `891.5334` n `31` status `ready` deltaP `3.2929` edge `74.2725` maxDD `0.0`
- `news_risk_high->unknown_24h` score `214.2438` n `49` status `ready` deltaP `3.2929` edge `17.8317` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.2246` n `49` status `ready` deltaP `45.0041` edge `6.497` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.1787` n `49` status `ready` deltaP `37.6083` edge `5.3475` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8255` n `31` status `ready` deltaP `45.7539` edge `2.0971` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.4771` n `31` status `ready` deltaP `34.3825` edge `2.1509` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.5829` n `31` status `ready` deltaP `53.8813` edge `1.5227` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.9016` n `49` status `ready` deltaP `2.166` edge `1.6594` maxDD `-0.5632`
- `market_context_high->unknown_4h` score `19.7457` n `31` status `ready` deltaP `2.8625` edge `1.6369` maxDD `-0.5073`
- `market_context_high->crypto_major_24h` score `18.2405` n `31` status `ready` deltaP `15.6426` edge `1.6624` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.5868` n `49` status `ready` deltaP `39.6315` edge `1.0519` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4175` n `49` status `ready` deltaP `33.4731` edge `1.0318` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7869` n `49` status `ready` deltaP `30.1245` edge `0.7777` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.2196` n `31` status `ready` deltaP `31.1779` edge `0.6945` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.0793` n `49` status `ready` deltaP `36.0344` edge `0.3153` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.4921` n `49` status `ready` deltaP `49.9523` edge `0.1289` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1792` n `49` status `ready` deltaP `44.523` edge `0.149` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.8178` n `31` status `ready` deltaP `16.0131` edge `0.3234` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `3.9816` n `49` status `ready` deltaP `43.553` edge `0.0604` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1952` n `31` status `ready` deltaP `26.8798` edge `0.1258` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
