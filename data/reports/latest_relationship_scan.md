# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T09:37:35.411768+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8676`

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

- `market_context_high->equity_24h` score `2.7129` n `47` status `ready` deltaP `15.9648` edge `0.1387` maxDD `-0.1909`
- `market_context_high->metal_24h` score `1.1137` n `47` status `ready` deltaP `18.3954` edge `-0.0021` maxDD `-0.2182`
- `market_context_high->fx_1h` score `0.5693` n `78` status `ready` deltaP `10.2564` edge `0.0012` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.1319` n `47` status `ready` deltaP `27.6411` edge `-0.0117` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1229` n `72` status `ready` deltaP `6.3346` edge `0.0076` maxDD `-0.1673`
- `market_context_high->fx_24h` score `-0.0552` n `47` status `ready` deltaP `6.0543` edge `-0.0046` maxDD `-0.8958`
- `market_context_high->metal_1h` score `-0.0881` n `78` status `ready` deltaP `3.1629` edge `0.0003` maxDD `-0.2812`
- `market_context_high->index_24h` score `-0.1046` n `47` status `ready` deltaP `5.8917` edge `0.0047` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.2726` n `78` status `ready` deltaP `-0.9827` edge `0.0062` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.4729` n `72` status `ready` deltaP `3.5569` edge `0.0091` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.6644` n `78` status `ready` deltaP `-4.445` edge `-0.0054` maxDD `-0.3447`
- `market_context_high->equity_1h` score `-0.8058` n `78` status `ready` deltaP `-0.046` edge `-0.0325` maxDD `-2.9731`
- `market_context_high->crypto_major_1h` score `-2.0577` n `78` status `ready` deltaP `-6.4103` edge `-0.0507` maxDD `-10.9631`
- `market_context_high->commodity_4h` score `-2.1347` n `72` status `ready` deltaP `-17.8015` edge `0.0028` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.597` n `72` status `ready` deltaP `-16.6328` edge `-0.1466` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1113` n `72` status `ready` deltaP `-22.0359` edge `-0.0209` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.934` n `78` status `ready` deltaP `-9.911` edge `-0.1219` maxDD `-14.1889`
- `market_context_high->crypto_major_4h` score `-8.6781` n `72` status `ready` deltaP `-7.9607` edge `-0.2196` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.4761` n `72` status `ready` deltaP `-28.3198` edge `-0.5914` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-20.3464` n `47` status `ready` deltaP `-35.4536` edge `-0.7001` maxDD `-47.393`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
