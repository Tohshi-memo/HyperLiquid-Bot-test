# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T10:07:41.653157+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8095`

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

- `news_risk_high->unknown_4h` score `901.8922` n `36` status `ready` deltaP `9.9594` edge `75.0985` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `38.892` n `36` status `ready` deltaP `4.7405` edge `3.2265` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `1.7606` n `36` status `ready` deltaP `19.3259` edge `0.0369` maxDD `-0.5216`
- `news_risk_high->metal_1h` score `1.32` n `36` status `ready` deltaP `19.145` edge `0.0039` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.8902` n `36` status `ready` deltaP `23.1707` edge `-0.0072` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8787` n `36` status `ready` deltaP `21.3415` edge `0.005` maxDD `-0.1029`
- `news_risk_high->fx_1h` score `-0.1029` n `36` status `ready` deltaP `2.4784` edge `0.0006` maxDD `-0.0917`
- `market_context_high->commodity_1h` score `-0.1657` n `97` status `ready` deltaP `3.5913` edge `0.0082` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `-0.1751` n `36` status `ready` deltaP `2.168` edge `0.0093` maxDD `-0.0677`
- `market_context_high->commodity_4h` score `-0.4637` n `85` status `ready` deltaP `3.4648` edge `0.0184` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5394` n `97` status `ready` deltaP `0.2161` edge `-0.0037` maxDD `-0.415`
- `news_risk_high->crypto_major_1h` score `-0.5924` n `36` status `ready` deltaP `2.179` edge `-0.0405` maxDD `-1.6642`
- `news_risk_high->equity_1h` score `-0.7718` n `36` status `ready` deltaP `-0.6653` edge `-0.0559` maxDD `-0.7554`
- `market_context_high->metal_1h` score `-1.0957` n `97` status `ready` deltaP `-1.8458` edge `-0.0037` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.1197` n `85` status `ready` deltaP `-5.8375` edge `-0.0027` maxDD `-0.4881`
- `news_risk_high->index_4h` score `-1.2273` n `36` status `ready` deltaP `-16.7852` edge `-0.0145` maxDD `-0.1422`
- `news_risk_high->index_1h` score `-1.4069` n `36` status `ready` deltaP `-12.7578` edge `-0.0058` maxDD `-0.111`
- `market_context_high->index_1h` score `-1.5143` n `97` status `ready` deltaP `-10.4096` edge `-0.0063` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-1.5279` n `36` status `ready` deltaP `-20.4923` edge `-0.0065` maxDD `-0.222`
- `market_context_high->fx_4h` score `-1.6328` n `85` status `ready` deltaP `-0.7173` edge `-0.004` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
