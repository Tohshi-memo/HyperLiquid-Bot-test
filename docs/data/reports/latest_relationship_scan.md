# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T19:52:25.776498+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10458`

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

- `market_context_high->unknown_24h` score `918.2442` n `33` status `ready` deltaP `2.2569` edge `76.5053` maxDD `0.0`
- `market_context_high->unknown_4h` score `255.0154` n `46` status `ready` deltaP `4.2285` edge `21.2336` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `157.5473` n `34` status `ready` deltaP `3.4519` edge `13.1213` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `107.463` n `34` status `ready` deltaP `2.2569` edge `8.9402` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `69.2856` n `34` status `ready` deltaP `48.0903` edge `5.4532` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.5487` n `34` status `ready` deltaP `37.6736` edge `3.8779` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1133` n `33` status `ready` deltaP `40.4514` edge `2.0731` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `13.0854` n `34` status `ready` deltaP `35.1865` edge `0.8948` maxDD `-2.1139`
- `news_risk_high->equity_24h` score `12.9785` n `34` status `ready` deltaP `31.6279` edge `0.8879` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `12.7996` n `33` status `ready` deltaP `34.6433` edge `0.8427` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.4683` n `34` status `ready` deltaP `44.3729` edge `0.4588` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3626` n `34` status `ready` deltaP `57.6491` edge `0.3168` maxDD `-0.0059`
- `market_context_high->crypto_major_4h` score `6.3114` n `46` status `ready` deltaP `16.5164` edge `0.5654` maxDD `-7.9647`
- `news_risk_high->commodity_4h` score `5.0425` n `34` status `ready` deltaP `52.1521` edge `0.0853` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8837` n `34` status `ready` deltaP `39.4199` edge `0.149` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.0821` n `46` status `ready` deltaP `20.5196` edge `0.2541` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.4437` n `34` status `ready` deltaP `15.5513` edge `0.2811` maxDD `-5.8243`
- `market_context_high->crypto_major_24h` score `3.0161` n `33` status `ready` deltaP `14.757` edge `0.3996` maxDD `-16.7312`
- `market_context_high->fx_24h` score `2.9678` n `33` status `ready` deltaP `36.0007` edge `0.0445` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.5567` n `33` status `ready` deltaP `18.1187` edge `0.131` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
