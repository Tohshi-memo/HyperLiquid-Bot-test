# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T20:22:30.115212+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10450`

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

- `market_context_high->unknown_24h` score `923.3238` n `33` status `ready` deltaP `2.2569` edge `76.9286` maxDD `0.0`
- `market_context_high->unknown_4h` score `219.349` n `48` status `ready` deltaP `4.3191` edge `18.2608` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `160.4621` n `34` status `ready` deltaP `3.4519` edge `13.3642` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `112.5426` n `34` status `ready` deltaP `2.2569` edge `9.3635` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `69.5448` n `34` status `ready` deltaP `48.0903` edge `5.4748` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.7923` n `34` status `ready` deltaP `37.6736` edge `3.8982` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1745` n `33` status `ready` deltaP `40.4514` edge `2.0782` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `13.1506` n `34` status `ready` deltaP `35.4914` edge `0.8982` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `13.0432` n `33` status `ready` deltaP `34.6433` edge `0.863` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `13.0397` n `34` status `ready` deltaP `31.6279` edge `0.893` maxDD `-0.7099`
- `news_risk_high->commodity_24h` score `8.5045` n `34` status `ready` deltaP `44.7201` edge `0.4595` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3662` n `34` status `ready` deltaP `57.6491` edge `0.3171` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `5.0425` n `34` status `ready` deltaP `52.1521` edge `0.0853` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8897` n `34` status `ready` deltaP `39.4199` edge `0.1495` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `3.8862` n `48` status `ready` deltaP `19.7662` edge `0.2428` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.4605` n `34` status `ready` deltaP `15.5513` edge `0.2825` maxDD `-5.8243`
- `market_context_high->crypto_major_4h` score `3.3609` n `48` status `ready` deltaP `13.9228` edge `0.5123` maxDD `-9.2725`
- `market_context_high->crypto_major_24h` score `3.2753` n `33` status `ready` deltaP `14.757` edge `0.4212` maxDD `-16.7312`
- `market_context_high->fx_24h` score `2.9992` n `33` status `ready` deltaP `36.3479` edge `0.0448` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.5627` n `33` status `ready` deltaP `18.1187` edge `0.1315` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
