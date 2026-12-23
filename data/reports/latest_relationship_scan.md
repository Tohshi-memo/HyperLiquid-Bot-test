# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T00:22:35.474271+00:00`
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

- `market_context_high->fx_1h` score `-0.4129` n `115` status `ready` deltaP `1.7821` edge `-0.0027` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4917` n `109` status `ready` deltaP `5.4441` edge `0.0222` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5909` n `115` status `ready` deltaP `-2.8013` edge `-0.0068` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-0.9539` n `115` status `ready` deltaP `6.6741` edge `0.0033` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.0037` n `115` status `ready` deltaP `4.772` edge `-0.0145` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2848` n `115` status `ready` deltaP `-2.951` edge `-0.0081` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4962` n `115` status `ready` deltaP `-9.6082` edge `-0.0091` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.7625` n `115` status `ready` deltaP `-1.6092` edge `-0.0104` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2313` n `115` status `ready` deltaP `-10.6655` edge `-0.0111` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5493` n `115` status `ready` deltaP `-7.4199` edge `-0.1107` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.0885` n `109` status `ready` deltaP `-4.1571` edge `-0.1298` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4792` n `115` status `ready` deltaP `-15.1207` edge `-0.1484` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.7053` n `109` status `ready` deltaP `0.1895` edge `-0.0075` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.1482` n `109` status `ready` deltaP `-18.7612` edge `-0.0685` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-4.1913` n `115` status `ready` deltaP `-16.4085` edge `-0.0949` maxDD `-6.2655`
- `market_context_high->crypto_major_4h` score `-4.6583` n `115` status `ready` deltaP `0.5143` edge `-0.2588` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8759` n `115` status `ready` deltaP `-10.5064` edge `-0.1319` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.7549` n `115` status `ready` deltaP `-2.4788` edge `-0.2377` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.8611` n `109` status `ready` deltaP `-22.7781` edge `-0.8018` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.027` n `109` status `ready` deltaP `-25.2039` edge `-1.5039` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
