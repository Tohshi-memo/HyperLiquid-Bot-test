# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T00:22:34.349621+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->metal_24h` score `-0.4184` n `103` status `ready` deltaP `4.4203` edge `0.0268` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.445` n `109` status `ready` deltaP `8.2751` edge `0.0087` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4454` n `109` status `ready` deltaP `-1.806` edge `0.0014` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5587` n `109` status `ready` deltaP `0.0288` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6218` n `109` status `ready` deltaP `0.0288` edge `-0.0046` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.2017` n `109` status `ready` deltaP `-2.1328` edge `-0.0141` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3476` n `109` status `ready` deltaP `2.6069` edge `-0.0024` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5776` n `109` status `ready` deltaP `-13.2776` edge `-0.01` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.7287` n `103` status `ready` deltaP `-1.4353` edge `-0.1122` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8114` n `109` status `ready` deltaP `-3.6793` edge `-0.0728` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3748` n `109` status `ready` deltaP `-6.2627` edge `-0.0861` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5125` n `109` status `ready` deltaP `-15.4521` edge `-0.077` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8175` n `109` status `ready` deltaP `-18.6269` edge `-0.1684` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8555` n `103` status `ready` deltaP `-0.0236` edge `-0.0186` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1724` n `109` status `ready` deltaP `-3.5131` edge `-0.2038` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5118` n `103` status `ready` deltaP `-20.7114` edge `-0.0858` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0301` n `109` status `ready` deltaP `1.5369` edge `-0.1709` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.1662` n `103` status `ready` deltaP `-32.5672` edge `-1.0953` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4256` n `103` status `ready` deltaP `-24.3593` edge `-1.3552` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
