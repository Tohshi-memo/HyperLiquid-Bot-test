# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T11:22:34.340856+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8274`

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

- `market_context_high->metal_24h` score `0.264` n `103` status `ready` deltaP `8.33` edge `0.0576` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3946` n `109` status `ready` deltaP `1.9749` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.515` n `109` status `ready` deltaP `1.3761` edge `0.0001` maxDD `-0.6911`
- `market_context_high->commodity_1h` score `-0.5186` n `109` status `ready` deltaP `-2.7042` edge `-0.002` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.615` n `109` status `ready` deltaP `7.6653` edge `-0.0014` maxDD `-0.4094`
- `market_context_high->index_1h` score `-0.7654` n `109` status `ready` deltaP `-6.2627` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9007` n `109` status `ready` deltaP `1.5258` edge `0.0001` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3029` n `109` status `ready` deltaP `2.9118` edge `-0.0007` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3476` n `109` status `ready` deltaP `-9.6191` edge `-0.0049` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8698` n `109` status `ready` deltaP `-4.4278` edge `-0.0753` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.313` n `103` status `ready` deltaP `-6.4017` edge `-0.154` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1874` n `109` status `ready` deltaP `-14.9684` edge `-0.112` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.2224` n `109` status `ready` deltaP `-13.6557` edge `-0.0648` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.5306` n `109` status `ready` deltaP `-7.3106` edge `-0.0921` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5709` n `103` status `ready` deltaP `2.0041` edge `-0.0084` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0138` n `109` status `ready` deltaP `-3.2082` edge `-0.1855` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4877` n `103` status `ready` deltaP `-20.83` edge `-0.083` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.041` n `109` status `ready` deltaP `0.4699` edge `-0.1647` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.3322` n `103` status `ready` deltaP `-28.7065` edge `-0.9682` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0228` n `103` status `ready` deltaP `-19.9282` edge `-1.2049` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
