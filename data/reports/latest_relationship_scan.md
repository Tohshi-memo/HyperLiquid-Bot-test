# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T13:52:55.119770+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `967.8945` n `39` status `ready` deltaP `8.0089` edge `80.6117` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `656.0041` n `36` status `ready` deltaP `3.6458` edge `54.6427` maxDD `0.0`
- `news_risk_high->unknown_24h` score `358.2406` n `39` status `ready` deltaP `-4.0465` edge `29.8901` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.9637` n `36` status `ready` deltaP `5.9381` edge `22.0599` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `50.4267` n `39` status `ready` deltaP `9.7843` edge `4.1541` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.1949` n `36` status `ready` deltaP `19.0972` edge `0.6216` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.9815` n `36` status `ready` deltaP `11.2847` edge `0.3647` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9854` n `36` status `ready` deltaP `29.8736` edge `0.0707` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8707` n `36` status `ready` deltaP `20.3125` edge `0.189` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.745` n `36` status `ready` deltaP `30.2083` edge `0.0519` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.7215` n `36` status `ready` deltaP `22.9167` edge `0.1117` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.6161` n `36` status `ready` deltaP `14.5833` edge `0.0793` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.413` n `36` status `ready` deltaP `16.517` edge `0.0294` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.3559` n `36` status `ready` deltaP `10.8062` edge `0.0731` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2172` n `39` status `ready` deltaP `18.7461` edge `0.0106` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8979` n `39` status `ready` deltaP `15.8771` edge `0.0036` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.8919` n `39` status `ready` deltaP `22.062` edge `-0.0065` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2841` n `39` status `ready` deltaP `8.9744` edge `0.0023` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2554` n `36` status `ready` deltaP `-9.519` edge `0.1698` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.027` n `39` status `ready` deltaP `6.1054` edge `-0.0041` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
