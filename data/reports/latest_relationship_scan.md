# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T07:07:33.938004+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9752`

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

- `market_context_high->unknown_24h` score `761.5403` n `33` status `ready` deltaP `2.0833` edge `63.4478` maxDD `0.0`
- `market_context_high->unknown_4h` score `370.0491` n `33` status `ready` deltaP `2.9148` edge `30.8285` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.7375` n `46` status `ready` deltaP `49.4792` edge `5.4816` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.3377` n `46` status `ready` deltaP `4.2567` edge `4.6818` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.8713` n `46` status `ready` deltaP `34.8958` edge `3.9233` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8896` n `33` status `ready` deltaP `41.8403` edge `2.0452` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.1842` n `33` status `ready` deltaP `42.1101` edge `1.0957` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.4794` n `46` status `ready` deltaP `35.3186` edge `1.0717` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.4244` n `46` status `ready` deltaP `32.9533` edge `0.8546` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.3793` n `46` status `ready` deltaP `57.7219` edge `0.3177` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `7.8909` n `46` status `ready` deltaP `43.3651` edge `0.4174` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.8877` n `33` status `ready` deltaP `31.8655` edge `0.4519` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.7129` n `46` status `ready` deltaP `25.6694` edge `0.4679` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.1954` n `46` status `ready` deltaP `41.5761` edge `0.1606` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `5.1566` n `46` status `ready` deltaP `53.8043` edge `0.0838` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `5.1206` n `33` status `ready` deltaP `23.1661` edge `0.323` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9783` n `33` status `ready` deltaP `10.0073` edge `0.2117` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7542` n `33` status `ready` deltaP `19.5076` edge `0.1382` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4853` n `46` status `ready` deltaP `31.2765` edge `0.0167` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.348` n `46` status `ready` deltaP `10.2708` edge `0.2556` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
