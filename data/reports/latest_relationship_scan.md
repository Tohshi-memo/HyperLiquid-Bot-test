# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T11:37:32.304988+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8410`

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

- `news_risk_high->unknown_4h` score `629.2775` n `30` status `ready` deltaP `11.626` edge `52.3695` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `11.1789` n `30` status `ready` deltaP `1.5569` edge `0.9383` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `1.8301` n `30` status `ready` deltaP `20.2845` edge `0.0363` maxDD `-0.5216`
- `news_risk_high->commodity_4h` score `0.9557` n `30` status `ready` deltaP `24.685` edge `-0.0089` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.8383` n `30` status `ready` deltaP `13.1836` edge `0.0035` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.6204` n `30` status `ready` deltaP `16.4939` edge `0.0042` maxDD `-0.1029`
- `news_risk_high->crypto_major_1h` score `0.0258` n `30` status `ready` deltaP `9.2515` edge `-0.0084` maxDD `-1.6642`
- `news_risk_high->equity_1h` score `-0.0778` n `30` status `ready` deltaP `9.5908` edge `-0.0353` maxDD `-0.7554`
- `market_context_high->commodity_1h` score `-0.1922` n `100` status `ready` deltaP `2.1018` edge `0.0073` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.2536` n `30` status `ready` deltaP `-0.2994` edge `-0.0002` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.3864` n `91` status `ready` deltaP `5.1612` edge `0.017` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5806` n `100` status `ready` deltaP `-0.2994` edge `-0.0037` maxDD `-0.415`
- `news_risk_high->metal_4h` score `-0.6079` n `30` status `ready` deltaP `-7.124` edge `0.0079` maxDD `-0.0677`
- `news_risk_high->index_1h` score `-0.7857` n `30` status `ready` deltaP `-5.1297` edge `-0.0049` maxDD `-0.11`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.2674` n `91` status `ready` deltaP `-8.483` edge `-0.004` maxDD `-0.4881`
- `news_risk_high->index_4h` score `-1.3498` n `30` status `ready` deltaP `-19.1057` edge `-0.0148` maxDD `-0.1374`
- `market_context_high->crypto_alt_1h` score `-1.3609` n `100` status `ready` deltaP `-2.1497` edge `-0.0578` maxDD `-4.8541`
- `news_risk_high->crypto_alt_1h` score `-1.4286` n `30` status `ready` deltaP `-10.1497` edge `-0.055` maxDD `-1.8395`
- `market_context_high->fx_4h` score `-1.4519` n `91` status `ready` deltaP `1.439` edge `-0.0033` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
