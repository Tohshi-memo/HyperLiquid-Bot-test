# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T03:37:28.133145+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->metal_24h` score `-0.3604` n `109` status `ready` deltaP `6.4857` edge `0.0262` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7398` n `123` status `ready` deltaP `-4.6212` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8643` n `115` status `ready` deltaP `5.8391` edge `-0.01` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9611` n `115` status `ready` deltaP `6.6741` edge `0.0027` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.2772` n `123` status `ready` deltaP `-2.7165` edge `-0.0067` maxDD `-1.1966`
- `market_context_high->metal_4h` score `-1.7139` n `115` status `ready` deltaP `-1.1519` edge `-0.0094` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.8846` n `123` status `ready` deltaP `-11.275` edge `-0.0113` maxDD `-0.9799`
- `market_context_high->index_4h` score `-2.0676` n `115` status `ready` deltaP `-9.2935` edge `-0.0066` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-3.0129` n `109` status `ready` deltaP `-4.1571` edge `-0.1235` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0428` n `115` status `ready` deltaP `-13.7487` edge `-0.1016` maxDD `-7.748`
- `market_context_high->crypto_alt_1h` score `-3.3402` n `123` status `ready` deltaP `-8.6011` edge `-0.1233` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.8081` n `109` status `ready` deltaP `-16.5042` edge `-0.0552` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9386` n `109` status `ready` deltaP `-2.0674` edge `-0.0119` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.1228` n `115` status `ready` deltaP `2.0387` edge `-0.2003` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.15` n `123` status `ready` deltaP `-18.3547` edge `-0.1114` maxDD `-10.2987`
- `market_context_high->crypto_alt_4h` score `-6.057` n `115` status `ready` deltaP `-0.9544` edge `-0.1897` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.5437` n `123` status `ready` deltaP `-12.1732` edge `-0.1552` maxDD `-15.7166`
- `market_context_high->equity_24h` score `-15.8997` n `109` status `ready` deltaP `-20.5212` edge `-0.6534` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4332` n `109` status `ready` deltaP `-26.072` edge `-1.5502` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
