# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T21:07:21.777171+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3973`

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

- `market_context_high->unknown_4h` score `984.1367` n `51` status `ready` deltaP `3.6585` edge `81.987` maxDD `0.0`
- `market_context_high->unknown_1h` score `238.9167` n `51` status `ready` deltaP `3.4137` edge `19.8956` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.6054` n `51` status `ready` deltaP `67.8819` edge `5.0979` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.4844` n `51` status `ready` deltaP `65.625` edge `4.4362` maxDD `0.0`
- `market_context_high->equity_24h` score `27.5842` n `51` status `ready` deltaP `37.1528` edge `2.051` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6815` n `51` status `ready` deltaP `51.1717` edge `1.7743` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.6483` n `51` status `ready` deltaP `46.8825` edge `1.3826` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7463` n `51` status `ready` deltaP `33.7937` edge `0.4481` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1988` n `51` status `ready` deltaP `41.5748` edge `0.6099` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.8831` n `51` status `ready` deltaP `37.6736` edge `0.2391` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.98` n `51` status `ready` deltaP `10.7403` edge `0.3026` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8206` n `51` status `ready` deltaP `18.2389` edge `0.0578` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5081` n `51` status `ready` deltaP `7.4322` edge `0.2403` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.6162` n `51` status `ready` deltaP `7.4247` edge `0.0781` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3156` n `51` status `ready` deltaP `8.031` edge `0.0011` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.2907` n `33` status `ready` deltaP `9.2588` edge `0.002` maxDD `-0.116`
- `news_risk_high->crypto_major_1h` score `0.1986` n `33` status `ready` deltaP `1.2928` edge `0.1386` maxDD `-7.7401`
- `market_context_high->fx_4h` score `-0.2852` n `51` status `ready` deltaP `8.5814` edge `-0.0106` maxDD `-1.2965`
- `news_risk_high->commodity_1h` score `-0.3884` n `33` status `ready` deltaP `-4.2824` edge `0.0015` maxDD `-0.1532`
- `market_context_high->commodity_1h` score `-0.4602` n `51` status `ready` deltaP `0.3522` edge `-0.0052` maxDD `-1.1581`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
