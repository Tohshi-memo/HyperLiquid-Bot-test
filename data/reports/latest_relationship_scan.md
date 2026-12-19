# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T13:22:30.323883+00:00`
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

- `news_risk_high->unknown_4h` score `962.1804` n `39` status `ready` deltaP `7.2467` edge `80.1406` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `615.9713` n `34` status `ready` deltaP `6.0659` edge `51.2905` maxDD `0.0`
- `market_context_high->unknown_1h` score `274.5784` n `36` status `ready` deltaP `8.2668` edge `22.8456` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.7778` n `39` status `ready` deltaP `-1.6264` edge `17.8354` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `35.559` n `46` status `ready` deltaP `9.1122` edge `2.9196` maxDD `-0.7014`
- `market_context_high->unknown_4h` score `28.5342` n `35` status `ready` deltaP `-2.2039` edge `2.442` maxDD `-1.9569`
- `market_context_high->crypto_alt_24h` score `3.9856` n `34` status `ready` deltaP `14.4357` edge `0.3019` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7011` n `34` status `ready` deltaP `22.5711` edge `0.1123` maxDD `-1.348`
- `market_context_high->crypto_alt_1h` score `2.4003` n `36` status `ready` deltaP `26.7299` edge `0.0429` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.2813` n `34` status `ready` deltaP `20.3334` edge `0.0964` maxDD `-1.6814`
- `market_context_high->index_24h` score `1.8122` n `34` status `ready` deltaP `22.3876` edge `0.0263` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.292` n `36` status `ready` deltaP `15.3194` edge `0.0273` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.1591` n `35` status `ready` deltaP `9.2378` edge `0.0673` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `1.0746` n `39` status `ready` deltaP `17.0693` edge `0.0099` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8855` n `39` status `ready` deltaP `15.5723` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8795` n `39` status `ready` deltaP `23.0236` edge `-0.0145` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.716` n `46` status `ready` deltaP `12.4447` edge `0.0024` maxDD `-0.056`
- `market_context_high->crypto_major_24h` score `0.5659` n `34` status `ready` deltaP `13.5895` edge `0.0647` maxDD `-6.9842`
- `market_context_high->fx_24h` score `-0.0576` n `34` status `ready` deltaP `11.6883` edge `-0.0164` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.0631` n `39` status `ready` deltaP `5.6481` edge `-0.0126` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
