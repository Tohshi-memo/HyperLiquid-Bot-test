# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T13:37:32.424595+00:00`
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

- `news_risk_high->unknown_24h` score `1078.52` n `31` status `ready` deltaP `10.2253` edge `89.8085` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8514` n `74` status `ready` deltaP `-3.8072` edge `1.7906` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7789` n `31` status `ready` deltaP `43.7413` edge `0.1127` maxDD `-0.1522`
- `news_risk_high->metal_24h` score `3.3403` n `31` status `ready` deltaP `43.6742` edge `-0.0128` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5483` n `31` status `ready` deltaP `32.2916` edge `0.0224` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.6772` n `64` status `ready` deltaP `19.6265` edge `-0.0008` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5659` n `74` status `ready` deltaP `10.6611` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1913` n `74` status `ready` deltaP `7.5174` edge `-0.002` maxDD `-0.221`
- `news_risk_high->fx_4h` score `0.1602` n `64` status `ready` deltaP `11.3948` edge `0.0025` maxDD `-0.3012`
- `market_context_high->metal_24h` score `-0.2216` n `138` status `ready` deltaP `5.2684` edge `0.0542` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2547` n `74` status `ready` deltaP `-0.6069` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2773` n `74` status `ready` deltaP `4.9523` edge `0.03` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3253` n `138` status `ready` deltaP `4.6776` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.3725` n `138` status `ready` deltaP `10.6109` edge `0.0291` maxDD `-1.4739`
- `market_context_high->index_1h` score `-0.4868` n `138` status `ready` deltaP `1.3712` edge `0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5172` n `138` status `ready` deltaP `9.8709` edge `-0.0012` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5929` n `138` status `ready` deltaP `0.5749` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.6691` n `74` status `ready` deltaP `1.8086` edge `-0.0028` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8837` n `138` status `ready` deltaP `-2.1739` edge `0.0089` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9827` n `138` status `ready` deltaP `-0.1878` edge `0.0086` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
