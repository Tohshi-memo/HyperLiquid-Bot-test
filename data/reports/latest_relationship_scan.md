# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T04:22:26.837613+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6580`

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

- `market_context_high->unknown_4h` score `468.5879` n `97` status `ready` deltaP `1.7491` edge `39.044` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `16.4167` n `97` status `ready` deltaP `26.2439` edge `2.518` maxDD `-35.394`
- `market_context_high->equity_24h` score `12.0652` n `97` status `ready` deltaP `22.0916` edge `0.8778` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `7.2427` n `97` status `ready` deltaP `26.4537` edge `1.0306` maxDD `-14.2726`
- `market_context_high->commodity_24h` score `6.2678` n `97` status `ready` deltaP `41.2747` edge `0.3395` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.5209` n `97` status `ready` deltaP `26.0417` edge `0.1198` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `2.4431` n `97` status `ready` deltaP `21.4257` edge `1.4358` maxDD `-88.2335`
- `market_context_high->crypto_alt_4h` score `2.4151` n `97` status `ready` deltaP `13.1758` edge `0.7008` maxDD `-26.9876`
- `market_context_high->fx_1h` score `0.5084` n `97` status `ready` deltaP `10.4266` edge `0.0012` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.2654` n `97` status `ready` deltaP `3.8598` edge `0.1732` maxDD `-10.5256`
- `market_context_high->equity_4h` score `0.2103` n `97` status `ready` deltaP `5.032` edge `0.1672` maxDD `-4.5695`
- `market_context_high->commodity_1h` score `-0.2468` n `97` status `ready` deltaP `3.5095` edge `0.0011` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3813` n `97` status `ready` deltaP `13.667` edge `0.0397` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.4232` n `97` status `ready` deltaP `5.546` edge `-0.0016` maxDD `-1.318`
- `market_context_high->index_1h` score `-0.5505` n `97` status `ready` deltaP `-3.6592` edge `0.0002` maxDD `-0.3773`
- `market_context_high->commodity_4h` score `-0.5938` n `97` status `ready` deltaP `-0.2703` edge `0.0494` maxDD `-1.0997`
- `market_context_high->crypto_alt_1h` score `-0.6208` n `97` status `ready` deltaP `-0.4136` edge `0.1135` maxDD `-11.5599`
- `market_context_high->equity_1h` score `-0.9254` n `97` status `ready` deltaP `-2.9616` edge `-0.0098` maxDD `-3.4611`
- `market_context_high->index_4h` score `-1.0456` n `97` status `ready` deltaP `-6.4967` edge `0.0243` maxDD `-0.5365`
- `market_context_high->metal_1h` score `-1.6615` n `97` status `ready` deltaP `-9.0962` edge `-0.0153` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
