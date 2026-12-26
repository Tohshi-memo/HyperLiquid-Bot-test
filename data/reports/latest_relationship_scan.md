# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T00:52:30.570361+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11618`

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

- `news_risk_high->unknown_1h` score `26.6939` n `47` status `ready` deltaP `-1.0351` edge `2.259` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.7169` n `39` status `ready` deltaP `27.1733` edge `0.2699` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1539` n `39` status `ready` deltaP `18.7735` edge `0.2101` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.9471` n `39` status `ready` deltaP `27.6306` edge `0.0077` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.7482` n `39` status `ready` deltaP `21.877` edge `0.0361` maxDD `-0.2346`
- `news_risk_high->crypto_alt_1h` score `1.3188` n `47` status `ready` deltaP `12.9316` edge `0.0741` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.9068` n `47` status `ready` deltaP `14.8777` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4869` n `39` status `ready` deltaP `18.0387` edge `0.0001` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3792` n `139` status `ready` deltaP `12.1043` edge `0.0587` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.13` n `47` status `ready` deltaP `6.5805` edge `-0.0038` maxDD `-0.2057`
- `news_risk_high->crypto_major_1h` score `-0.1314` n `47` status `ready` deltaP `4.9019` edge `0.0192` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3338` n `139` status `ready` deltaP `4.56` edge `0.0055` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.453` n `139` status `ready` deltaP `2.0355` edge `0.0007` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4909` n `139` status `ready` deltaP `9.1904` edge `0.0279` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5251` n `139` status `ready` deltaP `1.4076` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5725` n `139` status `ready` deltaP `8.8535` edge `-0.0015` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9552` n `139` status `ready` deltaP `-3.4754` edge `0.0084` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0438` n `139` status `ready` deltaP `-1.1833` edge `0.0074` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0613` n `139` status `ready` deltaP `-2.9133` edge `-0.0101` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.4562` n `47` status `ready` deltaP `-13.5622` edge `-0.0034` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
