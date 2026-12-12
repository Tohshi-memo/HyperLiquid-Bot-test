# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T19:07:34.833560+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10328`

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

- `market_context_high->unknown_24h` score `916.4622` n `33` status `ready` deltaP `2.2569` edge `76.3568` maxDD `0.0`
- `market_context_high->unknown_4h` score `251.2952` n `43` status `ready` deltaP `4.0768` edge `20.9246` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `145.4821` n `36` status `ready` deltaP `3.9421` edge `12.1126` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.7656` n `36` status `ready` deltaP `48.0903` edge `5.4932` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.1161` n `36` status `ready` deltaP `37.3264` edge `3.9275` maxDD `0.0`
- `news_risk_high->unknown_24h` score `37.0506` n `36` status `ready` deltaP `2.2569` edge `3.0725` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0221` n `33` status `ready` deltaP `40.4514` edge `2.0655` maxDD `0.0`
- `news_risk_high->equity_24h` score `13.5698` n `36` status `ready` deltaP `32.1181` edge `0.9339` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5455` n `36` status `ready` deltaP `35.3828` edge `0.8485` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `12.4106` n `33` status `ready` deltaP `34.2961` edge `0.8126` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.5598` n `36` status `ready` deltaP `45.4861` edge `0.459` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3817` n `36` status `ready` deltaP `57.8125` edge `0.3173` maxDD `-0.0059`
- `market_context_high->crypto_major_4h` score `8.2505` n `43` status `ready` deltaP `20.9125` edge `0.659` maxDD `-5.8699`
- `news_risk_high->commodity_4h` score `5.0647` n `36` status `ready` deltaP `52.4899` edge `0.0849` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8648` n `36` status `ready` deltaP `39.0625` edge `0.1498` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.5577` n `43` status `ready` deltaP `22.8942` edge `0.2779` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.1672` n `36` status `ready` deltaP `14.7206` edge `0.2636` maxDD `-5.8243`
- `market_context_high->fx_24h` score `2.9226` n `33` status `ready` deltaP `35.4798` edge `0.0442` maxDD `-0.3081`
- `news_risk_high->crypto_alt_4h` score `2.8436` n `36` status `ready` deltaP `20.6978` edge `0.3062` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `2.6609` n `33` status `ready` deltaP `14.757` edge `0.37` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
