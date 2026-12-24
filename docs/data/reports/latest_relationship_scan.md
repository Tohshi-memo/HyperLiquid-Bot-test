# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T01:07:42.025436+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `0.0695` n `113` status `ready` deltaP `8.2043` edge `0.062` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4566` n `141` status `ready` deltaP `3.2233` edge `0.0016` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.729` n `141` status `ready` deltaP `-2.0724` edge `-0.0048` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0041` n `138` status `ready` deltaP `0.4971` edge `0.0019` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1585` n `138` status `ready` deltaP `5.3751` edge `-0.0099` maxDD `-2.1311`
- `market_context_high->fx_4h` score `-1.6612` n `138` status `ready` deltaP `-0.6871` edge `0.0001` maxDD `-1.0498`
- `market_context_high->index_4h` score `-1.7952` n `138` status `ready` deltaP `-6.5549` edge `0.0018` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.893` n `141` status `ready` deltaP `-5.3117` edge `-0.0153` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.0182` n `113` status `ready` deltaP `-12.1251` edge `-0.0258` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-3.1272` n `138` status `ready` deltaP `4.5798` edge `-0.1241` maxDD `-17.9215`
- `market_context_high->commodity_24h` score `-3.4129` n `113` status `ready` deltaP `-0.3749` edge `-0.0978` maxDD `-9.0621`
- `market_context_high->equity_1h` score `-3.6543` n `141` status `ready` deltaP `-8.053` edge `-0.0544` maxDD `-10.3815`
- `market_context_high->equity_4h` score `-4.0046` n `138` status `ready` deltaP `-9.5307` edge `-0.0121` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.2336` n `113` status `ready` deltaP `-4.7228` edge `-0.0221` maxDD `-5.2706`
- `market_context_high->crypto_alt_1h` score `-4.9035` n `141` status `ready` deltaP `-6.5167` edge `-0.0984` maxDD `-14.6755`
- `market_context_high->crypto_alt_4h` score `-5.7173` n `138` status `ready` deltaP `1.6017` edge `-0.1357` maxDD `-22.1134`
- `market_context_high->crypto_major_1h` score `-6.055` n `141` status `ready` deltaP `-8.3843` edge `-0.1258` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.8395` n `113` status `ready` deltaP `-12.7304` edge `-0.2608` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.9666` n `113` status `ready` deltaP `-23.9` edge `-1.3461` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
