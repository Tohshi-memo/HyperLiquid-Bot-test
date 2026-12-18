# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T06:52:28.440473+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6065`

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

- `news_risk_high->unknown_4h` score `956.9894` n `39` status `ready` deltaP `5.5699` edge `79.7192` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `571.2642` n `31` status `ready` deltaP `3.4722` edge `47.5822` maxDD `0.0`
- `news_risk_high->unknown_24h` score `522.3051` n `39` status `ready` deltaP `-4.2201` edge `43.5633` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `233.0428` n `36` status `ready` deltaP `4.2914` edge `19.4108` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `18.5058` n `39` status `ready` deltaP `8.1376` edge `1.505` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5439` n `31` status `ready` deltaP `19.5788` edge `0.7308` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.8564` n `31` status `ready` deltaP `16.2802` edge `0.5411` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.2571` n `31` status `ready` deltaP `35.4615` edge `0.2115` maxDD `-0.1186`
- `market_context_high->metal_24h` score `2.8596` n `31` status `ready` deltaP `23.0063` edge `0.1267` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.8188` n `36` status `ready` deltaP `28.9754` edge `0.0628` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6286` n `31` status `ready` deltaP `18.246` edge `0.1826` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.38` n `31` status `ready` deltaP `27.5202` edge `0.0394` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4731` n `36` status `ready` deltaP `11.416` edge `0.0788` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4095` n `36` status `ready` deltaP `16.2176` edge `0.0311` maxDD `-0.4077`
- `news_risk_high->fx_4h` score `1.1193` n `39` status `ready` deltaP `18.1637` edge `0.0068` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.074` n `39` status `ready` deltaP `17.5266` edge `0.0068` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `1.0674` n `39` status `ready` deltaP `22.062` edge `0.016` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2257` n `39` status `ready` deltaP `8.2259` edge `-0.0002` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.151` n `36` status `ready` deltaP `-9.3666` edge `0.1554` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.1031` n `39` status `ready` deltaP `6.7152` edge `0.0016` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
