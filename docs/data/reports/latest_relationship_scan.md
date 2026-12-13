# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T20:07:25.543900+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10744`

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

- `news_risk_high->unknown_4h` score `844.5115` n `35` status `ready` deltaP `0.5357` edge `70.3796` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `498.034` n `52` status `ready` deltaP `1.9097` edge `41.4901` maxDD `0.0`
- `market_context_high->unknown_4h` score `195.0896` n `57` status `ready` deltaP `4.4956` edge `16.238` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `52.1746` n `57` status `ready` deltaP `3.2462` edge `4.3333` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.4245` n `52` status `ready` deltaP `31.7708` edge `1.1569` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.97` n `52` status `ready` deltaP `30.6624` edge `0.9858` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.602` n `52` status `ready` deltaP `17.1607` edge `0.6824` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.2013` n `52` status `ready` deltaP `22.1688` edge `0.166` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8571` n `57` status `ready` deltaP `12.5454` edge `0.2409` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6465` n `52` status `ready` deltaP `24.0117` edge `0.0992` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0204` n `57` status `ready` deltaP `7.055` edge `0.4775` maxDD `-13.5743`
- `news_risk_high->metal_4h` score `1.8399` n `35` status `ready` deltaP `23.9808` edge `0.0276` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.7232` n `57` status `ready` deltaP `16.3618` edge `0.0593` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6158` n `57` status `ready` deltaP `22.0074` edge `0.0191` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5251` n `57` status `ready` deltaP `12.9425` edge `0.0834` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2202` n `52` status `ready` deltaP `25.5476` edge `0.0233` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9085` n `35` status `ready` deltaP `14.5384` edge `0.0527` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6926` n `57` status `ready` deltaP `4.1943` edge `0.1287` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.4779` n `35` status `ready` deltaP `14.0375` edge `0.0023` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4452` n `57` status `ready` deltaP `14.2242` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
