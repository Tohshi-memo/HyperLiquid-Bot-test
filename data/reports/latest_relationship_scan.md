# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T21:07:28.147569+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8589`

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

- `news_risk_high->unknown_4h` score `776.495` n `46` status `ready` deltaP `8.5698` edge `64.658` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `226.3077` n `39` status `ready` deltaP `-1.9631` edge `18.8818` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.7874` n `46` status `ready` deltaP `8.9625` edge `4.1063` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `11.4807` n `50` status `ready` deltaP `10.006` edge `0.9092` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1266` n `39` status `ready` deltaP `26.5759` edge `-0.0065` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.4839` n `50` status `ready` deltaP `7.2515` edge `0.0171` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `0.4373` n `38` status `ready` deltaP `1.2596` edge `0.052` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3589` n `46` status `ready` deltaP `8.8879` edge `0.009` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2727` n `46` status `ready` deltaP `11.6715` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->fx_4h` score `-0.0076` n `38` status `ready` deltaP `7.1726` edge `-0.0019` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.377` n `50` status `ready` deltaP `0.5988` edge `-0.0059` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6087` n `46` status `ready` deltaP `-5.9229` edge `0.0001` maxDD `-0.0917`
- `market_context_high->crypto_alt_1h` score `-0.7065` n `50` status `ready` deltaP `7.8503` edge `-0.0694` maxDD `-3.5473`
- `market_context_high->metal_1h` score `-0.9506` n `50` status `ready` deltaP `-4.5988` edge `-0.0079` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-0.9556` n `38` status `ready` deltaP `-13.6874` edge `0.0693` maxDD `-2.378`
- `market_context_high->index_4h` score `-1.2636` n `38` status `ready` deltaP `-14.3373` edge `0.0119` maxDD `-0.2659`
- `market_context_high->index_1h` score `-1.4693` n `50` status `ready` deltaP `-9.7425` edge `-0.0077` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.5273` n `50` status `ready` deltaP `-1.8383` edge `-0.0571` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
