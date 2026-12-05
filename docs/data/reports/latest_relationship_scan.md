# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T23:22:26.956087+00:00`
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

- `market_context_high->unknown_4h` score `982.2491` n `51` status `ready` deltaP `3.6585` edge `81.8297` maxDD `0.0`
- `market_context_high->unknown_1h` score `216.1275` n `51` status `ready` deltaP `3.4137` edge `17.9965` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.6881` n `51` status `ready` deltaP `68.5764` edge `5.1835` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.1437` n `51` status `ready` deltaP `65.4514` edge `4.4923` maxDD `0.0`
- `news_risk_high->unknown_1h` score `39.7628` n `42` status `ready` deltaP `0.1924` edge `3.3234` maxDD `-0.556`
- `market_context_high->equity_24h` score `27.9304` n `51` status `ready` deltaP `38.1944` edge `2.0729` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.5943` n `51` status `ready` deltaP `50.562` edge `1.7711` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.4263` n `51` status `ready` deltaP `45.9679` edge `1.3702` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.9027` n `51` status `ready` deltaP `35.0132` edge `0.453` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1675` n `51` status `ready` deltaP `41.2275` edge `0.6082` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.0326` n `51` status `ready` deltaP `39.0625` edge `0.2423` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.1745` n `32` status `ready` deltaP `36.5854` edge `0.0306` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `2.0065` n `51` status `ready` deltaP `11.0397` edge `0.304` maxDD `-6.9613`
- `news_risk_high->crypto_alt_4h` score `1.9778` n `32` status `ready` deltaP `13.186` edge `0.4057` maxDD `-14.8704`
- `market_context_high->index_4h` score `1.9424` n `51` status `ready` deltaP `19.6108` edge `0.0588` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5174` n `51` status `ready` deltaP `7.8813` edge `0.2385` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.5201` n `51` status `ready` deltaP `6.3576` edge `0.0772` maxDD `-1.0997`
- `news_risk_high->crypto_major_1h` score `0.3291` n `42` status `ready` deltaP `3.7567` edge `0.1389` maxDD `-7.7401`
- `market_context_high->fx_1h` score `0.3239` n `51` status `ready` deltaP `8.1807` edge `0.0008` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.1246` n `42` status `ready` deltaP `6.3944` edge `-0.0002` maxDD `-0.116`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
