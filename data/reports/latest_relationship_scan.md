# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T19:07:31.357574+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8575`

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

- `market_context_high->fx_1h` score `-0.4009` n `115` status `ready` deltaP `1.9318` edge `-0.0027` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4041` n `109` status `ready` deltaP `5.4441` edge `0.0295` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6384` n `115` status `ready` deltaP `-3.5498` edge `-0.0079` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8337` n `109` status `ready` deltaP `2.4404` edge `0.0026` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9111` n `109` status `ready` deltaP `5.9885` edge `-0.0149` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0848` n `115` status `ready` deltaP `-0.8552` edge `-0.0054` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1421` n `109` status `ready` deltaP `4.741` edge `0.0005` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3548` n `115` status `ready` deltaP `-8.1112` edge `-0.0073` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.3933` n `109` status `ready` deltaP `-10.2288` edge `-0.0067` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2679` n `115` status `ready` deltaP `-5.9229` edge `-0.0846` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.0571` n `109` status `ready` deltaP `-14.0537` edge `-0.1014` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1557` n `109` status `ready` deltaP `-4.1571` edge `-0.1354` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.368` n `109` status `ready` deltaP `3.8354` edge `-0.0037` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.7274` n `109` status `ready` deltaP `-1.2265` edge `-0.162` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.9` n `115` status `ready` deltaP `-14.7618` edge `-0.0816` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.2594` n `115` status `ready` deltaP `-8.71` edge `-0.0925` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.6427` n `109` status `ready` deltaP `-22.407` edge `-0.0854` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.5727` n `109` status `ready` deltaP `2.604` edge `-0.1399` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.1988` n `109` status `ready` deltaP `-26.4239` edge `-0.9723` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.052` n `109` status `ready` deltaP `-21.5581` edge `-1.275` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
