# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T22:37:36.054292+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8690`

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

- `market_context_high->fx_1h` score `-0.4033` n `115` status `ready` deltaP `1.9318` edge `-0.0029` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4845` n `109` status `ready` deltaP `5.4441` edge `0.0228` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6002` n `115` status `ready` deltaP `-2.951` edge `-0.007` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.045` n `115` status `ready` deltaP `5.7595` edge `0.0018` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.108` n `115` status `ready` deltaP `3.8574` edge `-0.0171` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2261` n `115` status `ready` deltaP `-2.3522` edge `-0.0072` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4387` n `115` status `ready` deltaP `-9.0094` edge `-0.0083` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.6497` n `115` status `ready` deltaP `-0.6945` edge `-0.0071` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1899` n `115` status `ready` deltaP `-10.2081` edge `-0.0107` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5462` n `115` status `ready` deltaP `-7.2702` edge `-0.1113` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1245` n `109` status `ready` deltaP `-4.1571` edge `-0.1328` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.3695` n `115` status `ready` deltaP `-14.5109` edge `-0.1384` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5972` n `109` status `ready` deltaP `1.4048` edge `-0.0066` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-4.1134` n `115` status `ready` deltaP `-15.9594` edge `-0.0914` maxDD `-6.2655`
- `market_context_high->crypto_major_4h` score `-4.1677` n `115` status `ready` deltaP `1.4289` edge `-0.202` maxDD `-20.6814`
- `market_context_high->index_24h` score `-4.3259` n `109` status `ready` deltaP `-19.9765` edge `-0.0752` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.8255` n `115` status `ready` deltaP `-10.207` edge `-0.1297` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.3359` n `115` status `ready` deltaP `-2.3263` edge `-0.2038` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.7383` n `109` status `ready` deltaP `-23.9934` edge `-0.8668` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.3561` n `109` status `ready` deltaP `-23.9886` edge `-1.426` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
