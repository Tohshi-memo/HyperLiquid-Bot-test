# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T10:22:40.612757+00:00`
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

- `market_context_high->unknown_24h` score `390.8784` n `31` status `ready` deltaP `1.5598` edge `32.5628` maxDD `0.0`
- `market_context_high->unknown_4h` score `339.1143` n `33` status `ready` deltaP `2.0002` edge `28.2567` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `71.4226` n `49` status `ready` deltaP `45.0041` edge `5.7635` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `57.4671` n `49` status `ready` deltaP `37.6083` edge `4.5382` maxDD `0.0`
- `market_context_high->equity_24h` score `30.2391` n `31` status `ready` deltaP `45.7539` edge `2.2149` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.0644` n `33` status `ready` deltaP `48.2077` edge `1.3784` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `18.7655` n `31` status `ready` deltaP `34.3825` edge `1.3416` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `17.0004` n `49` status `ready` deltaP `39.6315` edge `1.1697` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2265` n `49` status `ready` deltaP `33.8601` edge `1.0133` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7522` n `49` status `ready` deltaP `31.1162` edge `0.7682` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `9.4385` n `31` status `ready` deltaP `15.6426` edge `0.9289` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `8.9167` n `33` status `ready` deltaP `27.282` edge `0.6119` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.246` n `49` status `ready` deltaP `59.311` edge `0.296` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.1461` n `49` status `ready` deltaP `1.7169` edge `0.5161` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.4108` n `49` status `ready` deltaP `44.523` edge `0.1683` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.1977` n `49` status `ready` deltaP `33.9547` edge `0.2557` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1132` n `49` status `ready` deltaP `44.4033` edge `0.0657` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9439` n `33` status `ready` deltaP `12.4025` edge `0.2762` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4268` n `31` status `ready` deltaP `26.8798` edge `0.1451` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4221` n `49` status `ready` deltaP `30.5314` edge `0.0164` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
