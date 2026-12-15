# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T00:07:25.489788+00:00`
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

- `market_context_high->unknown_24h` score `892.9031` n `48` status `ready` deltaP `4.5139` edge `74.3785` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.4993` n `39` status `ready` deltaP `2.0638` edge `62.8684` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.9657` n `48` status `ready` deltaP `9.7561` edge `32.4321` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2536` n `48` status `ready` deltaP `3.2186` edge `13.4234` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `134.4229` n `39` status `ready` deltaP `-3.1784` edge `11.2328` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.2539` n `48` status `ready` deltaP `36.9792` edge `1.2573` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.3424` n `48` status `ready` deltaP `32.8125` edge `1.3212` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.6338` n `48` status `ready` deltaP `22.5694` edge `0.9065` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.4025` n `39` status `ready` deltaP `39.2495` edge `0.329` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6337` n `48` status `ready` deltaP `31.9613` edge `0.0277` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.5108` n `48` status `ready` deltaP `34.8958` edge `0.1138` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4816` n `48` status `ready` deltaP `22.1037` edge `0.0817` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.4346` n `48` status `ready` deltaP `23.6111` edge `0.209` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.123` n `39` status `ready` deltaP `25.1486` edge `0.0434` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.9157` n `48` status `ready` deltaP `23.9584` edge `0.0371` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `1.7357` n `48` status `ready` deltaP `8.6382` edge `0.1735` maxDD `-3.5821`
- `market_context_high->crypto_alt_1h` score `1.5959` n `48` status `ready` deltaP `14.9077` edge `0.0762` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0901` n `39` status `ready` deltaP `17.8588` edge `0.0064` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8256` n `39` status `ready` deltaP `15.4042` edge `0.0363` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
