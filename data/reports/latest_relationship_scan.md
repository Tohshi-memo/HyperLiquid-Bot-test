# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T18:37:29.485521+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10044`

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

- `market_context_high->commodity_24h` score `3.3324` n `39` status `ready` deltaP `36.0043` edge `0.0808` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.4704` n `39` status `ready` deltaP `17.922` edge `-0.0169` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.2229` n `100` status `ready` deltaP `8.561` edge `0.0153` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2498` n `100` status `ready` deltaP `1.0539` edge `0.0069` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6417` n `100` status `ready` deltaP `-1.0479` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8452` n `100` status `ready` deltaP `3.2744` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9445` n `100` status `ready` deltaP `0.0` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.0984` n `39` status `ready` deltaP `-15.4514` edge `0.0517` maxDD `-2.1612`
- `market_context_high->crypto_alt_1h` score `-1.3219` n `100` status `ready` deltaP `-1.7006` edge `-0.0558` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3579` n `100` status `ready` deltaP `-9.8293` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5945` n `100` status `ready` deltaP `-11.3473` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9875` n `100` status `ready` deltaP `-5.0671` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->index_24h` score `-2.1813` n `39` status `ready` deltaP `-22.7431` edge `-0.0094` maxDD `-0.824`
- `market_context_high->crypto_major_1h` score `-2.5045` n `100` status `ready` deltaP `-2.5988` edge `-0.0608` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2334` n `100` status `ready` deltaP `-14.2934` edge `-0.0656` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3454` n `100` status `ready` deltaP `-16.0488` edge `-0.1172` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1272` n `100` status `ready` deltaP `-5.2195` edge `-0.1916` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.6027` n `39` status `ready` deltaP `-5.6758` edge `-0.3891` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-5.7238` n `100` status `ready` deltaP `2.1707` edge `-0.1496` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-8.1776` n `39` status `ready` deltaP `-31.0764` edge `-0.5688` maxDD `-13.1283`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
