# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T16:52:29.803197+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12738`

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

- `news_risk_high->unknown_24h` score `1064.0975` n `32` status `ready` deltaP `9.3588` edge `88.6124` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7781` n `74` status `ready` deltaP `-3.5078` edge `1.7825` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.6117` n `32` status `ready` deltaP `42.9701` edge `0.1101` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2578` n `32` status `ready` deltaP `42.8076` edge `-0.0139` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6003` n `32` status `ready` deltaP `32.8964` edge `0.0227` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.1899` n `74` status `ready` deltaP `21.3868` edge `-0.0002` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6879` n `74` status `ready` deltaP `16.6735` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_24h` score `0.5035` n `125` status `ready` deltaP `14.7258` edge `0.0343` maxDD `-1.2412`
- `market_context_high->equity_24h` score `0.3001` n `125` status `ready` deltaP `9.6333` edge `0.3702` maxDD `-17.009`
- `market_context_high->metal_24h` score `0.2831` n `125` status `ready` deltaP `8.4076` edge `0.067` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1905` n `74` status `ready` deltaP `7.5174` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2282` n `74` status `ready` deltaP `5.7008` edge `0.0313` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2625` n `74` status `ready` deltaP `-0.7566` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.3741` n `132` status `ready` deltaP `3.4613` edge `0.0009` maxDD `-0.7546`
- `market_context_high->metal_1h` score `-0.3829` n `132` status `ready` deltaP `3.5248` edge `0.0061` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.5723` n `125` status `ready` deltaP `9.0512` edge `-0.0028` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6504` n `74` status `ready` deltaP `2.108` edge `-0.0024` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.6505` n `125` status `ready` deltaP `1.6951` edge `0.011` maxDD `-0.7887`
- `market_context_high->fx_1h` score `-0.7541` n `132` status `ready` deltaP `-1.3655` edge `-0.0026` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
