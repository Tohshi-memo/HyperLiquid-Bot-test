# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T22:52:38.357516+00:00`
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

- `market_context_high->unknown_24h` score `900.2831` n `48` status `ready` deltaP `4.5139` edge `74.9935` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.4387` n `39` status `ready` deltaP `2.2162` edge `62.529` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.9051` n `48` status `ready` deltaP `9.9085` edge `32.0927` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.6016` n `48` status `ready` deltaP `3.2186` edge `13.7024` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.8029` n `39` status `ready` deltaP `-3.1784` edge `11.8478` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.7885` n `48` status `ready` deltaP `36.1111` edge `1.2243` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.1444` n `48` status `ready` deltaP `31.9444` edge `1.3016` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.3825` n `48` status `ready` deltaP `22.2222` edge `0.8766` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.3278` n `39` status `ready` deltaP `38.3814` edge `0.3252` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5668` n `48` status `ready` deltaP `31.1992` edge `0.0272` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.447` n `48` status `ready` deltaP `34.0278` edge `0.1114` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4086` n `48` status `ready` deltaP `21.3415` edge `0.0807` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.3917` n `48` status `ready` deltaP `23.6111` edge `0.2035` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.05` n `39` status `ready` deltaP `24.3864` edge `0.0424` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.8174` n `48` status `ready` deltaP `23.0903` edge `0.0347` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6091` n `48` status `ready` deltaP `15.2071` edge `0.0753` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.4806` n `48` status `ready` deltaP `8.0284` edge `0.1563` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0231` n `39` status `ready` deltaP `17.0967` edge `0.0059` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7925` n `39` status `ready` deltaP `14.9469` edge `0.0351` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6797` n `48` status `ready` deltaP `15.6312` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
