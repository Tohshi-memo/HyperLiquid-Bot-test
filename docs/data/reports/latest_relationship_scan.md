# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T15:22:38.786236+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10086`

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

- `market_context_high->fx_1h` score `-0.3009` n `118` status `ready` deltaP `2.6946` edge `-0.0011` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3861` n `103` status `ready` deltaP `5.5269` edge `0.0158` maxDD `-3.1717`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.7937` n `116` status `ready` deltaP `3.853` edge `-0.0157` maxDD `-1.2732`
- `market_context_high->commodity_1h` score `-0.9184` n `118` status `ready` deltaP `-5.9804` edge `-0.0159` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3086` n `118` status `ready` deltaP `-2.9433` edge `-0.0078` maxDD `-1.1966`
- `market_context_high->commodity_24h` score `-1.657` n `103` status `ready` deltaP `-1.9907` edge `-0.0993` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6595` n `116` status `ready` deltaP `-13.7037` edge `-0.0137` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9721` n `118` status `ready` deltaP `-11.7147` edge `-0.0114` maxDD `-0.9877`
- `market_context_high->fx_24h` score `-2.481` n `103` status `ready` deltaP `-1.372` edge `-0.0145` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5219` n `116` status `ready` deltaP `-6.9018` edge `-0.0302` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.5234` n `103` status `ready` deltaP `-17.2802` edge `-0.0562` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2697` n `116` status `ready` deltaP `-18.1139` edge `-0.165` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.3971` n `116` status `ready` deltaP `-1.4824` edge `-0.2465` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1524` n `118` status `ready` deltaP `-17.8499` edge `-0.1118` maxDD `-10.5518`
- `market_context_high->crypto_alt_1h` score `-5.9077` n `118` status `ready` deltaP `-12.0648` edge `-0.1451` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.1414` n `118` status `ready` deltaP `-13.9095` edge `-0.1795` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.7134` n `116` status `ready` deltaP `-5.8347` edge `-0.2525` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.82` n `103` status `ready` deltaP `-18.3151` edge `-0.6021` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.2674` n `103` status `ready` deltaP `-30.6146` edge `-1.8264` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
