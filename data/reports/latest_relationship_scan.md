# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T00:22:35.275537+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9396`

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

- `market_context_high->commodity_24h` score `0.5756` n `62` status `ready` deltaP `18.4339` edge `0.0107` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.0562` n `100` status `ready` deltaP `11.1524` edge `0.0194` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.274` n `103` status `ready` deltaP `0.7078` edge `0.0061` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5972` n `103` status `ready` deltaP `0.0363` edge `-0.0015` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7038` n `103` status `ready` deltaP `-1.7557` edge `-0.0039` maxDD `-0.4438`
- `market_context_high->fx_24h` score `-0.7185` n `62` status `ready` deltaP `5.821` edge `-0.0217` maxDD `-1.1583`
- `market_context_high->fx_4h` score `-0.868` n `100` status `ready` deltaP `2.9695` edge `-0.0038` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3832` n `100` status `ready` deltaP `-10.2866` edge `-0.0057` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5198` n `103` status `ready` deltaP `-10.4209` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.7129` n `103` status `ready` deltaP `-3.2484` edge `-0.0681` maxDD `-6.388`
- `market_context_high->metal_24h` score `-1.9952` n `62` status `ready` deltaP `-13.2492` edge `0.0132` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-2.1281` n `100` status `ready` deltaP `-6.1341` edge `-0.0107` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.7735` n `103` status `ready` deltaP `-4.1466` edge `-0.0729` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0307` n `62` status `ready` deltaP `-29.155` edge `-0.0467` maxDD `-1.1317`
- `market_context_high->equity_1h` score `-3.2459` n `103` status `ready` deltaP `-13.9367` edge `-0.0658` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4932` n `100` status `ready` deltaP `-17.4207` edge `-0.127` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0204` n `100` status `ready` deltaP `-5.2195` edge `-0.1779` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.8945` n `100` status `ready` deltaP `0.9512` edge `-0.1557` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-9.7546` n `62` status `ready` deltaP `-9.2142` edge `-0.7287` maxDD `-31.8371`
- `market_context_high->equity_24h` score `-13.4277` n `62` status `ready` deltaP `-43.2192` edge `-0.9692` maxDD `-20.8009`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
