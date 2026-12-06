# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T00:07:23.870948+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4287`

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

- `market_context_high->unknown_4h` score `993.4211` n `51` status `ready` deltaP `3.6585` edge `82.7607` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.0406` n `51` status `ready` deltaP `3.7131` edge `19.0706` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.9398` n `51` status `ready` deltaP `69.0972` edge `5.201` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0602` n `51` status `ready` deltaP `65.2778` edge `4.4865` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9976` n `51` status `ready` deltaP `38.1944` edge `2.0785` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.5217` n `51` status `ready` deltaP `50.1046` edge `1.7681` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.2877` n `51` status `ready` deltaP `45.5106` edge `1.3617` maxDD `-3.2901`
- `news_risk_high->unknown_1h` score `13.2414` n `45` status `ready` deltaP `-3.4764` edge `1.142` maxDD `-0.5632`
- `market_context_high->equity_4h` score `7.9499` n `51` status `ready` deltaP `35.3181` edge `0.4549` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1581` n `51` status `ready` deltaP `41.2275` edge `0.607` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.0887` n `51` status `ready` deltaP `39.5833` edge `0.2435` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.2199` n `33` status `ready` deltaP `37.1536` edge `0.0306` maxDD `-0.1304`
- `news_risk_high->crypto_alt_4h` score `2.2341` n `33` status `ready` deltaP `13.9598` edge `0.4334` maxDD `-14.8704`
- `market_context_high->crypto_major_1h` score `1.9941` n `51` status `ready` deltaP `10.89` edge `0.3034` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.9862` n `51` status `ready` deltaP `20.0682` edge `0.0594` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.4839` n `51` status `ready` deltaP `7.5819` edge `0.2362` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.4763` n `51` status `ready` deltaP `5.9003` edge `0.0766` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3132` n `51` status `ready` deltaP `8.031` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->crypto_major_1h` score `0.0787` n `45` status `ready` deltaP `2.6547` edge `0.1208` maxDD `-8.2723`
- `news_risk_high->metal_1h` score `-0.014` n `45` status `ready` deltaP `4.6574` edge `-0.0016` maxDD `-0.1665`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
