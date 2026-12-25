# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T10:52:35.794953+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_1h` score `34.4787` n `37` status `ready` deltaP `-0.2063` edge `2.9022` maxDD `-1.2083`
- `news_risk_high->metal_1h` score `0.8546` n `37` status `ready` deltaP `13.9748` edge `-0.0006` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.5393` n `37` status `ready` deltaP `9.7589` edge `0.0014` maxDD `-0.0549`
- `news_risk_high->crypto_alt_1h` score `0.5374` n `37` status `ready` deltaP `10.2161` edge `0.0512` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.3723` n `37` status `ready` deltaP `10.3739` edge `0.0414` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2163` n `140` status `ready` deltaP `11.3419` edge `0.0502` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3996` n `140` status `ready` deltaP `3.5501` edge `0.0038` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4351` n `140` status `ready` deltaP `2.5449` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6095` n `140` status `ready` deltaP `8.3363` edge `-0.0028` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6101` n `140` status `ready` deltaP `0.2994` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-0.9932` n `140` status `ready` deltaP `-1.604` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0446` n `140` status `ready` deltaP `-4.4295` edge `0.0033` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.0499` n `140` status `ready` deltaP `0.6907` edge `0.0129` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-1.0845` n `140` status `ready` deltaP `-1.3066` edge `0.003` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6451` n `140` status `ready` deltaP `-0.1045` edge `-0.0021` maxDD `-1.0771`
- `news_risk_high->commodity_1h` score `-1.6928` n `37` status `ready` deltaP `-12.0287` edge `-0.0067` maxDD `-0.334`
- `news_risk_high->index_1h` score `-2.027` n `37` status `ready` deltaP `-20.4281` edge `-0.0052` maxDD `-0.2026`
- `news_risk_high->equity_1h` score `-2.2814` n `37` status `ready` deltaP `-14.258` edge `-0.0377` maxDD `-1.2556`
- `market_context_high->equity_4h` score `-2.5023` n `140` status `ready` deltaP `-8.0009` edge `-0.0102` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8143` n `140` status `ready` deltaP `-4.2387` edge `-0.0249` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
