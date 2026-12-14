# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T17:37:34.456168+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `903.9908` n `48` status `ready` deltaP `3.8194` edge `75.3071` maxDD `0.0`
- `news_risk_high->unknown_4h` score `759.4574` n `39` status `ready` deltaP `1.7589` edge `63.2836` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `394.9237` n `48` status `ready` deltaP `9.4512` edge `32.8473` maxDD `0.0`
- `news_risk_high->unknown_24h` score `226.8397` n `37` status `ready` deltaP `-4.2887` edge `18.9416` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `162.8221` n `48` status `ready` deltaP `2.9192` edge `13.5561` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.2704` n `48` status `ready` deltaP `32.4653` edge `1.1221` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.5024` n `48` status `ready` deltaP `28.2986` edge `1.1154` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `6.9398` n `37` status `ready` deltaP `40.4561` edge `0.3251` maxDD `-0.3194`
- `market_context_high->crypto_major_24h` score `6.6906` n `48` status `ready` deltaP `19.7916` edge `0.8041` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.523` n `48` status `ready` deltaP `30.7418` edge `0.0266` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1763` n `48` status `ready` deltaP `30.3819` edge `0.101` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1576` n `48` status `ready` deltaP `23.2639` edge `0.1758` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0631` n `48` status `ready` deltaP `18.5976` edge `0.0702` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.7045` n `39` status `ready` deltaP `21.6425` edge `0.0319` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.4141` n `48` status `ready` deltaP `19.4445` edge `0.0254` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.3309` n `48` status `ready` deltaP `13.8598` edge `0.0611` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.9793` n `39` status `ready` deltaP `16.6393` edge `0.0053` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.8932` n `48` status `ready` deltaP `6.6565` edge `0.1165` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `0.8635` n `39` status `ready` deltaP `15.8615` edge `0.0381` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6953` n `48` status `ready` deltaP `15.9306` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
