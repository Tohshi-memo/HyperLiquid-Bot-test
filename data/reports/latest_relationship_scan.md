# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T23:52:28.677239+00:00`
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

- `market_context_high->unknown_24h` score `897.0395` n `48` status `ready` deltaP `4.5139` edge `74.7232` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.3601` n `39` status `ready` deltaP `2.0638` edge `62.8568` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.8265` n `48` status `ready` deltaP `9.7561` edge `32.4205` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.1084` n `48` status `ready` deltaP `3.2186` edge `13.4113` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `138.5593` n `39` status `ready` deltaP `-3.1784` edge `11.5775` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.162` n `48` status `ready` deltaP `36.8056` edge `1.2508` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.303` n `48` status `ready` deltaP `32.6389` edge `1.3173` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.5787` n `48` status `ready` deltaP `22.3958` edge `0.9006` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.3857` n `39` status `ready` deltaP `39.0759` edge `0.328` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6203` n `48` status `ready` deltaP `31.8089` edge `0.0276` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.4979` n `48` status `ready` deltaP `34.7222` edge `0.1133` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4658` n `48` status `ready` deltaP `21.9512` edge `0.0814` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.4261` n `48` status `ready` deltaP `23.6111` edge `0.2079` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.1072` n `39` status `ready` deltaP `24.9961` edge `0.0431` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.8958` n `48` status `ready` deltaP `23.7848` edge `0.0366` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `1.6791` n `48` status `ready` deltaP `8.4857` edge `0.1698` maxDD `-3.5821`
- `market_context_high->crypto_alt_1h` score `1.6199` n `48` status `ready` deltaP `15.0574` edge `0.0772` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0767` n `39` status `ready` deltaP `17.7064` edge `0.0063` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8146` n `39` status `ready` deltaP `15.2518` edge `0.0359` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
