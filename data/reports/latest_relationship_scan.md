# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T13:37:25.830521+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4500`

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

- `news_risk_high->unknown_4h` score `962.1096` n `39` status `ready` deltaP `7.2467` edge `80.1347` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `672.9629` n `33` status `ready` deltaP `6.0659` edge `56.0398` maxDD `0.0`
- `market_context_high->unknown_1h` score `274.8076` n `36` status `ready` deltaP `8.2668` edge `22.8647` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.6386` n `39` status `ready` deltaP `-1.6264` edge `17.8238` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `38.821` n `34` status `ready` deltaP `-2.7081` edge `3.3026` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `35.5458` n `46` status `ready` deltaP `9.1122` edge `2.9185` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `3.8687` n `33` status `ready` deltaP `13.5445` edge `0.2981` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7275` n `33` status `ready` deltaP `22.0314` edge `0.1181` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.1944` n `33` status `ready` deltaP `19.353` edge `0.0957` maxDD `-1.6814`
- `market_context_high->index_24h` score `1.7922` n `33` status `ready` deltaP `21.8529` edge `0.0282` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `1.3682` n `36` status `ready` deltaP `24.1018` edge `0.0358` maxDD `-0.6858`
- `market_context_high->commodity_1h` score `1.2944` n `36` status `ready` deltaP `15.3194` edge `0.0275` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.088` n `39` status `ready` deltaP `17.2217` edge `0.01` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0638` n `34` status `ready` deltaP `8.0613` edge `0.0672` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.8977` n `39` status `ready` deltaP `15.7247` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8893` n `39` status `ready` deltaP `23.1969` edge `-0.0144` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7292` n `46` status `ready` deltaP `12.5944` edge `0.0025` maxDD `-0.056`
- `market_context_high->crypto_major_24h` score `0.3953` n `33` status `ready` deltaP `12.3418` edge `0.0588` maxDD `-6.9842`
- `market_context_high->fx_24h` score `0.0265` n `33` status `ready` deltaP `13.3817` edge `-0.0169` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.0623` n `39` status `ready` deltaP `5.6481` edge `-0.0125` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
