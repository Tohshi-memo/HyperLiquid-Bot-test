# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T02:22:34.287590+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->fx_1h` score `-0.3802` n `121` status `ready` deltaP `2.2096` edge `-0.0019` maxDD `-0.5612`
- `market_context_high->metal_24h` score `-0.467` n `109` status `ready` deltaP `5.6177` edge `0.0231` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.7061` n `121` status `ready` deltaP `-4.1681` edge `-0.0081` maxDD `-1.0374`
- `market_context_high->commodity_4h` score `-0.8593` n `115` status `ready` deltaP `5.9916` edge `-0.0106` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-0.9551` n `115` status `ready` deltaP `6.6741` edge `0.0032` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.4109` n `121` status `ready` deltaP `-4.0122` edge `-0.0092` maxDD `-1.1966`
- `market_context_high->metal_4h` score `-1.7735` n `115` status `ready` deltaP `-1.7616` edge `-0.0103` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.7845` n `121` status `ready` deltaP `-11.2288` edge `-0.0122` maxDD `-0.9321`
- `market_context_high->index_4h` score `-2.1477` n `115` status `ready` deltaP `-10.0557` edge `-0.0082` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-3.0417` n `109` status `ready` deltaP `-4.1571` edge `-0.1259` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.1696` n `121` status `ready` deltaP `-8.528` edge `-0.1234` maxDD `-12.755`
- `market_context_high->equity_4h` score `-3.2533` n `115` status `ready` deltaP `-14.5109` edge `-0.1235` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8464` n `109` status `ready` deltaP `-1.1994` edge `-0.01` maxDD `-5.5361`
- `market_context_high->index_24h` score `-3.9423` n `109` status `ready` deltaP `-17.3723` edge `-0.0606` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.3596` n `115` status `ready` deltaP `1.4289` edge `-0.2266` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.1532` n `121` status `ready` deltaP `-18.3488` edge `-0.1179` maxDD `-9.8035`
- `market_context_high->crypto_major_1h` score `-6.2678` n `121` status `ready` deltaP `-11.8276` edge `-0.1543` maxDD `-14.8`
- `market_context_high->crypto_alt_4h` score `-6.3481` n `115` status `ready` deltaP `-1.5641` edge `-0.2099` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-16.718` n `109` status `ready` deltaP `-21.3892` edge `-0.7158` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.3981` n `109` status `ready` deltaP `-26.072` edge `-1.5457` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
