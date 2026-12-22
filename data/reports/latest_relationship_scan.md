# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T07:37:31.523342+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8334`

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

- `market_context_high->metal_24h` score `0.2052` n `103` status `ready` deltaP `8.33` edge `0.0527` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3828` n `109` status `ready` deltaP `9.0373` edge `0.0088` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4244` n `109` status `ready` deltaP `-1.3569` edge `0.0011` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4293` n `109` status `ready` deltaP `1.5258` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.508` n `109` status `ready` deltaP `1.5258` edge `0.0` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7965` n `109` status `ready` deltaP `-6.8615` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.941` n `109` status `ready` deltaP `0.916` edge `-0.001` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3103` n `109` status `ready` deltaP `2.7593` edge `-0.0003` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4084` n `109` status `ready` deltaP `-10.5337` edge `-0.0066` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8363` n `109` status `ready` deltaP `-4.1284` edge `-0.073` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.0519` n `103` status `ready` deltaP `-4.6656` edge `-0.1321` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.2033` n `109` status `ready` deltaP `-13.506` edge `-0.0642` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.3935` n `109` status `ready` deltaP `-16.1879` edge `-0.1303` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.4874` n `109` status `ready` deltaP `-7.1609` edge `-0.0895` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5769` n `103` status `ready` deltaP `2.0041` edge `-0.0089` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1969` n `109` status `ready` deltaP `-3.9704` edge `-0.2039` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5501` n `103` status `ready` deltaP `-20.83` edge `-0.0882` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.539` n `109` status `ready` deltaP `-0.4448` edge `-0.2001` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.5129` n `103` status `ready` deltaP `-21.8379` edge `-1.255` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-21.5857` n `103` status `ready` deltaP `-31.3107` edge `-1.0553` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
