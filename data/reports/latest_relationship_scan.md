# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T12:07:35.947234+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8472`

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

- `market_context_high->commodity_1h` score `-0.2085` n `100` status `ready` deltaP `1.8024` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3409` n `93` status `ready` deltaP `6.0828` edge `0.0167` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5806` n `100` status `ready` deltaP `-0.2994` edge `-0.0037` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8926` n `93` status `ready` deltaP `2.4079` edge `-0.0032` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.3212` n `93` status `ready` deltaP `-9.4282` edge `-0.0044` maxDD `-0.5035`
- `market_context_high->crypto_alt_1h` score `-1.3609` n `100` status `ready` deltaP `-2.1497` edge `-0.0578` maxDD `-4.8541`
- `market_context_high->index_1h` score `-1.6172` n `100` status `ready` deltaP `-11.6467` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.2891` n `93` status `ready` deltaP `-8.5218` edge `-0.0082` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5512` n `100` status `ready` deltaP `-2.7485` edge `-0.0637` maxDD `-7.1131`
- `market_context_high->equity_4h` score `-3.2592` n `93` status `ready` deltaP `-16.7946` edge `-0.111` maxDD `-7.5901`
- `market_context_high->equity_1h` score `-3.2729` n `100` status `ready` deltaP `-14.7425` edge `-0.0659` maxDD `-3.3514`
- `market_context_high->crypto_alt_4h` score `-3.9301` n `93` status `ready` deltaP `-5.2878` edge `-0.2009` maxDD `-15.4165`
- `market_context_high->crypto_major_4h` score `-6.9239` n `93` status `ready` deltaP `-2.5112` edge `-0.2184` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1654` n `100` status `ready` deltaP `4.7066` edge `-4.6156` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-165.5882` n `93` status `ready` deltaP `-13.9654` edge `-13.6317` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `369.5655` n `28` status `thin_sample` deltaP `11.1498` edge `32.9298` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `77.105` n `14` status `thin_sample` deltaP `-1.5873` edge `13.7889` maxDD `-0.4319`
- `market_context_high->equity_24h` score `9.1074` n `14` status `thin_sample` deltaP `27.2321` edge `1.4556` maxDD `-0.5321`
- `market_context_high->crypto_alt_24h` score `6.4124` n `14` status `thin_sample` deltaP `28.249` edge `0.9766` maxDD `-1.2544`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
