# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T19:52:28.767984+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10529`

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

- `market_context_high->metal_24h` score `0.1563` n `128` status `ready` deltaP `9.7222` edge `0.056` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2329` n `140` status `ready` deltaP `6.2447` edge `0.0072` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4631` n `140` status `ready` deltaP `1.9461` edge `0.0` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5956` n `140` status `ready` deltaP `8.1838` edge `0.0` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6772` n `140` status `ready` deltaP `-0.4491` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6833` n `140` status `ready` deltaP `4.6385` edge `0.0148` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0345` n `140` status `ready` deltaP `-2.5022` edge `-0.0094` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1018` n `140` status `ready` deltaP `-5.649` edge `0.0041` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5628` n `128` status `ready` deltaP `-5.9028` edge `-0.0089` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8752` n `140` status `ready` deltaP `-2.696` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4153` n `140` status `ready` deltaP `-8.4582` edge `0.004` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6465` n `140` status `ready` deltaP `-3.3405` edge `-0.0169` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8245` n `140` status `ready` deltaP `5.7796` edge `-0.0933` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2429` n `140` status `ready` deltaP `3.8197` edge `-0.0898` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.7916` n `128` status `ready` deltaP `-1.7361` edge `-0.1004` maxDD `-19.5966`
- `market_context_high->fx_24h` score `-3.9798` n `128` status `ready` deltaP `-1.9965` edge `-0.0165` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5246` n `140` status `ready` deltaP `-5.3807` edge `-0.0744` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.2166` n `140` status `ready` deltaP `-4.769` edge `-0.088` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.4064` n `128` status `ready` deltaP `-5.9895` edge `-0.1235` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.577` n `128` status `ready` deltaP `-20.3993` edge `-1.1456` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
