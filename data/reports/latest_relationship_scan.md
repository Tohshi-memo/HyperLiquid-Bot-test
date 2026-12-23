# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T20:07:43.720001+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10189`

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

- `market_context_high->metal_24h` score `-0.2489` n `108` status `ready` deltaP `5.7871` edge `0.0373` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3015` n `130` status `ready` deltaP `2.8858` edge `-0.0016` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.6942` n `130` status `ready` deltaP `-0.5366` edge `-0.0038` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7459` n `118` status `ready` deltaP `4.9142` edge `-0.0124` maxDD `-1.6121`
- `market_context_high->fx_4h` score `-0.7931` n `118` status `ready` deltaP `4.152` edge `0.0018` maxDD `-0.8265`
- `market_context_high->index_1h` score `-1.496` n `130` status `ready` deltaP `-6.3035` edge `-0.0078` maxDD `-0.9877`
- `market_context_high->index_4h` score `-1.5442` n `118` status `ready` deltaP `-12.2675` edge `-0.0085` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-2.0401` n `130` status `ready` deltaP `-6.9853` edge `-0.0164` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.2357` n `108` status `ready` deltaP `-14.5834` edge `-0.0373` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3217` n `118` status `ready` deltaP `-5.5239` edge `-0.0227` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-2.9607` n `108` status `ready` deltaP `-1.3888` edge `-0.101` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.8599` n `118` status `ready` deltaP `-17.3522` edge `-0.1211` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.0028` n `108` status `ready` deltaP `-3.125` edge `-0.0183` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0526` n `118` status `ready` deltaP `0.3591` edge `-0.2146` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.2684` n `130` status `ready` deltaP `-12.0543` edge `-0.0789` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.3352` n `130` status `ready` deltaP `-9.0189` edge `-0.1177` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.3989` n `130` status `ready` deltaP `-10.0875` edge `-0.1431` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.3824` n `118` status `ready` deltaP `-4.5422` edge `-0.2335` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.0451` n `108` status `ready` deltaP `-15.3935` edge `-0.3976` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.8766` n `108` status `ready` deltaP `-26.794` edge `-1.5693` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
