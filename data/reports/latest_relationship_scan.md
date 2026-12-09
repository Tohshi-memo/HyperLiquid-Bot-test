# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T11:37:27.712409+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9301`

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

- `news_risk_high->crypto_major_24h` score `93.1229` n `50` status `ready` deltaP `57.2778` edge `7.537` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.5072` n `50` status `ready` deltaP `48.0` edge `5.9179` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.4856` n `50` status `ready` deltaP `44.5208` edge `1.3442` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4911` n `50` status `ready` deltaP `33.3354` edge `1.1277` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.9262` n `50` status `ready` deltaP `32.5915` edge `0.8562` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4182` n `50` status `ready` deltaP `40.5764` edge `0.3966` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0073` n `50` status `ready` deltaP `50.8542` edge `0.1758` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.6709` n `50` status `ready` deltaP `50.7778` edge `0.1383` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.469` n `31` status `ready` deltaP `18.7077` edge `0.3597` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.309` n `50` status `ready` deltaP `45.8902` edge `0.0774` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0117` n `50` status `ready` deltaP `12.1916` edge `0.2981` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5677` n `50` status `ready` deltaP `32.1707` edge `0.0178` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8287` n `50` status `ready` deltaP `7.7425` edge `0.1971` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.7353` n `50` status `ready` deltaP `7.372` edge `0.1542` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4752` n `50` status `ready` deltaP `21.8841` edge `0.012` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4088` n `31` status `ready` deltaP `-1.0962` edge `0.1618` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.375` n `50` status `ready` deltaP `18.1796` edge `0.0203` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.4237` n `31` status `ready` deltaP `13.2364` edge `0.0052` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2332` n `31` status `ready` deltaP `11.7925` edge `-0.0031` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.2201` n `50` status `ready` deltaP `5.9461` edge `0.0056` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
