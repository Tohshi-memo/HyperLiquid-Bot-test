# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T22:22:29.096771+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8901`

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

- `market_context_high->unknown_24h` score `900.1835` n `48` status `ready` deltaP `4.5139` edge `74.9852` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.4447` n `39` status `ready` deltaP `2.2162` edge `62.5295` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.9111` n `48` status `ready` deltaP `9.9085` edge `32.0932` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.598` n `48` status `ready` deltaP `3.2186` edge `13.7021` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.7033` n `39` status `ready` deltaP `-3.1784` edge `11.8395` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.6107` n `48` status `ready` deltaP `35.7639` edge `1.2118` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.0538` n `48` status `ready` deltaP `31.5972` edge `1.2923` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.2615` n `48` status `ready` deltaP `21.875` edge `0.8634` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.2972` n `39` status `ready` deltaP `38.0342` edge `0.3236` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5668` n `48` status `ready` deltaP `31.1992` edge `0.0272` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.4203` n `48` status `ready` deltaP `33.6806` edge `0.1103` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.3746` n `48` status `ready` deltaP `21.0366` edge `0.0799` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.373` n `48` status `ready` deltaP `23.6111` edge `0.2011` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.016` n `39` status `ready` deltaP `24.0815` edge `0.0416` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.7788` n `48` status `ready` deltaP `22.7431` edge `0.0338` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.5503` n `48` status `ready` deltaP `15.0574` edge `0.0714` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.3662` n `48` status `ready` deltaP `7.7235` edge `0.1488` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0231` n `39` status `ready` deltaP `17.0967` edge `0.0059` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.787` n `39` status `ready` deltaP `14.9469` edge `0.0344` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6797` n `48` status `ready` deltaP `15.6312` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
