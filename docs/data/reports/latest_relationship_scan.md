# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T13:07:39.576502+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9314`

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

- `news_risk_high->crypto_major_24h` score `91.7171` n `50` status `ready` deltaP `56.2361` edge `7.4268` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.9708` n `50` status `ready` deltaP `48.0` edge `5.8732` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.4145` n `30` status `ready` deltaP `54.4207` edge `1.5884` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.8233` n `50` status `ready` deltaP `45.5625` edge `1.3654` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2379` n `50` status `ready` deltaP `32.4207` edge `1.1127` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.9046` n `50` status `ready` deltaP `32.5915` edge `0.8544` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.0947` n `30` status `ready` deltaP `32.5915` edge `0.758` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3714` n `50` status `ready` deltaP `40.5764` edge `0.3927` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.061` n `50` status `ready` deltaP `51.375` edge `0.1768` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8091` n `50` status `ready` deltaP `51.125` edge `0.1475` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.3323` n `31` status `ready` deltaP `18.1089` edge `0.3523` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3006` n `50` status `ready` deltaP `45.8902` edge `0.0767` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.875` n `50` status `ready` deltaP `11.5928` edge `0.2907` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4777` n `50` status `ready` deltaP `31.2561` edge `0.0164` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.9071` n `30` status `ready` deltaP `23.9228` edge `0.0306` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.8319` n `50` status `ready` deltaP `7.8293` edge `0.1592` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.8275` n `50` status `ready` deltaP `7.8922` edge `0.196` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5837` n `30` status `ready` deltaP `19.563` edge `0.0198` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.5601` n `30` status `ready` deltaP `15.1626` edge `0.0813` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.5489` n `50` status `ready` deltaP `22.3415` edge `0.0151` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
