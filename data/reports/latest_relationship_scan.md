# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T09:52:37.747485+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3797`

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

- `news_risk_high->unknown_4h` score `943.5516` n `39` status `ready` deltaP `7.2467` edge `78.5882` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `487.0445` n `36` status `ready` deltaP `6.0659` edge `40.5466` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.2929` n `37` status `ready` deltaP `6.3886` edge `21.251` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `189.281` n `39` status `ready` deltaP `-1.6264` edge `15.794` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.1895` n `39` status `ready` deltaP `9.7843` edge `4.051` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.1423` n `36` status `ready` deltaP `16.0697` edge `0.3874` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7073` n `36` status `ready` deltaP `23.8783` edge `0.1041` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.4982` n `36` status `ready` deltaP `22.1307` edge `0.1025` maxDD `-1.6814`
- `market_context_high->crypto_major_24h` score `2.2813` n `36` status `ready` deltaP `15.8771` edge `0.1924` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.2237` n `37` status `ready` deltaP `25.0769` edge `0.0392` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.8882` n `36` status `ready` deltaP `23.368` edge `0.0261` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3257` n `37` status `ready` deltaP `15.7712` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.021` n `39` status `ready` deltaP `16.4595` edge `0.0095` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9695` n `37` status `ready` deltaP `7.7827` edge `0.0612` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8826` n `39` status `ready` deltaP `23.0236` edge `-0.0141` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7344` n `39` status `ready` deltaP `13.743` edge `0.0042` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2258` n `39` status `ready` deltaP `7.9265` edge `0.0018` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.0564` n `36` status `ready` deltaP `11.7128` edge `-0.0164` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.1185` n `39` status `ready` deltaP `4.7335` edge `-0.0136` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.2419` n `37` status `ready` deltaP `-11.3712` edge `0.1184` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
