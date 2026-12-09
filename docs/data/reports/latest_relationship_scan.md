# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T06:22:31.028724+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6125`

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

- `news_risk_high->crypto_major_24h` score `96.2618` n `50` status `ready` deltaP `60.2292` edge `7.7789` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.5344` n `50` status `ready` deltaP `48.0` edge `6.0035` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `17.2967` n `50` status `ready` deltaP `40.875` edge `1.1861` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2408` n `50` status `ready` deltaP `35.9268` edge `1.1729` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8717` n `50` status `ready` deltaP `32.1341` edge `0.8547` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5765` n `50` status `ready` deltaP `41.4444` edge `0.404` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5813` n `50` status `ready` deltaP `47.2083` edge `0.1646` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.8945` n `50` status `ready` deltaP `47.1319` edge `0.0979` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1696` n `50` status `ready` deltaP `44.8232` edge `0.0729` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1712` n `50` status `ready` deltaP `12.7904` edge `0.3074` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7016` n `50` status `ready` deltaP `33.6951` edge `0.0188` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7712` n `50` status `ready` deltaP `7.1437` edge `0.1963` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.6159` n `50` status `ready` deltaP `7.8293` edge `0.1412` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3096` n `50` status `ready` deltaP `20.9695` edge `0.0043` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2588` n `50` status `ready` deltaP `17.1317` edge `0.0176` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2297` n `50` status `ready` deltaP `6.0958` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0311` n `50` status `ready` deltaP `2.8024` edge `0.0416` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.304` n `50` status `ready` deltaP `0.7066` edge `0.0012` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.5949` n `50` status `ready` deltaP `-4.2994` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0502` n `50` status `ready` deltaP `-3.4085` edge `-0.0047` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
