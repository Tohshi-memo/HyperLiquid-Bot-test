# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T01:37:24.213724+00:00`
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

- `market_context_high->unknown_24h` score `867.5795` n `48` status `ready` deltaP `4.5139` edge `72.2682` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.4788` n `39` status `ready` deltaP `1.9114` edge `62.8677` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.9451` n `48` status `ready` deltaP `9.6037` edge `32.4314` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2441` n `48` status `ready` deltaP `3.0689` edge `13.4236` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `109.0993` n `39` status `ready` deltaP `-3.1784` edge `9.1225` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.912` n `48` status `ready` deltaP `38.0208` edge `1.3052` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5931` n `48` status `ready` deltaP `33.8541` edge `1.3464` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.0382` n `48` status `ready` deltaP `23.6111` edge `0.9514` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.509` n `39` status `ready` deltaP `40.2912` edge `0.3357` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6373` n `48` status `ready` deltaP `31.9613` edge `0.028` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.5946` n `48` status `ready` deltaP `35.9375` edge `0.1176` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4822` n `48` status `ready` deltaP `23.6111` edge `0.2151` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.473` n `48` status `ready` deltaP `21.9512` edge `0.082` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `2.1144` n `39` status `ready` deltaP `24.9961` edge `0.0437` maxDD `-0.0649`
- `market_context_high->crypto_alt_4h` score `2.0921` n `48` status `ready` deltaP `9.5528` edge `0.1971` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9976` n `48` status `ready` deltaP `24.6528` edge `0.0393` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6798` n `48` status `ready` deltaP `15.3568` edge `0.0802` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0937` n `39` status `ready` deltaP `17.8588` edge `0.0067` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8857` n `39` status `ready` deltaP `16.3188` edge `0.0379` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.775` n `48` status `ready` deltaP `1.2704` edge `0.3564` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
