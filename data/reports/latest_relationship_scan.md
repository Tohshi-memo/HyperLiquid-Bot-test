# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T06:07:45.512381+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8868`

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

- `market_context_high->unknown_24h` score `774.772` n `48` status `ready` deltaP `4.3403` edge `64.5354` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.1997` n `39` status `ready` deltaP `2.6736` edge `62.6727` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `387.6661` n `48` status `ready` deltaP `10.3659` edge `32.2364` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9545` n `48` status `ready` deltaP `3.0689` edge `13.7328` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.3301` n `48` status `ready` deltaP `38.5417` edge `1.4199` maxDD `-2.2802`
- `news_risk_high->unknown_24h` score `16.2918` n `39` status `ready` deltaP `-3.352` edge `1.3897` maxDD `-0.1095`
- `market_context_high->equity_24h` score `11.6697` n `48` status `ready` deltaP `34.2014` edge `1.3539` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.0143` n `48` status `ready` deltaP `24.6527` edge `1.0696` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.8189` n `39` status `ready` deltaP `43.4162` edge `0.3546` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.7972` n `48` status `ready` deltaP `11.9918` edge `0.2396` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6881` n `48` status `ready` deltaP `36.8056` edge `0.1238` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5913` n `48` status `ready` deltaP `31.6565` edge `0.0262` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.5017` n `48` status `ready` deltaP `23.6111` edge `0.2176` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.2694` n `48` status `ready` deltaP `20.4268` edge `0.0752` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0108` n `48` status `ready` deltaP `24.6528` edge `0.0404` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9136` n `48` status `ready` deltaP `16.7041` edge `0.0907` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.9108` n `39` status `ready` deltaP `23.4717` edge `0.0369` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.2191` n `48` status `ready` deltaP `3.5569` edge `0.3981` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0477` n `39` status `ready` deltaP `17.554` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.008` n `39` status `ready` deltaP `17.9957` edge `0.0424` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
