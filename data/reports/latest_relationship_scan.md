# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T05:52:25.014899+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `11195`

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

- `market_context_high->metal_24h` score `-0.145` n `140` status `ready` deltaP `7.8757` edge `0.0432` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3435` n `140` status `ready` deltaP `4.4483` edge `0.005` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5028` n `140` status `ready` deltaP `1.3473` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5282` n `140` status `ready` deltaP `9.314` edge `0.0011` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.676` n `140` status `ready` deltaP `-0.4491` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9121` n `140` status `ready` deltaP `1.3644` edge `0.0073` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9434` n `140` status `ready` deltaP `-0.8555` edge `-0.0087` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2048` n `140` status `ready` deltaP `-7.0896` edge `0.0005` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.3038` n `140` status `ready` deltaP `-2.6022` edge `0.0023` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6669` n `140` status `ready` deltaP `-0.1816` edge `-0.0034` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.7895` n `140` status `ready` deltaP `-10.5088` edge `-0.0303` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9485` n `140` status `ready` deltaP `-5.2866` edge `-0.0291` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5857` n `140` status `ready` deltaP `2.5125` edge `-0.1691` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6612` n `140` status `ready` deltaP `1.6102` edge `-0.1287` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8678` n `140` status `ready` deltaP `-0.9272` edge `-0.0143` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-4.0344` n `140` status `ready` deltaP `-1.7146` edge `0.0239` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.8627` n `140` status `ready` deltaP `-7.1771` edge `-0.0906` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0396` n `140` status `ready` deltaP `-5.1498` edge `-0.1044` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.7131` n `140` status `ready` deltaP `-6.7151` edge `-0.1164` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.9396` n `140` status `ready` deltaP `-16.3469` edge `-0.9627` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
