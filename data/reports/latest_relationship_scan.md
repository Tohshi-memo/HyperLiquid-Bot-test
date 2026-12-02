# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T21:07:28.545144+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7808`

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

- `market_context_high->unknown_4h` score `318.2966` n `116` status `ready` deltaP `0.8674` edge `26.5256` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6501` n `116` status `ready` deltaP `30.4538` edge `0.1935` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3748` n `116` status `ready` deltaP `11.1295` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0192` n `116` status `ready` deltaP `10.0557` edge `0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2244` n `116` status `ready` deltaP `17.6605` edge `0.0332` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.3852` n `116` status `ready` deltaP `6.6691` edge `-0.0569` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `-0.3935` n `116` status `ready` deltaP `10.6602` edge `0.3556` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.4908` n `116` status `ready` deltaP `1.6344` edge `0.0009` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6147` n `116` status `ready` deltaP `-2.6946` edge `-0.0047` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6999` n `116` status `ready` deltaP `-5.0898` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0138` n `116` status `ready` deltaP `-7.5676` edge `-0.0168` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3588` n `116` status `ready` deltaP `-4.522` edge `-0.051` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.468` n `116` status `ready` deltaP `-3.8974` edge `0.0366` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4691` n `116` status `ready` deltaP `-11.1544` edge `0.0206` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1278` n `116` status `ready` deltaP `-14.324` edge `-0.0025` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3083` n `116` status `ready` deltaP `-5.0935` edge `-0.0583` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6989` n `116` status `ready` deltaP `-8.884` edge `-0.0313` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8914` n `116` status `ready` deltaP `-15.0231` edge `-0.0476` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.54` n `116` status `ready` deltaP `-0.0778` edge `-0.1946` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.7021` n `116` status `ready` deltaP `-0.1975` edge `0.2876` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
