# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T06:07:29.910873+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8262`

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

- `market_context_high->unknown_4h` score `193.206` n `116` status `ready` deltaP `0.7149` edge `16.1024` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9534` n `116` status `ready` deltaP `29.7594` edge `0.2234` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3312` n `116` status `ready` deltaP `10.381` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1607` n `116` status `ready` deltaP `7.7691` edge `-0.0014` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3552` n `116` status `ready` deltaP `15.9244` edge `0.028` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6299` n `116` status `ready` deltaP `-3.7425` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7012` n `116` status `ready` deltaP `-3.7425` edge `-0.0088` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9172` n `116` status `ready` deltaP `-5.9209` edge `-0.0154` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.0484` n `116` status `ready` deltaP `9.1358` edge `0.2818` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.2184` n `116` status `ready` deltaP `-2.7059` edge `-0.0308` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2599` n `116` status `ready` deltaP `-2.8753` edge `-0.0493` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6364` n `116` status `ready` deltaP `-4.7956` edge `0.021` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7531` n `116` status `ready` deltaP `-14.0507` edge `0.0035` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.087` n `116` status `ready` deltaP `-13.1045` edge `-0.0054` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4281` n `116` status `ready` deltaP `-3.874` edge `-0.0818` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5305` n `116` status `ready` deltaP `-11.517` edge `-0.0409` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.727` n `116` status `ready` deltaP `-8.1355` edge `-0.0399` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.4862` n `116` status `ready` deltaP `-4.7653` edge `-0.2422` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.6269` n `116` status `ready` deltaP `0.5927` edge `-0.4532` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6454` n `116` status `ready` deltaP `-3.853` edge `-0.0297` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
