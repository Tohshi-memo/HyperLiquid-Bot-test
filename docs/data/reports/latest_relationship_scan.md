# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T11:07:25.570231+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3941`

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

- `market_context_high->unknown_4h` score `551.8837` n `70` status `ready` deltaP `2.3824` edge `45.9811` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `47.7789` n `70` status `ready` deltaP `50.8978` edge `3.7525` maxDD `-6.1526`
- `market_context_high->crypto_alt_24h` score `34.5583` n `70` status `ready` deltaP `44.489` edge `2.8894` maxDD `-20.4906`
- `market_context_high->equity_24h` score `20.0111` n `70` status `ready` deltaP `30.2083` edge `1.4662` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.3043` n `70` status `ready` deltaP `44.1376` edge `1.3731` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `10.9715` n `70` status `ready` deltaP `28.9547` edge `0.9476` maxDD `-13.4408`
- `market_context_high->commodity_24h` score `7.791` n `70` status `ready` deltaP `41.1904` edge `0.467` maxDD `-3.3879`
- `market_context_high->index_24h` score `4.6447` n `70` status `ready` deltaP `30.7292` edge `0.1822` maxDD `0.0`
- `market_context_high->equity_4h` score `4.6433` n `70` status `ready` deltaP `21.7683` edge `0.2951` maxDD `-1.2622`
- `market_context_high->crypto_major_1h` score `1.4386` n `70` status `ready` deltaP `9.6749` edge `0.2443` maxDD `-7.2824`
- `market_context_high->index_4h` score `0.6943` n `70` status `ready` deltaP `9.1202` edge `0.0414` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.666` n `70` status `ready` deltaP `3.8109` edge `0.1819` maxDD `-7.0867`
- `market_context_high->fx_1h` score `0.5715` n `70` status `ready` deltaP `11.1848` edge `0.0014` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.2977` n `70` status `ready` deltaP `4.4033` edge `0.0717` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.062` n `70` status `ready` deltaP `12.3258` edge `-0.0037` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `0.0519` n `70` status `ready` deltaP `8.9393` edge `0.0032` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.1551` n `70` status `ready` deltaP `3.2507` edge `0.0035` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.6425` n `70` status `ready` deltaP `-1.2532` edge `0.0099` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.9017` n `70` status `ready` deltaP `11.364` edge `0.0288` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-2.0298` n `70` status `ready` deltaP `-20.7448` edge `-0.0454` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
