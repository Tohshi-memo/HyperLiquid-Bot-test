# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T07:52:27.415570+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7984`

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

- `market_context_high->commodity_24h` score `1.3811` n `92` status `ready` deltaP `24.4565` edge `0.0444` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3172` n `116` status `ready` deltaP `10.2313` edge `0.0008` maxDD `-0.2674`
- `market_context_high->index_24h` score `-0.0907` n `92` status `ready` deltaP `5.7065` edge `0.0071` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2296` n `116` status `ready` deltaP `6.5496` edge `-0.0021` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5021` n `116` status `ready` deltaP `-1.7964` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5929` n `116` status `ready` deltaP `-2.2455` edge `-0.0049` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6514` n `116` status `ready` deltaP `10.9651` edge `0.3205` maxDD `-24.836`
- `market_context_high->equity_1h` score `-0.8405` n `116` status `ready` deltaP `-0.4801` edge `-0.0115` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-0.8434` n `92` status `ready` deltaP `10.0619` edge `0.0045` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.8751` n `116` status `ready` deltaP `-5.9209` edge `-0.01` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-1.1263` n `116` status `ready` deltaP `0.8516` edge `0.0536` maxDD `-6.9605`
- `market_context_high->equity_24h` score `-1.4095` n `92` status `ready` deltaP `8.3107` edge `-0.1532` maxDD `-0.2397`
- `market_context_high->commodity_4h` score `-1.524` n `116` status `ready` deltaP `-12.5263` edge `0.0227` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5342` n `116` status `ready` deltaP `-4.6459` edge `0.0331` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.6763` n `116` status `ready` deltaP `-7.0069` edge `0.0066` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1352` n `116` status `ready` deltaP `-9.2305` edge `-0.0232` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5952` n `116` status `ready` deltaP `-6.9379` edge `-0.0301` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.4316` n `92` status `ready` deltaP `-6.9746` edge `-0.212` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.3755` n `116` status `ready` deltaP `-1.5664` edge `-0.0076` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.8857` n `92` status `ready` deltaP `-18.4179` edge `-0.3837` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
