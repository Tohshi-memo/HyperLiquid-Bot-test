# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T06:37:28.871561+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7946`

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

- `market_context_high->commodity_24h` score `1.2673` n `92` status `ready` deltaP `23.5884` edge `0.0407` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3429` n `116` status `ready` deltaP `10.6804` edge `0.0011` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.0448` n `92` status `ready` deltaP `6.5746` edge `0.0126` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2311` n `116` status `ready` deltaP `6.5496` edge `-0.0023` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.4842` n `116` status `ready` deltaP `-1.497` edge `-0.0009` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.5914` n `116` status `ready` deltaP `10.9651` edge `0.3282` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6046` n `116` status `ready` deltaP `-2.3952` edge `-0.0054` maxDD `-1.1581`
- `market_context_high->equity_24h` score `-0.6381` n `92` status `ready` deltaP `9.1787` edge `-0.0947` maxDD `-0.2397`
- `market_context_high->equity_1h` score `-0.8125` n `116` status `ready` deltaP `-0.1807` edge `-0.0099` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-0.8369` n `116` status `ready` deltaP `-5.3221` edge `-0.0091` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.9002` n `92` status `ready` deltaP `9.1939` edge `0.003` maxDD `-5.0429`
- `market_context_high->equity_4h` score `-1.0413` n `116` status `ready` deltaP `0.8516` edge `0.0645` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.5023` n `116` status `ready` deltaP `-4.3465` edge `0.0352` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5217` n `116` status `ready` deltaP `-12.5263` edge `0.023` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6638` n `116` status `ready` deltaP `-7.0069` edge `0.0082` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.0419` n `116` status `ready` deltaP `-8.4683` edge `-0.0205` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5585` n `116` status `ready` deltaP `-6.6385` edge `-0.0274` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.377` n `92` status `ready` deltaP `-6.9746` edge `-0.205` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.2874` n `116` status `ready` deltaP `-1.5664` edge `0.0037` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.5239` n `92` status `ready` deltaP `-17.5499` edge `-0.3431` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
