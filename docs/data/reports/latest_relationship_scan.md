# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T21:22:27.301625+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10589`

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

- `news_risk_high->unknown_4h` score `769.4966` n `37` status `ready` deltaP `0.8446` edge `64.1263` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `512.8248` n `52` status `ready` deltaP `2.4306` edge `42.7192` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.5836` n `57` status `ready` deltaP `4.4956` edge `16.3625` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `58.261` n `57` status `ready` deltaP `3.5456` edge `4.8385` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.9122` n `52` status `ready` deltaP `30.9028` edge `1.12` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9585` n `52` status `ready` deltaP `30.4888` edge `0.986` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.2853` n `52` status `ready` deltaP `16.2927` edge `0.6618` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.091` n `52` status `ready` deltaP `21.3008` edge `0.1626` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7313` n `57` status `ready` deltaP `11.7832` edge `0.2355` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.5399` n `52` status `ready` deltaP `23.1437` edge `0.0961` maxDD `-0.432`
- `news_risk_high->metal_4h` score `2.0007` n `37` status `ready` deltaP `25.6757` edge `0.0297` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.9059` n `57` status `ready` deltaP `6.2928` edge `0.4679` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.768` n `57` status `ready` deltaP `16.6667` edge `0.061` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5464` n `57` status `ready` deltaP `21.2452` edge `0.0184` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4855` n `57` status `ready` deltaP `12.6431` edge `0.0821` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1688` n `52` status `ready` deltaP `24.6795` edge `0.0225` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.0078` n `37` status `ready` deltaP `16.4017` edge `0.053` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6419` n `57` status `ready` deltaP `3.5955` edge `0.1262` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.5362` n `37` status `ready` deltaP `15.1286` edge `0.0025` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4452` n `57` status `ready` deltaP `14.2242` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
