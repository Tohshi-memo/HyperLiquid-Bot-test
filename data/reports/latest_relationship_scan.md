# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T00:52:32.715367+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12318`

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

- `news_risk_high->unknown_24h` score `799.8096` n `74` status `ready` deltaP `2.4306` edge `66.6346` maxDD `0.0`
- `risk_on_high->unknown_4h` score `323.027` n `39` status `ready` deltaP `11.4329` edge `26.8427` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `323.027` n `39` status `ready` deltaP `11.4329` edge `26.8427` maxDD `0.0`
- `market_context_high->unknown_24h` score `233.7358` n `85` status `ready` deltaP `1.2541` edge `19.474` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `125.5647` n `165` status `ready` deltaP `5.9784` edge `10.4328` maxDD `-0.3812`
- `market_context_high->equity_24h` score `5.2733` n `85` status `ready` deltaP `27.453` edge `0.4982` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.3758` n `74` status `ready` deltaP `-3.8072` edge `0.3343` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.5711` n `85` status `ready` deltaP `32.8554` edge `0.0399` maxDD `-1.2412`
- `market_context_high->crypto_major_24h` score `2.1954` n `85` status `ready` deltaP `11.2704` edge `0.2101` maxDD `-5.183`
- `market_context_high->metal_24h` score `1.2448` n `85` status `ready` deltaP `14.375` edge `0.0819` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.055` n `74` status `ready` deltaP `19.1002` edge `0.0038` maxDD `-0.4576`
- `market_context_high->crypto_alt_24h` score `1.0351` n `85` status `ready` deltaP `9.7284` edge `0.2752` maxDD `-14.304`
- `news_risk_high->metal_24h` score `0.8375` n `74` status `ready` deltaP `22.2128` edge `-0.0372` maxDD `-0.2877`
- `market_context_high->equity_4h` score `0.799` n `165` status `ready` deltaP `11.9226` edge `0.0954` maxDD `-5.9976`
- `news_risk_high->fx_4h` score `0.6589` n `74` status `ready` deltaP `16.5211` edge `0.0027` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6449` n `74` status `ready` deltaP `11.709` edge `0.0015` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.425` n `165` status `ready` deltaP `10.5876` edge `0.0115` maxDD `-0.7333`
- `risk_on_high->fx_4h` score `0.2162` n `39` status `ready` deltaP `11.8434` edge `0.0022` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2162` n `39` status `ready` deltaP `11.8434` edge `0.0022` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1477` n `74` status `ready` deltaP `6.3198` edge `0.0004` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
