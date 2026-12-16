# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T10:37:33.049702+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `779.7355` n `39` status `ready` deltaP `2.2162` edge `64.9704` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `68.3487` n `39` status `ready` deltaP `-2.8312` edge `5.7243` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.8323` n `39` status `ready` deltaP `42.5481` edge `0.3621` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.8156` n `39` status `ready` deltaP `22.2522` edge `0.0371` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1221` n `39` status `ready` deltaP `18.4686` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8576` n `39` status `ready` deltaP `15.4042` edge `0.0404` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4789` n `39` status `ready` deltaP `11.669` edge `0.0093` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.4097` n `39` status `ready` deltaP `-5.681` edge `0.0081` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6973` n `39` status `ready` deltaP `-7.6271` edge `0.0001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7285` n `39` status `ready` deltaP `-1.7504` edge `-0.0011` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-0.9833` n `39` status `ready` deltaP `10.5535` edge `-0.0193` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.748` n `39` status `ready` deltaP `-5.6618` edge `-0.0357` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.8851` n `39` status `ready` deltaP `-15.24` edge `0.0033` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.1613` n `39` status `ready` deltaP `-9.4235` edge `-0.0926` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.2489` n `39` status `ready` deltaP `-17.8553` edge `0.0674` maxDD `-1.5283`
- `news_risk_high->equity_4h` score `-2.7859` n `39` status `ready` deltaP `-10.5965` edge `-0.0606` maxDD `-4.0731`
- `news_risk_high->fx_24h` score `-2.8161` n `39` status `ready` deltaP `-15.3713` edge `-0.0236` maxDD `-1.3545`
- `news_risk_high->crypto_alt_1h` score `-3.1796` n `39` status `ready` deltaP `-16.7051` edge `-0.0611` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.6338` n `39` status `ready` deltaP `-21.2555` edge `-0.097` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.0678` n `39` status `ready` deltaP `-38.8889` edge `0.249` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
