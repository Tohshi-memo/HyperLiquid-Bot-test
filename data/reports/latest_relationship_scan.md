# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T19:22:29.165433+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3942`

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

- `market_context_high->unknown_4h` score `992.5451` n `51` status `ready` deltaP `3.6585` edge `82.6877` maxDD `0.0`
- `market_context_high->unknown_1h` score `241.5987` n `51` status `ready` deltaP `3.264` edge `20.1201` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.8701` n `51` status `ready` deltaP `66.6667` edge `4.9614` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.9568` n `51` status `ready` deltaP `64.4097` edge `4.317` maxDD `0.0`
- `market_context_high->equity_24h` score `27.0178` n `51` status `ready` deltaP `35.9375` edge `2.0119` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.0183` n `51` status `ready` deltaP `51.7815` edge `1.7983` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.9923` n `51` status `ready` deltaP `47.4923` edge `1.4072` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.8027` n `51` status `ready` deltaP `33.7937` edge `0.4528` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.129` n `51` status `ready` deltaP `40.5331` edge `0.6079` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.7367` n `51` status `ready` deltaP `36.4583` edge `0.235` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.0252` n `51` status `ready` deltaP `11.1894` edge `0.3054` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8242` n `51` status `ready` deltaP `18.2389` edge `0.0581` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5774` n `51` status `ready` deltaP `8.031` edge `0.2452` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.5848` n `51` status `ready` deltaP `7.2722` edge `0.0765` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3156` n `51` status `ready` deltaP `8.031` edge `0.0011` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3351` n `51` status `ready` deltaP `7.9717` edge `-0.0107` maxDD `-1.2965`
- `market_context_high->commodity_1h` score `-0.4952` n `51` status `ready` deltaP `-0.2466` edge `-0.0057` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5305` n `51` status `ready` deltaP `-0.5019` edge `0.0042` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.6087` n `51` status `ready` deltaP `-1.9989` edge `0.0192` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.7752` n `51` status `ready` deltaP `9.5588` edge `0.0122` maxDD `-5.0243`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
