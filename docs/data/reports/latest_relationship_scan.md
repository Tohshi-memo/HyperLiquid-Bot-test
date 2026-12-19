# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T20:07:33.674064+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9133`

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

- `news_risk_high->unknown_4h` score `776.1434` n `46` status `ready` deltaP `8.5698` edge `64.6287` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `228.5999` n `39` status `ready` deltaP `-1.6159` edge `19.0705` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3938` n `46` status `ready` deltaP `8.9625` edge `4.0735` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `15.722` n `46` status `ready` deltaP `8.9625` edge `1.2696` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0819` n `39` status `ready` deltaP `25.8814` edge `-0.0076` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.7824` n `34` status `ready` deltaP `4.358` edge `0.0601` maxDD `-0.2499`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.3723` n `46` status `ready` deltaP `9.0403` edge `0.0091` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `0.3562` n `46` status `ready` deltaP `7.7975` edge `0.0188` maxDD `-0.3427`
- `news_risk_high->commodity_4h` score `0.2648` n `46` status `ready` deltaP `11.5191` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.0378` n `34` status `ready` deltaP `8.1062` edge `-0.0023` maxDD `-0.4183`
- `market_context_high->equity_4h` score `-0.2318` n `34` status `ready` deltaP `-8.7339` edge `0.108` maxDD `-2.0257`
- `market_context_high->fx_1h` score `-0.3981` n `46` status `ready` deltaP `0.2994` edge `-0.0066` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6242` n `46` status `ready` deltaP `-6.2223` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.8618` n `34` status `ready` deltaP `-9.6934` edge `0.0155` maxDD `-0.2426`
- `market_context_high->crypto_alt_1h` score `-0.9892` n `46` status `ready` deltaP `8.546` edge `-0.0683` maxDD `-3.3549`
- `market_context_high->metal_1h` score `-1.1655` n `46` status `ready` deltaP `-7.1205` edge `-0.009` maxDD `-0.5858`
- `news_risk_high->index_1h` score `-1.6177` n `46` status `ready` deltaP `-11.9891` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.6975` n `46` status `ready` deltaP `-3.365` edge `-0.0611` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
