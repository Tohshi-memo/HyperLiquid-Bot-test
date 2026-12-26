# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T10:37:34.745925+00:00`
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

- `news_risk_high->unknown_24h` score `812.5215` n `37` status `ready` deltaP `0.6277` edge `67.7231` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `24.4765` n `71` status `ready` deltaP `-2.2033` edge `2.082` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9803` n `37` status `ready` deltaP `45.7539` edge `0.11` maxDD `0.0`
- `news_risk_high->metal_24h` score `1.4219` n `37` status `ready` deltaP `26.4884` edge `-0.0256` maxDD `-0.2664`
- `news_risk_high->fx_24h` score `1.3509` n `37` status `ready` deltaP `18.4178` edge `0.0194` maxDD `-0.0352`
- `news_risk_high->fx_4h` score `1.1333` n `59` status `ready` deltaP `22.2716` edge `0.0039` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7858` n `71` status `ready` deltaP `13.3803` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2758` n `71` status `ready` deltaP `9.1275` edge `-0.0019` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.0181` n `59` status `ready` deltaP `7.3403` edge `-0.0034` maxDD `-0.4576`
- `market_context_high->metal_24h` score `-0.1148` n `139` status `ready` deltaP `6.5584` edge `0.0545` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3237` n `139` status `ready` deltaP `4.7097` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4203` n `139` status `ready` deltaP `2.6343` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4291` n `139` status `ready` deltaP `10.2303` edge `0.0289` maxDD `-1.5022`
- `news_risk_high->crypto_alt_1h` score `-0.4857` n `71` status `ready` deltaP `2.2012` edge `0.0214` maxDD `-3.8671`
- `news_risk_high->commodity_4h` score `-0.4956` n `59` status `ready` deltaP `1.8422` edge `0.009` maxDD `-1.119`
- `news_risk_high->index_1h` score `-0.5507` n `71` status `ready` deltaP `-6.1609` edge `-0.002` maxDD `-0.2026`
- `market_context_high->commodity_4h` score `-0.5748` n `139` status `ready` deltaP `8.8535` edge `-0.0018` maxDD `-2.8067`
- `news_risk_high->crypto_alt_4h` score `-0.594` n `59` status `ready` deltaP `10.0661` edge `0.0459` maxDD `-10.7996`
- `market_context_high->fx_1h` score `-0.6101` n `139` status `ready` deltaP `0.3597` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->index_4h` score `-0.8245` n `139` status `ready` deltaP `-1.0364` edge `0.0089` maxDD `-0.9491`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
