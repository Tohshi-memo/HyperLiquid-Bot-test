# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T01:22:32.887725+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->fx_1h` score `-0.455` n `117` status `ready` deltaP `1.369` edge `-0.0027` maxDD `-0.5477`
- `market_context_high->metal_24h` score `-0.4893` n `109` status `ready` deltaP `5.4441` edge `0.0224` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6296` n `117` status `ready` deltaP `-3.1847` edge `-0.0075` maxDD `-0.8254`
- `market_context_high->fx_4h` score `-0.9247` n `115` status `ready` deltaP `6.979` edge `0.0037` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-0.9285` n `115` status `ready` deltaP `5.3818` edge `-0.0123` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.3652` n `117` status `ready` deltaP `-3.7835` edge `-0.0084` maxDD `-1.0781`
- `market_context_high->index_1h` score `-1.5671` n `117` status `ready` deltaP `-10.3217` edge `-0.0097` maxDD `-0.4998`
- `market_context_high->metal_4h` score `-1.7759` n `115` status `ready` deltaP `-1.7616` edge `-0.0105` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2193` n `115` status `ready` deltaP `-10.6655` edge `-0.0101` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.6931` n `117` status `ready` deltaP `-7.5644` edge `-0.1134` maxDD `-10.5156`
- `market_context_high->commodity_24h` score `-3.0621` n `109` status `ready` deltaP `-4.1571` edge `-0.1276` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4215` n `115` status `ready` deltaP `-15.1207` edge `-0.141` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.7716` n `109` status `ready` deltaP `-0.5049` edge `-0.0084` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.0495` n `109` status `ready` deltaP `-18.0667` edge `-0.0649` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-4.3462` n `117` status `ready` deltaP `-17.3768` edge `-0.0977` maxDD `-6.5574`
- `market_context_high->crypto_major_4h` score `-4.5754` n `115` status `ready` deltaP `0.8192` edge `-0.2502` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-5.2875` n `117` status `ready` deltaP `-10.7708` edge `-0.1366` maxDD `-11.5775`
- `market_context_high->crypto_alt_4h` score `-6.6189` n `115` status `ready` deltaP `-2.1739` edge `-0.2284` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.3375` n `109` status `ready` deltaP `-22.0837` edge `-0.7628` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.2682` n `109` status `ready` deltaP `-25.8984` edge `-1.5302` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
