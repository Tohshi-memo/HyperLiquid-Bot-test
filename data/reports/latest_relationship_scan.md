# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T03:22:24.503257+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6332`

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

- `market_context_high->unknown_4h` score `430.2268` n `101` status `ready` deltaP `1.8308` edge `35.8467` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `14.2154` n `101` status `ready` deltaP `23.7125` edge `2.3436` maxDD `-41.3356`
- `market_context_high->equity_24h` score `11.1359` n `101` status `ready` deltaP `21.5604` edge `0.8039` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `6.326` n `101` status `ready` deltaP `23.9631` edge `0.9793` maxDD `-16.9094`
- `market_context_high->commodity_24h` score `6.0678` n `101` status `ready` deltaP `41.0702` edge `0.3242` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.361` n `101` status `ready` deltaP `25.3472` edge `0.1111` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `1.4172` n `101` status `ready` deltaP `11.6215` edge `0.6497` maxDD `-32.3056`
- `market_context_high->fx_1h` score `0.5523` n `101` status `ready` deltaP `10.9607` edge `0.0013` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.0089` n `101` status `ready` deltaP `2.5805` edge `0.1654` maxDD `-11.8508`
- `market_context_high->equity_4h` score `-0.0066` n `101` status `ready` deltaP `3.2329` edge `0.1577` maxDD `-5.0744`
- `market_context_high->commodity_1h` score `-0.2908` n `101` status `ready` deltaP `2.6487` edge `0.0012` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3604` n `101` status `ready` deltaP `13.8304` edge `0.0413` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.5314` n `101` status `ready` deltaP `4.1551` edge `-0.001` maxDD `-1.3457`
- `market_context_high->crypto_alt_24h` score `-0.5876` n `101` status `ready` deltaP `19.0576` edge `1.2387` maxDD `-100.9537`
- `market_context_high->index_1h` score `-0.6674` n `101` status `ready` deltaP `-5.1698` edge `0.0` maxDD `-0.4208`
- `market_context_high->equity_1h` score `-0.9393` n `101` status `ready` deltaP `-2.7643` edge `-0.0092` maxDD `-3.7569`
- `market_context_high->commodity_4h` score `-0.9434` n `101` status `ready` deltaP `-1.7809` edge `0.047` maxDD `-1.0997`
- `market_context_high->crypto_alt_1h` score `-1.0449` n `101` status `ready` deltaP `-1.5296` edge `0.099` maxDD `-14.1549`
- `market_context_high->metal_1h` score `-1.0568` n `101` status `ready` deltaP `-8.6811` edge `-0.0151` maxDD `-1.0013`
- `market_context_high->index_4h` score `-1.275` n `101` status `ready` deltaP `-7.8875` edge `0.0225` maxDD `-0.67`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
