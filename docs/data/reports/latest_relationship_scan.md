# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T15:22:30.152556+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `7027`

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

- `news_risk_high->unknown_4h` score `820.1343` n `44` status `ready` deltaP `8.1208` edge `68.2976` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `226.2074` n `39` status `ready` deltaP `-1.6264` edge `18.8712` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `192.7624` n `36` status `ready` deltaP `8.2668` edge `16.0276` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `40.2186` n `46` status `ready` deltaP `9.1122` edge `3.3079` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.1665` n `44` status `ready` deltaP `19.0688` edge `0.0047` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.959` n `39` status `ready` deltaP `24.2368` edge `-0.0124` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `0.9068` n `36` status `ready` deltaP `10.0632` edge `0.0255` maxDD `-0.3616`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `market_context_high->crypto_alt_1h` score `0.5794` n `36` status `ready` deltaP `16.2176` edge `-0.0072` maxDD `-0.7979`
- `news_risk_high->metal_4h` score `0.5099` n `44` status `ready` deltaP `10.1303` edge `0.0091` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2006` n `44` status `ready` deltaP `10.449` edge `-0.0108` maxDD `-0.3182`
- `news_risk_high->fx_1h` score `-0.6234` n `46` status `ready` deltaP `-6.2223` edge `0.0002` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-1.3258` n `36` status `ready` deltaP `-8.0339` edge `-0.0102` maxDD `-0.4049`
- `news_risk_high->index_1h` score `-1.6177` n `46` status `ready` deltaP `-11.9891` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.7481` n `36` status `ready` deltaP `-11.7099` edge `-0.011` maxDD `-0.5285`
- `market_context_high->equity_1h` score `-1.7803` n `36` status `ready` deltaP `-5.8383` edge `-0.0578` maxDD `-1.7978`
- `market_context_high->index_1h` score `-1.9748` n `36` status `ready` deltaP `-17.1823` edge `-0.0094` maxDD `-0.2493`
- `news_risk_high->commodity_1h` score `-2.0029` n `46` status `ready` deltaP `-16.2653` edge `-0.0057` maxDD `-0.222`
- `news_risk_high->equity_1h` score `-2.7935` n `46` status `ready` deltaP `-12.36` edge `-0.0783` maxDD `-1.7673`
- `news_risk_high->fx_24h` score `-2.8604` n `39` status `ready` deltaP `-15.2958` edge `-0.0278` maxDD `-1.3545`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
