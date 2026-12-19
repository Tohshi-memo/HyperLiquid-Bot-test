# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T02:52:26.762810+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5391`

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

- `news_risk_high->unknown_4h` score `934.2615` n `39` status `ready` deltaP `7.5516` edge `77.812` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `535.3409` n `36` status `ready` deltaP `6.0659` edge `44.5713` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.2381` n `37` status `ready` deltaP `6.3886` edge `21.4131` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `237.5774` n `39` status `ready` deltaP `-1.6264` edge `19.8187` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.1347` n `39` status `ready` deltaP `9.7843` edge `4.2131` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.1557` n `36` status `ready` deltaP `16.9362` edge `0.5494` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.8445` n `36` status `ready` deltaP `15.8771` edge `0.406` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5661` n `36` status `ready` deltaP `22.304` edge `0.107` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.4562` n `37` status `ready` deltaP `26.8733` edge `0.0466` maxDD `-0.6858`
- `market_context_high->commodity_24h` score `2.3496` n `36` status `ready` deltaP `20.4121` edge `0.0974` maxDD `-1.348`
- `market_context_high->index_24h` score `2.0925` n `36` status `ready` deltaP `24.0612` edge `0.0385` maxDD `-0.2963`
- `market_context_high->equity_24h` score `1.4534` n `36` status `ready` deltaP `19.9066` edge `0.0736` maxDD `-5.1486`
- `market_context_high->commodity_1h` score `1.3461` n `37` status `ready` deltaP `16.0706` edge `0.0268` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2062` n `39` status `ready` deltaP `18.5937` edge `0.0107` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8308` n `39` status `ready` deltaP `14.9625` edge `0.0041` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.792` n `37` status `ready` deltaP `5.9534` edge `0.0586` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.6501` n `39` status `ready` deltaP `19.5574` edge `-0.0208` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2499` n `39` status `ready` deltaP `8.3756` edge `0.0019` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1733` n `37` status `ready` deltaP `-10.4565` edge `0.1211` maxDD `-1.2215`
- `market_context_high->fx_24h` score `-0.1911` n `36` status `ready` deltaP `9.2865` edge `-0.0175` maxDD `-1.1797`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
