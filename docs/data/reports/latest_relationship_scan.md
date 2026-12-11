# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T09:37:28.947346+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9967`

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

- `market_context_high->unknown_24h` score `386.8187` n `31` status `ready` deltaP `1.2132` edge `32.2268` maxDD `0.0`
- `market_context_high->unknown_4h` score `347.1173` n `33` status `ready` deltaP `2.1526` edge `28.9226` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `71.9398` n `49` status `ready` deltaP `45.0041` edge `5.8066` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `58.0275` n `49` status `ready` deltaP `37.6083` edge `4.5849` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1383` n `31` status `ready` deltaP `45.7539` edge `2.2065` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.9984` n `33` status `ready` deltaP `48.2077` edge `1.3729` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `19.3259` n `31` status `ready` deltaP `34.3825` edge `1.3883` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.8996` n `49` status `ready` deltaP `39.6315` edge `1.1613` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1605` n `49` status `ready` deltaP `33.8601` edge `1.0078` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7402` n `49` status `ready` deltaP `31.1162` edge `0.7672` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `9.9557` n `31` status `ready` deltaP `15.6426` edge `0.972` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `8.9047` n `33` status `ready` deltaP `27.282` edge `0.6109` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.1072` n `49` status `ready` deltaP `58.7911` edge `0.2879` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.326` n `49` status `ready` deltaP `1.8666` edge `0.5301` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.3892` n `49` status `ready` deltaP `44.523` edge `0.1665` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.1965` n `49` status `ready` deltaP `33.9547` edge `0.2556` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1204` n `49` status `ready` deltaP `44.4033` edge `0.0663` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9463` n `33` status `ready` deltaP `12.4025` edge `0.2764` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4052` n `31` status `ready` deltaP `26.8798` edge `0.1433` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4391` n `49` status `ready` deltaP `30.6838` edge `0.0168` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
