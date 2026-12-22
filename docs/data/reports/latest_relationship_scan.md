# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T02:07:28.364030+00:00`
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

- `market_context_high->metal_24h` score `-0.2318` n `103` status `ready` deltaP `5.5522` edge `0.0348` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.4268` n `109` status `ready` deltaP `8.4275` edge `0.0092` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.429` n `109` status `ready` deltaP `-1.5066` edge `0.0015` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5048` n `109` status `ready` deltaP `0.6276` edge `-0.0032` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6085` n `109` status `ready` deltaP `0.1785` edge `-0.0039` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.9165` n `109` status `ready` deltaP `-8.9573` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1648` n `109` status `ready` deltaP `-1.8279` edge `-0.0114` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3077` n `109` status `ready` deltaP `2.9118` edge `-0.0011` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5933` n `109` status `ready` deltaP `-13.43` edge `-0.011` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8083` n `109` status `ready` deltaP `-3.5296` edge `-0.0734` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8352` n `103` status `ready` deltaP `-2.5823` edge `-0.1182` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.3244` n `109` status `ready` deltaP `-5.9633` edge `-0.0839` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5617` n `109` status `ready` deltaP `-15.7515` edge `-0.0791` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.7135` n `103` status `ready` deltaP `1.136` edge `-0.0145` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8632` n `109` status `ready` deltaP `-19.0842` edge `-0.1712` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1708` n `109` status `ready` deltaP `-3.5131` edge `-0.2036` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6647` n `103` status `ready` deltaP `-21.8716` edge `-0.0908` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.2254` n `109` status `ready` deltaP `0.7747` edge `-0.1821` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3737` n `103` status `ready` deltaP `-24.4421` edge `-1.348` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.5481` n `103` status `ready` deltaP `-33.7413` edge `-1.1193` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
