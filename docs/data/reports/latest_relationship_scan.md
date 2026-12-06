# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T22:37:25.130316+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5803`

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

- `market_context_high->unknown_4h` score `841.7093` n `36` status `ready` deltaP `4.1159` edge `70.115` maxDD `0.0`
- `market_context_high->unknown_1h` score `225.3278` n `36` status `ready` deltaP `2.5282` edge `18.7691` maxDD `-0.3575`
- `news_risk_high->crypto_major_24h` score `87.0437` n `30` status `ready` deltaP `43.8542` edge `7.2027` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.3554` n `30` status `ready` deltaP `52.5` edge `6.0601` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.785` n `36` status `ready` deltaP `67.1875` edge `4.6175` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.3212` n `36` status `ready` deltaP `62.5` edge `4.1101` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6452` n `36` status `ready` deltaP `41.3194` edge `2.2783` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.5289` n `36` status `ready` deltaP `53.4722` edge `1.776` maxDD `-0.0727`
- `news_risk_high->equity_24h` score `20.5628` n `30` status `ready` deltaP `41.3194` edge `1.4381` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `20.3122` n `36` status `ready` deltaP `49.5427` edge `1.3624` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.7485` n `53` status `ready` deltaP `33.6085` edge `1.0682` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0721` n `53` status `ready` deltaP `30.6748` edge `0.7978` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `9.8985` n `36` status `ready` deltaP `25.1736` edge `0.7494` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.0221` n `36` status `ready` deltaP `38.1944` edge `0.4227` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8657` n `36` status `ready` deltaP `47.9167` edge `0.2527` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.1713` n `36` status `ready` deltaP `18.5296` edge `0.4588` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3576` n `36` status `ready` deltaP `16.2841` edge `0.3857` maxDD `-1.8238`
- `news_risk_high->index_24h` score `4.3567` n `30` status `ready` deltaP `37.9167` edge `0.1245` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.5943` n `30` status `ready` deltaP `35.1736` edge `0.1029` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `3.577` n `30` status `ready` deltaP `37.1528` edge `0.0504` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
