# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T16:07:43.749531+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5664`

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

- `news_risk_high->unknown_4h` score `967.4157` n `39` status `ready` deltaP `8.9236` edge `80.5657` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `603.8101` n `36` status `ready` deltaP `3.6458` edge `50.2932` maxDD `0.0`
- `news_risk_high->unknown_24h` score `306.0466` n `39` status `ready` deltaP `-4.0465` edge `25.5406` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.3109` n `36` status `ready` deltaP `5.9381` edge `22.0055` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.7739` n `39` status `ready` deltaP `9.7843` edge `4.0997` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2983` n `36` status `ready` deltaP `19.4444` edge `0.6279` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.8073` n `36` status `ready` deltaP `12.8472` edge `0.4231` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9386` n `36` status `ready` deltaP `29.8736` edge `0.0668` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8767` n `36` status `ready` deltaP `20.3125` edge `0.1895` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7378` n `36` status `ready` deltaP `30.2083` edge `0.0513` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5348` n `36` status `ready` deltaP `21.5278` edge `0.1054` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.8467` n `36` status `ready` deltaP `16.1458` edge `0.0881` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3411` n `36` status `ready` deltaP `15.9182` edge `0.0274` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2861` n `39` status `ready` deltaP `19.2034` edge `0.0133` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2347` n `36` status `ready` deltaP `9.8916` edge `0.0691` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9051` n `39` status `ready` deltaP `15.8771` edge `0.0042` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7705` n `39` status `ready` deltaP `20.6731` edge `-0.0128` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2771` n `39` status `ready` deltaP `8.8247` edge `0.0024` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2265` n `36` status `ready` deltaP `-9.519` edge `0.1661` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.0518` n `39` status `ready` deltaP `5.1908` edge `-0.0081` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
