# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T09:07:31.753793+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `64.3809` n `31` status `ready` deltaP `3.1824` edge `5.3673` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `0.8131` n `31` status `ready` deltaP `17.1431` edge `0.0027` maxDD `-0.0197`
- `news_risk_high->metal_1h` score `0.6955` n `31` status `ready` deltaP `11.8215` edge `0.0005` maxDD `-0.0414`
- `market_context_high->metal_24h` score `0.0868` n `140` status `ready` deltaP `10.1288` edge `0.0475` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `-0.0565` n `31` status `ready` deltaP `3.9405` edge `0.0169` maxDD `-1.3663`
- `market_context_high->metal_1h` score `-0.3443` n `140` status `ready` deltaP `4.4483` edge `0.0049` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.4136` n `31` status `ready` deltaP `4.4717` edge `-0.02` maxDD `-2.3599`
- `market_context_high->index_1h` score `-0.453` n `140` status `ready` deltaP `2.2455` edge `-0.0007` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.63` n `140` status `ready` deltaP `8.0314` edge `-0.0034` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6868` n `140` status `ready` deltaP `-0.5988` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->commodity_1h` score `-0.9285` n `31` status `ready` deltaP `-9.2766` edge `-0.0034` maxDD `-0.3036`
- `market_context_high->commodity_1h` score `-1.0088` n `140` status `ready` deltaP `-1.9034` edge `-0.0101` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.03` n `140` status `ready` deltaP `-0.392` edge `0.0039` maxDD `-2.3332`
- `market_context_high->index_4h` score `-1.0897` n `140` status `ready` deltaP `-5.1917` edge `0.0026` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.1387` n `140` status `ready` deltaP `-0.5224` edge `0.0096` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6475` n `140` status `ready` deltaP `-0.1045` edge `-0.0023` maxDD `-1.0771`
- `news_risk_high->index_1h` score `-2.4206` n `31` status `ready` deltaP `-25.1739` edge `-0.0067` maxDD `-0.175`
- `market_context_high->equity_4h` score `-2.5722` n `140` status `ready` deltaP `-8.6106` edge `-0.0151` maxDD `-12.5811`
- `news_risk_high->equity_1h` score `-2.6183` n `31` status `ready` deltaP `-16.9113` edge `-0.0495` maxDD `-1.1428`
- `market_context_high->equity_1h` score `-2.8563` n `140` status `ready` deltaP `-4.5381` edge `-0.0264` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
