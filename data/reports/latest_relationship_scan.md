# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T19:07:29.405123+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10909`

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

- `market_context_high->unknown_24h` score `904.8042` n `31` status `ready` deltaP `3.2929` edge `75.3784` maxDD `0.0`
- `news_risk_high->unknown_24h` score `227.5146` n `49` status `ready` deltaP `3.2929` edge `18.9376` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.4406` n `49` status `ready` deltaP `45.0041` edge `6.515` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.7004` n `49` status `ready` deltaP `38.4749` edge `5.3852` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.9988` n `31` status `ready` deltaP `35.2491` edge `2.1886` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.9167` n `31` status `ready` deltaP `45.7539` edge `2.1047` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.227` n `31` status `ready` deltaP `53.2725` edge `1.4971` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.4565` n `31` status `ready` deltaP `15.6426` edge `1.6804` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `15.8192` n `49` status `ready` deltaP `2.0163` edge `1.3202` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.678` n `49` status `ready` deltaP `39.6315` edge `1.0595` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0616` n `49` status `ready` deltaP `32.8643` edge `1.0062` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `12.9559` n `31` status `ready` deltaP `2.7103` edge `1.0721` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.481` n `49` status `ready` deltaP `29.2113` edge `0.7583` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9137` n `31` status `ready` deltaP `30.2647` edge `0.6751` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.2873` n `49` status `ready` deltaP `37.0743` edge `0.3257` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.3165` n `49` status `ready` deltaP `48.9124` edge `0.1212` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.19` n `49` status `ready` deltaP `44.523` edge `0.1499` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.759` n `31` status `ready` deltaP `16.0131` edge `0.3185` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0143` n `49` status `ready` deltaP `43.8574` edge `0.0611` maxDD `-0.183`
- `market_context_high->index_24h` score `3.206` n `31` status `ready` deltaP `26.8798` edge `0.1267` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
