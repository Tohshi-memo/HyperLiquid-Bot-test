# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T18:37:32.353569+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9083`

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

- `news_risk_high->unknown_4h` score `775.703` n `46` status `ready` deltaP `8.5698` edge `64.592` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `233.5118` n `39` status `ready` deltaP `-1.6264` edge `19.4799` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3122` n `46` status `ready` deltaP `8.9625` edge `4.0667` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `23.3679` n `40` status `ready` deltaP `7.006` edge `1.9198` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0744` n `39` status `ready` deltaP `25.7966` edge `-0.008` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7555` n `46` status `ready` deltaP `12.8938` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.7027` n `40` status `ready` deltaP `9.2515` edge `0.022` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3467` n `46` status `ready` deltaP `8.7355` edge `0.009` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2973` n `46` status `ready` deltaP `12.1289` edge `-0.0096` maxDD `-0.3182`
- `market_context_high->fx_1h` score `-0.4137` n `40` status `ready` deltaP `0.1497` edge `-0.0076` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->crypto_alt_1h` score `-0.8346` n `40` status `ready` deltaP `7.2006` edge `-0.0839` maxDD `-3.3549`
- `news_risk_high->index_1h` score `-1.6177` n `46` status `ready` deltaP `-11.9891` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.6366` n `40` status `ready` deltaP `-12.6497` edge `-0.0114` maxDD `-0.5858`
- `market_context_high->equity_1h` score `-1.8456` n `40` status `ready` deltaP `-5.5389` edge `-0.0681` maxDD `-1.9021`
- `market_context_high->index_1h` score `-1.9748` n `40` status `ready` deltaP `-15.7934` edge `-0.0095` maxDD `-0.3157`
- `news_risk_high->commodity_1h` score `-1.9778` n `46` status `ready` deltaP `-15.9659` edge `-0.0056` maxDD `-0.222`
- `news_risk_high->equity_1h` score `-2.7587` n `46` status `ready` deltaP `-12.0606` edge `-0.0774` maxDD `-1.7673`
- `news_risk_high->fx_24h` score `-2.899` n `39` status `ready` deltaP `-15.6424` edge `-0.0287` maxDD `-1.3545`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
