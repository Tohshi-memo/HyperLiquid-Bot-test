# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T02:07:34.578716+00:00`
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

- `market_context_high->fx_1h` score `-0.4169` n `120` status `ready` deltaP `1.7964` edge `-0.0022` maxDD `-0.5612`
- `market_context_high->metal_24h` score `-0.4682` n `109` status `ready` deltaP `5.6177` edge `0.023` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6835` n `120` status `ready` deltaP `-3.9321` edge `-0.0077` maxDD `-0.9638`
- `market_context_high->commodity_4h` score `-0.8763` n `115` status `ready` deltaP `5.8391` edge `-0.011` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9405` n `115` status `ready` deltaP `6.8266` edge `0.0034` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.4372` n `120` status `ready` deltaP `-4.2964` edge `-0.0095` maxDD `-1.1966`
- `market_context_high->index_1h` score `-1.6933` n `120` status `ready` deltaP `-11.0479` edge `-0.0116` maxDD `-0.8018`
- `market_context_high->metal_4h` score `-1.7625` n `115` status `ready` deltaP `-1.6092` edge `-0.0104` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1671` n `115` status `ready` deltaP `-10.2081` edge `-0.0088` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-3.0387` n `120` status `ready` deltaP `-8.3333` edge `-0.1204` maxDD `-12.0893`
- `market_context_high->commodity_24h` score `-3.0465` n `109` status `ready` deltaP `-4.1571` edge `-0.1263` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.3049` n `115` status `ready` deltaP `-14.6633` edge `-0.1291` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8277` n `109` status `ready` deltaP `-1.0258` edge `-0.0096` maxDD `-5.5361`
- `market_context_high->index_24h` score `-3.9694` n `109` status `ready` deltaP `-17.5459` edge `-0.0617` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.4245` n `115` status `ready` deltaP `1.2765` edge `-0.2339` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.8727` n `120` status `ready` deltaP `-18.1886` edge `-0.1107` maxDD `-8.5947`
- `market_context_high->crypto_major_1h` score `-5.9475` n `120` status `ready` deltaP `-11.497` edge `-0.1477` maxDD `-13.7022`
- `market_context_high->crypto_alt_4h` score `-6.4299` n `115` status `ready` deltaP `-1.7166` edge `-0.2157` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-16.8747` n `109` status `ready` deltaP `-21.5628` edge `-0.7277` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.3716` n `109` status `ready` deltaP `-26.072` edge `-1.5423` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
