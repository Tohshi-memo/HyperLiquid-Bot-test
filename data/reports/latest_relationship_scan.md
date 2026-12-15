# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T00:52:27.941318+00:00`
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

- `market_context_high->unknown_24h` score `880.2359` n `48` status `ready` deltaP `4.5139` edge `73.3229` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.4534` n `39` status `ready` deltaP `1.7589` edge `62.8666` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.9197` n `48` status `ready` deltaP `9.4512` edge `32.4303` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2225` n `48` status `ready` deltaP `3.0689` edge `13.4218` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `121.7557` n `39` status `ready` deltaP `-3.1784` edge `10.1772` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.5752` n `48` status `ready` deltaP `37.5` edge `1.2806` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.4545` n `48` status `ready` deltaP `33.3333` edge `1.3321` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.8325` n `48` status `ready` deltaP `23.0902` edge `0.9285` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.4538` n `39` status `ready` deltaP `39.7703` edge `0.3321` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6361` n `48` status `ready` deltaP `31.9613` edge `0.0279` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.5504` n `48` status `ready` deltaP `35.4167` edge `0.1154` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.484` n `48` status `ready` deltaP `22.1037` edge `0.0819` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.4596` n `48` status `ready` deltaP `23.6111` edge `0.2122` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.1254` n `39` status `ready` deltaP `25.1486` edge `0.0436` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.9741` n `48` status `ready` deltaP `24.4792` edge `0.0385` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `1.9031` n `48` status `ready` deltaP `9.0955` edge `0.1844` maxDD `-3.5821`
- `market_context_high->crypto_alt_1h` score `1.6067` n `48` status `ready` deltaP `14.9077` edge `0.0771` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0925` n `39` status `ready` deltaP `17.8588` edge `0.0066` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8549` n `39` status `ready` deltaP `15.8615` edge `0.037` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6781` n `48` status `ready` deltaP `15.6312` edge `0.0045` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
