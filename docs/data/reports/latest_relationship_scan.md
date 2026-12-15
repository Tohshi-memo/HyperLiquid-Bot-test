# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T08:22:32.911179+00:00`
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

- `news_risk_high->unknown_4h` score `755.4505` n `39` status `ready` deltaP `2.6736` edge `62.9436` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `729.3256` n `48` status `ready` deltaP `4.3403` edge `60.7482` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.9169` n `48` status `ready` deltaP `10.3659` edge `32.5073` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8921` n `48` status `ready` deltaP `2.9192` edge `13.7286` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.0153` n `48` status `ready` deltaP `38.5417` edge `1.477` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.58` n `48` status `ready` deltaP `34.2014` edge `1.3424` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.6908` n `48` status `ready` deltaP `25.3472` edge `1.1517` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9304` n `39` status `ready` deltaP `44.6314` edge `0.3608` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.1206` n `48` status `ready` deltaP `13.3638` edge `0.2574` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6928` n `48` status `ready` deltaP `36.8056` edge `0.1244` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5062` n `48` status `ready` deltaP `30.7418` edge `0.0252` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4763` n `48` status `ready` deltaP `23.4375` edge `0.2155` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.1056` n `48` status `ready` deltaP `19.0549` edge `0.0707` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.006` n `48` status `ready` deltaP `24.6528` edge `0.04` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9856` n `48` status `ready` deltaP `17.0035` edge `0.0947` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.747` n `39` status `ready` deltaP `22.0998` edge `0.0324` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4546` n `48` status `ready` deltaP `4.3191` edge `0.4232` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0094` n `39` status `ready` deltaP `17.8432` edge `0.0436` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9625` n `39` status `ready` deltaP `16.6393` edge `0.0039` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.8243` n `48` status `ready` deltaP `4.878` edge `0.1502` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
