# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T04:07:25.370490+00:00`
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

- `market_context_high->unknown_24h` score `769.2109` n `47` status `ready` deltaP `4.8611` edge `64.0685` maxDD `0.0`
- `news_risk_high->unknown_4h` score `748.2593` n `39` status `ready` deltaP `2.0638` edge `62.3484` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `402.8945` n `47` status `ready` deltaP `9.7561` edge `33.5095` maxDD `0.0`
- `market_context_high->unknown_1h` score `181.5124` n `47` status `ready` deltaP `2.9526` edge `15.1134` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.7884` n `47` status `ready` deltaP `41.615` edge `1.6876` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.8273` n `47` status `ready` deltaP `37.186` edge `1.7313` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.1219` n `47` status `ready` deltaP `42.6603` edge `1.6119` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `4.982` n `39` status `ready` deltaP `43.7634` edge `0.3732` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3861` n `47` status `ready` deltaP `44.8729` edge `0.1595` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4309` n `47` status `ready` deltaP `21.9489` edge `0.2196` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3406` n `47` status `ready` deltaP `29.1677` edge `0.0219` maxDD `-0.0372`
- `market_context_high->metal_4h` score `1.9359` n `47` status `ready` deltaP `17.3229` edge `0.0681` maxDD `-0.1143`
- `market_context_high->fx_24h` score `1.7703` n `47` status `ready` deltaP `23.5963` edge `0.0274` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.6509` n `39` status `ready` deltaP `21.0327` edge `0.0315` maxDD `-0.0649`
- `news_risk_high->unknown_24h` score `1.5891` n `39` status `ready` deltaP `-2.8312` edge `0.161` maxDD `-0.1095`
- `market_context_high->crypto_alt_4h` score `1.5642` n `47` status `ready` deltaP `7.6187` edge `0.166` maxDD `-3.5821`
- `market_context_high->crypto_alt_1h` score `0.9085` n `47` status `ready` deltaP `13.9158` edge `0.0663` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9054` n `39` status `ready` deltaP `15.7091` edge `0.0445` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8385` n `39` status `ready` deltaP `15.4198` edge `0.0017` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7001` n `47` status `ready` deltaP `0.9244` edge `0.3491` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
