# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T10:52:36.628939+00:00`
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

- `market_context_high->commodity_4h` score `0.0695` n `103` status `ready` deltaP `12.4408` edge `0.0238` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1915` n `103` status `ready` deltaP `2.0551` edge `0.0077` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.658` n `103` status `ready` deltaP `-0.7122` edge `-0.0043` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.7438` n `103` status `ready` deltaP `4.9387` edge `-0.001` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-0.9814` n `100` status `ready` deltaP `5.8411` edge `-0.0649` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.195` n `100` status `ready` deltaP `-0.9223` edge `-0.0023` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3323` n `103` status `ready` deltaP `-5.0187` edge `-0.0116` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5929` n `103` status `ready` deltaP `-2.3502` edge `-0.0587` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5937` n `103` status `ready` deltaP `-13.5878` edge `-0.01` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6264` n `103` status `ready` deltaP `-11.6185` edge `-0.0072` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6931` n `103` status `ready` deltaP `-3.9969` edge `-0.0672` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.5396` n `103` status `ready` deltaP `-15.8828` edge `-0.0773` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.8742` n `100` status `ready` deltaP `-16.1762` edge `-0.0629` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9455` n `103` status `ready` deltaP `-19.7579` edge `-0.1694` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0391` n `103` status `ready` deltaP `-5.6447` edge `-0.1725` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.6292` n `100` status `ready` deltaP `-8.2781` edge `-0.0441` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.973` n `103` status `ready` deltaP `-0.1643` edge `-0.1548` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.0883` n `100` status `ready` deltaP `-27.7755` edge `-1.0154` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-21.5683` n `100` status `ready` deltaP `-23.8411` edge `-1.3573` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
