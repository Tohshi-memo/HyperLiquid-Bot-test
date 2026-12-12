# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T12:22:30.902731+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9845`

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

- `market_context_high->unknown_24h` score `873.5315` n `33` status `ready` deltaP `2.0833` edge `72.7804` maxDD `0.0`
- `market_context_high->unknown_4h` score `428.7403` n `33` status `ready` deltaP `3.2197` edge `35.7174` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `78.8951` n `46` status `ready` deltaP `5.3046` edge `6.5546` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.564` n `46` status `ready` deltaP `48.0903` edge `5.4764` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.2056` n `46` status `ready` deltaP `35.0694` edge `3.95` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2846` n `33` status `ready` deltaP `40.2778` edge `2.0052` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.8744` n `46` status `ready` deltaP `33.7561` edge `1.0317` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.6839` n `33` status `ready` deltaP `39.976` edge `0.9849` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.9241` n `46` status `ready` deltaP `30.8192` edge `0.7438` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.521` n `46` status `ready` deltaP `47.0109` edge `0.4456` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3572` n `46` status `ready` deltaP `57.8955` edge `0.3147` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.222` n `33` status `ready` deltaP `32.0391` edge `0.4786` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.8021` n `46` status `ready` deltaP `25.6694` edge `0.392` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1164` n `46` status `ready` deltaP `53.347` edge `0.0835` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.779` n `46` status `ready` deltaP `37.9303` edge `0.1502` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.2098` n `33` status `ready` deltaP `23.1661` edge `0.2471` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.5609` n `33` status `ready` deltaP `8.66` edge `0.1859` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.5073` n `46` status `ready` deltaP `31.5814` edge `0.0165` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4888` n `33` status `ready` deltaP `30.7923` edge `0.0393` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.3377` n `33` status `ready` deltaP `15.8618` edge `0.1278` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
