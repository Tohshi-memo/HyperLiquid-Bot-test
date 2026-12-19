# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T12:37:34.716822+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4324`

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

- `news_risk_high->unknown_4h` score `959.2884` n `39` status `ready` deltaP `7.2467` edge `79.8996` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `509.9069` n `36` status `ready` deltaP `6.0659` edge `42.4518` maxDD `0.0`
- `market_context_high->unknown_1h` score `261.5054` n `37` status `ready` deltaP `5.9395` edge `21.7717` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `212.1434` n `39` status `ready` deltaP `-1.6264` edge `17.6992` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `35.8312` n `45` status `ready` deltaP `11.0446` edge `2.9294` maxDD `-0.7014`
- `market_context_high->unknown_4h` score `6.5283` n `37` status `ready` deltaP `-1.2772` edge `0.602` maxDD `-1.9569`
- `market_context_high->crypto_alt_24h` score `4.2831` n `36` status `ready` deltaP `16.0697` edge `0.3158` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7049` n `36` status `ready` deltaP `23.8783` edge `0.1039` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.4442` n `36` status `ready` deltaP `22.1307` edge `0.098` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2117` n `37` status `ready` deltaP `24.7775` edge `0.0402` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.845` n `36` status `ready` deltaP `23.368` edge `0.0225` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3521` n `37` status `ready` deltaP `16.0706` edge `0.0273` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.0425` n `37` status `ready` deltaP `8.5449` edge `0.0622` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `1.0356` n `39` status `ready` deltaP `16.612` edge `0.0097` maxDD `-0.0649`
- `market_context_high->crypto_major_24h` score `1.0249` n `36` status `ready` deltaP `15.8771` edge `0.0877` maxDD `-6.9842`
- `news_risk_high->commodity_24h` score `0.8811` n `39` status `ready` deltaP `23.0236` edge `-0.0143` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.86` n `39` status `ready` deltaP `15.2674` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.6239` n `45` status `ready` deltaP `11.324` edge `0.0022` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.0576` n `36` status `ready` deltaP `13.6193` edge `-0.0145` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.071` n `39` status `ready` deltaP `5.4957` edge `-0.0126` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
