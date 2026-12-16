# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T04:37:34.588884+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8559`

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

- `market_context_high->unknown_24h` score `783.6793` n `46` status `ready` deltaP `4.8611` edge `65.2742` maxDD `0.0`
- `news_risk_high->unknown_4h` score `748.2233` n `39` status `ready` deltaP `2.0638` edge `62.3454` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `423.2321` n `46` status `ready` deltaP `9.7561` edge `35.2043` maxDD `0.0`
- `market_context_high->unknown_1h` score `190.0485` n `46` status `ready` deltaP `2.9745` edge `15.8246` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5631` n `46` status `ready` deltaP `41.1987` edge `1.6716` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.4842` n `46` status `ready` deltaP `36.6773` edge `1.6907` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.8658` n `46` status `ready` deltaP `42.429` edge `1.5806` maxDD `-5.197`
- `news_risk_high->unknown_24h` score `6.0903` n `39` status `ready` deltaP `-2.8312` edge `0.5361` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.9668` n `39` status `ready` deltaP `43.5898` edge `0.3724` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3592` n `46` status `ready` deltaP `44.5954` edge `0.1579` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3871` n `46` status `ready` deltaP `21.3013` edge `0.2183` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3342` n `46` status `ready` deltaP `29.1026` edge `0.0218` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.05` n `46` status `ready` deltaP `18.4981` edge `0.0697` maxDD `-0.108`
- `market_context_high->fx_24h` score `1.6979` n `46` status `ready` deltaP `22.8563` edge `0.0263` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.6217` n `39` status `ready` deltaP `20.7278` edge `0.0311` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5986` n `46` status `ready` deltaP `15.0612` edge `0.0754` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `0.9068` n `46` status `ready` deltaP `6.5549` edge `0.159` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `0.9031` n `39` status `ready` deltaP `15.7091` edge `0.0442` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8665` n `39` status `ready` deltaP `15.7247` edge `0.002` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6589` n `46` status `ready` deltaP `15.3671` edge `0.0038` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
