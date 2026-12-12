# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T20:52:36.452476+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9907`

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

- `market_context_high->unknown_24h` score `924.4806` n `33` status `ready` deltaP `2.2569` edge `77.025` maxDD `0.0`
- `news_risk_high->unknown_1h` score `197.0652` n `32` status `ready` deltaP `5.8757` edge `16.3983` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `190.155` n `32` status `ready` deltaP `2.2569` edge `15.8312` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.7093` n `50` status `ready` deltaP `4.4024` edge `15.6236` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `68.6688` n `32` status `ready` deltaP `48.0903` edge `5.4018` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.0855` n `32` status `ready` deltaP `37.6736` edge `3.8393` maxDD `0.0`
- `market_context_high->equity_24h` score `28.2333` n `33` status `ready` deltaP `40.4514` edge `2.0831` maxDD `0.0`
- `news_risk_high->unknown_4h` score `16.1267` n `32` status `ready` deltaP `3.2774` edge `1.327` maxDD `-0.0636`
- `news_risk_high->crypto_major_4h` score `13.721` n `32` status `ready` deltaP `35.061` edge `0.9486` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `13.2688` n `33` status `ready` deltaP `34.6433` edge `0.8818` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `12.2396` n `32` status `ready` deltaP `31.0764` edge `0.83` maxDD `-0.7099`
- `news_risk_high->commodity_24h` score `8.3828` n `32` status `ready` deltaP `43.2292` edge `0.4593` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3431` n `32` status `ready` deltaP `57.4653` edge `0.3164` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.9911` n `32` status `ready` deltaP `51.6006` edge `0.0847` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8414` n `32` status `ready` deltaP `39.2361` edge `0.1467` maxDD `-0.0523`
- `news_risk_high->crypto_major_1h` score `3.5931` n `32` status `ready` deltaP `16.5045` edge `0.2872` maxDD `-5.8243`
- `market_context_high->crypto_major_24h` score `3.5189` n `33` status `ready` deltaP `14.757` edge `0.4415` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.4872` n `50` status `ready` deltaP `17.2378` edge `0.2264` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.0318` n `33` status `ready` deltaP `36.6951` edge `0.0452` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `2.7531` n `50` status `ready` deltaP `11.561` edge `0.4701` maxDD `-10.204`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
