# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T22:37:32.283493+00:00`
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

- `market_context_high->unknown_24h` score `900.2339` n `48` status `ready` deltaP `4.5139` edge `74.9894` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.4423` n `39` status `ready` deltaP `2.2162` edge `62.5293` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.9087` n `48` status `ready` deltaP `9.9085` edge `32.093` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.6028` n `48` status `ready` deltaP `3.2186` edge `13.7025` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.7537` n `39` status `ready` deltaP `-3.1784` edge `11.8437` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.693` n `48` status `ready` deltaP `35.9375` edge `1.2175` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.0979` n `48` status `ready` deltaP `31.7708` edge `1.2968` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.3158` n `48` status `ready` deltaP `22.0486` edge `0.8692` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.3125` n `39` status `ready` deltaP `38.2078` edge `0.3244` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5546` n `48` status `ready` deltaP `31.0467` edge `0.0272` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.4333` n `48` status `ready` deltaP `33.8542` edge `0.1108` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.3904` n `48` status `ready` deltaP `21.189` edge `0.0802` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.3824` n `48` status `ready` deltaP `23.6111` edge `0.2023` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.0318` n `39` status `ready` deltaP `24.2339` edge `0.0419` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.7987` n `48` status `ready` deltaP `22.9167` edge `0.0343` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.5851` n `48` status `ready` deltaP `15.2071` edge `0.0733` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.418` n `48` status `ready` deltaP `7.876` edge `0.1521` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0109` n `39` status `ready` deltaP `16.9442` edge `0.0059` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7894` n `39` status `ready` deltaP `14.9469` edge `0.0347` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6797` n `48` status `ready` deltaP `15.6312` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
