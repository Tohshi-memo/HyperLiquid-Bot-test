# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T12:22:27.734541+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `967.211` n `39` status `ready` deltaP `7.3992` edge `80.5588` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `497.6665` n `32` status `ready` deltaP `3.6458` edge `41.4479` maxDD `0.0`
- `news_risk_high->unknown_24h` score `392.827` n `39` status `ready` deltaP `-4.0465` edge `32.7723` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.2125` n `36` status `ready` deltaP `5.7884` edge `21.9983` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.6756` n `39` status `ready` deltaP `9.6346` edge `4.0925` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.1544` n `32` status `ready` deltaP `19.2708` edge `0.7004` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.1477` n `32` status `ready` deltaP `17.8819` edge `0.5547` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `4.5877` n `32` status `ready` deltaP `32.6389` edge `0.1762` maxDD `-0.2523`
- `market_context_high->crypto_alt_1h` score `3.0238` n `36` status `ready` deltaP `30.0233` edge `0.0729` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.829` n `32` status `ready` deltaP `22.7431` edge `0.1259` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.7714` n `32` status `ready` deltaP `18.5764` edge `0.1923` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4728` n `32` status `ready` deltaP `28.125` edge `0.0431` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4601` n `36` status `ready` deltaP `11.5684` edge `0.0767` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4574` n `36` status `ready` deltaP `16.8164` edge `0.0311` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2559` n `39` status `ready` deltaP `19.051` edge `0.0118` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9307` n `39` status `ready` deltaP `16.182` edge `0.0043` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9239` n `39` status `ready` deltaP `22.062` edge `-0.0024` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.3161` n `39` status `ready` deltaP `9.4235` edge `0.0034` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2239` n `36` status `ready` deltaP `-9.8239` edge `0.1678` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0947` n `39` status `ready` deltaP `6.8676` edge `-0.0005` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
