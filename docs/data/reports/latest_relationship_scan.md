# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T23:37:33.931043+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8940`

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

- `news_risk_high->unknown_4h` score `790.442` n `39` status `ready` deltaP `4.1979` edge `65.8494` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `245.8006` n `39` status `ready` deltaP `-2.8312` edge `20.512` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.6612` n `33` status `ready` deltaP `8.8599` edge `19.7523` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.2356` n `33` status `ready` deltaP `3.2617` edge `16.3504` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.3292` n `39` status `ready` deltaP `40.4648` edge `0.3115` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0349` n `33` status `ready` deltaP `28.2662` edge `0.0875` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9152` n `39` status `ready` deltaP `23.1669` edge `0.0393` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3667` n `33` status `ready` deltaP `18.5144` edge `0.0921` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1632` n `39` status `ready` deltaP `18.7735` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0877` n `33` status `ready` deltaP `18.7625` edge `0.0368` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9078` n `33` status `ready` deltaP `15.0084` edge `0.0457` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4962` n `39` status `ready` deltaP `11.2883` edge `0.0215` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4283` n `39` status `ready` deltaP `10.4714` edge `0.0108` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1244` n `33` status `ready` deltaP `10.1488` edge `-0.005` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1107` n `33` status `ready` deltaP `1.2158` edge `0.0402` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3273` n `33` status `ready` deltaP `-0.0182` edge `0.0112` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5001` n `39` status `ready` deltaP `-6.8786` edge `0.0045` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5969` n `33` status `ready` deltaP `-3.4976` edge `0.0022` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.6543` n `39` status `ready` deltaP `11.3157` edge `0.0178` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
