# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T09:07:37.851527+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `7579`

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

- `news_risk_high->crypto_major_24h` score `94.8607` n `50` status `ready` deltaP `58.8403` edge `7.6714` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.1216` n `50` status `ready` deltaP `48.0` edge `5.9691` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `18.5343` n `50` status `ready` deltaP `42.7847` edge `1.2765` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7874` n `50` status `ready` deltaP `34.25` edge `1.1463` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8371` n `50` status `ready` deltaP `32.2866` edge `0.8508` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.447` n `50` status `ready` deltaP `40.5764` edge `0.399` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.8145` n `50` status `ready` deltaP `49.1181` edge `0.1713` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3149` n `50` status `ready` deltaP `49.0417` edge `0.1202` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.263` n `50` status `ready` deltaP `45.5854` edge `0.0756` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0309` n `50` status `ready` deltaP `12.1916` edge `0.2997` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7076` n `50` status `ready` deltaP `33.6951` edge `0.0193` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7604` n `50` status `ready` deltaP `7.2934` edge `0.1944` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5503` n `50` status `ready` deltaP `7.2195` edge `0.1398` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4006` n `50` status `ready` deltaP `21.7317` edge `0.0068` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2923` n `50` status `ready` deltaP `17.4311` edge `0.0184` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2189` n `50` status `ready` deltaP `5.9461` edge `0.0055` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.0145` n `50` status `ready` deltaP `2.503` edge `0.0398` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3028` n `50` status `ready` deltaP `0.7066` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6112` n `50` status `ready` deltaP `-4.5988` edge `-0.0014` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0399` n `50` status `ready` deltaP `-3.2561` edge `-0.0044` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
