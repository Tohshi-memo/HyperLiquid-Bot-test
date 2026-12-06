# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T09:07:28.178989+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `5257`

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

- `market_context_high->unknown_4h` score `768.3027` n `43` status `ready` deltaP `3.9634` edge `63.9988` maxDD `0.0`
- `market_context_high->unknown_1h` score `300.1242` n `43` status `ready` deltaP `3.4326` edge `24.9961` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.9228` n `43` status `ready` deltaP `72.5694` edge `5.3431` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.7523` n `43` status `ready` deltaP `67.7083` edge `4.6113` maxDD `0.0`
- `market_context_high->equity_24h` score `30.056` n `43` status `ready` deltaP `41.3194` edge `2.2292` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `28.1784` n `43` status `ready` deltaP `55.6012` edge `1.9826` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.627` n `43` status `ready` deltaP `50.4573` edge `1.5492` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5943` n `53` status `ready` deltaP `35.2853` edge `1.1275` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8149` n `53` status `ready` deltaP `31.5894` edge `0.8536` maxDD `-3.0365`
- `market_context_high->equity_4h` score `9.6068` n `43` status `ready` deltaP `40.3183` edge `0.5406` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6852` n `43` status `ready` deltaP `45.6597` edge `0.2527` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.4385` n `43` status `ready` deltaP `35.1138` edge `0.6837` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `5.9334` n `43` status `ready` deltaP `17.8805` edge `0.4433` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `4.387` n `43` status `ready` deltaP `13.3094` edge `0.3274` maxDD `-2.0434`
- `news_risk_high->commodity_4h` score `3.2857` n `53` status `ready` deltaP `39.174` edge `0.0369` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2044` n `53` status `ready` deltaP `38.8691` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.835` n `53` status `ready` deltaP `11.6936` edge `0.2867` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.4333` n `43` status `ready` deltaP `23.8869` edge `0.0712` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5313` n `53` status `ready` deltaP `5.6745` edge `0.1861` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3823` n `53` status `ready` deltaP `21.4134` edge `0.0074` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
