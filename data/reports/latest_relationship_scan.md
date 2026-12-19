# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T21:37:29.188222+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8685`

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

- `news_risk_high->unknown_4h` score `776.273` n `46` status `ready` deltaP `8.5698` edge `64.6395` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `225.2054` n `39` status `ready` deltaP `-2.1367` edge `18.7911` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.6686` n `46` status `ready` deltaP `8.9625` edge `4.0964` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `9.3432` n `52` status `ready` deltaP `10.4675` edge `0.728` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1494` n `39` status `ready` deltaP `26.9231` edge `-0.0059` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6107` n `52` status `ready` deltaP `8.8669` edge `0.0169` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `0.5736` n `40` status `ready` deltaP `3.3232` edge `0.0496` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3333` n `46` status `ready` deltaP `8.583` edge `0.0089` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2561` n `46` status `ready` deltaP `11.3667` edge `-0.0098` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.0989` n `40` status `ready` deltaP `9.1463` edge `-0.0014` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.2895` n `52` status `ready` deltaP `2.2225` edge `-0.0055` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.4657` n `52` status `ready` deltaP `9.316` edge `-0.0483` maxDD `-3.5473`
- `news_risk_high->fx_1h` score `-0.6242` n `46` status `ready` deltaP `-6.2223` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.7772` n `52` status `ready` deltaP `-2.5219` edge `-0.0073` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.0527` n `40` status `ready` deltaP `-13.4451` edge `0.0595` maxDD `-2.386`
- `market_context_high->index_4h` score `-1.1197` n `40` status `ready` deltaP `-11.4634` edge `0.0112` maxDD `-0.2659`
- `market_context_high->index_1h` score `-1.2922` n `52` status `ready` deltaP `-7.5887` edge `-0.0073` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.3486` n `52` status `ready` deltaP `-0.0691` edge `-0.054` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
