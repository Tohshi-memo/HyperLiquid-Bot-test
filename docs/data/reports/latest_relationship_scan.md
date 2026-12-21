# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T11:07:34.410554+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8938`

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

- `market_context_high->commodity_4h` score `0.0489` n `103` status `ready` deltaP `12.2883` edge `0.0231` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1938` n `103` status `ready` deltaP `2.0551` edge `0.0074` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6657` n `103` status `ready` deltaP `-0.8619` edge `-0.0043` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.7525` n `103` status `ready` deltaP `4.7863` edge `-0.0011` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-0.9997` n `100` status `ready` deltaP `5.6684` edge `-0.0661` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.1788` n `100` status `ready` deltaP `-0.7496` edge `-0.0021` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3212` n `103` status `ready` deltaP `-4.8662` edge `-0.0112` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.582` n `103` status `ready` deltaP `-2.2005` edge `-0.0583` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.6024` n `103` status `ready` deltaP `-13.7402` edge `-0.0101` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6396` n `103` status `ready` deltaP `-11.7682` edge `-0.0073` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6751` n `103` status `ready` deltaP `-3.8472` edge `-0.0667` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4032` n `103` status `ready` deltaP `-14.2404` edge `-0.0768` maxDD `-3.616`
- `market_context_high->index_24h` score `-3.8952` n `100` status `ready` deltaP `-16.3489` edge `-0.0635` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9213` n `103` status `ready` deltaP `-19.6054` edge `-0.1682` maxDD `-8.306`
- `market_context_high->crypto_alt_4h` score `-4.0258` n `103` status `ready` deltaP `-5.6447` edge `-0.1708` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.6118` n `100` status `ready` deltaP `-8.1054` edge `-0.0438` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.9296` n `103` status `ready` deltaP `-0.0118` edge `-0.1522` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.0388` n `100` status `ready` deltaP `-27.9482` edge `-1.0115` maxDD `-25.0998`
- `market_context_high->crypto_major_24h` score `-21.5862` n `100` status `ready` deltaP `-23.8411` edge `-1.3596` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
