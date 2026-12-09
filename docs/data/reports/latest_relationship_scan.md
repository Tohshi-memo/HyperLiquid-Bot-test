# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T00:37:27.668914+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `90.9013` n `53` status `ready` deltaP `56.5842` edge `7.4393` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.8221` n `53` status `ready` deltaP `43.8188` edge `5.7402` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.6379` n `53` status `ready` deltaP `38.6104` edge `1.1463` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4214` n `53` status `ready` deltaP `33.3036` edge `1.1263` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1939` n `53` status `ready` deltaP `30.2175` edge `0.811` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4889` n `53` status `ready` deltaP `40.1467` edge `0.4068` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.493` n `53` status `ready` deltaP `45.925` edge `0.1658` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.5109` n `53` status `ready` deltaP `43.2521` edge `0.0918` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.0148` n `53` status `ready` deltaP `42.5277` edge `0.0753` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8373` n `53` status `ready` deltaP `35.2106` edge `0.02` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8327` n `53` status `ready` deltaP `11.2445` edge `0.2895` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4198` n `53` status `ready` deltaP `5.3751` edge `0.1788` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3556` n `53` status `ready` deltaP `18.0121` edge `0.0198` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3387` n `53` status `ready` deltaP `21.1085` edge `0.0058` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0527` n `53` status `ready` deltaP `4.6595` edge `0.1154` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1241` n `53` status `ready` deltaP `4.926` edge `0.0044` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2683` n `53` status `ready` deltaP `1.2739` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2688` n `53` status `ready` deltaP `0.4943` edge `0.032` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6018` n `53` status `ready` deltaP `-4.4176` edge `-0.0014` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.504` n `53` status `ready` deltaP `-8.2711` edge `0.0015` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
