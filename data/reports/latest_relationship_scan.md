# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T06:22:37.599823+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10717`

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

- `market_context_high->unknown_24h` score `849.556` n `47` status `ready` deltaP `3.125` edge `70.7755` maxDD `0.0`
- `news_risk_high->unknown_4h` score `725.4974` n `39` status `ready` deltaP `-0.0703` edge `60.4658` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `360.9638` n `48` status `ready` deltaP `7.622` edge `30.0295` maxDD `0.0`
- `market_context_high->unknown_1h` score `93.4886` n `48` status `ready` deltaP `2.1707` edge `7.7833` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.7523` n `47` status `ready` deltaP `26.5551` edge `1.0258` maxDD `-1.8779`
- `market_context_high->equity_24h` score `11.178` n `47` status `ready` deltaP `23.7811` edge `0.843` maxDD `-4.2696`
- `market_context_high->crypto_major_24h` score `7.6352` n `47` status `ready` deltaP `20.7373` edge `0.9035` maxDD `-3.697`
- `market_context_high->index_24h` score `3.0259` n `47` status `ready` deltaP `26.3409` edge `0.0962` maxDD `-0.2386`
- `market_context_high->fx_4h` score `2.3696` n `48` status `ready` deltaP `29.065` edge `0.025` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1238` n `48` status `ready` deltaP `19.2073` edge `0.0712` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.0747` n `47` status `ready` deltaP `24.5973` edge `0.1521` maxDD `-1.341`
- `news_risk_high->metal_4h` score `1.7652` n `39` status `ready` deltaP `22.2522` edge `0.0329` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2362` n `48` status `ready` deltaP `13.261` edge `0.0572` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0565` n `39` status `ready` deltaP `17.2335` edge `0.0537` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.8866` n `48` status `ready` deltaP `6.1992` edge `0.119` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.826` n `39` status `ready` deltaP `14.9625` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8198` n `48` status `ready` deltaP `1.7277` edge `0.3591` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6275` n `48` status `ready` deltaP `14.733` edge `0.004` maxDD `-0.0747`
- `market_context_high->fx_24h` score `0.6049` n `47` status `ready` deltaP `14.9601` edge `0.015` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.476` n `48` status `ready` deltaP `4.4536` edge `0.0992` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
