# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T21:22:30.483780+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5961`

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

- `news_risk_high->crypto_major_24h` score `91.4384` n `53` status `ready` deltaP `57.9731` edge `7.4748` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.3272` n `53` status `ready` deltaP `45.9021` edge `5.7684` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.9316` n `53` status `ready` deltaP `40.3465` edge `1.1592` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4478` n `53` status `ready` deltaP `33.3036` edge `1.1285` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2275` n `53` status `ready` deltaP `30.2175` edge `0.8138` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5129` n `53` status `ready` deltaP `40.1467` edge `0.4088` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.7101` n `53` status `ready` deltaP `48.0084` edge `0.17` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.0507` n `53` status `ready` deltaP `40.9951` edge `0.0685` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.8872` n `53` status `ready` deltaP `41.3081` edge `0.0728` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9189` n `53` status `ready` deltaP `36.1252` edge `0.0207` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8831` n `53` status `ready` deltaP `11.3942` edge `0.2927` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5133` n `53` status `ready` deltaP `5.8242` edge `0.1836` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3699` n `53` status `ready` deltaP `21.1085` edge `0.0084` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3125` n `53` status `ready` deltaP `17.563` edge `0.0192` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.2085` n `53` status `ready` deltaP `5.4217` edge `0.1233` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1277` n `53` status `ready` deltaP `4.926` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1844` n `53` status `ready` deltaP `2.1721` edge `0.0014` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3743` n `53` status `ready` deltaP `-0.4039` edge `0.0292` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6392` n `53` status `ready` deltaP `-5.0164` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3492` n `53` status `ready` deltaP `-6.0142` edge `0.0063` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
