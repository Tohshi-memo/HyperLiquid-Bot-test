# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T14:07:30.593710+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6500`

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

- `news_risk_high->unknown_4h` score `962.1024` n `39` status `ready` deltaP `7.2467` edge `80.1341` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `797.7701` n `31` status `ready` deltaP `6.0659` edge `66.4404` maxDD `0.0`
- `market_context_high->unknown_1h` score `274.7704` n `36` status `ready` deltaP `8.2668` edge `22.8616` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.6086` n `39` status `ready` deltaP `-1.6264` edge `17.8213` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `61.8484` n `32` status `ready` deltaP `-3.811` edge `5.2289` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `35.5482` n `46` status `ready` deltaP `9.1122` edge `2.9187` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `3.3907` n `31` status `ready` deltaP `11.5894` edge `0.2713` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7693` n `31` status `ready` deltaP `20.814` edge `0.1297` maxDD `-1.348`
- `market_context_high->index_24h` score `1.7559` n `31` status `ready` deltaP `20.6799` edge `0.033` maxDD `-0.2963`
- `market_context_high->metal_24h` score `1.3036` n `31` status `ready` deltaP `17.2024` edge `0.0943` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.2896` n `36` status `ready` deltaP `15.3194` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1136` n `39` status `ready` deltaP `17.5266` edge `0.0101` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.9104` n `39` status `ready` deltaP `23.5436` edge `-0.014` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.8891` n `32` status `ready` deltaP `5.4878` edge `0.0698` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.8843` n `39` status `ready` deltaP `15.5723` edge `0.0045` maxDD `-0.1029`
- `market_context_high->crypto_alt_1h` score `0.8297` n `36` status `ready` deltaP `18.8456` edge `0.0026` maxDD `-0.7493`
- `news_risk_high->metal_1h` score `0.7543` n `46` status `ready` deltaP `12.8938` edge `0.0026` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `-0.0623` n `39` status `ready` deltaP `5.6481` edge `-0.0125` maxDD `-0.3182`
- `market_context_high->crypto_major_24h` score `-0.0773` n `31` status `ready` deltaP `9.6047` edge `0.0342` maxDD `-6.9842`
- `market_context_high->equity_4h` score `-0.0778` n `32` status `ready` deltaP `-14.7104` edge `0.1617` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
