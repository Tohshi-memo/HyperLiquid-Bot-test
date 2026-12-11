# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T23:52:25.262291+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `512.5235` n `31` status `ready` deltaP `2.0833` edge `42.6964` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.5543` n `33` status `ready` deltaP `1.3904` edge `30.4641` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `61.8117` n `49` status `ready` deltaP `45.0929` edge `4.962` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `46.9819` n `49` status `ready` deltaP `36.4583` edge `3.6721` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.4358` n `49` status `ready` deltaP `0.9684` edge `2.7119` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.2979` n `31` status `ready` deltaP `43.2292` edge `2.1533` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2355` n `33` status `ready` deltaP `43.787` edge `1.0888` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.0593` n `49` status `ready` deltaP `37.1068` edge `1.1081` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `10.3976` n `49` status `ready` deltaP `29.4394` edge `0.7237` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `8.9756` n `49` status `ready` deltaP `61.5009` edge `0.3422` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2803` n `31` status `ready` deltaP `33.2325` edge `0.4755` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.3856` n `49` status `ready` deltaP `26.543` edge `0.4348` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.3564` n `49` status `ready` deltaP `34.2333` edge `0.3504` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.0632` n `49` status `ready` deltaP `40.4478` edge `0.1665` maxDD `-0.1373`
- `market_context_high->crypto_alt_4h` score `4.55` n `33` status `ready` deltaP `22.7088` edge `0.2785` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.2774` n `49` status `ready` deltaP `45.1655` edge `0.0743` maxDD `-0.183`
- `market_context_high->index_24h` score `3.0792` n `31` status `ready` deltaP `22.8046` edge `0.1433` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `3.0526` n `33` status `ready` deltaP `10.6061` edge `0.2139` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6484` n `49` status `ready` deltaP `32.9704` edge `0.019` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4997` n `31` status `ready` deltaP `11.9288` edge `0.1758` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
