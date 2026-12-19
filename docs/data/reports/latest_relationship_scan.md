# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T14:22:30.160264+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `7027`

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

- `news_risk_high->unknown_4h` score `929.8893` n `40` status `ready` deltaP `7.439` edge `77.4484` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `866.2409` n `30` status `ready` deltaP `6.0659` edge `72.1463` maxDD `0.0`
- `market_context_high->unknown_1h` score `274.5436` n `36` status `ready` deltaP `8.2668` edge `22.8427` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.4862` n `39` status `ready` deltaP `-1.6264` edge `17.8111` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `74.5368` n `31` status `ready` deltaP `-4.4158` edge `6.2903` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `35.5602` n `46` status `ready` deltaP `9.1122` edge `2.9197` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `3.2771` n `30` status `ready` deltaP `10.5142` edge `0.269` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.796` n `30` status `ready` deltaP `20.1271` edge `0.1365` maxDD `-1.348`
- `market_context_high->index_24h` score `1.7403` n `30` status `ready` deltaP `20.0347` edge `0.036` maxDD `-0.2963`
- `market_context_high->metal_24h` score `1.2406` n `30` status `ready` deltaP `16.0196` edge `0.0941` maxDD `-1.6814`
- `news_risk_high->metal_4h` score `0.9774` n `40` status `ready` deltaP `15.8841` edge `0.0097` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9459` n `40` status `ready` deltaP `16.3415` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9226` n `39` status `ready` deltaP `23.7169` edge `-0.0136` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `0.8219` n `36` status `ready` deltaP `15.3194` edge `0.025` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `0.7918` n `31` status `ready` deltaP `4.0765` edge `0.0711` maxDD `-0.2499`
- `news_risk_high->metal_1h` score `0.7543` n `46` status `ready` deltaP `12.8938` edge `0.0026` maxDD `-0.056`
- `market_context_high->crypto_alt_1h` score `0.6098` n `36` status `ready` deltaP `16.2176` edge `-0.0033` maxDD `-0.7979`
- `market_context_high->equity_4h` score `0.1026` n `31` status `ready` deltaP `-13.5523` edge `0.1728` maxDD `-1.21`
- `market_context_high->equity_24h` score `0.0749` n `30` status `ready` deltaP `17.1288` edge `-0.0194` maxDD `-5.1486`
- `news_risk_high->commodity_4h` score `-0.0033` n `40` status `ready` deltaP `6.7378` edge `-0.0122` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
