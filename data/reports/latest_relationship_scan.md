# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T07:22:46.437271+00:00`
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

- `market_context_high->metal_24h` score `0.1968` n `103` status `ready` deltaP `8.33` edge `0.052` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.3574` n `109` status `ready` deltaP `9.1897` edge `0.0099` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4127` n `109` status `ready` deltaP `-1.2072` edge `0.0016` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4281` n `109` status `ready` deltaP `1.5258` edge `-0.0028` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5182` n `109` status `ready` deltaP `1.3761` edge `-0.0003` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8051` n `109` status `ready` deltaP `-7.0112` edge `-0.0056` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.952` n `109` status `ready` deltaP `0.7636` edge `-0.0014` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3103` n `109` status `ready` deltaP `2.7593` edge `-0.0003` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4092` n `109` status `ready` deltaP `-10.5337` edge `-0.0067` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8215` n `109` status `ready` deltaP `-3.9787` edge `-0.0721` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.0304` n `103` status `ready` deltaP `-4.492` edge `-0.1305` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.2284` n `109` status `ready` deltaP `-13.6557` edge `-0.0653` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.4099` n `109` status `ready` deltaP `-16.1879` edge `-0.1324` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.4682` n `109` status `ready` deltaP `-7.0112` edge `-0.0889` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5769` n `103` status `ready` deltaP `2.0041` edge `-0.0089` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.2306` n `109` status `ready` deltaP `-4.1229` edge `-0.2072` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5537` n `103` status `ready` deltaP `-20.83` edge `-0.0885` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.6004` n `109` status `ready` deltaP `-0.5972` edge `-0.2042` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.5773` n `103` status `ready` deltaP `-22.0115` edge `-1.2621` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-21.668` n `103` status `ready` deltaP `-31.4843` edge `-1.061` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
