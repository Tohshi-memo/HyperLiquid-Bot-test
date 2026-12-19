# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T20:38:01.972341+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9221`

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

- `news_risk_high->unknown_4h` score `776.3282` n `46` status `ready` deltaP `8.5698` edge `64.6441` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `227.4004` n `39` status `ready` deltaP `-1.7895` edge `18.9717` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5606` n `46` status `ready` deltaP `8.9625` edge `4.0874` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `13.2587` n `48` status `ready` deltaP `9.506` edge `1.0607` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1039` n `39` status `ready` deltaP `26.2287` edge `-0.0071` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.4824` n `36` status `ready` deltaP `1.2534` edge `0.0558` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3711` n `46` status `ready` deltaP `9.0403` edge `0.009` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `0.3288` n `48` status `ready` deltaP `7.4351` edge `0.0177` maxDD `-0.3427`
- `news_risk_high->commodity_4h` score `0.2648` n `46` status `ready` deltaP `11.5191` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->fx_4h` score `-0.124` n `36` status `ready` deltaP `4.9796` edge `-0.0022` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.4893` n `48` status `ready` deltaP `-1.4845` edge `-0.0064` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6087` n `46` status `ready` deltaP `-5.9229` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_4h` score `-0.6193` n `36` status `ready` deltaP `-11.3483` edge `0.0867` maxDD `-2.2353`
- `market_context_high->crypto_alt_1h` score `-0.884` n `48` status `ready` deltaP `6.1003` edge `-0.0805` maxDD `-3.5473`
- `market_context_high->index_4h` score `-1.0725` n `36` status `ready` deltaP `-12.1443` edge `0.0134` maxDD `-0.2614`
- `market_context_high->metal_1h` score `-1.139` n `48` status `ready` deltaP `-6.8488` edge `-0.0086` maxDD `-0.5858`
- `news_risk_high->index_1h` score `-1.6429` n `46` status `ready` deltaP `-12.2885` edge `-0.0068` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.6488` n `48` status `ready` deltaP `-11.9261` edge `-0.0081` maxDD `-0.3165`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
