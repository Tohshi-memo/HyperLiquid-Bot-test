# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T15:37:31.964438+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12710`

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

- `news_risk_high->unknown_24h` score `1075.1495` n `32` status `ready` deltaP `9.3588` edge `89.5334` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.9005` n `74` status `ready` deltaP `-3.2084` edge `1.7907` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.5231` n `32` status `ready` deltaP `42.1036` edge `0.1085` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2602` n `32` status `ready` deltaP `42.8076` edge `-0.0137` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6051` n `32` status `ready` deltaP `32.8964` edge `0.0231` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7799` n `72` status `ready` deltaP `21.5109` edge `-0.0002` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.3944` n `72` status `ready` deltaP `15.7351` edge `0.0036` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_24h` score `0.0743` n `130` status `ready` deltaP `13.3462` edge `0.0319` maxDD `-1.2412`
- `market_context_high->metal_24h` score `0.0129` n `130` status `ready` deltaP `5.8845` edge `0.0613` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2469` n `74` status `ready` deltaP `-0.4572` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2804` n `74` status `ready` deltaP `4.9523` edge `0.0296` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3189` n `132` status `ready` deltaP `4.7405` edge `0.0062` maxDD `-0.9622`
- `market_context_high->equity_24h` score `-0.3224` n `130` status `ready` deltaP `9.0895` edge `0.3428` maxDD `-19.2451`
- `market_context_high->index_1h` score `-0.438` n `132` status `ready` deltaP `2.2455` edge `0.0009` maxDD `-0.762`
- `market_context_high->commodity_4h` score `-0.5061` n `130` status `ready` deltaP `10.2204` edge `-0.0021` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6504` n `74` status `ready` deltaP `2.108` edge `-0.0024` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7517` n `132` status `ready` deltaP `-1.3655` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->index_4h` score `-0.7566` n `130` status `ready` deltaP `-0.1524` edge `0.0101` maxDD `-0.8196`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
