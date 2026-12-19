# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T09:22:49.369777+00:00`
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

- `news_risk_high->unknown_4h` score `937.7088` n `39` status `ready` deltaP `7.2467` edge `78.1013` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `482.9657` n `36` status `ready` deltaP `6.0659` edge `40.2067` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.4801` n `37` status `ready` deltaP `6.688` edge `21.2646` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `185.2022` n `39` status `ready` deltaP `-1.6264` edge `15.4541` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3767` n `39` status `ready` deltaP `10.0837` edge `4.0646` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.3091` n `36` status `ready` deltaP `16.0697` edge `0.4013` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7061` n `36` status `ready` deltaP `23.8783` edge `0.104` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.5078` n `36` status `ready` deltaP `22.1307` edge `0.1033` maxDD `-1.6814`
- `market_context_high->crypto_major_24h` score `2.4817` n `36` status `ready` deltaP `15.8771` edge `0.2091` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.2536` n `37` status `ready` deltaP `25.3763` edge `0.0397` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.8954` n `36` status `ready` deltaP `23.368` edge `0.0267` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.2958` n `37` status `ready` deltaP `15.4718` edge `0.0266` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.021` n `39` status `ready` deltaP `16.4595` edge `0.0095` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9379` n `37` status `ready` deltaP `7.4778` edge `0.0606` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8818` n `39` status `ready` deltaP `23.0236` edge `-0.0142` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.721` n `39` status `ready` deltaP `13.5906` edge `0.0041` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2094` n `39` status `ready` deltaP `7.6271` edge `0.0017` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.0767` n `36` status `ready` deltaP `11.3662` edge `-0.0167` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.139` n `39` status `ready` deltaP `4.4286` edge `-0.0142` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.2529` n `37` status `ready` deltaP `-11.5236` edge `0.118` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
