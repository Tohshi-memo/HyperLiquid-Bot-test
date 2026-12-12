# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T18:22:34.309492+00:00`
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

- `market_context_high->unknown_24h` score `914.7018` n `33` status `ready` deltaP `2.2569` edge `76.2101` maxDD `0.0`
- `market_context_high->unknown_4h` score `246.4309` n `40` status `ready` deltaP `3.9024` edge `20.5204` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `118.0774` n `39` status `ready` deltaP `4.2837` edge `9.8266` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.6` n `39` status `ready` deltaP `48.0903` edge `5.4794` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.4776` n `39` status `ready` deltaP `36.8056` edge `3.9611` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9369` n `33` status `ready` deltaP `40.4514` edge `2.0584` maxDD `0.0`
- `news_risk_high->equity_24h` score `13.9354` n `39` status `ready` deltaP `32.7591` edge `0.9601` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `12.0125` n `33` status `ready` deltaP `33.7753` edge `0.7829` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `11.3803` n `39` status `ready` deltaP `30.9569` edge `0.7809` maxDD `-2.1139`
- `market_context_high->crypto_major_4h` score `10.744` n `40` status `ready` deltaP `26.3415` edge `0.7834` maxDD `-3.0941`
- `news_risk_high->commodity_24h` score `8.6879` n `39` status `ready` deltaP `47.1021` edge `0.4589` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3928` n `39` status `ready` deltaP `58.0262` edge `0.3168` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `5.3936` n `40` status `ready` deltaP `28.0183` edge `0.3134` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.093` n `39` status `ready` deltaP `52.9784` edge `0.084` maxDD `-0.0221`
- `news_risk_high->crypto_alt_4h` score `4.9939` n `39` status `ready` deltaP `22.3773` edge `0.3466` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.8174` n `39` status `ready` deltaP `38.7553` edge `0.1479` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.8761` n `33` status `ready` deltaP `34.959` edge `0.0438` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.6983` n `39` status `ready` deltaP `34.2832` edge `0.0144` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4566` n `33` status `ready` deltaP `17.077` edge `0.1296` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `2.3441` n `33` status `ready` deltaP `14.757` edge `0.3436` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
