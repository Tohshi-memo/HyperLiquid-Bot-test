# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T10:20:01.259471+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10101`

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

- `market_context_high->unknown_24h` score `822.6011` n `31` status `ready` deltaP `3.2986` edge `68.5281` maxDD `0.0`
- `news_risk_high->unknown_24h` score `145.3115` n `49` status `ready` deltaP `3.2986` edge `12.0873` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0205` n `49` status `ready` deltaP `43.8776` edge `6.4875` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.9325` n `49` status `ready` deltaP `39.2361` edge `5.4828` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2309` n `31` status `ready` deltaP `36.0103` edge `2.2862` maxDD `-0.2287`
- `market_context_high->equity_24h` score `30.1346` n `31` status `ready` deltaP `47.2222` edge `2.1964` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.966` n `31` status `ready` deltaP `51.2195` edge `1.4057` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.0364` n `31` status `ready` deltaP `14.5161` edge `1.6529` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.8959` n `49` status `ready` deltaP `41.0998` edge `1.1512` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.8006` n `49` status `ready` deltaP `30.8113` edge `0.9148` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `11.2113` n `49` status `ready` deltaP `1.5672` edge `0.9392` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.4585` n `49` status `ready` deltaP `27.3052` edge `0.6858` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.8912` n `31` status `ready` deltaP `28.3586` edge `0.6026` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2162` n `49` status `ready` deltaP `41.3513` edge `0.3746` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5137` n `49` status `ready` deltaP `47.2186` edge `0.1589` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3529` n `49` status `ready` deltaP `48.8273` edge `0.1248` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7277` n `31` status `ready` deltaP `16.6119` edge `0.3119` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2814` n `49` status `ready` deltaP `45.4704` edge `0.0726` maxDD `-0.183`
- `market_context_high->index_24h` score `3.5296` n `31` status `ready` deltaP `29.5754` edge `0.1357` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3773` n `49` status `ready` deltaP `30.2265` edge `0.0147` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
