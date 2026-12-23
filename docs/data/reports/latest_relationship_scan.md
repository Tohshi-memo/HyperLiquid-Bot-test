# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T15:37:30.837306+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10096`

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

- `market_context_high->fx_1h` score `-0.2889` n `118` status `ready` deltaP `2.8443` edge `-0.0011` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.4237` n `104` status `ready` deltaP `5.2617` edge `0.0155` maxDD `-3.392`
- `market_context_high->commodity_4h` score `-0.7827` n `116` status `ready` deltaP `4.0054` edge `-0.0153` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9269` n `118` status `ready` deltaP `-6.1301` edge `-0.016` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.311` n `118` status `ready` deltaP `-2.9433` edge `-0.008` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6508` n `116` status `ready` deltaP `-13.5513` edge `-0.0136` maxDD `-0.9491`
- `market_context_high->commodity_24h` score `-1.7317` n `104` status `ready` deltaP `-2.3771` edge `-0.1063` maxDD `-2.3222`
- `market_context_high->index_1h` score `-1.9853` n `118` status `ready` deltaP `-11.8644` edge `-0.0115` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.4857` n `104` status `ready` deltaP `-16.7201` edge `-0.0551` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-2.5047` n `104` status `ready` deltaP `-1.7361` edge `-0.0151` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5219` n `116` status `ready` deltaP `-6.9018` edge `-0.0302` maxDD `-2.3824`
- `market_context_high->equity_4h` score `-4.2613` n `116` status `ready` deltaP `-18.1139` edge `-0.1651` maxDD `-12.8366`
- `market_context_high->crypto_major_4h` score `-4.3917` n `116` status `ready` deltaP `-1.4824` edge `-0.2458` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1669` n `118` status `ready` deltaP `-17.9996` edge `-0.1131` maxDD `-10.465`
- `market_context_high->crypto_alt_1h` score `-5.9365` n `118` status `ready` deltaP `-12.2145` edge `-0.1465` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.1702` n `118` status `ready` deltaP `-14.0592` edge `-0.1809` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.7206` n `116` status `ready` deltaP `-5.8347` edge `-0.2531` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.7354` n `104` status `ready` deltaP `-17.7083` edge `-0.5953` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-40.9015` n `104` status `ready` deltaP `-29.8211` edge `-1.8012` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
