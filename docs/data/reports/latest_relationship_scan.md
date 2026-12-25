# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T05:07:32.879902+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10826`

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

- `market_context_high->metal_24h` score `-0.151` n `140` status `ready` deltaP `7.8757` edge `0.0427` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3309` n `140` status `ready` deltaP `4.6765` edge `0.0051` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.506` n `140` status `ready` deltaP `1.2706` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5243` n `140` status `ready` deltaP `9.314` edge `0.0016` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6449` n `140` status `ready` deltaP `-0.0747` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8963` n `140` status `ready` deltaP `1.6688` edge `0.0073` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9322` n `140` status `ready` deltaP `-0.6407` edge `-0.0087` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2301` n `140` status `ready` deltaP `-7.5462` edge `0.0003` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.3434` n `140` status `ready` deltaP `-3.1221` edge `0.0007` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6924` n `140` status `ready` deltaP `-0.486` edge `-0.0035` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.8288` n `140` status `ready` deltaP `-10.9654` edge `-0.0323` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9338` n `140` status `ready` deltaP `-5.2072` edge `-0.0284` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.555` n `140` status `ready` deltaP `2.8169` edge `-0.1672` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6305` n `140` status `ready` deltaP `1.9146` edge `-0.1268` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8516` n `140` status `ready` deltaP `-0.7539` edge `-0.0141` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-4.1529` n `140` status `ready` deltaP `-1.7146` edge `0.0087` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.8123` n `140` status `ready` deltaP `-6.8023` edge `-0.0889` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0568` n `140` status `ready` deltaP `-5.1498` edge `-0.1066` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.6696` n `140` status `ready` deltaP `-6.4862` edge `-0.1143` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.0574` n `140` status `ready` deltaP `-16.3469` edge `-0.9778` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
