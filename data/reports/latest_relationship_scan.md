# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T21:52:45.128297+00:00`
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

- `news_risk_high->unknown_4h` score `776.2238` n `46` status `ready` deltaP `8.5698` edge `64.6354` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `224.6894` n `39` status `ready` deltaP `-2.1367` edge `18.7481` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.6698` n `46` status `ready` deltaP `8.9625` edge `4.0965` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `7.4529` n `53` status `ready` deltaP `8.7985` edge `0.5816` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1607` n `39` status `ready` deltaP `27.0967` edge `-0.0056` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6585` n `53` status `ready` deltaP `9.4792` edge `0.0168` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `0.6482` n `41` status `ready` deltaP `4.4208` edge `0.0485` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3211` n `46` status `ready` deltaP `8.4306` edge `0.0089` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2561` n `46` status `ready` deltaP `11.3667` edge `-0.0098` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.148` n `41` status `ready` deltaP `10.0609` edge `-0.0012` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.2486` n `53` status `ready` deltaP `2.9799` edge `-0.0053` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.3363` n `53` status `ready` deltaP `9.9283` edge `-0.0358` maxDD `-3.5473`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.6952` n `53` status `ready` deltaP `-1.5422` edge `-0.007` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.0126` n `41` status `ready` deltaP `-12.1952` edge `0.0563` maxDD `-2.386`
- `market_context_high->index_4h` score `-1.0491` n `41` status `ready` deltaP `-10.061` edge `0.0109` maxDD `-0.2659`
- `market_context_high->index_1h` score `-1.2085` n `53` status `ready` deltaP `-6.5727` edge `-0.0071` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.271` n `53` status `ready` deltaP `0.7655` edge `-0.0531` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
