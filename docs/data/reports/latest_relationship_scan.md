# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T16:22:35.664477+00:00`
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

- `news_risk_high->unknown_24h` score `1068.4151` n `32` status `ready` deltaP `9.3588` edge `88.9722` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7505` n `74` status `ready` deltaP `-3.3581` edge `1.7792` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5767` n `32` status `ready` deltaP `42.6235` edge `0.1095` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2578` n `32` status `ready` deltaP `42.8076` edge `-0.0139` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6027` n `32` status `ready` deltaP `32.8964` edge `0.0229` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.2155` n `74` status `ready` deltaP `21.6916` edge `-0.0001` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.6879` n `74` status `ready` deltaP `16.6735` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_24h` score `0.3456` n `127` status `ready` deltaP `14.1527` edge `0.0333` maxDD `-1.2412`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `7.3677` edge `-0.0021` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.1705` n `127` status `ready` deltaP `7.3745` edge `0.0645` maxDD `-3.6233`
- `market_context_high->equity_24h` score `-0.0161` n `127` status `ready` deltaP `8.3544` edge `0.3508` maxDD `-17.3519`
- `news_risk_high->index_1h` score `-0.2461` n `74` status `ready` deltaP `-0.4572` edge `-0.0013` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2477` n `74` status `ready` deltaP `5.4014` edge `0.0308` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3506` n `132` status `ready` deltaP `4.1327` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4376` n `132` status `ready` deltaP `2.2455` edge `0.0009` maxDD `-0.7577`
- `market_context_high->commodity_4h` score `-0.5617` n `127` status `ready` deltaP `9.21` edge `-0.0025` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6395` n `74` status `ready` deltaP `2.2577` edge `-0.002` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.6954` n `127` status `ready` deltaP `0.8762` edge `0.0107` maxDD `-0.7887`
- `market_context_high->fx_1h` score `-0.7529` n `132` status `ready` deltaP `-1.3655` edge `-0.0025` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
