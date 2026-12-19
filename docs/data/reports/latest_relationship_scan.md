# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T12:07:30.201144+00:00`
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

- `news_risk_high->unknown_4h` score `953.4708` n `39` status `ready` deltaP `7.2467` edge `79.4148` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `506.3729` n `36` status `ready` deltaP `6.0659` edge `42.1573` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.8078` n `37` status `ready` deltaP `5.9395` edge `21.2969` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `208.6094` n `39` status `ready` deltaP `-1.6264` edge `17.4047` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `36.2746` n `43` status `ready` deltaP `10.5278` edge `2.9698` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `4.4343` n `36` status `ready` deltaP `16.0697` edge `0.3284` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7049` n `36` status `ready` deltaP `23.8783` edge `0.1039` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.4526` n `36` status `ready` deltaP `22.1307` edge `0.0987` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2093` n `37` status `ready` deltaP `24.7775` edge `0.04` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.8522` n `36` status `ready` deltaP `23.368` edge `0.0231` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3389` n `37` status `ready` deltaP `15.9209` edge `0.0272` maxDD `-0.4077`
- `market_context_high->crypto_major_24h` score `1.2493` n `36` status `ready` deltaP `15.8771` edge `0.1064` maxDD `-6.9842`
- `news_risk_high->metal_4h` score `1.0222` n `39` status `ready` deltaP `16.4595` edge `0.0096` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0157` n `37` status `ready` deltaP `8.24` edge `0.062` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8811` n `39` status `ready` deltaP `23.0236` edge `-0.0143` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.8356` n `39` status `ready` deltaP `14.9625` edge `0.0045` maxDD `-0.1029`
- `market_context_high->unknown_4h` score `0.7107` n `37` status `ready` deltaP `-1.2772` edge `0.1172` maxDD `-1.9569`
- `news_risk_high->metal_1h` score `0.3297` n `43` status `ready` deltaP `9.8663` edge `0.0022` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.0364` n `36` status `ready` deltaP `13.2726` edge `-0.0149` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.0884` n `39` status `ready` deltaP `5.1908` edge `-0.0128` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
