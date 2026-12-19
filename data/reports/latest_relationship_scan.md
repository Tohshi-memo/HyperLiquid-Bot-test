# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T14:37:29.393521+00:00`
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

- `news_risk_high->unknown_4h` score `899.2176` n `41` status `ready` deltaP `7.6219` edge `74.8912` maxDD `-0.2439`
- `market_context_high->unknown_1h` score `274.3288` n `36` status `ready` deltaP `8.2668` edge `22.8248` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.4274` n `39` status `ready` deltaP `-1.6264` edge `17.8062` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `88.0356` n `30` status `ready` deltaP `-5.061` edge `7.4195` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `35.5722` n `46` status `ready` deltaP `9.1122` edge `2.9207` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.0044` n `41` status `ready` deltaP `17.0732` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9331` n `39` status `ready` deltaP `23.8902` edge `-0.0134` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `0.8506` n `41` status `ready` deltaP `14.3293` edge `0.0095` maxDD `-0.0649`
- `market_context_high->commodity_1h` score `0.8203` n `36` status `ready` deltaP `15.3194` edge `0.0248` maxDD `-0.4077`
- `news_risk_high->metal_1h` score `0.7543` n `46` status `ready` deltaP `12.8938` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.7002` n `30` status `ready` deltaP `2.5711` edge `0.0735` maxDD `-0.2499`
- `market_context_high->crypto_alt_1h` score `0.6074` n `36` status `ready` deltaP `16.2176` edge `-0.0036` maxDD `-0.7979`
- `market_context_high->equity_4h` score `0.3352` n `30` status `ready` deltaP `-12.3069` edge `0.1885` maxDD `-1.0785`
- `news_risk_high->commodity_4h` score `0.0545` n `41` status `ready` deltaP `7.7744` edge `-0.0117` maxDD `-0.3182`
- `market_context_high->fx_4h` score `-0.2663` n `30` status `ready` deltaP `3.0082` edge `-0.0073` maxDD `-0.4183`
- `news_risk_high->fx_1h` score `-0.6157` n `46` status `ready` deltaP `-6.0726` edge `0.0002` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.7764` n `30` status `ready` deltaP `-10.4777` edge `0.0221` maxDD `-0.1431`
- `market_context_high->metal_4h` score `-1.2948` n `30` status `ready` deltaP `-7.2967` edge `-0.0254` maxDD `-1.0417`
- `market_context_high->fx_1h` score `-1.5373` n `36` status `ready` deltaP `-10.662` edge `-0.0103` maxDD `-0.4049`
- `news_risk_high->index_1h` score `-1.6177` n `46` status `ready` deltaP `-11.9891` edge `-0.0067` maxDD `-0.1878`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
