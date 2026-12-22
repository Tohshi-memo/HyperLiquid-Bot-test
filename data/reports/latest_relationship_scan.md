# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T23:22:41.078223+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8688`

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

- `market_context_high->fx_1h` score `-0.3901` n `115` status `ready` deltaP `2.0815` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4917` n `109` status `ready` deltaP `5.4441` edge `0.0222` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5815` n `115` status `ready` deltaP `-2.6516` edge `-0.0066` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-0.9989` n `115` status `ready` deltaP `6.2168` edge `0.0026` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.0728` n `115` status `ready` deltaP `4.1623` edge `-0.0162` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2537` n `115` status `ready` deltaP `-2.6516` edge `-0.0075` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4507` n `115` status `ready` deltaP `-9.1591` edge `-0.0083` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.7091` n `115` status `ready` deltaP `-1.1519` edge `-0.009` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2325` n `115` status `ready` deltaP `-10.6655` edge `-0.0112` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5602` n `115` status `ready` deltaP `-7.4199` edge `-0.1121` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1089` n `109` status `ready` deltaP `-4.1571` edge `-0.1315` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4479` n `115` status `ready` deltaP `-14.9682` edge `-0.1454` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6437` n `109` status `ready` deltaP `0.884` edge `-0.007` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-4.1445` n `115` status `ready` deltaP `-16.2588` edge `-0.092` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.2494` n `109` status `ready` deltaP `-19.4556` edge `-0.0723` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.4403` n `115` status `ready` deltaP `0.9716` edge `-0.2339` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8819` n `115` status `ready` deltaP `-10.5064` edge `-0.1324` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.5917` n `115` status `ready` deltaP `-2.4788` edge `-0.2241` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.3726` n `109` status `ready` deltaP `-23.4725` edge `-0.8398` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.6898` n `109` status `ready` deltaP `-24.5095` edge `-1.4653` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
