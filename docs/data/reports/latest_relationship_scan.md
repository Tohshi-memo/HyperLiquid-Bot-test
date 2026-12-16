# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T11:37:30.922890+00:00`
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

- `news_risk_high->unknown_4h` score `782.6589` n `39` status `ready` deltaP `2.3687` edge `65.213` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `71.5191` n `39` status `ready` deltaP `-2.8312` edge `5.9885` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7759` n `39` status `ready` deltaP `41.8537` edge `0.3595` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.9016` n `39` status `ready` deltaP `22.862` edge `0.0402` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1622` n `39` status `ready` deltaP `18.9259` edge `0.0053` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8914` n `39` status `ready` deltaP `15.7091` edge `0.0427` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4695` n `39` status `ready` deltaP `11.5193` edge `0.0091` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.4113` n `39` status `ready` deltaP `-5.681` edge `0.0079` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6716` n `39` status `ready` deltaP `-7.178` edge `0.0004` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7273` n `39` status `ready` deltaP `-1.7504` edge `-0.001` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-0.7854` n `39` status `ready` deltaP `11.1633` edge `0.002` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.7504` n `39` status `ready` deltaP `-5.6618` edge `-0.0359` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.8573` n `39` status `ready` deltaP `-15.0876` edge `0.0046` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.1776` n `39` status `ready` deltaP `-9.5732` edge `-0.0937` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.1789` n `39` status `ready` deltaP `-17.1608` edge `0.0686` maxDD `-1.5283`
- `news_risk_high->equity_4h` score `-2.5393` n `39` status `ready` deltaP `-10.1392` edge `-0.0431` maxDD `-4.0731`
- `news_risk_high->fx_24h` score `-2.836` n `39` status `ready` deltaP `-15.5449` edge `-0.0241` maxDD `-1.3545`
- `news_risk_high->crypto_alt_1h` score `-3.2252` n `39` status `ready` deltaP `-17.0045` edge `-0.0629` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.429` n `39` status `ready` deltaP `-20.6457` edge `-0.084` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.0222` n `39` status `ready` deltaP `-38.8889` edge `0.2528` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
