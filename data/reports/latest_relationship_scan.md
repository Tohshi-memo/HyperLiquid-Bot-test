# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T05:23:00.154579+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8418`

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

- `market_context_high->metal_24h` score `0.0692` n `103` status `ready` deltaP `7.6355` edge `0.046` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2107` n `109` status `ready` deltaP `10.4092` edge `0.014` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3979` n `109` status `ready` deltaP `-1.0575` edge `0.0025` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4401` n `109` status `ready` deltaP `1.3761` edge `-0.0028` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.54` n `109` status `ready` deltaP `1.0767` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8736` n `109` status `ready` deltaP `-8.2088` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0254` n `109` status `ready` deltaP `-0.1511` edge `-0.0047` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4716` n `109` status `ready` deltaP `-11.4483` edge `-0.0086` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8535` n `109` status `ready` deltaP `-4.1284` edge `-0.0752` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.8895` n `103` status `ready` deltaP `-3.1031` edge `-0.1217` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.3879` n `109` status `ready` deltaP `-14.7036` edge `-0.0716` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.5222` n `109` status `ready` deltaP `-7.0112` edge `-0.0934` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5865` n `103` status `ready` deltaP `2.0041` edge `-0.0097` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.6119` n `109` status `ready` deltaP `-17.1025` edge `-0.1522` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.3841` n `109` status `ready` deltaP `-4.8851` edge `-0.2218` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6127` n `103` status `ready` deltaP `-21.1772` edge `-0.0911` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.8472` n `109` status `ready` deltaP `-1.207` edge `-0.2207` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.1215` n `103` status `ready` deltaP `-23.4004` edge `-1.3226` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.2879` n `103` status `ready` deltaP `-32.8732` edge `-1.1034` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
