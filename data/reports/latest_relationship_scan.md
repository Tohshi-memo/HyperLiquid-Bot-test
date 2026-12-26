# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T12:52:31.836116+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12575`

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

- `news_risk_high->unknown_24h` score `993.0742` n `31` status `ready` deltaP `7.5194` edge `82.7155` maxDD `-0.4222`
- `news_risk_high->unknown_1h` score `20.25` n `74` status `ready` deltaP `-5.0089` edge `1.7485` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.1306` n `31` status `ready` deltaP `46.4471` edge `0.1179` maxDD `0.0`
- `news_risk_high->metal_24h` score `3.0479` n `31` status `ready` deltaP `40.9683` edge `-0.0145` maxDD `-0.0373`
- `news_risk_high->fx_24h` score `2.3096` n `31` status `ready` deltaP `29.4125` edge `0.0217` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.5702` n `62` status `ready` deltaP `17.614` edge `-0.0011` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.4925` n `74` status `ready` deltaP `9.7589` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.2465` n `62` status `ready` deltaP `13.0556` edge `0.0025` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.2068` n `74` status `ready` deltaP `7.8168` edge `-0.002` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.2239` n `139` status `ready` deltaP `5.3452` edge `0.0535` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2547` n `74` status `ready` deltaP `-0.6069` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3322` n `139` status `ready` deltaP `4.56` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.3429` n `74` status `ready` deltaP `3.7506` edge `0.0296` maxDD `-3.8849`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.467` n `139` status `ready` deltaP `1.7361` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5059` n `139` status `ready` deltaP `10.073` edge `-0.0011` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5862` n `139` status `ready` deltaP `0.6591` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.7581` n `74` status `ready` deltaP `0.7566` edge `-0.0072` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8641` n `139` status `ready` deltaP `-1.7986` edge `0.0089` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9797` n `139` status `ready` deltaP `-0.1163` edge `0.0085` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
