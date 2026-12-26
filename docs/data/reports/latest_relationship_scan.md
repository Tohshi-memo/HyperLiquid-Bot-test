# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T09:52:34.409449+00:00`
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

- `news_risk_high->unknown_24h` score `818.9283` n `37` status `ready` deltaP `0.6277` edge `68.257` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `26.2297` n `68` status `ready` deltaP `-2.9235` edge `2.2329` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9827` n `37` status `ready` deltaP `45.7539` edge `0.1102` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.4683` n `37` status `ready` deltaP `27.0083` edge `-0.0252` maxDD `-0.2664`
- `news_risk_high->fx_24h` score `1.3925` n `37` status `ready` deltaP `18.9377` edge `0.0194` maxDD `-0.0352`
- `news_risk_high->fx_4h` score `1.2534` n `58` status `ready` deltaP `23.7574` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7862` n `68` status `ready` deltaP `13.385` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.4195` n `68` status `ready` deltaP `11.8616` edge `-0.0017` maxDD `-0.221`
- `news_risk_high->metal_4h` score `-0.0` n `58` status `ready` deltaP `7.0225` edge `-0.0036` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.0684` n `139` status `ready` deltaP `7.0783` edge `0.0549` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `-0.2505` n `68` status `ready` deltaP `4.2885` edge `0.036` maxDD `-2.8375`
- `market_context_high->metal_1h` score `-0.3237` n `139` status `ready` deltaP `4.7097` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3283` n `58` status `ready` deltaP `11.1321` edge `0.059` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.4203` n `139` status `ready` deltaP `2.6343` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4291` n `139` status `ready` deltaP `10.2303` edge `0.0289` maxDD `-1.5022`
- `news_risk_high->index_1h` score `-0.5343` n `68` status `ready` deltaP `-5.8295` edge `-0.0021` maxDD `-0.2026`
- `market_context_high->commodity_4h` score `-0.5802` n `139` status `ready` deltaP `8.7656` edge `-0.0019` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5981` n `139` status `ready` deltaP `0.5094` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->commodity_4h` score `-0.6999` n `58` status `ready` deltaP `2.5141` edge `0.0094` maxDD `-1.0925`
- `news_risk_high->crypto_major_1h` score `-0.7195` n `68` status `ready` deltaP `2.6154` edge `-0.0125` maxDD `-5.1079`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
