# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T01:22:29.216977+00:00`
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

- `market_context_high->unknown_24h` score `871.7867` n `48` status `ready` deltaP `4.5139` edge `72.6188` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.4558` n `39` status `ready` deltaP `1.7589` edge `62.8668` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.9221` n `48` status `ready` deltaP `9.4512` edge `32.4305` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2069` n `48` status `ready` deltaP `2.9192` edge `13.4215` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `113.3065` n `39` status `ready` deltaP `-3.1784` edge `9.4731` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.8081` n `48` status `ready` deltaP `37.8472` edge `1.2977` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5521` n `48` status `ready` deltaP `33.6805` edge `1.3423` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.973` n `48` status `ready` deltaP `23.4375` edge `0.9442` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.4906` n `39` status `ready` deltaP `40.1175` edge `0.3345` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6373` n `48` status `ready` deltaP `31.9613` edge `0.028` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.5809` n `48` status `ready` deltaP `35.7639` edge `0.117` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4864` n `48` status `ready` deltaP `22.1037` edge `0.0821` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.4775` n `48` status `ready` deltaP `23.6111` edge `0.2145` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.1278` n `39` status `ready` deltaP `25.1486` edge `0.0438` maxDD `-0.0649`
- `market_context_high->crypto_alt_4h` score `2.0247` n `48` status `ready` deltaP `9.4004` edge `0.1925` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9952` n `48` status `ready` deltaP `24.6528` edge `0.0391` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6559` n `48` status `ready` deltaP `15.2071` edge `0.0792` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0937` n `39` status `ready` deltaP `17.8588` edge `0.0067` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8754` n `39` status `ready` deltaP `16.1664` edge `0.0376` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.7343` n `48` status `ready` deltaP `1.1179` edge `0.3522` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
