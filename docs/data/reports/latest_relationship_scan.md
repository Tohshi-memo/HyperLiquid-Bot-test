# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T20:37:37.712644+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3993`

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

- `market_context_high->unknown_4h` score `985.0235` n `51` status `ready` deltaP `3.6585` edge `82.0609` maxDD `0.0`
- `market_context_high->unknown_1h` score `238.1703` n `51` status `ready` deltaP `3.264` edge `19.8344` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.1312` n `51` status `ready` deltaP `67.5347` edge `5.0607` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.057` n `51` status `ready` deltaP `65.2778` edge `4.4029` maxDD `0.0`
- `market_context_high->equity_24h` score `27.4376` n `51` status `ready` deltaP `36.8056` edge `2.0411` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.7551` n `51` status `ready` deltaP `51.4766` edge `1.7784` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.7159` n `51` status `ready` deltaP `47.1874` edge `1.3862` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7535` n `51` status `ready` deltaP `33.7937` edge `0.4487` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1859` n `51` status `ready` deltaP `41.4012` edge `0.6094` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.8421` n `51` status `ready` deltaP `37.3264` edge `0.238` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.9933` n `51` status `ready` deltaP `10.89` edge `0.3033` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8206` n `51` status `ready` deltaP `18.2389` edge `0.0578` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5252` n `51` status `ready` deltaP `7.5819` edge `0.2415` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.6138` n `51` status `ready` deltaP `7.4247` edge `0.0779` maxDD `-1.0997`
- `news_risk_high->crypto_major_1h` score `0.556` n `32` status `ready` deltaP `2.863` edge `0.149` maxDD `-7.7401`
- `market_context_high->fx_1h` score `0.3275` n `51` status `ready` deltaP `8.1807` edge `0.0011` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.2252` n `32` status `ready` deltaP `8.0277` edge `0.0018` maxDD `-0.116`
- `market_context_high->fx_4h` score `-0.2852` n `51` status `ready` deltaP `8.5814` edge `-0.0106` maxDD `-1.2965`
- `market_context_high->commodity_1h` score `-0.4625` n `51` status `ready` deltaP `0.3522` edge `-0.0055` maxDD `-1.1581`
- `news_risk_high->commodity_1h` score `-0.4851` n `32` status `ready` deltaP `-6.0816` edge `0.0011` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
