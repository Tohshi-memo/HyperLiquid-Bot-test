# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T13:22:55.861586+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10547`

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

- `market_context_high->metal_1h` score `-0.3451` n `144` status `ready` deltaP `5.0524` edge `0.0037` maxDD `-1.1966`
- `market_context_high->metal_24h` score `-0.5648` n `115` status `ready` deltaP `5.9888` edge `0.0208` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.6151` n `144` status `ready` deltaP `-0.1913` edge `-0.0031` maxDD `-0.9592`
- `market_context_high->fx_1h` score `-0.72` n `144` status `ready` deltaP `-0.8441` edge `-0.0028` maxDD `-0.4591`
- `market_context_high->commodity_4h` score `-0.7825` n `144` status `ready` deltaP `5.6402` edge `-0.007` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.8685` n `144` status `ready` deltaP `2.2357` edge `0.0077` maxDD `-2.3824`
- `market_context_high->index_4h` score `-1.5734` n `144` status `ready` deltaP `-4.3529` edge `0.0056` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.7019` n `144` status `ready` deltaP `-3.4473` edge `-0.0118` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8653` n `144` status `ready` deltaP `-2.6761` edge `-0.0033` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8984` n `115` status `ready` deltaP `-11.2017` edge `-0.0166` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.5943` n `144` status `ready` deltaP `6.7582` edge `-0.0703` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.0528` n `144` status `ready` deltaP `5.149` edge `-0.0743` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.2407` n `144` status `ready` deltaP `-5.7177` edge `-0.0386` maxDD `-10.1337`
- `market_context_high->commodity_24h` score `-3.3396` n `115` status `ready` deltaP `0.6114` edge `-0.0723` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.3478` n `144` status `ready` deltaP `-7.3679` edge `0.0274` maxDD `-12.5811`
- `market_context_high->fx_24h` score `-4.4675` n `115` status `ready` deltaP `-6.7134` edge `-0.0257` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6706` n `144` status `ready` deltaP `-5.2562` edge `-0.0874` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.6324` n `144` status `ready` deltaP `-6.2084` edge `-0.1077` maxDD `-15.9555`
- `market_context_high->equity_24h` score `-6.8023` n `115` status `ready` deltaP `-11.73` edge `-0.2642` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-36.3476` n `115` status `ready` deltaP `-27.0441` edge `-1.4555` maxDD `-90.787`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
