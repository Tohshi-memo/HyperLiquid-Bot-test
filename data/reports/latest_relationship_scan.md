# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T12:52:43.612386+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10361`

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

- `market_context_high->unknown_24h` score `842.6735` n `31` status `ready` deltaP `3.2986` edge `70.2008` maxDD `0.0`
- `news_risk_high->unknown_24h` score `165.3839` n `49` status `ready` deltaP `3.2986` edge `13.76` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.1952` n `49` status `ready` deltaP `44.0512` edge `6.5009` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8418` n `49` status `ready` deltaP `39.0625` edge `5.4764` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1402` n `31` status `ready` deltaP `35.8367` edge `2.2798` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.5292` n `31` status `ready` deltaP `46.1806` edge `2.1529` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.7823` n `31` status `ready` deltaP `52.439` edge `1.4656` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.2111` n `31` status `ready` deltaP `14.6897` edge `1.6663` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.2906` n `49` status `ready` deltaP `40.0582` edge `1.1077` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.617` n `49` status `ready` deltaP `32.0308` edge `0.9747` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.3723` n `49` status `ready` deltaP `28.6772` edge `0.7528` maxDD `-3.0365`
- `news_risk_high->unknown_1h` score `9.9633` n `49` status `ready` deltaP `1.5672` edge `0.8352` maxDD `-0.5632`
- `market_context_high->crypto_alt_4h` score `9.805` n `31` status `ready` deltaP `29.7306` edge `0.6696` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.0582` n `49` status `ready` deltaP `40.8305` edge `0.3649` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3232` n `49` status `ready` deltaP `45.4825` edge `0.1546` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1047` n `49` status `ready` deltaP `47.9592` edge `0.1099` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.4603` n `31` status `ready` deltaP `15.564` edge `0.2966` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1894` n `49` status `ready` deltaP `44.8606` edge `0.069` maxDD `-0.183`
- `market_context_high->index_24h` score `3.3391` n `31` status `ready` deltaP `27.8393` edge `0.1314` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3347` n `49` status `ready` deltaP `29.7692` edge `0.0142` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
