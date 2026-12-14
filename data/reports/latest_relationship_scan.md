# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T17:52:31.828849+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `904.1852` n `48` status `ready` deltaP `3.8194` edge `75.3233` maxDD `0.0`
- `news_risk_high->unknown_4h` score `759.7036` n `39` status `ready` deltaP `1.9114` edge `63.3031` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `395.1699` n `48` status `ready` deltaP `9.6037` edge `32.8668` maxDD `0.0`
- `news_risk_high->unknown_24h` score `185.236` n `38` status `ready` deltaP `-4.0753` edge `15.4732` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `162.8653` n `48` status `ready` deltaP `2.9192` edge `13.5597` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.3311` n `48` status `ready` deltaP `32.6389` edge `1.126` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.5832` n `48` status `ready` deltaP `28.4722` edge `1.1246` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.6937` n `48` status `ready` deltaP `19.7916` edge `0.8045` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.3327` n `38` status `ready` deltaP `38.3224` edge `0.3212` maxDD `-0.3635`
- `market_context_high->fx_4h` score `2.5364` n `48` status `ready` deltaP `30.8943` edge `0.0267` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1876` n `48` status `ready` deltaP `30.5556` edge `0.1013` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1685` n `48` status `ready` deltaP `23.2639` edge `0.1772` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0885` n `48` status `ready` deltaP `18.75` edge `0.0713` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.7299` n `39` status `ready` deltaP `21.7949` edge `0.033` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.4328` n `48` status `ready` deltaP `19.6181` edge `0.0258` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.3501` n `48` status `ready` deltaP `13.8598` edge `0.0627` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.9927` n `39` status `ready` deltaP `16.7918` edge `0.0054` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.9462` n `48` status `ready` deltaP `6.8089` edge `0.1199` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `0.8516` n `39` status `ready` deltaP `15.7091` edge `0.0376` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.7031` n `48` status `ready` deltaP `16.0803` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
