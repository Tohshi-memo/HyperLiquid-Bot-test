# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T14:37:35.244278+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `402.5722` n `54` status `ready` deltaP `0.8681` edge `33.5419` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `402.5722` n `54` status `ready` deltaP `0.8681` edge `33.5419` maxDD `0.0`
- `news_risk_high->unknown_24h` score `396.6646` n `74` status `ready` deltaP `0.8681` edge `33.0496` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.1886` n `229` status `ready` deltaP `0.8681` edge `27.6766` maxDD `0.0`
- `risk_on_high->unknown_4h` score `106.734` n `54` status `ready` deltaP `7.4695` edge `8.8447` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `106.734` n `54` status `ready` deltaP `7.4695` edge `8.8447` maxDD `0.0`
- `market_context_high->unknown_4h` score `70.3687` n `254` status `ready` deltaP `3.1388` edge `5.8604` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `40.9224` n `83` status `ready` deltaP `-5.3549` edge `3.4735` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `5.3347` n `54` status `ready` deltaP `-4.5963` edge `0.5022` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `5.3347` n `54` status `ready` deltaP `-4.5963` edge `0.5022` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `4.3351` n `54` status `ready` deltaP `44.2708` edge `0.0794` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.3351` n `54` status `ready` deltaP `44.2708` edge `0.0794` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.0038` n `74` status `ready` deltaP `32.2822` edge `0.0762` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7369` n `74` status `ready` deltaP `25.0891` edge `0.2837` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0878` n `54` status `ready` deltaP `17.5587` edge `0.0097` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0878` n `54` status `ready` deltaP `17.5587` edge `0.0097` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7156` n `83` status `ready` deltaP `14.3329` edge `0.0083` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5183` n `83` status `ready` deltaP `11.7668` edge `0.0116` maxDD `-0.221`
- `news_risk_high->equity_24h` score `0.3183` n `74` status `ready` deltaP `8.8025` edge `0.2122` maxDD `-8.4057`
- `news_risk_high->fx_1h` score `0.1933` n `83` status `ready` deltaP `7.8241` edge `0.0002` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
