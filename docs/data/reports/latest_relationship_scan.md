# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T07:37:27.343572+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5285`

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

- `news_risk_high->unknown_4h` score `933.3936` n `39` status `ready` deltaP `7.2467` edge `77.7417` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `492.6473` n `36` status `ready` deltaP `6.0659` edge `41.0135` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.1237` n `37` status `ready` deltaP `6.3886` edge `21.2369` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `194.8838` n `39` status `ready` deltaP `-1.6264` edge `16.2609` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.0203` n `39` status `ready` deltaP `9.7843` edge `4.0369` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `5.8107` n `36` status `ready` deltaP `16.0697` edge `0.4431` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.1393` n `36` status `ready` deltaP `15.8771` edge `0.2639` maxDD `-6.9842`
- `market_context_high->commodity_24h` score `2.6826` n `36` status `ready` deltaP `23.705` edge `0.1032` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.5246` n `36` status `ready` deltaP `22.1307` edge `0.1047` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.3304` n `37` status `ready` deltaP `25.8254` edge `0.0431` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.9266` n `36` status `ready` deltaP `23.368` edge `0.0293` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3473` n `37` status `ready` deltaP `16.0706` edge `0.0269` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.0466` n `39` status `ready` deltaP `16.7644` edge `0.0096` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.8666` n `39` status `ready` deltaP `22.8503` edge `-0.015` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.8504` n `37` status `ready` deltaP `6.5632` edge `0.0594` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.7064` n `39` status `ready` deltaP `13.4381` edge `0.0039` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2343` n `39` status `ready` deltaP `8.0762` edge `0.0019` maxDD `-0.056`
- `market_context_high->equity_24h` score `0.131` n `36` status `ready` deltaP `19.9066` edge `-0.0366` maxDD `-5.1486`
- `market_context_high->fx_24h` score `-0.1445` n `36` status `ready` deltaP `10.1531` edge `-0.0173` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.1959` n `39` status `ready` deltaP `3.514` edge `-0.0154` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
