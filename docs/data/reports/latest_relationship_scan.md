# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T03:37:25.337095+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `718.1256` n `39` status `ready` deltaP `-0.2228` edge `59.8525` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `587.224` n `49` status `ready` deltaP `3.125` edge `48.9145` maxDD `0.0`
- `market_context_high->unknown_4h` score `257.3513` n `54` status `ready` deltaP `5.6176` edge `21.419` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `70.9954` n `54` status `ready` deltaP `3.2602` edge `5.9016` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.633` n `49` status `ready` deltaP `30.3819` edge `1.1002` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.1679` n `49` status `ready` deltaP `34.3714` edge `1.0609` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `8.5246` n `49` status `ready` deltaP `17.5241` edge `0.7505` maxDD `-10.5554`
- `market_context_high->metal_24h` score `3.0747` n `49` status `ready` deltaP `21.4711` edge `0.1601` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.7691` n `49` status `ready` deltaP `24.387` edge `0.0924` maxDD `-0.2708`
- `market_context_high->crypto_alt_1h` score `1.9354` n `54` status `ready` deltaP `15.957` edge `0.0975` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.8916` n `54` status `ready` deltaP `17.7563` edge `0.0625` maxDD `-0.1926`
- `market_context_high->fx_4h` score `1.8913` n `54` status `ready` deltaP `23.8144` edge `0.0208` maxDD `-0.0898`
- `market_context_high->crypto_major_4h` score `1.8412` n `54` status `ready` deltaP `6.2952` edge `0.4596` maxDD `-13.5743`
- `market_context_high->crypto_alt_4h` score `1.6698` n `54` status `ready` deltaP `11.5233` edge `0.2237` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `1.5957` n `39` status `ready` deltaP `21.0327` edge `0.0269` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1772` n `39` status `ready` deltaP `18.9103` edge `0.058` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0716` n `49` status `ready` deltaP `22.6899` edge `0.0233` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.9827` n `54` status `ready` deltaP `6.8641` edge `0.1481` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.8528` n `39` status `ready` deltaP `15.2674` edge `0.0039` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.3776` n `39` status `ready` deltaP `10.0223` edge `0.0073` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
