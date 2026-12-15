# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T00:37:23.918884+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `884.4599` n `48` status `ready` deltaP `4.5139` edge `73.6749` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.4752` n `39` status `ready` deltaP `1.9114` edge `62.8674` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.9415` n `48` status `ready` deltaP `9.6037` edge `32.4311` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2452` n `48` status `ready` deltaP `3.2186` edge `13.4227` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `125.9797` n `39` status `ready` deltaP `-3.1784` edge `10.5292` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.4665` n `48` status `ready` deltaP `37.3264` edge `1.2727` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.4182` n `48` status `ready` deltaP `33.1597` edge `1.3286` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.7673` n `48` status `ready` deltaP `22.9166` edge `0.9213` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.4362` n `39` status `ready` deltaP `39.5967` edge `0.331` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6361` n `48` status `ready` deltaP `31.9613` edge `0.0279` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.5375` n `48` status `ready` deltaP `35.2431` edge `0.1149` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4828` n `48` status `ready` deltaP `22.1037` edge `0.0818` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.451` n `48` status `ready` deltaP `23.6111` edge `0.2111` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.1242` n `39` status `ready` deltaP `25.1486` edge `0.0435` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.9554` n `48` status `ready` deltaP `24.3056` edge `0.0381` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `1.8477` n `48` status `ready` deltaP `8.9431` edge `0.1808` maxDD `-3.5821`
- `market_context_high->crypto_alt_1h` score `1.6019` n `48` status `ready` deltaP `14.9077` edge `0.0767` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0925` n `39` status `ready` deltaP `17.8588` edge `0.0066` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8454` n `39` status `ready` deltaP `15.7091` edge `0.0368` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6789` n `48` status `ready` deltaP `15.6312` edge `0.0046` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
