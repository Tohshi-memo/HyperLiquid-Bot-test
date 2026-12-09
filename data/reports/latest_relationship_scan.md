# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T06:37:31.763640+00:00`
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

- `news_risk_high->crypto_major_24h` score `96.191` n `50` status `ready` deltaP `60.2292` edge `7.773` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `75.526` n `50` status `ready` deltaP `48.0` edge `6.0028` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `17.4186` n `50` status `ready` deltaP `41.0486` edge `1.1951` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.213` n `50` status `ready` deltaP `35.7744` edge `1.1716` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.8875` n `50` status `ready` deltaP `32.2866` edge `0.855` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5554` n `50` status `ready` deltaP `41.2708` edge `0.4034` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6048` n `50` status `ready` deltaP `47.3819` edge `0.1654` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.9384` n `50` status `ready` deltaP `47.3056` edge `0.1004` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1866` n `50` status `ready` deltaP `44.9756` edge `0.0733` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.1724` n `50` status `ready` deltaP `12.7904` edge `0.3075` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7028` n `50` status `ready` deltaP `33.6951` edge `0.0189` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.7892` n `50` status `ready` deltaP `7.2934` edge `0.1968` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.6147` n `50` status `ready` deltaP `7.8293` edge `0.1411` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3096` n `50` status `ready` deltaP `20.9695` edge `0.0043` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2719` n `50` status `ready` deltaP `17.2814` edge `0.0177` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2297` n `50` status `ready` deltaP `6.0958` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `0.0299` n `50` status `ready` deltaP `2.8024` edge `0.0415` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2897` n `50` status `ready` deltaP `0.8563` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.5949` n `50` status `ready` deltaP `-4.2994` edge `-0.0013` maxDD `-0.7041`
- `news_risk_high->index_4h` score `-1.0494` n `50` status `ready` deltaP `-3.4085` edge `-0.0046` maxDD `-1.5772`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
