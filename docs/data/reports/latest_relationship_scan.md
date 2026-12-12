# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T04:37:24.626260+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9306`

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

- `market_context_high->unknown_24h` score `654.5807` n `32` status `ready` deltaP `2.0833` edge `54.5345` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.3057` n `33` status `ready` deltaP `1.5429` edge `30.7757` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.0472` n `46` status `ready` deltaP `50.6944` edge `5.4993` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.1082` n `46` status `ready` deltaP `3.5082` edge `4.751` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.3083` n `46` status `ready` deltaP `36.4583` edge `3.9493` maxDD `0.0`
- `market_context_high->equity_24h` score `28.4704` n `32` status `ready` deltaP `43.0556` edge `2.0855` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3342` n `33` status `ready` deltaP `43.0248` edge `1.1021` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.0194` n `46` status `ready` deltaP `36.5339` edge `1.1086` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5744` n `46` status `ready` deltaP `33.868` edge `0.861` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.6502` n `46` status `ready` deltaP `59.458` edge `0.3287` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3844` n `32` status `ready` deltaP `33.3333` edge `0.4835` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.5288` n `46` status `ready` deltaP `41.629` edge `0.3988` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.8095` n `46` status `ready` deltaP `26.1268` edge `0.4729` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4087` n `46` status `ready` deltaP `43.3122` edge `0.1668` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.2172` n `33` status `ready` deltaP `23.6235` edge `0.328` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0059` n `46` status `ready` deltaP `52.2799` edge `0.0814` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9459` n `33` status `ready` deltaP `10.0073` edge `0.209` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8361` n `32` status `ready` deltaP `20.4861` edge `0.1385` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5743` n `46` status `ready` deltaP `32.3436` edge `0.017` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3156` n `46` status `ready` deltaP `10.2708` edge `0.2529` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
