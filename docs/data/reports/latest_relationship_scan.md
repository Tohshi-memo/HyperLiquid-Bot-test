# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T07:37:26.444393+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8505`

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

- `news_risk_high->unknown_4h` score `763.2065` n `39` status `ready` deltaP `2.0638` edge `63.594` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `696.8977` n `34` status `ready` deltaP `4.8611` edge `58.0424` maxDD `0.0`
- `market_context_high->unknown_4h` score `486.7181` n `34` status `ready` deltaP `9.7561` edge `40.4948` maxDD `0.0`
- `market_context_high->unknown_1h` score `263.3953` n `34` status `ready` deltaP `3.9539` edge `21.9303` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `50.3619` n `39` status `ready` deltaP `-2.8312` edge `4.2254` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.5322` n `34` status `ready` deltaP `34.2933` edge `1.2984` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.9769` n `34` status `ready` deltaP `38.5927` edge `1.1076` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.2943` n `34` status `ready` deltaP `28.2374` edge `1.0816` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9465` n `39` status `ready` deltaP `43.5898` edge `0.3698` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0233` n `34` status `ready` deltaP `41.9015` edge `0.1328` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `1.9508` n `34` status `ready` deltaP `28.4314` edge `0.1759` maxDD `-5.8935`
- `market_context_high->fx_4h` score `1.8839` n `34` status `ready` deltaP `24.7938` edge `0.013` maxDD `-0.0372`
- `news_risk_high->metal_4h` score `1.6581` n `39` status `ready` deltaP `21.0327` edge `0.0321` maxDD `-0.0649`
- `market_context_high->metal_24h` score `1.6009` n `34` status `ready` deltaP `12.1221` edge `0.1787` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `1.2456` n `34` status `ready` deltaP `22.5872` edge `0.0497` maxDD `-1.9143`
- `news_risk_high->fx_4h` score `1.0393` n `39` status `ready` deltaP `17.554` edge `0.0042` maxDD `-0.1029`
- `market_context_high->metal_4h` score `0.9662` n `34` status `ready` deltaP `13.9437` edge `0.0531` maxDD `-0.108`
- `news_risk_high->commodity_4h` score `0.8654` n `39` status `ready` deltaP `15.4042` edge `0.0414` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.483` n `34` status `ready` deltaP `10.5801` edge `0.0069` maxDD `-0.3081`
- `news_risk_high->metal_1h` score `0.4345` n `39` status `ready` deltaP `11.0702` edge `0.0076` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
