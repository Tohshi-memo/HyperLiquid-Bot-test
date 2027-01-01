# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T08:52:28.862921+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10698`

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

- `risk_on_high->unknown_24h` score `517.3378` n `54` status `ready` deltaP `0.8681` edge `43.1057` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `517.3378` n `54` status `ready` deltaP `0.8681` edge `43.1057` maxDD `0.0`
- `news_risk_high->unknown_24h` score `501.8782` n `60` status `ready` deltaP `0.8681` edge `41.8174` maxDD `0.0`
- `market_context_high->unknown_24h` score `384.6886` n `235` status `ready` deltaP `0.8681` edge `32.0516` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.5122` n `54` status `ready` deltaP `5.4878` edge `14.0061` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.5122` n `54` status `ready` deltaP `5.4878` edge `14.0061` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.1302` n `235` status `ready` deltaP `1.2325` edge `8.2699` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `83.1278` n `60` status `ready` deltaP `3.8211` edge `6.9111` maxDD `-0.4075`
- `news_risk_high->unknown_1h` score `45.4988` n `60` status `ready` deltaP `-9.9901` edge `3.8797` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.5242` n `54` status `ready` deltaP `-6.8419` edge `3.1163` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.5242` n `54` status `ready` deltaP `-6.8419` edge `3.1163` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.7134` n `235` status `ready` deltaP `1.0383` edge `2.4962` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1598` n `54` status `ready` deltaP `61.9791` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1598` n `54` status `ready` deltaP `61.9791` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `6.1283` n `60` status `ready` deltaP `34.8958` edge `0.3228` maxDD `-1.2467`
- `news_risk_high->metal_24h` score `3.6455` n `60` status `ready` deltaP `35.1736` edge `0.1104` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7739` n `60` status `ready` deltaP `16.3673` edge `0.0137` maxDD `-0.221`
- `news_risk_high->index_1h` score `0.3645` n `60` status `ready` deltaP `8.9521` edge `0.0042` maxDD `-0.0389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
