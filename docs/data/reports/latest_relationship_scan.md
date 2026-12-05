# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T23:07:23.706169+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4063`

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

- `market_context_high->unknown_4h` score `978.0899` n `51` status `ready` deltaP `3.6585` edge `81.4831` maxDD `0.0`
- `market_context_high->unknown_1h` score `212.5707` n `51` status `ready` deltaP `3.4137` edge `17.7001` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.6449` n `51` status `ready` deltaP `68.5764` edge `5.1799` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.1876` n `51` status `ready` deltaP `65.625` edge `4.4948` maxDD `0.0`
- `news_risk_high->unknown_1h` score `49.7461` n `41` status `ready` deltaP `0.0182` edge `4.1565` maxDD `-0.556`
- `market_context_high->equity_24h` score `27.9148` n `51` status `ready` deltaP `38.1944` edge `2.0716` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6125` n `51` status `ready` deltaP `50.7144` edge `1.7716` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.4565` n `51` status `ready` deltaP `46.1203` edge `1.3717` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.8809` n `51` status `ready` deltaP `34.8607` edge `0.4522` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1796` n `51` status `ready` deltaP `41.4012` edge `0.6086` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.0151` n `51` status `ready` deltaP `38.8889` edge `0.242` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.1867` n `32` status `ready` deltaP `36.7378` edge `0.0306` maxDD `-0.1304`
- `news_risk_high->crypto_alt_4h` score `1.9974` n `32` status `ready` deltaP `13.3384` edge `0.4072` maxDD `-14.8704`
- `market_context_high->crypto_major_1h` score `1.9941` n `51` status `ready` deltaP `11.0397` edge `0.3024` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.9266` n `51` status `ready` deltaP `19.4584` edge `0.0585` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.508` n `51` status `ready` deltaP `7.8813` edge `0.2373` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.6368` n `41` status `ready` deltaP `4.9182` edge `0.1706` maxDD `-7.7401`
- `market_context_high->commodity_4h` score `0.5334` n `51` status `ready` deltaP `6.51` edge `0.0773` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3371` n `51` status `ready` deltaP `8.3304` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.3057` n `41` status `ready` deltaP `7.6384` edge `0.001` maxDD `-0.116`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
