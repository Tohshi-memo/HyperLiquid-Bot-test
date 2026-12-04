# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T03:07:24.947143+00:00`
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

- `market_context_high->unknown_4h` score `214.9337` n `116` status `ready` deltaP `0.2576` edge `17.9161` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.7004` n `116` status `ready` deltaP `17.5108` edge `1.5032` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6859` n `116` status `ready` deltaP `37.7455` edge `0.2312` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.0335` n `116` status `ready` deltaP `8.926` edge `0.1296` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.3423` n `116` status `ready` deltaP `14.7761` edge `0.5507` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5399` n `116` status `ready` deltaP `14.1235` edge `0.0034` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.176` n `116` status `ready` deltaP `13.1045` edge `0.0062` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1687` n `116` status `ready` deltaP `22.1744` edge `0.0535` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.0203` n `116` status `ready` deltaP `4.933` edge `0.0215` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3523` n `116` status `ready` deltaP `1.6467` edge `0.0` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6493` n `116` status `ready` deltaP `-4.3413` edge `-0.0031` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.818` n `116` status `ready` deltaP `0.7433` edge `0.089` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.9007` n `116` status `ready` deltaP `-3.0751` edge `0.0396` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9148` n `116` status `ready` deltaP `-6.5197` edge `-0.0111` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1942` n `116` status `ready` deltaP `-3.887` edge `-0.0344` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.8751` n `116` status `ready` deltaP `-3.1118` edge `-0.0165` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.0061` n `116` status `ready` deltaP `-12.4947` edge `0.0009` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2187` n `116` status `ready` deltaP `-5.7403` edge `0.0093` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.673` n `116` status `ready` deltaP `-15.0231` edge `-0.0294` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5111` n `116` status `ready` deltaP `-0.9459` edge `-0.1864` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
