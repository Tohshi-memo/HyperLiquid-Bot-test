# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T18:07:31.818214+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5667`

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

- `news_risk_high->unknown_4h` score `967.1793` n `39` status `ready` deltaP `8.9236` edge `80.546` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `568.9988` n `36` status `ready` deltaP `3.8194` edge `47.3911` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.2353` n `39` status `ready` deltaP `-3.8729` edge `22.6385` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.7781` n `36` status `ready` deltaP `5.9381` edge `22.2111` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.2411` n `39` status `ready` deltaP `9.7843` edge `4.3053` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.3122` n `36` status `ready` deltaP `19.618` edge `0.6279` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.3102` n `36` status `ready` deltaP `14.0625` edge `0.4569` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.8679` n `36` status `ready` deltaP `29.5742` edge `0.0629` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7632` n `36` status `ready` deltaP `20.1389` edge `0.1812` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6015` n `36` status `ready` deltaP `28.8194` edge `0.0492` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.4078` n `36` status `ready` deltaP `20.6597` edge `0.1006` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.0214` n `36` status `ready` deltaP `17.5347` edge `0.0934` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3591` n `36` status `ready` deltaP `16.0679` edge `0.0279` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2825` n `39` status `ready` deltaP `19.2034` edge `0.013` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.082` n `36` status `ready` deltaP `8.6721` edge `0.0645` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9683` n `39` status `ready` deltaP `16.4869` edge `0.0054` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.688` n `39` status `ready` deltaP `19.805` edge `-0.0176` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2678` n `39` status `ready` deltaP `8.675` edge `0.0022` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.0413` n `36` status `ready` deltaP `-10.7385` edge `0.1399` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1511` n `39` status `ready` deltaP `3.9713` edge `-0.0127` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
