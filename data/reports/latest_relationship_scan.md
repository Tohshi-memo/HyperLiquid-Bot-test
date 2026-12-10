# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T10:37:30.051731+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10381`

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

- `market_context_high->unknown_24h` score `828.0815` n `31` status `ready` deltaP `3.2986` edge `68.9848` maxDD `0.0`
- `news_risk_high->unknown_24h` score `150.7919` n `49` status `ready` deltaP `3.2986` edge `12.544` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0121` n `49` status `ready` deltaP `43.8776` edge `6.4868` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.9229` n `49` status `ready` deltaP `39.2361` edge `5.482` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2213` n `31` status `ready` deltaP `36.0103` edge `2.2854` maxDD `-0.2287`
- `market_context_high->equity_24h` score `30.0547` n `31` status `ready` deltaP `47.0486` edge `2.1909` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.0034` n `31` status `ready` deltaP `51.372` edge `1.4078` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.028` n `31` status `ready` deltaP `14.5161` edge `1.6522` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.816` n `49` status `ready` deltaP `40.9262` edge `1.1457` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.838` n `49` status `ready` deltaP `30.9638` edge `0.9169` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `11.1885` n `49` status `ready` deltaP `1.5672` edge `0.9373` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.5259` n `49` status `ready` deltaP `27.4577` edge `0.6904` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.9586` n `31` status `ready` deltaP `28.5111` edge `0.6072` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2066` n `49` status `ready` deltaP `41.3513` edge `0.3738` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4926` n `49` status `ready` deltaP `47.045` edge `0.1583` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3337` n `49` status `ready` deltaP `48.8273` edge `0.1232` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.6929` n `31` status `ready` deltaP `16.4622` edge `0.31` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2766` n `49` status `ready` deltaP `45.4704` edge `0.0722` maxDD `-0.183`
- `market_context_high->index_24h` score `3.5085` n `31` status `ready` deltaP `29.4018` edge `0.1351` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3883` n `49` status `ready` deltaP `30.3789` edge `0.0146` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
