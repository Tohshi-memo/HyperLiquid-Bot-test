# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T22:07:36.990847+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3999`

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

- `market_context_high->unknown_4h` score `980.5943` n `51` status `ready` deltaP `3.6585` edge `81.6918` maxDD `0.0`
- `market_context_high->unknown_1h` score `235.3503` n `51` status `ready` deltaP `3.4137` edge `19.5984` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.3281` n `51` status `ready` deltaP `68.5764` edge `5.1535` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0743` n `51` status `ready` deltaP `65.7986` edge `4.4842` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8066` n `51` status `ready` deltaP `37.8472` edge `2.0649` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6875` n `51` status `ready` deltaP `51.1717` edge `1.7748` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.6181` n `51` status `ready` deltaP `46.7301` edge `1.3811` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.8045` n `51` status `ready` deltaP `34.251` edge `0.4499` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1964` n `51` status `ready` deltaP `41.5748` edge `0.6096` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.9614` n `51` status `ready` deltaP `38.3681` edge `0.241` maxDD `0.0`
- `news_risk_high->crypto_major_1h` score `2.2234` n `37` status `ready` deltaP `7.1897` edge `0.2591` maxDD `-7.7401`
- `market_context_high->crypto_major_1h` score `1.9387` n `51` status `ready` deltaP `10.7403` edge `0.2973` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8742` n `51` status `ready` deltaP `18.8486` edge `0.0582` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.4667` n `51` status `ready` deltaP `7.4322` edge `0.235` maxDD `-5.387`
- `news_risk_high->metal_1h` score `0.8024` n `37` status `ready` deltaP `13.5176` edge `0.0032` maxDD `-0.116`
- `market_context_high->commodity_4h` score `0.5894` n `51` status `ready` deltaP `7.1198` edge `0.0779` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `0.333` n `37` status `ready` deltaP `-4.9685` edge `0.1888` maxDD `-6.039`
- `market_context_high->fx_1h` score `0.2868` n `51` status `ready` deltaP `7.7316` edge `0.0007` maxDD `-0.2674`
- `news_risk_high->commodity_1h` score `-0.054` n `37` status `ready` deltaP `1.942` edge `0.0053` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `-0.084` n `37` status `ready` deltaP `0.7363` edge `0.01` maxDD `-0.0539`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
