# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T20:22:26.523504+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10644`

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

- `news_risk_high->unknown_4h` score `806.8658` n `36` status `ready` deltaP `0.6944` edge `67.2414` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `498.0755` n `52` status `ready` deltaP `2.0833` edge `41.4924` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.6376` n `57` status `ready` deltaP `4.4956` edge `16.367` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `52.9318` n `57` status `ready` deltaP `3.2462` edge `4.3964` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.3182` n `52` status `ready` deltaP `31.5972` edge `1.1492` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9748` n `52` status `ready` deltaP `30.6624` edge `0.9862` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.5437` n `52` status `ready` deltaP `16.9871` edge `0.6787` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.1778` n `52` status `ready` deltaP `21.9952` edge `0.1652` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8341` n `57` status `ready` deltaP `12.393` edge `0.24` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6242` n `52` status `ready` deltaP `23.8381` edge `0.0985` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.9976` n `57` status `ready` deltaP `6.9026` edge `0.4756` maxDD `-13.5743`
- `news_risk_high->metal_4h` score `1.9043` n `36` status `ready` deltaP `24.6951` edge `0.0282` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.7268` n `57` status `ready` deltaP `16.3618` edge `0.0596` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6012` n `57` status `ready` deltaP `21.8549` edge `0.0189` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5263` n `57` status `ready` deltaP `12.9425` edge `0.0835` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2096` n `52` status `ready` deltaP `25.374` edge `0.0231` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9731` n `36` status `ready` deltaP `15.7351` edge `0.053` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6894` n `57` status `ready` deltaP `4.1943` edge `0.1283` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.5202` n `36` status `ready` deltaP `14.8374` edge `0.0024` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4333` n `57` status `ready` deltaP `14.0745` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
