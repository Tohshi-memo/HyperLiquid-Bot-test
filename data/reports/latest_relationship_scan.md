# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T21:22:32.542641+00:00`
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

- `news_risk_high->unknown_4h` score `776.4002` n `46` status `ready` deltaP `8.5698` edge `64.6501` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `225.7941` n `39` status `ready` deltaP `-1.9631` edge `18.839` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.701` n `46` status `ready` deltaP `8.9625` edge `4.0991` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `10.7171` n `51` status `ready` deltaP `10.2413` edge `0.844` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.138` n `39` status `ready` deltaP `26.7495` edge `-0.0062` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.551` n `51` status `ready` deltaP `8.075` edge `0.0172` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `0.5067` n `39` status `ready` deltaP `2.3218` edge `0.0507` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3455` n `46` status `ready` deltaP `8.7355` edge `0.0089` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2648` n `46` status `ready` deltaP `11.5191` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.0466` n `39` status `ready` deltaP `8.1848` edge `-0.0017` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.3323` n `51` status `ready` deltaP `1.4295` edge `-0.0057` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.5802` n `51` status `ready` deltaP `8.5241` edge `-0.0577` maxDD `-3.5473`
- `news_risk_high->fx_1h` score `-0.6164` n `46` status `ready` deltaP `-6.0726` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.8611` n `51` status `ready` deltaP `-3.54` edge `-0.0075` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.0957` n `39` status `ready` deltaP `-14.7671` edge `0.0628` maxDD `-2.386`
- `market_context_high->index_4h` score `-1.1948` n `39` status `ready` deltaP `-12.9378` edge `0.0114` maxDD `-0.2659`
- `market_context_high->index_1h` score `-1.3778` n `51` status `ready` deltaP `-8.6445` edge `-0.0074` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.4324` n `51` status `ready` deltaP `-0.9363` edge `-0.0552` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
