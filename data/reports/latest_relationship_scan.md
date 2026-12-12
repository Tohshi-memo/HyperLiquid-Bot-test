# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T03:37:31.498379+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `556.8887` n `31` status `ready` deltaP `2.0833` edge `46.3935` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.5519` n `33` status `ready` deltaP `1.3904` edge `30.7139` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.9476` n `46` status `ready` deltaP `50.6944` edge `5.491` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.351` n `46` status `ready` deltaP `3.2088` edge `4.6899` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2951` n `46` status `ready` deltaP `36.4583` edge `3.9482` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8131` n `31` status `ready` deltaP `43.2292` edge `2.1129` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2418` n `33` status `ready` deltaP `43.0248` edge `1.0944` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.1857` n `46` status `ready` deltaP `36.7075` edge `1.1213` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.482` n `46` status `ready` deltaP `33.868` edge `0.8533` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.7693` n `46` status `ready` deltaP `60.1525` edge `0.334` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.6391` n `31` status `ready` deltaP `33.2325` edge `0.5054` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.3725` n `46` status `ready` deltaP `40.9345` edge `0.3904` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7021` n `46` status `ready` deltaP `25.6694` edge `0.467` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4907` n `46` status `ready` deltaP `44.0067` edge `0.169` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.1098` n `33` status `ready` deltaP `23.1661` edge `0.3221` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9597` n `46` status `ready` deltaP `51.8226` edge `0.0806` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9003` n `33` status `ready` deltaP `10.0073` edge `0.2052` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8007` n `31` status `ready` deltaP `20.3741` edge `0.1363` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.6255` n `46` status `ready` deltaP `32.9533` edge `0.0172` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5072` n `31` status `ready` deltaP `29.6035` edge `0.0382` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
