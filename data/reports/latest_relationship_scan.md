# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T02:52:27.711013+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7334`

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

- `market_context_high->unknown_4h` score `217.0181` n `116` status `ready` deltaP `0.2576` edge `18.0898` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6931` n `116` status `ready` deltaP `37.7455` edge `0.2318` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.6544` n `116` status `ready` deltaP `17.5108` edge `1.4973` maxDD `-63.3858`
- `market_context_high->equity_24h` score `2.0071` n `116` status `ready` deltaP `8.926` edge `0.1274` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.3102` n `116` status `ready` deltaP `14.6236` edge `0.5476` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5399` n `116` status `ready` deltaP `14.1235` edge `0.0034` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1753` n `116` status `ready` deltaP `13.1045` edge `0.0061` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1702` n `116` status `ready` deltaP `22.1744` edge `0.0537` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.0016` n `116` status `ready` deltaP `4.7594` edge `0.0211` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3538` n `116` status `ready` deltaP `1.6467` edge `-0.0002` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6602` n `116` status `ready` deltaP `-4.491` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8336` n `116` status `ready` deltaP `0.5936` edge `0.088` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.911` n `116` status `ready` deltaP `-3.2275` edge `0.0393` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9265` n `116` status `ready` deltaP `-6.6694` edge `-0.0116` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2348` n `116` status `ready` deltaP `-4.0367` edge `-0.0386` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.9229` n `116` status `ready` deltaP `-3.2643` edge `-0.0216` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.018` n `116` status `ready` deltaP `-12.6472` edge `0.0004` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2328` n `116` status `ready` deltaP `-5.89` edge `0.0085` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6984` n `116` status `ready` deltaP `-15.1756` edge `-0.0305` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5358` n `116` status `ready` deltaP `-1.1195` edge `-0.1873` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
