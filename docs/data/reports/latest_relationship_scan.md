# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T07:07:26.043765+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `96.0434` n `50` status `ready` deltaP `60.2292` edge `7.7607` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.5128` n `50` status `ready` deltaP `48.0` edge `6.0017` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `17.6624` n `50` status `ready` deltaP `41.3958` edge `1.2131` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.1514` n `50` status `ready` deltaP `35.4695` edge `1.1685` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.9056` n `50` status `ready` deltaP `32.439` edge `0.8555` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5144` n `50` status `ready` deltaP `40.9236` edge `0.4023` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6493` n `50` status `ready` deltaP `47.7292` edge `0.1668` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0261` n `50` status `ready` deltaP `47.6528` edge `0.1054` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2194` n `50` status `ready` deltaP `45.2805` edge `0.074` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.176` n `50` status `ready` deltaP `12.7904` edge `0.3078` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.704` n `50` status `ready` deltaP `33.6951` edge `0.019` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8216` n `50` status `ready` deltaP `7.5928` edge `0.1975` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5941` n `50` status `ready` deltaP `7.6768` edge `0.1404` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3254` n `50` status `ready` deltaP `21.122` edge `0.0046` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2743` n `50` status `ready` deltaP `17.2814` edge `0.0179` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2177` n `50` status `ready` deltaP `5.9461` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0131` n `50` status `ready` deltaP `2.6527` edge `0.0411` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3028` n `50` status `ready` deltaP `0.7066` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.5949` n `50` status `ready` deltaP `-4.2994` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0494` n `50` status `ready` deltaP `-3.4085` edge `-0.0046` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
