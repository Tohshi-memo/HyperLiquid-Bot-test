# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T07:52:27.637031+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8235`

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

- `news_risk_high->unknown_4h` score `823.5155` n `45` status `ready` deltaP `10.7113` edge `68.5621` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `137.0152` n `38` status `ready` deltaP `-3.0336` edge `11.4479` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `58.0815` n `45` status `ready` deltaP `7.9242` edge `4.8044` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.4047` n `45` status `ready` deltaP `21.8971` edge `0.0057` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.39` n `38` status `ready` deltaP `29.9616` edge `0.0047` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7162` n `45` status `ready` deltaP `12.3719` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5936` n `45` status `ready` deltaP `11.6124` edge `0.0104` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.3638` n `45` status `ready` deltaP `13.3773` edge `-0.0094` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.216` n `88` status `ready` deltaP `1.5242` edge `0.0081` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.5368` n `76` status `ready` deltaP `1.5645` edge `0.0217` maxDD `-0.4094`
- `news_risk_high->fx_1h` score `-0.5561` n `45` status `ready` deltaP `-4.9568` edge `0.0004` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.6954` n `88` status `ready` deltaP `-1.6739` edge `-0.0041` maxDD `-0.415`
- `market_context_high->crypto_alt_1h` score `-1.1074` n `88` status `ready` deltaP `1.2861` edge `-0.0482` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.2184` n `88` status `ready` deltaP `-3.2594` edge `-0.0045` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.3068` n `76` status `ready` deltaP `-9.5715` edge `-0.0018` maxDD `-0.4881`
- `market_context_high->index_1h` score `-1.4629` n `88` status `ready` deltaP `-9.7509` edge `-0.0064` maxDD `-0.3732`
- `news_risk_high->index_1h` score `-1.5999` n `45` status `ready` deltaP `-11.7964` edge `-0.0065` maxDD `-0.1878`
- `market_context_high->fx_4h` score `-1.8343` n `76` status `ready` deltaP `-3.6585` edge `-0.0054` maxDD `-0.5119`
- `news_risk_high->commodity_1h` score `-1.9147` n `45` status `ready` deltaP `-15.1929` edge `-0.0055` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.0853` n `45` status `ready` deltaP `6.2534` edge `-0.1518` maxDD `-8.9122`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
