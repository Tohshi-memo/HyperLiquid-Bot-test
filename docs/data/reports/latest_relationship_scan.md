# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T13:52:30.853065+00:00`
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

- `news_risk_high->unknown_4h` score `962.1072` n `39` status `ready` deltaP `7.2467` edge `80.1345` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `733.4453` n `32` status `ready` deltaP `6.0659` edge `61.08` maxDD `0.0`
- `market_context_high->unknown_1h` score `274.8148` n `36` status `ready` deltaP `8.2668` edge `22.8653` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.6182` n `39` status `ready` deltaP `-1.6264` edge `17.8221` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `49.9418` n `33` status `ready` deltaP `-3.2428` edge `4.2329` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `35.5446` n `46` status `ready` deltaP `9.1122` edge `2.9184` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `3.6334` n `32` status `ready` deltaP `12.5975` edge `0.2848` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7492` n `32` status `ready` deltaP `21.4471` edge `0.1238` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.1027` n `32` status `ready` deltaP `18.3113` edge `0.095` maxDD `-1.6814`
- `market_context_high->index_24h` score `1.7731` n `32` status `ready` deltaP `21.2847` edge `0.0304` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.2956` n `36` status `ready` deltaP `15.3194` edge `0.0276` maxDD `-0.4077`
- `market_context_high->crypto_alt_1h` score `1.12` n `36` status `ready` deltaP `21.4737` edge `0.0215` maxDD `-0.6858`
- `news_risk_high->metal_4h` score `1.1002` n `39` status `ready` deltaP `17.3742` edge `0.01` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.982` n `33` status `ready` deltaP `6.8136` edge `0.0687` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8991` n `39` status `ready` deltaP `23.3702` edge `-0.0143` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.8855` n `39` status `ready` deltaP `15.5723` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7411` n `46` status `ready` deltaP `12.7441` edge `0.0025` maxDD `-0.056`
- `market_context_high->crypto_major_24h` score `0.1608` n `32` status `ready` deltaP `11.016` edge `0.0481` maxDD `-6.9842`
- `market_context_high->fx_24h` score `-0.042` n `32` status `ready` deltaP `12.2292` edge `-0.018` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.0614` n `33` status `ready` deltaP `-12.9112` edge `0.1518` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
