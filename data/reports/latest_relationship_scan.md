# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T06:52:22.514889+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8576`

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

- `market_context_high->equity_24h` score `4.4137` n `36` status `ready` deltaP `10.7639` edge `0.3151` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4748` n `36` status `ready` deltaP `28.8194` edge `0.023` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.8015` n `72` status `ready` deltaP `13.0988` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.2118` n `72` status `ready` deltaP `7.4017` edge `0.0079` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1348` n `72` status `ready` deltaP `6.0462` edge `0.0032` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0965` n `72` status `ready` deltaP `2.179` edge `0.0077` maxDD `-0.4347`
- `market_context_high->commodity_24h` score `-0.3596` n `36` status `ready` deltaP `25.0` edge `-0.0571` maxDD `-10.1198`
- `market_context_high->equity_1h` score `-0.4206` n `72` status `ready` deltaP `3.2435` edge `-0.0153` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.5165` n `72` status `ready` deltaP `-1.9461` edge `-0.0039` maxDD `-0.2813`
- `market_context_high->index_24h` score `-0.5691` n `36` status `ready` deltaP `-1.9097` edge `0.018` maxDD `-0.2158`
- `market_context_high->metal_4h` score `-0.6272` n `72` status `ready` deltaP `2.0326` edge `0.0064` maxDD `-0.4441`
- `market_context_high->fx_24h` score `-0.8129` n `36` status `ready` deltaP `-1.7361` edge `-0.0158` maxDD `-0.8958`
- `market_context_high->crypto_major_1h` score `-1.3514` n `72` status `ready` deltaP `-5.3643` edge `-0.01` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2328` n `72` status `ready` deltaP `-19.4783` edge `0.0014` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7632` n `72` status `ready` deltaP `-17.5474` edge `-0.1618` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1866` n `72` status `ready` deltaP `-22.7981` edge `-0.0221` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4606` n `72` status `ready` deltaP `-9.6557` edge `-0.112` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.1545` n `72` status `ready` deltaP `-8.8754` edge `-0.2532` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.7551` n `36` status `ready` deltaP `-32.8125` edge `-0.6907` maxDD `-35.9448`
- `market_context_high->crypto_alt_4h` score `-19.0422` n `72` status `ready` deltaP `-29.9966` edge `-0.6274` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
