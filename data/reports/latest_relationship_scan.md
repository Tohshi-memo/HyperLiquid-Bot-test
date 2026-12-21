# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T02:22:31.201147+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9274`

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

- `market_context_high->commodity_4h` score `0.0783` n `103` status `ready` deltaP `12.8208` edge `0.022` maxDD `-0.4094`
- `market_context_high->commodity_24h` score `0.076` n `70` status `ready` deltaP `14.5448` edge `-0.0066` maxDD `-1.45`
- `market_context_high->commodity_1h` score `-0.2756` n `103` status `ready` deltaP `0.7078` edge `0.0059` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6252` n `103` status `ready` deltaP `-0.2631` edge `-0.0031` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7565` n `103` status `ready` deltaP `-2.3545` edge `-0.0043` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.923` n `103` status `ready` deltaP `1.9728` edge `-0.0042` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3685` n `103` status `ready` deltaP `-5.6997` edge `-0.0117` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.3943` n `103` status `ready` deltaP `-10.3072` edge `-0.0063` maxDD `-0.6326`
- `market_context_high->metal_24h` score `-1.424` n `70` status `ready` deltaP `-7.3551` edge `0.0215` maxDD `-2.2908`
- `market_context_high->index_1h` score `-1.4803` n `103` status `ready` deltaP `-9.9718` edge `-0.006` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6514` n `103` status `ready` deltaP `-2.6496` edge `-0.0642` maxDD `-6.388`
- `market_context_high->fx_24h` score `-1.7142` n `70` status `ready` deltaP `-0.0074` edge `-0.0264` maxDD `-1.6451`
- `market_context_high->crypto_major_1h` score `-2.7375` n `103` status `ready` deltaP `-3.8472` edge `-0.0719` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2363` n `103` status `ready` deltaP `-13.787` edge `-0.066` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.3165` n `70` status `ready` deltaP `-32.191` edge `-0.0585` maxDD `-1.5005`
- `market_context_high->equity_4h` score `-3.477` n `103` status `ready` deltaP `-16.7782` edge `-0.1292` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0662` n `103` status `ready` deltaP `-5.4159` edge `-0.1775` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.0883` n `103` status `ready` deltaP `-0.5408` edge `-0.1619` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-12.9601` n `70` status `ready` deltaP `-13.5554` edge `-0.9145` maxDD `-44.8677`
- `market_context_high->equity_24h` score `-15.0758` n `70` status `ready` deltaP `-45.5046` edge `-1.0774` maxDD `-25.1628`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
