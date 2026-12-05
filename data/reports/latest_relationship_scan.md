# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T05:07:35.827812+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6578`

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

- `market_context_high->unknown_4h` score `510.2283` n `94` status `ready` deltaP `2.5947` edge `42.5084` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `17.964` n `94` status `ready` deltaP `28.2838` edge `2.6419` maxDD `-31.5239`
- `market_context_high->equity_24h` score `12.7911` n `94` status `ready` deltaP `22.4808` edge `0.9357` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `7.8834` n `94` status `ready` deltaP `28.1558` edge `1.0642` maxDD `-12.297`
- `market_context_high->commodity_24h` score `6.4195` n `94` status `ready` deltaP `41.4007` edge `0.3513` maxDD `-3.3879`
- `market_context_high->crypto_alt_24h` score `4.4716` n `94` status `ready` deltaP `23.334` edge `1.5719` maxDD `-80.3345`
- `market_context_high->index_24h` score `3.643` n `94` status `ready` deltaP `26.5625` edge `0.1265` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `2.9042` n `94` status `ready` deltaP `14.4623` edge `0.7233` maxDD `-24.4574`
- `market_context_high->fx_1h` score `0.5875` n `94` status `ready` deltaP `11.3549` edge `0.0016` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.4924` n `94` status `ready` deltaP `4.9242` edge `0.1832` maxDD `-9.5656`
- `market_context_high->equity_4h` score `0.3964` n `94` status `ready` deltaP `6.516` edge `0.1772` maxDD `-4.2518`
- `market_context_high->crypto_alt_1h` score `-0.132` n `94` status `ready` deltaP `0.5192` edge `0.1372` maxDD `-8.9397`
- `market_context_high->commodity_1h` score `-0.2168` n `94` status `ready` deltaP `4.0578` edge `0.0013` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.3197` n `94` status `ready` deltaP `6.8533` edge `-0.0018` maxDD `-1.3089`
- `market_context_high->commodity_4h` score `-0.3346` n `94` status `ready` deltaP `0.7946` edge `0.0514` maxDD `-1.0997`
- `market_context_high->index_1h` score `-0.4549` n `94` status `ready` deltaP `-2.0799` edge `0.001` maxDD `-0.3034`
- `market_context_high->fx_24h` score `-0.4984` n `94` status `ready` deltaP `14.8899` edge `0.0389` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7503` n `94` status `ready` deltaP `-1.4333` edge `-0.0016` maxDD `-3.1358`
- `market_context_high->index_4h` score `-0.8646` n `94` status `ready` deltaP `-5.3418` edge `0.0259` maxDD `-0.424`
- `market_context_high->metal_1h` score `-1.5425` n `94` status `ready` deltaP `-7.7143` edge `-0.0146` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
