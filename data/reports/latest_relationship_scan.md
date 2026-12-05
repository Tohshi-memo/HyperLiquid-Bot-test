# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T04:42:51.982921+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6550`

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

- `market_context_high->unknown_4h` score `478.977` n `96` status `ready` deltaP `1.7277` edge `39.9099` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `16.9722` n `96` status `ready` deltaP `26.9097` edge `2.5618` maxDD `-33.8883`
- `market_context_high->equity_24h` score `12.3228` n `96` status `ready` deltaP `22.2222` edge `0.8984` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `7.4895` n `96` status `ready` deltaP `27.1088` edge `1.0439` maxDD `-13.4883`
- `market_context_high->commodity_24h` score `6.3194` n `96` status `ready` deltaP `41.3194` edge `0.3435` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.5636` n `96` status `ready` deltaP `26.2153` edge `0.1222` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `3.1616` n `96` status `ready` deltaP `22.0486` edge `1.4835` maxDD `-85.3461`
- `market_context_high->crypto_alt_4h` score `2.6307` n `96` status `ready` deltaP `13.5924` edge `0.7117` maxDD `-25.8705`
- `market_context_high->fx_1h` score `0.5589` n `96` status `ready` deltaP `11.0279` edge `0.0014` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.3653` n `96` status `ready` deltaP `4.2041` edge `0.1774` maxDD `-10.021`
- `market_context_high->equity_4h` score `0.2954` n `96` status `ready` deltaP `5.5132` edge `0.1713` maxDD `-4.2816`
- `market_context_high->commodity_1h` score `-0.2659` n `96` status `ready` deltaP `3.1437` edge `0.0011` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3631` n `96` status `ready` deltaP `14.0625` edge `0.0394` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.392` n `96` status `ready` deltaP `5.9197` edge `-0.0016` maxDD `-1.3089`
- `market_context_high->crypto_alt_1h` score `-0.4531` n `96` status `ready` deltaP `-0.1123` edge `0.1212` maxDD `-10.6163`
- `market_context_high->commodity_4h` score `-0.5048` n `96` status `ready` deltaP `0.1271` edge `0.05` maxDD `-1.0997`
- `market_context_high->index_1h` score `-0.5188` n `96` status `ready` deltaP `-3.1437` edge `0.0005` maxDD `-0.3507`
- `market_context_high->equity_1h` score `-0.8438` n `96` status `ready` deltaP `-2.4139` edge `-0.0067` maxDD `-3.1643`
- `market_context_high->index_4h` score `-0.9849` n `96` status `ready` deltaP `-6.1229` edge `0.0249` maxDD `-0.4945`
- `market_context_high->metal_1h` score `-1.623` n `96` status `ready` deltaP `-8.6452` edge `-0.0151` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
