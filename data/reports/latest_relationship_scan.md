# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T16:52:26.369062+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10448`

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

- `market_context_high->unknown_24h` score `515.83` n `50` status `ready` deltaP `1.9097` edge `42.9731` maxDD `0.0`
- `market_context_high->unknown_4h` score `201.5505` n `57` status `ready` deltaP `4.648` edge `16.7754` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `37.2527` n `57` status `ready` deltaP `3.0965` edge `3.0908` maxDD `-0.231`
- `market_context_high->equity_24h` score `18.3282` n `50` status `ready` deltaP `34.0278` edge `1.3005` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.9394` n `50` status `ready` deltaP `34.4514` edge `1.0288` maxDD `-0.4154`
- `market_context_high->crypto_major_24h` score `7.1857` n `50` status `ready` deltaP `17.9167` edge `0.726` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.42` n `50` status `ready` deltaP `23.1181` edge `0.1779` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.8857` n `50` status `ready` deltaP `25.5764` edge `0.1087` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8437` n `57` status `ready` deltaP `12.393` edge `0.2408` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0818` n `57` status `ready` deltaP `7.8172` edge `0.4803` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7574` n `57` status `ready` deltaP `16.8191` edge `0.0591` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6596` n `57` status `ready` deltaP `22.4647` edge `0.0197` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5802` n `57` status `ready` deltaP `13.2419` edge `0.086` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4096` n `50` status `ready` deltaP `28.7847` edge `0.026` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.7175` n `57` status `ready` deltaP `4.4937` edge `0.1299` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->commodity_1h` score `0.2314` n `34` status `ready` deltaP `5.442` edge `0.0151` maxDD `-0.0707`
- `news_risk_high->metal_1h` score `0.2023` n `34` status `ready` deltaP `6.9303` edge `0.0054` maxDD `-0.0529`
- `market_context_high->fx_1h` score `0.0203` n `57` status `ready` deltaP `6.0327` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3061` n `57` status `ready` deltaP `2.8562` edge `0.0118` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
