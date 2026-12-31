# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T04:37:30.061593+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12751`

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

- `risk_on_high->unknown_24h` score `413.7382` n `54` status `ready` deltaP `0.8681` edge `34.4724` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `413.7382` n `54` status `ready` deltaP `0.8681` edge `34.4724` maxDD `0.0`
- `news_risk_high->unknown_24h` score `381.9922` n `78` status `ready` deltaP `0.8681` edge `31.8269` maxDD `0.0`
- `market_context_high->unknown_24h` score `313.1878` n `229` status `ready` deltaP `0.8681` edge `26.0932` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.0934` n `54` status `ready` deltaP `6.4024` edge `10.2151` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.0934` n `54` status `ready` deltaP `6.4024` edge `10.2151` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.3291` n `239` status `ready` deltaP `2.2183` edge `4.5299` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.812` n `83` status `ready` deltaP `-5.804` edge `2.9673` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.3265` n `54` status `ready` deltaP `53.993` edge `0.0972` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.3265` n `54` status `ready` deltaP `53.993` edge `0.0972` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.0068` n `78` status `ready` deltaP `41.2393` edge `0.1834` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0581` n `78` status `ready` deltaP `15.5449` edge `0.3903` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.9076` n `78` status `ready` deltaP `27.0966` edge `0.2922` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.246` n `54` status `ready` deltaP `19.2355` edge `0.0117` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.246` n `54` status `ready` deltaP `19.2355` edge `0.0117` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9079` n `83` status `ready` deltaP `16.4671` edge `0.0101` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5486` n `83` status `ready` deltaP `12.8147` edge `0.0085` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2929` n `83` status `ready` deltaP `9.6205` edge `0.001` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2087` n `83` status `ready` deltaP `13.4568` edge `0.0` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `0.0012` n `54` status `ready` deltaP `6.6977` edge `0.0029` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
