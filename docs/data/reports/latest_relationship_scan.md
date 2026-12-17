# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T12:07:47.861535+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `market_context_high->unknown_24h` score `1051.1329` n `31` status `ready` deltaP `3.6458` edge `87.5701` maxDD `0.0`
- `news_risk_high->unknown_4h` score `853.8178` n `39` status `ready` deltaP `4.3504` edge `71.1297` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `632.9782` n `39` status `ready` deltaP `-4.0465` edge `52.7849` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `301.037` n `33` status `ready` deltaP `9.0124` edge `25.0326` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8368` n `33` status `ready` deltaP `5.5072` edge `18.0522` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.2023` n `31` status `ready` deltaP `26.3496` edge `1.1572` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.9187` n `31` status `ready` deltaP `24.4399` edge `0.9919` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.7605` n `31` status `ready` deltaP `23.4543` edge `0.4922` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.9935` n `31` status `ready` deltaP `27.5202` edge `0.1911` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.9509` n `31` status `ready` deltaP `39.2529` edge `0.2799` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.1638` n `31` status `ready` deltaP `31.5133` edge `0.0781` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.0852` n `39` status `ready` deltaP `32.305` edge `0.2064` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6152` n `33` status `ready` deltaP `26.3201` edge `0.0655` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4609` n `39` status `ready` deltaP `19.8132` edge `0.0238` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2685` n `33` status `ready` deltaP `16.6852` edge `0.0917` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1778` n `39` status `ready` deltaP `18.9259` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0472` n `33` status `ready` deltaP `18.3134` edge `0.0346` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6125` n `33` status `ready` deltaP `11.6547` edge `0.0302` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3979` n `39` status `ready` deltaP `9.4591` edge `0.0211` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3278` n `39` status `ready` deltaP `9.2738` edge `0.0059` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
