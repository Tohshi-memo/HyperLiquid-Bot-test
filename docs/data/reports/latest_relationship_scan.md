# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T11:52:29.883100+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `886.4106` n `48` status `ready` deltaP `3.4722` edge `73.8444` maxDD `0.0`
- `news_risk_high->unknown_4h` score `721.7724` n `39` status `ready` deltaP `0.6918` edge `60.1503` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `357.2387` n `48` status `ready` deltaP `8.3841` edge `29.714` maxDD `0.0`
- `market_context_high->unknown_1h` score `114.4777` n `48` status `ready` deltaP `2.7695` edge `9.5284` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.0348` n `48` status `ready` deltaP `28.6458` edge `1.0446` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.0356` n `48` status `ready` deltaP `25.6944` edge `0.9447` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7466` n `48` status `ready` deltaP `19.0972` edge `0.8159` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3136` n `48` status `ready` deltaP `28.4553` edge `0.0244` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1458` n `48` status `ready` deltaP `19.5122` edge `0.071` maxDD `-0.1143`
- `market_context_high->index_24h` score `2.0073` n `48` status `ready` deltaP `27.7778` edge `0.0967` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0012` n `48` status `ready` deltaP `23.0902` edge `0.1569` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.7872` n `39` status `ready` deltaP `22.5571` edge `0.0327` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2889` n `48` status `ready` deltaP `13.5604` edge `0.0596` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.0167` n `48` status `ready` deltaP `15.4514` edge `0.0189` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9283` n `39` status `ready` deltaP `16.014` edge `0.0454` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.77` n `39` status `ready` deltaP `14.3528` edge `0.0031` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.674` n `48` status `ready` deltaP `6.0467` edge `0.1023` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6361` n `48` status `ready` deltaP `14.8827` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.5019` n `48` status `ready` deltaP `1.1179` edge `0.3224` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.469` n `48` status `ready` deltaP `4.1542` edge `0.1003` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
