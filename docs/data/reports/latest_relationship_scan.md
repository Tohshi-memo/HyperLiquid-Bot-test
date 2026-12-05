# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T18:37:31.902948+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3887`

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

- `market_context_high->unknown_4h` score `924.1075` n `53` status `ready` deltaP `1.9242` edge `77.0028` maxDD `-0.2004`
- `market_context_high->unknown_1h` score `215.2549` n `53` status `ready` deltaP `3.5617` edge `17.9228` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.0305` n `53` status `ready` deltaP `66.1458` edge `4.8949` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.8243` n `53` status `ready` deltaP `63.8889` edge `4.2261` maxDD `0.0`
- `market_context_high->equity_24h` score `26.4637` n `53` status `ready` deltaP `35.4167` edge `1.9692` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4003` n `53` status `ready` deltaP `50.417` edge `1.7559` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.4466` n `53` status `ready` deltaP `46.0538` edge `1.3725` maxDD `-3.385`
- `market_context_high->equity_4h` score `7.6451` n `53` status `ready` deltaP `34.1636` edge `0.4372` maxDD `-1.229`
- `market_context_high->commodity_24h` score `5.9929` n `53` status `ready` deltaP `40.9002` edge `0.588` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.6482` n `53` status `ready` deltaP `35.9375` edge `0.2311` maxDD `0.0`
- `market_context_high->index_4h` score `1.8796` n `53` status `ready` deltaP `19.1268` edge `0.0568` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.7349` n `53` status `ready` deltaP `8.9679` edge `0.2859` maxDD `-7.194`
- `market_context_high->crypto_alt_1h` score `1.4278` n `53` status `ready` deltaP `7.6206` edge `0.2306` maxDD `-5.5347`
- `market_context_high->commodity_4h` score `0.7417` n `53` status `ready` deltaP `8.8127` edge `0.0793` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2048` n `53` status `ready` deltaP `8.0697` edge `0.0008` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3241` n `53` status `ready` deltaP `8.0131` edge `-0.01` maxDD `-1.3012`
- `market_context_high->commodity_1h` score `-0.41` n `53` status `ready` deltaP `1.3021` edge `-0.0051` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.4255` n `53` status `ready` deltaP `0.8248` edge `0.0041` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.8054` n `53` status `ready` deltaP `9.3226` edge `0.0143` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.8531` n `53` status `ready` deltaP `-0.6722` edge `0.0173` maxDD `-3.0464`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
