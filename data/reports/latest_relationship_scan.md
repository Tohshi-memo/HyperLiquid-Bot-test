# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T11:37:35.621011+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `87.6258` n `53` status `ready` deltaP `53.98` edge `7.1837` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.9486` n `53` status `ready` deltaP `56.8396` edge `5.8306` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.6835` n `33` status `ready` deltaP `51.0856` edge `1.8048` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.7594` n `33` status `ready` deltaP `48.628` edge `1.4891` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.6345` n `53` status `ready` deltaP `38.9577` edge `1.1437` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0426` n `53` status `ready` deltaP `31.4744` edge `1.0236` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6101` n `53` status `ready` deltaP `29.7601` edge `0.7654` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8488` n `33` status `ready` deltaP `17.828` edge `0.4366` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4831` n `33` status `ready` deltaP `18.7625` edge `0.3792` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.6137` n `53` status `ready` deltaP `40.5431` edge `0.1284` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.6747` n `33` status `ready` deltaP `19.831` edge `0.2264` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.1759` n `53` status `ready` deltaP `37.802` edge `0.0369` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.1402` n `53` status `ready` deltaP `38.4118` edge `0.0239` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.5424` n `53` status `ready` deltaP `10.7954` edge `0.2683` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.0683` n `53` status `ready` deltaP `29.1896` edge `-0.018` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.919` n `53` status `ready` deltaP `20.0078` edge `0.0769` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.2926` n `53` status `ready` deltaP `4.926` edge `0.1712` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1372` n `53` status `ready` deltaP `19.2792` edge `0.0012` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.1042` n `33` status `ready` deltaP `17.1425` edge `0.0089` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8416` n `53` status `ready` deltaP `12.9223` edge `0.0109` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
