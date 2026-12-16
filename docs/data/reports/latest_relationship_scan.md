# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T11:52:30.693091+00:00`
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

- `news_risk_high->unknown_4h` score `782.6121` n `39` status `ready` deltaP `2.3687` edge `65.2091` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `233.1755` n `30` status `ready` deltaP `-0.1996` edge `19.4518` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `72.3027` n `39` status `ready` deltaP `-2.8312` edge `6.0538` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7629` n `39` status `ready` deltaP `41.68` edge `0.359` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0439` n `30` status `ready` deltaP `28.2734` edge `0.0882` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9222` n `39` status `ready` deltaP `23.0144` edge `0.0409` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1756` n `39` status `ready` deltaP `19.0784` edge `0.0054` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.893` n `39` status `ready` deltaP `15.7091` edge `0.0429` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.8097` n `30` status `ready` deltaP `16.6267` edge `0.0154` maxDD `-0.4615`
- `news_risk_high->metal_1h` score `0.468` n `39` status `ready` deltaP `11.5193` edge `0.0089` maxDD `-0.056`
- `market_context_high->metal_1h` score `-0.1807` n `30` status `ready` deltaP `2.5449` edge `0.0129` maxDD `-0.243`
- `market_context_high->equity_1h` score `-0.4062` n `30` status `ready` deltaP `-2.5848` edge `0.0043` maxDD `-0.798`
- `news_risk_high->commodity_1h` score `-0.412` n `39` status `ready` deltaP `-5.681` edge `0.0078` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6622` n `39` status `ready` deltaP `-7.0283` edge `0.0006` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.7245` n `39` status `ready` deltaP `11.3157` edge `0.0088` maxDD `-10.1694`
- `news_risk_high->index_1h` score `-0.7273` n `39` status `ready` deltaP `-1.7504` edge `-0.001` maxDD `-0.1687`
- `market_context_high->crypto_major_1h` score `-0.836` n `30` status `ready` deltaP `-0.5988` edge `0.0022` maxDD `-2.4297`
- `market_context_high->index_1h` score `-1.0174` n `30` status `ready` deltaP `-4.5709` edge `0.0011` maxDD `-0.0993`
- `market_context_high->fx_1h` score `-1.2391` n `30` status `ready` deltaP `-8.0539` edge `-0.0086` maxDD `-0.277`
- `news_risk_high->equity_1h` score `-1.7504` n `39` status `ready` deltaP `-5.6618` edge `-0.0359` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
