# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T09:37:26.932215+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11735`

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

- `news_risk_high->unknown_24h` score `845.1134` n `36` status `ready` deltaP `0.3274` edge `70.4411` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `27.0247` n `67` status `ready` deltaP `-3.2308` edge `2.3012` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9815` n `36` status `ready` deltaP `45.7539` edge `0.1101` maxDD `0.0`
- `news_risk_high->fx_24h` score `1.5415` n `36` status `ready` deltaP `20.7395` edge `0.0198` maxDD `-0.0352`
- `news_risk_high->metal_24h` score `1.4401` n `36` status `ready` deltaP `26.6561` edge `-0.0252` maxDD `-0.2664`
- `news_risk_high->fx_4h` score `1.2534` n `58` status `ready` deltaP `23.7574` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.8641` n `67` status `ready` deltaP `14.3288` edge `0.0023` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.3999` n `67` status `ready` deltaP `11.4845` edge `-0.0017` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.0079` n `58` status `ready` deltaP `7.1747` edge `-0.0036` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.0534` n `139` status `ready` deltaP `7.2516` edge `0.055` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `-0.1457` n `67` status `ready` deltaP `4.9289` edge `0.0394` maxDD `-2.7521`
- `market_context_high->metal_1h` score `-0.3159` n `139` status `ready` deltaP `4.8594` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3291` n `58` status `ready` deltaP `11.1321` edge `0.0589` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.4125` n `139` status `ready` deltaP `2.784` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4283` n `139` status `ready` deltaP `10.2303` edge `0.029` maxDD `-1.5022`
- `news_risk_high->index_1h` score `-0.5721` n `67` status `ready` deltaP `-6.5578` edge `-0.0021` maxDD `-0.2026`
- `market_context_high->commodity_4h` score `-0.5809` n `139` status `ready` deltaP `8.7656` edge `-0.002` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5981` n `139` status `ready` deltaP `0.5094` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.6445` n `67` status `ready` deltaP `3.4275` edge `-0.0083` maxDD `-5.1079`
- `news_risk_high->commodity_4h` score `-0.7011` n `58` status `ready` deltaP `2.5141` edge `0.0093` maxDD `-1.0925`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
