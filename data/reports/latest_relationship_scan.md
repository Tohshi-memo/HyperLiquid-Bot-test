# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T02:22:28.698172+00:00`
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

- `market_context_high->metal_24h` score `-0.2072` n `103` status `ready` deltaP `5.7258` edge `0.0357` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.4098` n `109` status `ready` deltaP `8.58` edge `0.0096` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4205` n `109` status `ready` deltaP `-1.3569` edge `0.0016` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.506` n `109` status `ready` deltaP `0.6276` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6179` n `109` status `ready` deltaP `0.0288` edge `-0.0041` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.9165` n `109` status `ready` deltaP `-8.9573` edge `-0.0069` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1617` n `109` status `ready` deltaP `-1.8279` edge `-0.011` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3065` n `109` status `ready` deltaP `2.9118` edge `-0.001` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5846` n `109` status `ready` deltaP `-13.2776` edge `-0.0109` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8223` n `109` status `ready` deltaP `-3.6793` edge `-0.0742` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8473` n `103` status `ready` deltaP `-2.7559` edge `-0.1186` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.3472` n `109` status `ready` deltaP `-6.113` edge `-0.0848` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5605` n `109` status `ready` deltaP `-15.7515` edge `-0.079` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.6936` n `103` status `ready` deltaP `1.3096` edge `-0.014` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8498` n `109` status `ready` deltaP `-18.9318` edge `-0.1705` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1708` n `109` status `ready` deltaP `-3.5131` edge `-0.2036` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6695` n `103` status `ready` deltaP `-21.8716` edge `-0.0912` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.258` n `109` status `ready` deltaP `0.6223` edge `-0.1838` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3527` n `103` status `ready` deltaP `-24.4421` edge `-1.3453` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.5661` n `103` status `ready` deltaP `-33.7413` edge `-1.1208` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
