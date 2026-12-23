# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T15:07:38.308544+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.314` n `118` status `ready` deltaP `2.5449` edge `-0.0012` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3463` n `102` status `ready` deltaP `5.8006` edge `0.0164` maxDD `-2.9576`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.8056` n `116` status `ready` deltaP `3.7005` edge `-0.0162` maxDD `-1.2732`
- `market_context_high->commodity_1h` score `-0.9184` n `118` status `ready` deltaP `-5.9804` edge `-0.0159` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3074` n `118` status `ready` deltaP `-2.9433` edge `-0.0077` maxDD `-1.1966`
- `market_context_high->commodity_24h` score `-1.5825` n `102` status `ready` deltaP `-1.5932` edge `-0.0924` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6603` n `116` status `ready` deltaP `-13.7037` edge `-0.0138` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.959` n `118` status `ready` deltaP `-11.565` edge `-0.0113` maxDD `-0.9877`
- `market_context_high->fx_24h` score `-2.4563` n `102` status `ready` deltaP `-1.0008` edge `-0.0138` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5219` n `116` status `ready` deltaP `-6.9018` edge `-0.0302` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.5586` n `102` status `ready` deltaP `-17.8513` edge `-0.0569` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2642` n `116` status `ready` deltaP `-18.1139` edge `-0.1643` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.4026` n `116` status `ready` deltaP `-1.4824` edge `-0.2472` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1332` n `118` status `ready` deltaP `-17.7002` edge `-0.1112` maxDD `-10.5518`
- `market_context_high->crypto_alt_1h` score `-5.9065` n `118` status `ready` deltaP `-12.0648` edge `-0.145` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.1486` n `118` status `ready` deltaP `-13.9095` edge `-0.1801` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.7098` n `116` status `ready` deltaP `-5.8347` edge `-0.2522` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.8352` n `102` status `ready` deltaP `-18.127` edge `-0.6053` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.6597` n `102` status `ready` deltaP `-31.4236` edge `-1.8537` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
