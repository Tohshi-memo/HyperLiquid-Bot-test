# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T18:37:42.567675+00:00`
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

- `news_risk_high->unknown_4h` score `966.0933` n `39` status `ready` deltaP `8.9236` edge `80.4555` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `569.1081` n `36` status `ready` deltaP `4.1667` edge `47.3979` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.3447` n `39` status `ready` deltaP `-3.5256` edge `22.6453` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.8285` n `36` status `ready` deltaP `6.0878` edge `22.2143` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.2915` n `39` status `ready` deltaP `9.934` edge `4.3085` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.258` n `36` status `ready` deltaP `19.2708` edge `0.6257` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.3967` n `36` status `ready` deltaP `14.4097` edge `0.4618` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.8127` n `36` status `ready` deltaP `29.2748` edge `0.0603` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7344` n `36` status `ready` deltaP `20.1389` edge `0.1788` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.5677` n `36` status `ready` deltaP `28.4722` edge `0.0487` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.3608` n `36` status `ready` deltaP `20.3125` edge `0.099` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.0635` n `36` status `ready` deltaP `17.8819` edge `0.0946` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3267` n `36` status `ready` deltaP `15.7685` edge `0.0272` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2753` n `39` status `ready` deltaP `19.2034` edge `0.0124` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0444` n `36` status `ready` deltaP `8.3672` edge `0.0634` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9829` n `39` status `ready` deltaP `16.6393` edge `0.0056` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6574` n `39` status `ready` deltaP `19.4578` edge `-0.0192` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2491` n `39` status `ready` deltaP `8.3756` edge `0.0018` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.0993` n `36` status `ready` deltaP `-11.0434` edge `0.1345` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1755` n `39` status `ready` deltaP `3.6664` edge `-0.0138` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
