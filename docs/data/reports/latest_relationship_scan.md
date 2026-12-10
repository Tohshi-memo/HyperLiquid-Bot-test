# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T13:52:40.588750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10639`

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

- `market_context_high->unknown_24h` score `852.7127` n `31` status `ready` deltaP `3.2986` edge `71.0374` maxDD `0.0`
- `news_risk_high->unknown_24h` score `175.4231` n `49` status `ready` deltaP `3.2986` edge `14.5966` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.5651` n `49` status `ready` deltaP `44.7457` edge `6.5271` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8922` n `49` status `ready` deltaP `39.0625` edge `5.4806` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1906` n `31` status `ready` deltaP `35.8367` edge `2.284` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.45` n `31` status `ready` deltaP `46.1806` edge `2.1463` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0643` n `31` status `ready` deltaP `52.439` edge `1.4891` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.5811` n `31` status `ready` deltaP `15.3842` edge `1.6925` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.2114` n `49` status `ready` deltaP `40.0582` edge `1.1011` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.899` n `49` status `ready` deltaP `32.0308` edge `0.9982` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `13.1588` n `49` status `ready` deltaP `1.8666` edge `1.0995` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.5451` n `49` status `ready` deltaP `28.6772` edge `0.7672` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9778` n `31` status `ready` deltaP `29.7306` edge `0.684` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.9493` n `49` status `ready` deltaP `40.3097` edge `0.3593` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2719` n `49` status `ready` deltaP `44.9617` edge `0.1538` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0109` n `49` status `ready` deltaP `47.612` edge `0.1044` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.6643` n `31` status `ready` deltaP `15.7137` edge `0.3126` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1726` n `49` status `ready` deltaP `44.8606` edge `0.0676` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2879` n `31` status `ready` deltaP `27.3185` edge `0.1306` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3603` n `49` status `ready` deltaP `30.0741` edge `0.0143` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
