# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T13:52:28.522262+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3933`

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

- `market_context_high->unknown_4h` score `737.4292` n `59` status `ready` deltaP `2.1161` edge `61.445` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `57.8674` n `59` status `ready` deltaP `62.8472` edge `4.4033` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `49.1778` n `59` status `ready` deltaP `59.937` edge `3.7063` maxDD `-0.2849`
- `market_context_high->equity_24h` score `24.113` n `59` status `ready` deltaP `32.1181` edge `1.7953` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.7326` n `59` status `ready` deltaP `50.3307` edge `1.6175` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `17.6479` n `59` status `ready` deltaP `42.5383` edge `1.2573` maxDD `-4.2852`
- `market_context_high->commodity_24h` score `8.5449` n `59` status `ready` deltaP `39.9041` edge `0.5384` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.1775` n `59` status `ready` deltaP `33.5986` edge `0.402` maxDD `-1.229`
- `market_context_high->index_24h` score `5.1755` n `59` status `ready` deltaP `32.6389` edge `0.2137` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.0` n `59` status `ready` deltaP `10.375` edge `0.3052` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.9281` n `59` status `ready` deltaP `20.3622` edge `0.0526` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5728` n `59` status `ready` deltaP `8.0813` edge `0.2475` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.0018` n `59` status `ready` deltaP `10.7741` edge `0.0879` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3583` n `59` status `ready` deltaP `10.8723` edge `0.0018` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0164` n `59` status `ready` deltaP `5.7292` edge `0.0055` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.2093` n `59` status `ready` deltaP `3.9912` edge `0.0027` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.3023` n `59` status `ready` deltaP `3.9328` edge `0.0325` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.332` n `59` status `ready` deltaP `7.5548` edge `-0.0075` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.646` n `59` status `ready` deltaP `11.3966` edge `0.0209` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7715` n `59` status `ready` deltaP `-16.0474` edge `-0.0436` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
