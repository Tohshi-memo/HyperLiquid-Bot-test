# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T08:52:27.766187+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `5257`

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

- `market_context_high->unknown_4h` score `802.0587` n `44` status `ready` deltaP `3.9634` edge `66.8118` maxDD `0.0`
- `market_context_high->unknown_1h` score `326.7642` n `44` status `ready` deltaP `3.5383` edge `27.2154` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.8993` n `44` status `ready` deltaP `72.3958` edge `5.3423` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.6107` n `44` status `ready` deltaP `67.7083` edge `4.5995` maxDD `0.0`
- `market_context_high->equity_24h` score `29.9677` n `44` status `ready` deltaP `41.1458` edge `2.223` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `27.9162` n `44` status `ready` deltaP `55.6541` edge `1.9604` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.4518` n `44` status `ready` deltaP `50.4573` edge `1.5346` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5859` n `53` status `ready` deltaP `35.2853` edge `1.1268` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8185` n `53` status `ready` deltaP `31.5894` edge `0.8539` maxDD `-3.0365`
- `market_context_high->equity_4h` score `9.5745` n `44` status `ready` deltaP `40.424` edge `0.5372` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6821` n `44` status `ready` deltaP `45.4861` edge `0.2536` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.3841` n `44` status `ready` deltaP `35.7481` edge `0.6725` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `5.638` n `44` status `ready` deltaP `16.4534` edge `0.4282` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `4.1009` n `44` status `ready` deltaP `12.0849` edge `0.3155` maxDD `-2.346`
- `news_risk_high->commodity_4h` score `3.2869` n `53` status `ready` deltaP `39.174` edge `0.037` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2178` n `53` status `ready` deltaP `39.0216` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8362` n `53` status `ready` deltaP `11.6936` edge `0.2868` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.4543` n `44` status `ready` deltaP `24.2101` edge `0.0708` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5541` n `53` status `ready` deltaP `5.8242` edge `0.187` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3957` n `53` status `ready` deltaP `21.5658` edge `0.0075` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
