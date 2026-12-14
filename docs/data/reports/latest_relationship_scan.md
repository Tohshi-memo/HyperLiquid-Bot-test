# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T03:22:30.381940+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `718.1208` n `39` status `ready` deltaP `-0.2228` edge `59.8521` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `554.14` n `50` status `ready` deltaP `3.125` edge `46.1575` maxDD `0.0`
- `market_context_high->unknown_4h` score `242.84` n `55` status `ready` deltaP `5.6513` edge `20.2095` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `71.3979` n `55` status `ready` deltaP `3.4622` edge `5.9338` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6527` n `50` status `ready` deltaP `30.2083` edge `1.103` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.7198` n `50` status `ready` deltaP `32.5347` edge `1.0358` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `7.2035` n `50` status `ready` deltaP `16.0139` edge `0.6876` maxDD `-13.1921`
- `market_context_high->metal_24h` score `2.9036` n `50` status `ready` deltaP `20.0833` edge `0.1551` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7617` n `55` status `ready` deltaP `12.2977` edge `0.2346` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.5314` n `50` status `ready` deltaP `22.6319` edge `0.0895` maxDD `-0.3543`
- `market_context_high->crypto_major_4h` score `1.9855` n `55` status `ready` deltaP `6.9845` edge `0.4735` maxDD `-13.5743`
- `market_context_high->fx_4h` score `1.7658` n `55` status `ready` deltaP `22.4002` edge `0.02` maxDD `-0.1084`
- `market_context_high->metal_4h` score `1.7362` n `55` status `ready` deltaP `16.5105` edge `0.0593` maxDD `-0.3086`
- `market_context_high->crypto_alt_1h` score `1.7323` n `55` status `ready` deltaP `14.8122` edge `0.0882` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5909` n `39` status `ready` deltaP `21.0327` edge `0.0265` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1788` n `39` status `ready` deltaP `18.9103` edge `0.0582` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0851` n `50` status `ready` deltaP `22.9653` edge `0.0232` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.8635` n `55` status `ready` deltaP `5.7866` edge `0.14` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.8516` n `39` status `ready` deltaP `15.2674` edge `0.0038` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.3769` n `39` status `ready` deltaP `10.0223` edge `0.0072` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
