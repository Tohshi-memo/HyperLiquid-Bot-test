# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T15:37:37.055476+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8250`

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

- `market_context_high->metal_24h` score `0.2796` n `103` status `ready` deltaP `8.33` edge `0.0589` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3814` n `109` status `ready` deltaP `2.1246` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.5054` n `109` status `ready` deltaP `-2.2551` edge `-0.0033` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5306` n `109` status `ready` deltaP `1.2264` edge `-0.0009` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7421` n `109` status `ready` deltaP `-5.8136` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8116` n `109` status `ready` deltaP `2.7453` edge `0.0034` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9139` n `109` status `ready` deltaP `5.6836` edge `-0.0131` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-1.2615` n `109` status `ready` deltaP `3.3691` edge `-0.0003` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3317` n `109` status `ready` deltaP `-9.3142` edge `-0.0049` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8012` n `109` status `ready` deltaP `-3.829` edge `-0.0705` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.4479` n `103` status `ready` deltaP `-6.4017` edge `-0.1713` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0626` n `109` status `ready` deltaP `-14.0537` edge `-0.1021` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.1182` n `109` status `ready` deltaP `-12.7575` edge `-0.0621` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4299` n `109` status `ready` deltaP `-6.8615` edge `-0.0867` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6222` n `103` status `ready` deltaP `1.4832` edge `-0.0092` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0238` n `109` status `ready` deltaP `-3.0558` edge `-0.1878` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4061` n `103` status `ready` deltaP `-20.83` edge `-0.0762` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1068` n `109` status `ready` deltaP `0.6223` edge `-0.1712` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.9285` n `103` status `ready` deltaP `-25.7551` edge `-0.8709` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.2718` n `103` status `ready` deltaP `-20.2754` edge `-1.2345` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
