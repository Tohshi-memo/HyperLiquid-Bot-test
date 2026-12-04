# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T03:22:26.356684+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7334`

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

- `market_context_high->unknown_4h` score `213.1217` n `116` status `ready` deltaP `0.2576` edge `17.7651` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.7472` n `116` status `ready` deltaP `17.5108` edge `1.5092` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6799` n `116` status `ready` deltaP `37.7455` edge `0.2307` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.0918` n `116` status `ready` deltaP `9.0996` edge `0.1333` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.3705` n `116` status `ready` deltaP `14.9285` edge `0.5533` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5391` n `116` status `ready` deltaP `14.1235` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1753` n `116` status `ready` deltaP `13.1045` edge `0.0061` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1663` n `116` status `ready` deltaP `22.1744` edge `0.0532` maxDD `-5.0429`
- `market_context_high->index_24h` score `0.0402` n `116` status `ready` deltaP `5.1066` edge `0.022` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3422` n `116` status `ready` deltaP `1.7964` edge `0.0003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6376` n `116` status `ready` deltaP `-4.1916` edge `-0.0026` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8141` n `116` status `ready` deltaP `0.7433` edge `0.0895` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8897` n `116` status `ready` deltaP `-2.9227` edge `0.04` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9101` n `116` status `ready` deltaP `-6.5197` edge `-0.0105` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1537` n `116` status `ready` deltaP `-3.7373` edge `-0.0302` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.8204` n `116` status `ready` deltaP `-2.9594` edge `-0.0105` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9935` n `116` status `ready` deltaP `-12.3423` edge `0.0015` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2156` n `116` status `ready` deltaP `-5.7403` edge `0.0097` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6464` n `116` status `ready` deltaP `-14.8707` edge `-0.0282` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4864` n `116` status `ready` deltaP `-0.7723` edge `-0.1855` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
