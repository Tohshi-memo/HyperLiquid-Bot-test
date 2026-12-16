# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T12:22:29.914563+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `news_risk_high->unknown_4h` score `782.6279` n `39` status `ready` deltaP `2.5211` edge `65.2094` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `220.2993` n `31` status `ready` deltaP `0.4878` edge `18.3742` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `73.8603` n `39` status `ready` deltaP `-2.8312` edge `6.1836` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7371` n `39` status `ready` deltaP `41.3328` edge `0.358` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.9598` n `39` status `ready` deltaP `23.3193` edge `0.042` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.7915` n `31` status `ready` deltaP `26.2072` edge `0.078` maxDD `-0.8425`
- `news_risk_high->fx_4h` score `1.1914` n `39` status `ready` deltaP `19.2308` edge `0.0057` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8914` n `39` status `ready` deltaP `15.7091` edge `0.0427` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.8853` n `31` status `ready` deltaP `17.6598` edge `0.0182` maxDD `-0.4615`
- `news_risk_high->metal_1h` score `0.4594` n `39` status `ready` deltaP `11.3696` edge `0.0088` maxDD `-0.056`
- `market_context_high->metal_1h` score `-0.0867` n `31` status `ready` deltaP `4.0081` edge `0.0152` maxDD `-0.243`
- `market_context_high->equity_1h` score `-0.3541` n `31` status `ready` deltaP `-0.8644` edge `0.0154` maxDD `-0.798`
- `news_risk_high->commodity_1h` score `-0.4214` n `39` status `ready` deltaP `-5.8307` edge `0.0076` maxDD `-0.1536`
- `market_context_high->crypto_major_1h` score `-0.5822` n `31` status `ready` deltaP `1.1638` edge `0.0116` maxDD `-2.4297`
- `news_risk_high->crypto_major_4h` score `-0.6056` n `39` status `ready` deltaP `11.6206` edge `0.022` maxDD `-10.1694`
- `news_risk_high->fx_1h` score `-0.6451` n `39` status `ready` deltaP `-6.7289` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7249` n `39` status `ready` deltaP `-1.7504` edge `-0.0008` maxDD `-0.1687`
- `market_context_high->index_1h` score `-0.8615` n `31` status `ready` deltaP `-2.7429` edge `0.0019` maxDD `-0.0993`
- `market_context_high->fx_1h` score `-1.4019` n `31` status `ready` deltaP `-9.0448` edge `-0.0105` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.724` n `39` status `ready` deltaP `-5.6618` edge `-0.0337` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
