# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T16:52:26.124439+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10384`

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

- `market_context_high->unknown_24h` score `901.0127` n `33` status `ready` deltaP `2.0833` edge `75.0705` maxDD `0.0`
- `market_context_high->unknown_4h` score `392.342` n `34` status `ready` deltaP `3.4612` edge `32.6826` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `83.4267` n `45` status `ready` deltaP `5.1596` edge `6.9332` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `71.6028` n `45` status `ready` deltaP `48.0903` edge `5.6463` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `52.5912` n `45` status `ready` deltaP `36.2847` edge `4.1407` maxDD `0.0`
- `market_context_high->equity_24h` score `27.7245` n `33` status `ready` deltaP `40.4514` edge `2.0407` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.1107` n `45` status `ready` deltaP `33.7847` edge `1.0512` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.6795` n `34` status `ready` deltaP `39.6969` edge `0.9864` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.1688` n `45` status `ready` deltaP `30.0237` edge `0.7695` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `11.1596` n `33` status `ready` deltaP `33.2544` edge `0.7153` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.9104` n `45` status `ready` deltaP `49.4792` edge `0.4616` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3926` n `45` status `ready` deltaP `58.3681` edge `0.3145` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `6.135` n `45` status `ready` deltaP `25.7961` edge `0.4189` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1582` n `45` status `ready` deltaP `54.004` edge `0.0826` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.8917` n `34` status `ready` deltaP `24.4889` edge `0.2951` maxDD `-2.0577`
- `news_risk_high->index_24h` score `4.789` n `45` status `ready` deltaP `38.0556` edge `0.1502` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.7856` n `33` status `ready` deltaP `33.9173` edge `0.0432` maxDD `-0.3081`
- `news_risk_high->crypto_major_1h` score `2.5033` n `45` status `ready` deltaP `9.6773` edge `0.2725` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4925` n `45` status `ready` deltaP `31.3956` edge `0.0165` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.3516` n `33` status `ready` deltaP `16.0354` edge `0.1278` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
