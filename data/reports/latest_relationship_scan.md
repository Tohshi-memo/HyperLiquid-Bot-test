# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T17:07:28.285751+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10424`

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

- `market_context_high->unknown_24h` score `479.2036` n `51` status `ready` deltaP `1.9097` edge `39.9209` maxDD `0.0`
- `market_context_high->unknown_4h` score `201.5949` n `57` status `ready` deltaP `4.648` edge `16.7791` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `37.2527` n `57` status `ready` deltaP `3.0965` edge `3.0908` maxDD `-0.231`
- `market_context_high->equity_24h` score `17.8943` n `51` status `ready` deltaP `33.8542` edge `1.2655` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.4018` n `51` status `ready` deltaP `32.6083` edge `1.0033` maxDD `-0.6428`
- `market_context_high->crypto_major_24h` score `7.0844` n `51` status `ready` deltaP `18.3313` edge `0.7148` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.4463` n `51` status `ready` deltaP `23.6111` edge `0.1768` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.8809` n `51` status `ready` deltaP `25.7557` edge `0.1071` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8389` n `57` status `ready` deltaP `12.393` edge `0.2404` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0826` n `57` status `ready` deltaP `7.8172` edge `0.4804` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7708` n `57` status `ready` deltaP `16.9716` edge `0.0592` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6718` n `57` status `ready` deltaP `22.6171` edge `0.0197` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5646` n `57` status `ready` deltaP `13.2419` edge `0.0847` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.417` n `51` status `ready` deltaP `29.0033` edge `0.0255` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.7105` n `57` status `ready` deltaP `4.4937` edge `0.129` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->commodity_1h` score `0.1582` n `35` status `ready` deltaP `4.0975` edge `0.0147` maxDD `-0.0716`
- `news_risk_high->metal_1h` score `0.1276` n `35` status `ready` deltaP `5.4833` edge `0.0055` maxDD `-0.056`
- `market_context_high->fx_1h` score `0.0281` n `57` status `ready` deltaP `6.1824` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3061` n `57` status `ready` deltaP `2.8562` edge `0.0118` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
