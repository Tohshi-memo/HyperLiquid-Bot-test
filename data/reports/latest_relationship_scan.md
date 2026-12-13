# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T10:22:25.817411+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9590`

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

- `market_context_high->unknown_24h` score `1020.831` n `33` status `ready` deltaP `2.2569` edge `85.0542` maxDD `0.0`
- `market_context_high->unknown_4h` score `207.6197` n `56` status `ready` deltaP `4.3119` edge `17.2834` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2509` n `33` status `ready` deltaP `38.5417` edge `2.0973` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.4705` n `33` status `ready` deltaP `37.5947` edge `1.2956` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.976` n `33` status `ready` deltaP `14.9306` edge `0.8951` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9649` n `33` status `ready` deltaP `22.1118` edge `0.1384` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.6153` n `56` status `ready` deltaP `10.8667` edge `0.2171` maxDD `-2.728`
- `market_context_high->fx_24h` score `2.3089` n `33` status `ready` deltaP `28.709` edge `0.0382` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `1.892` n `56` status `ready` deltaP `6.5331` edge `0.4462` maxDD `-12.4415`
- `market_context_high->metal_4h` score `1.7992` n `56` status `ready` deltaP `16.9425` edge `0.0576` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.7749` n `33` status `ready` deltaP `12.6263` edge `0.1904` maxDD `-1.0949`
- `market_context_high->fx_4h` score `1.6917` n `56` status `ready` deltaP `22.8659` edge `0.0197` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.2217` n `57` status `ready` deltaP `11.5952` edge `0.0671` maxDD `-2.0741`
- `market_context_high->unknown_1h` score `1.0715` n `57` status `ready` deltaP `2.9468` edge `0.0767` maxDD `-0.231`
- `market_context_high->crypto_major_1h` score `0.5008` n `57` status `ready` deltaP `3.5955` edge `0.1081` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4692` n `57` status `ready` deltaP `14.5236` edge `0.002` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.47` n `56` status `ready` deltaP `0.3484` edge `0.0075` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8372` n `57` status `ready` deltaP `-8.0444` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.2627` n `56` status `ready` deltaP `-3.2665` edge `-0.0019` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
