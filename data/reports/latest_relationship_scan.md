# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T22:37:45.175307+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8976`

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

- `news_risk_high->unknown_4h` score `789.9296` n `39` status `ready` deltaP `4.1979` edge `65.8067` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.1488` n `33` status `ready` deltaP `8.8599` edge `19.7096` maxDD `-0.1677`
- `news_risk_high->unknown_24h` score `198.3646` n `39` status `ready` deltaP `-2.8312` edge `16.559` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `195.9644` n `33` status `ready` deltaP `2.9623` edge `16.3298` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.3941` n `39` status `ready` deltaP `40.812` edge `0.3175` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0109` n `33` status `ready` deltaP `28.1165` edge `0.0865` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0192` n `39` status `ready` deltaP `23.7766` edge `0.0439` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.414` n `33` status `ready` deltaP `19.1242` edge `0.0941` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2144` n `39` status `ready` deltaP `19.3832` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0713` n `33` status `ready` deltaP `18.4631` edge `0.0367` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9754` n `33` status `ready` deltaP `15.6181` edge `0.0503` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5435` n `39` status `ready` deltaP `11.8981` edge `0.0235` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4571` n `39` status `ready` deltaP `10.9205` edge `0.0115` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1577` n `33` status `ready` deltaP `10.7585` edge `-0.0048` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1514` n `33` status `ready` deltaP `1.5152` edge `0.0416` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2985` n `33` status `ready` deltaP `0.4309` edge `0.0119` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5164` n `39` status `ready` deltaP `-7.178` edge `0.0044` maxDD `-0.1536`
- `news_risk_high->crypto_major_4h` score `-0.5204` n `39` status `ready` deltaP `11.9255` edge `0.0309` maxDD `-10.1694`
- `market_context_high->index_1h` score `-0.5798` n `33` status `ready` deltaP `-3.1982` edge `0.0024` maxDD `-0.0993`
- `market_context_high->equity_4h` score `-0.6281` n `33` status `ready` deltaP `-12.8557` edge `0.0821` maxDD `-1.4873`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
