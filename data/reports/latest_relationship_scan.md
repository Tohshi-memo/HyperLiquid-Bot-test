# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T10:07:29.750544+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10101`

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

- `market_context_high->unknown_24h` score `820.8395` n `31` status `ready` deltaP `3.2986` edge `68.3813` maxDD `0.0`
- `news_risk_high->unknown_24h` score `143.5499` n `49` status `ready` deltaP `3.2986` edge `11.9405` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0361` n `49` status `ready` deltaP `43.8776` edge `6.4888` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.956` n `49` status `ready` deltaP `39.4097` edge `5.4836` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2544` n `31` status `ready` deltaP `36.1839` edge `2.287` maxDD `-0.2287`
- `market_context_high->equity_24h` score `30.2109` n `31` status `ready` deltaP `47.3958` edge `2.2016` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.9202` n `31` status `ready` deltaP `51.0671` edge `1.4029` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.052` n `31` status `ready` deltaP `14.5161` edge `1.6542` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.9722` n `49` status `ready` deltaP `41.2734` edge `1.1564` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.7548` n `49` status `ready` deltaP `30.6589` edge `0.912` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `10.4745` n `49` status `ready` deltaP `1.5672` edge `0.8778` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.3899` n `49` status `ready` deltaP `27.1528` edge `0.6811` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.8226` n `31` status `ready` deltaP `28.2062` edge `0.5979` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2258` n `49` status `ready` deltaP `41.3513` edge `0.3754` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5348` n `49` status `ready` deltaP `47.3923` edge `0.1595` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3697` n `49` status `ready` deltaP `48.8273` edge `0.1262` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7445` n `31` status `ready` deltaP `16.6119` edge `0.3133` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2862` n `49` status `ready` deltaP `45.4704` edge `0.073` maxDD `-0.183`
- `market_context_high->index_24h` score `3.5507` n `31` status `ready` deltaP `29.7491` edge `0.1363` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3895` n `49` status `ready` deltaP `30.3789` edge `0.0147` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
