# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T11:52:25.834631+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9867`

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

- `market_context_high->unknown_24h` score `864.0887` n `33` status `ready` deltaP `2.0833` edge `71.9935` maxDD `0.0`
- `market_context_high->unknown_4h` score `422.4307` n `33` status `ready` deltaP `3.2197` edge `35.1916` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `72.7355` n `46` status `ready` deltaP `5.1549` edge `6.0423` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.4644` n `46` status `ready` deltaP `48.0903` edge `5.4681` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.0074` n `46` status `ready` deltaP `34.7222` edge `3.9358` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2618` n `33` status `ready` deltaP `40.2778` edge `2.0033` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.8516` n `46` status `ready` deltaP `33.7561` edge `1.0298` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.8438` n `33` status `ready` deltaP `40.2809` edge `0.9962` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.084` n `46` status `ready` deltaP `31.1241` edge `0.7551` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.4752` n `46` status `ready` deltaP `46.6637` edge `0.4441` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3234` n `46` status `ready` deltaP `57.5483` edge `0.3142` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.0238` n `33` status `ready` deltaP `31.6919` edge `0.4644` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.8897` n `46` status `ready` deltaP `25.6694` edge `0.3993` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1456` n `46` status `ready` deltaP `53.6519` edge `0.0839` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8116` n `46` status `ready` deltaP `38.2775` edge `0.1506` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.2974` n `33` status `ready` deltaP `23.1661` edge `0.2544` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.6773` n `33` status `ready` deltaP `8.8097` edge `0.1946` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.4951` n `46` status `ready` deltaP `31.4289` edge `0.0165` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.455` n `33` status `ready` deltaP `30.4451` edge `0.0388` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.3703` n `33` status `ready` deltaP `16.209` edge `0.1282` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
