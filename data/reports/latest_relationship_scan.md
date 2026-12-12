# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T20:37:29.745678+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10486`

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

- `market_context_high->unknown_24h` score `923.8878` n `33` status `ready` deltaP `2.2569` edge `76.9756` maxDD `0.0`
- `market_context_high->unknown_4h` score `203.2544` n `49` status `ready` deltaP `4.3616` edge `16.9193` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `178.3327` n `33` status `ready` deltaP `6.0651` edge `14.836` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `150.4062` n `33` status `ready` deltaP `2.2569` edge `12.5188` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `69.1512` n `33` status `ready` deltaP `48.0903` edge `5.442` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.4467` n `33` status `ready` deltaP `37.6736` edge `3.8694` maxDD `0.0`
- `market_context_high->equity_24h` score `28.2069` n `33` status `ready` deltaP `40.4514` edge `2.0809` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `13.4991` n `33` status `ready` deltaP `35.2873` edge `0.9286` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `13.156` n `33` status `ready` deltaP `34.6433` edge `0.8724` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `12.6284` n `33` status `ready` deltaP `31.3605` edge `0.8605` maxDD `-0.7099`
- `news_risk_high->commodity_24h` score `8.4435` n `33` status `ready` deltaP `44.0026` edge `0.4592` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3519` n `33` status `ready` deltaP `57.56` edge `0.3165` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `5.0187` n `33` status `ready` deltaP `51.8847` edge `0.0851` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8646` n `33` status `ready` deltaP `39.3308` edge `0.148` maxDD `-0.0523`
- `news_risk_high->crypto_major_1h` score `3.8237` n `33` status `ready` deltaP `17.4515` edge `0.3001` maxDD `-5.8243`
- `market_context_high->crypto_alt_4h` score `3.7024` n `49` status `ready` deltaP `18.4732` edge `0.2361` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `3.3953` n `33` status `ready` deltaP `14.757` edge `0.4312` maxDD `-16.7312`
- `market_context_high->crypto_major_4h` score `3.0375` n `49` status `ready` deltaP `12.7146` edge `0.4895` maxDD `-9.7872`
- `market_context_high->fx_24h` score `3.0155` n `33` status `ready` deltaP `36.5215` edge `0.045` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.5663` n `33` status `ready` deltaP `18.1187` edge `0.1318` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
