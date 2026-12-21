# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T19:07:59.404640+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.266` n `105` status `ready` deltaP `1.1292` edge `0.0046` maxDD `-0.3648`
- `market_context_high->commodity_4h` score `-0.3464` n `103` status `ready` deltaP `9.0871` edge `0.0115` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5427` n `105` status `ready` deltaP `1.4286` edge `-0.0038` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6745` n `105` status `ready` deltaP `-1.3744` edge `-0.004` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.7794` n `100` status `ready` deltaP `2.4429` edge `0.0099` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.9051` n `103` status `ready` deltaP `2.3473` edge `-0.0044` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3547` n `103` status `ready` deltaP `-4.7138` edge `-0.0165` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.4655` n `105` status `ready` deltaP `-9.7419` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->commodity_24h` score `-1.472` n `100` status `ready` deltaP `0.9066` edge `-0.0949` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.4886` n `105` status `ready` deltaP `-0.884` edge `-0.0551` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5772` n `103` status `ready` deltaP `-13.4353` edge `-0.0089` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.6988` n `105` status `ready` deltaP `-3.9863` edge `-0.0664` maxDD `-7.2209`
- `market_context_high->equity_1h` score `-3.2744` n `105` status `ready` deltaP `-14.0832` edge `-0.0687` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.6671` n `103` status `ready` deltaP `-18.5383` edge `-0.1497` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-3.9829` n `103` status `ready` deltaP `-4.73` edge `-0.1714` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.009` n `100` status `ready` deltaP `-2.6401` edge `-0.03` maxDD `-5.252`
- `market_context_high->index_24h` score `-4.2964` n `100` status `ready` deltaP `-19.3979` edge `-0.0766` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8058` n `103` status `ready` deltaP `1.0552` edge `-0.149` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.5894` n `100` status `ready` deltaP `-31.7024` edge `-1.053` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.6381` n `100` status `ready` deltaP `-23.9239` edge `-1.3657` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
