# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T23:07:46.954966+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8690`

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

- `market_context_high->fx_1h` score `-0.3901` n `115` status `ready` deltaP `2.0815` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4905` n `109` status `ready` deltaP `5.4441` edge `0.0223` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5901` n `115` status `ready` deltaP `-2.8013` edge `-0.0067` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0134` n `115` status `ready` deltaP `6.0644` edge `0.0024` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.0886` n `115` status `ready` deltaP `4.0098` edge `-0.0165` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2393` n `115` status `ready` deltaP `-2.5019` edge `-0.0073` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4507` n `115` status `ready` deltaP `-9.1591` edge `-0.0083` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.6885` n `115` status `ready` deltaP `-0.9994` edge `-0.0083` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2191` n `115` status `ready` deltaP `-10.513` edge `-0.0111` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5618` n `115` status `ready` deltaP `-7.4199` edge `-0.1123` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1137` n `109` status `ready` deltaP `-4.1571` edge `-0.1319` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4236` n `115` status `ready` deltaP `-14.8158` edge `-0.1433` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6286` n `109` status `ready` deltaP `1.0576` edge `-0.0069` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-4.1278` n `115` status `ready` deltaP `-16.1091` edge `-0.0916` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.2753` n `109` status `ready` deltaP `-19.6292` edge `-0.0733` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.3544` n `115` status `ready` deltaP `1.1241` edge `-0.2239` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8759` n `115` status `ready` deltaP `-10.5064` edge `-0.1319` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.5161` n `115` status `ready` deltaP `-2.4788` edge `-0.2178` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.4981` n `109` status `ready` deltaP `-23.6462` edge `-0.8491` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.5848` n `109` status `ready` deltaP `-24.3359` edge `-1.453` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
