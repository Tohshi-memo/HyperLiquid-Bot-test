# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T22:52:35.971891+00:00`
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
- `market_context_high->metal_24h` score `-0.4881` n `109` status `ready` deltaP `5.4441` edge `0.0225` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5987` n `115` status `ready` deltaP `-2.951` edge `-0.0068` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0292` n `115` status `ready` deltaP `5.9119` edge `0.0021` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.091` n `115` status `ready` deltaP `4.0098` edge `-0.0167` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2393` n `115` status `ready` deltaP `-2.5019` edge `-0.0073` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4507` n `115` status `ready` deltaP `-9.1591` edge `-0.0083` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.6691` n `115` status `ready` deltaP `-0.847` edge `-0.0077` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2045` n `115` status `ready` deltaP `-10.3606` edge `-0.0109` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5524` n `115` status `ready` deltaP `-7.2702` edge `-0.1121` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1185` n `109` status `ready` deltaP `-4.1571` edge `-0.1323` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.3985` n `115` status `ready` deltaP `-14.6633` edge `-0.1411` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6123` n `109` status `ready` deltaP `1.2312` edge `-0.0067` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-4.129` n `115` status `ready` deltaP `-16.1091` edge `-0.0917` maxDD `-6.2655`
- `market_context_high->crypto_major_4h` score `-4.2638` n `115` status `ready` deltaP `1.2765` edge `-0.2133` maxDD `-20.6814`
- `market_context_high->index_24h` score `-4.3012` n `109` status `ready` deltaP `-19.8028` edge `-0.0743` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.8567` n `115` status `ready` deltaP `-10.3567` edge `-0.1313` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.4381` n `115` status `ready` deltaP `-2.4788` edge `-0.2113` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.6212` n `109` status `ready` deltaP `-23.8198` edge `-0.8582` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.4705` n `109` status `ready` deltaP `-24.1623` edge `-1.4395` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
