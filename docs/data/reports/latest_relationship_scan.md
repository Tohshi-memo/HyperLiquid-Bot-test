# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T06:07:54.893902+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9212`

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

- `market_context_high->commodity_24h` score `0.0648` n `85` status `ready` deltaP `16.2491` edge `-0.0223` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0139` n `103` status `ready` deltaP `12.1359` edge `0.0212` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2195` n `103` status `ready` deltaP `1.606` edge `0.0071` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6322` n `103` status `ready` deltaP `-0.4128` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6391` n `103` status `ready` deltaP `-1.0072` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8245` n `103` status `ready` deltaP `3.5668` edge `-0.0022` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.9371` n `85` status `ready` deltaP `-0.1138` edge `0.0138` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3845` n `103` status `ready` deltaP `-5.9333` edge `-0.0122` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4679` n `103` status `ready` deltaP `-11.4536` edge `-0.0081` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5881` n `103` status `ready` deltaP `-11.1694` edge `-0.007` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6303` n `103` status `ready` deltaP `-2.6496` edge `-0.0615` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7003` n `103` status `ready` deltaP `-3.8472` edge `-0.0688` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-3.2881` n `85` status `ready` deltaP `-5.7361` edge `-0.0368` maxDD `-3.251`
- `market_context_high->equity_1h` score `-3.4808` n `103` status `ready` deltaP `-15.4337` edge `-0.0754` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.6674` n `103` status `ready` deltaP `-17.4713` edge `-0.149` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0593` n `103` status `ready` deltaP `-5.6447` edge `-0.1751` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.356` n `85` status `ready` deltaP `-22.424` edge `-0.0614` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8676` n `103` status `ready` deltaP `0.5979` edge `-0.1511` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.3896` n `85` status `ready` deltaP `-34.7293` edge `-1.0565` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-16.6692` n `85` status `ready` deltaP `-19.6058` edge `-1.1001` maxDD `-59.835`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
