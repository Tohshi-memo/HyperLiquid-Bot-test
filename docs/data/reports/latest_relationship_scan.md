# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T15:22:36.509963+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10705`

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

- `market_context_high->unknown_24h` score `870.4391` n `31` status `ready` deltaP `3.2986` edge `72.5146` maxDD `0.0`
- `news_risk_high->unknown_24h` score `193.1495` n `49` status `ready` deltaP `3.2986` edge `16.0738` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.7614` n `49` status `ready` deltaP `44.9193` edge `6.5423` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.6753` n `49` status `ready` deltaP `38.5417` edge `5.466` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.9738` n `31` status `ready` deltaP `35.3159` edge `2.2694` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.238` n `31` status `ready` deltaP `45.6597` edge `2.1321` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0401` n `31` status `ready` deltaP `52.2866` edge `1.4881` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.7773` n `31` status `ready` deltaP `15.5578` edge `1.7077` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.9993` n `49` status `ready` deltaP `39.5373` edge `1.0869` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8748` n `49` status `ready` deltaP `31.8784` edge `0.9972` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4017` n `49` status `ready` deltaP `28.2198` edge `0.7583` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.8344` n `31` status `ready` deltaP `29.2732` edge `0.6751` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.8085` n `49` status `ready` deltaP `39.6152` edge `0.3522` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2099` n `49` status `ready` deltaP `44.4409` edge `0.1521` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0217` n `49` status `ready` deltaP `47.612` edge `0.1053` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9162` n `31` status `ready` deltaP `16.3125` edge `0.3296` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1366` n `49` status `ready` deltaP `44.8606` edge `0.0646` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2258` n `31` status `ready` deltaP `26.7977` edge `0.1289` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4321` n `49` status `ready` deltaP `30.8363` edge `0.0152` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3651` n `49` status `ready` deltaP `8.9393` edge `0.2659` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
