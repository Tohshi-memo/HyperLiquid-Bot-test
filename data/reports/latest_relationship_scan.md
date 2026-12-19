# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T10:07:33.650207+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3797`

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

- `news_risk_high->unknown_4h` score `946.5338` n `39` status `ready` deltaP `7.3992` edge `78.8357` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `489.3185` n `36` status `ready` deltaP `6.0659` edge `40.7361` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.2929` n `37` status `ready` deltaP `6.3886` edge `21.251` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `191.555` n `39` status `ready` deltaP `-1.6264` edge `15.9835` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.1895` n `39` status `ready` deltaP `9.7843` edge `4.051` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.0583` n `36` status `ready` deltaP `16.0697` edge `0.3804` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7085` n `36` status `ready` deltaP `23.8783` edge `0.1042` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.4922` n `36` status `ready` deltaP `22.1307` edge `0.102` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2249` n `37` status `ready` deltaP `25.0769` edge `0.0393` maxDD `-0.6858`
- `market_context_high->crypto_major_24h` score `2.1745` n `36` status `ready` deltaP `15.8771` edge `0.1835` maxDD `-6.9842`
- `market_context_high->index_24h` score `1.8846` n `36` status `ready` deltaP `23.368` edge `0.0258` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3401` n `37` status `ready` deltaP `15.9209` edge `0.0273` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.021` n `39` status `ready` deltaP `16.4595` edge `0.0095` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9829` n `37` status `ready` deltaP `7.9351` edge `0.0613` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8834` n `39` status `ready` deltaP `23.0236` edge `-0.014` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7466` n `39` status `ready` deltaP `13.8954` edge `0.0042` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2335` n `39` status `ready` deltaP `8.0762` edge `0.0018` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.0466` n `36` status `ready` deltaP `11.8862` edge `-0.0163` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.1098` n `39` status `ready` deltaP `4.8859` edge `-0.0135` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.2316` n `37` status `ready` deltaP `-11.2187` edge `0.1187` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
