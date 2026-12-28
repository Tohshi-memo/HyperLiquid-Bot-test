# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T01:22:30.483274+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12273`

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

- `news_risk_high->unknown_24h` score `792.6624` n `74` status `ready` deltaP `2.4306` edge `66.039` maxDD `0.0`
- `risk_on_high->unknown_4h` score `289.7834` n `41` status `ready` deltaP `11.4329` edge `24.0724` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `289.7834` n `41` status `ready` deltaP `11.4329` edge `24.0724` maxDD `0.0`
- `market_context_high->unknown_24h` score `254.552` n `87` status `ready` deltaP `1.2812` edge `21.2085` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `119.7883` n `167` status `ready` deltaP `6.0437` edge `9.951` maxDD `-0.3812`
- `market_context_high->equity_24h` score `4.8507` n `87` status `ready` deltaP `25.88` edge `0.4818` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.407` n `74` status `ready` deltaP `-3.6575` edge `0.3359` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.3404` n `87` status `ready` deltaP `31.4177` edge `0.0386` maxDD `-1.2412`
- `market_context_high->crypto_major_24h` score `1.384` n `87` status `ready` deltaP `9.5666` edge `0.1719` maxDD `-5.9611`
- `market_context_high->metal_24h` score `1.1001` n `87` status `ready` deltaP `13.5117` edge `0.0756` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.0526` n `74` status `ready` deltaP `19.1002` edge `0.0036` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8056` n `74` status `ready` deltaP `22.0392` edge `-0.0387` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6449` n `74` status `ready` deltaP `11.709` edge `0.0015` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6297` n `74` status `ready` deltaP `16.2162` edge `0.0023` maxDD `-0.3012`
- `market_context_high->equity_4h` score `0.4096` n `167` status `ready` deltaP `11.3928` edge `0.0932` maxDD `-5.9976`
- `market_context_high->index_4h` score `0.3324` n `167` status `ready` deltaP `10.1304` edge `0.011` maxDD `-0.7333`
- `risk_on_high->fx_4h` score `0.312` n `41` status `ready` deltaP `13.4146` edge `0.004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.312` n `41` status `ready` deltaP `13.4146` edge `0.004` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1368` n `74` status `ready` deltaP `6.1701` edge `0.0` maxDD `-0.221`
- `market_context_high->crypto_alt_24h` score `-0.0364` n `87` status `ready` deltaP `8.1598` edge `0.2301` maxDD `-16.3361`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
