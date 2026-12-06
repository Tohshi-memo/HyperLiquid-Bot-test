# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T07:37:26.747098+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4381`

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

- `market_context_high->unknown_4h` score `939.8147` n `49` status `ready` deltaP `3.6585` edge `78.2935` maxDD `0.0`
- `market_context_high->unknown_1h` score `260.1234` n `49` status `ready` deltaP `4.0022` edge `21.6589` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.4892` n `49` status `ready` deltaP `71.875` edge `5.3116` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.6697` n `49` status `ready` deltaP `67.3611` edge `4.5234` maxDD `0.0`
- `market_context_high->equity_24h` score `29.375` n `49` status `ready` deltaP `40.2778` edge `2.1794` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4236` n `49` status `ready` deltaP `51.8044` edge `1.7942` maxDD `-1.008`
- `market_context_high->crypto_alt_4h` score `20.2984` n `49` status `ready` deltaP `46.6806` edge `1.4014` maxDD `-1.0191`
- `news_risk_high->crypto_major_4h` score `16.218` n `50` status `ready` deltaP `35.9268` edge `1.1752` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.0883` n `50` status `ready` deltaP `30.7622` edge `0.8819` maxDD `-3.0365`
- `market_context_high->equity_4h` score `8.8568` n `49` status `ready` deltaP `38.5422` edge `0.4918` maxDD `-0.1879`
- `market_context_high->index_24h` score `6.6654` n `49` status `ready` deltaP `44.6181` edge `0.258` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.1349` n `49` status `ready` deltaP `38.531` edge `0.622` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `4.0599` n `49` status `ready` deltaP `12.5321` edge `0.3446` maxDD `-4.5194`
- `news_risk_high->commodity_4h` score `3.4338` n `50` status `ready` deltaP `40.7256` edge `0.0389` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2159` n `50` status `ready` deltaP `38.878` edge `0.0271` maxDD `-0.1304`
- `market_context_high->crypto_alt_1h` score `2.9749` n `49` status `ready` deltaP `8.6948` edge `0.266` maxDD `-3.7512`
- `news_risk_high->crypto_major_1h` score `2.9478` n `53` status `ready` deltaP `11.993` edge `0.2941` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.3468` n `49` status `ready` deltaP `23.6467` edge `0.0656` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.6584` n `53` status `ready` deltaP `6.423` edge `0.1917` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3672` n `50` status `ready` deltaP `20.9695` edge `0.0091` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
