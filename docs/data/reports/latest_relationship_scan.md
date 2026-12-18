# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T16:22:41.791105+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5664`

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

- `news_risk_high->unknown_4h` score `969.8445` n `39` status `ready` deltaP `8.9236` edge `80.7681` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `598.0093` n `36` status `ready` deltaP `3.6458` edge `49.8098` maxDD `0.0`
- `news_risk_high->unknown_24h` score `300.2458` n `39` status `ready` deltaP `-4.0465` edge `25.0572` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.6581` n `36` status `ready` deltaP `5.9381` edge `22.2011` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.1211` n `39` status `ready` deltaP `9.7843` edge `4.2953` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2947` n `36` status `ready` deltaP `19.4444` edge `0.6276` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.8692` n `36` status `ready` deltaP `13.0208` edge `0.4271` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9326` n `36` status `ready` deltaP `29.8736` edge `0.0663` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8707` n `36` status `ready` deltaP `20.3125` edge `0.189` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7215` n `36` status `ready` deltaP `30.0347` edge `0.0511` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5125` n `36` status `ready` deltaP `21.3542` edge `0.1047` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.8677` n `36` status `ready` deltaP `16.3194` edge `0.0887` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3567` n `36` status `ready` deltaP `16.0679` edge `0.0277` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2861` n `39` status `ready` deltaP `19.2034` edge `0.0133` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2165` n `36` status `ready` deltaP `9.7391` edge `0.0686` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9075` n `39` status `ready` deltaP `15.8771` edge `0.0044` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.756` n `39` status `ready` deltaP `20.4995` edge `-0.0135` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2686` n `39` status `ready` deltaP `8.675` edge `0.0023` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.1998` n `36` status `ready` deltaP `-9.6715` edge `0.1637` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.0636` n `39` status `ready` deltaP `5.0383` edge `-0.0086` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
