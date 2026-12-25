# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T16:22:27.016103+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12720`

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

- `news_risk_high->unknown_1h` score `25.1808` n `39` status `ready` deltaP `-4.2146` edge `2.1541` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.9884` n `37` status `ready` deltaP `29.7792` edge `0.2561` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.5241` n `37` status `ready` deltaP `20.9913` edge `0.2124` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9033` n `37` status `ready` deltaP `23.0966` edge `0.0409` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7421` n `37` status `ready` deltaP `25.5933` edge `0.0042` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7825` n `39` status `ready` deltaP `13.0739` edge `-0.0006` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5243` n `39` status `ready` deltaP `10.79` edge `0.0457` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4074` n `39` status `ready` deltaP `10.6595` edge `0.044` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.405` n `140` status `ready` deltaP `12.3818` edge `0.059` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3442` n `37` status `ready` deltaP `15.4747` edge `-0.0011` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.2933` n `39` status `ready` deltaP `9.4235` edge `0.0006` maxDD `-0.0655`
- `market_context_high->index_1h` score `-0.3915` n `140` status `ready` deltaP `3.2934` edge `0.0002` maxDD `-0.7879`
- `market_context_high->metal_1h` score `-0.3996` n `140` status `ready` deltaP `3.5501` edge `0.0038` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.5599` n `140` status `ready` deltaP `8.946` edge `-0.0005` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6042` n `140` status `ready` deltaP `0.4491` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.7729` n `140` status `ready` deltaP `4.5035` edge `0.023` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9492` n `140` status `ready` deltaP `-3.21` edge `0.0074` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.9714` n `140` status `ready` deltaP `-1.3046` edge `-0.0093` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0975` n `140` status `ready` deltaP `-1.9164` edge `0.0054` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.3736` n `39` status `ready` deltaP `-8.2643` edge `-0.0052` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
