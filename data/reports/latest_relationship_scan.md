# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T06:22:26.725997+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6634`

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

- `market_context_high->unknown_4h` score `568.7895` n `89` status `ready` deltaP `2.5349` edge `47.3889` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `30.7043` n `89` status `ready` deltaP `31.9893` edge `2.8185` maxDD `-28.8455`
- `market_context_high->equity_24h` score `13.7438` n `89` status `ready` deltaP `23.1098` edge `1.0109` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `8.6344` n `89` status `ready` deltaP `31.0393` edge `1.0997` maxDD `-10.6392`
- `market_context_high->crypto_alt_24h` score `7.2608` n `89` status `ready` deltaP `26.8004` edge `1.771` maxDD `-71.1707`
- `market_context_high->commodity_24h` score `6.6775` n `89` status `ready` deltaP `41.5516` edge `0.3718` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.8204` n `89` status `ready` deltaP `27.4306` edge `0.1355` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.0752` n `89` status `ready` deltaP `14.9254` edge `0.7277` maxDD `-23.6356`
- `market_context_high->fx_1h` score `0.5916` n `89` status `ready` deltaP `11.421` edge `0.0015` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.5477` n `89` status `ready` deltaP `5.2765` edge `0.1845` maxDD `-9.2902`
- `market_context_high->equity_4h` score `0.4284` n `89` status `ready` deltaP `6.3664` edge `0.1823` maxDD `-4.2518`
- `market_context_high->commodity_4h` score `-0.0743` n `89` status `ready` deltaP `2.2437` edge `0.0551` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.2033` n `89` status `ready` deltaP `8.3533` edge `-0.0021` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.207` n `89` status `ready` deltaP `4.2303` edge `0.0014` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.2313` n `89` status `ready` deltaP `-1.1657` edge `0.1357` maxDD `-8.9397`
- `market_context_high->index_1h` score `-0.3659` n `89` status `ready` deltaP `-0.4844` edge `0.0016` maxDD `-0.2889`
- `market_context_high->fx_24h` score `-0.4857` n `89` status `ready` deltaP `15.2895` edge `0.0373` maxDD `-5.0429`
- `market_context_high->index_4h` score `-0.5671` n `89` status `ready` deltaP `-3.1755` edge `0.0279` maxDD `-0.3548`
- `market_context_high->equity_1h` score `-0.8154` n `89` status `ready` deltaP `-2.5802` edge `-0.0023` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.6786` n `89` status `ready` deltaP `-9.2495` edge `-0.0157` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
