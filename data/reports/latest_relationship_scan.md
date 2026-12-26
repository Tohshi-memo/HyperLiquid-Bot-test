# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T03:07:30.897437+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `6.7033` n `56` status `ready` deltaP `-0.0427` edge `0.5865` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.7265` n `44` status `ready` deltaP `22.27` edge `0.2345` maxDD `-3.461`
- `news_risk_high->crypto_major_4h` score `2.2198` n `44` status `ready` deltaP `18.6114` edge `0.1758` maxDD `-5.8579`
- `news_risk_high->metal_4h` score `1.2228` n `44` status `ready` deltaP `19.5261` edge `0.003` maxDD `-0.1689`
- `news_risk_high->fx_1h` score `1.1149` n `56` status `ready` deltaP `17.4187` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->crypto_alt_1h` score `1.0167` n `56` status `ready` deltaP `10.2652` edge `0.0667` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `0.9523` n `44` status `ready` deltaP `14.5926` edge `0.0224` maxDD `-0.5593`
- `news_risk_high->fx_4h` score `0.6955` n `44` status `ready` deltaP `21.674` edge `0.0026` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3305` n `139` status `ready` deltaP `11.5844` edge `0.0581` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1987` n `56` status `ready` deltaP `7.7203` edge `-0.0024` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.333` n `139` status `ready` deltaP `4.56` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4306` n `139` status `ready` deltaP `10.2303` edge `0.0287` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.46` n `139` status `ready` deltaP `1.8858` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5725` n `139` status `ready` deltaP `8.8535` edge `-0.0015` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.8579` n `56` status `ready` deltaP `1.6253` edge `-0.0062` maxDD `-3.4237`
- `market_context_high->index_4h` score `-0.9299` n `139` status `ready` deltaP `-3.0181` edge `0.0086` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9741` n `139` status `ready` deltaP `0.0362` edge `0.0082` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0364` n `139` status `ready` deltaP `-2.4642` edge `-0.0099` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.1856` n `56` status `ready` deltaP `-10.2545` edge `-0.0029` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
