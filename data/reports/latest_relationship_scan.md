# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T17:37:40.282114+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10539`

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

- `market_context_high->metal_24h` score `-0.1384` n `119` status `ready` deltaP `8.094` edge `0.0423` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2392` n `140` status `ready` deltaP `6.2447` edge `0.0064` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5145` n `140` status `ready` deltaP `1.0479` edge `-0.0006` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6603` n `140` status `ready` deltaP `7.2692` edge `-0.0022` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6772` n `140` status `ready` deltaP `-0.4491` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6857` n `140` status `ready` deltaP `4.6385` edge `0.0145` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0633` n `140` status `ready` deltaP `-2.9513` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1136` n `140` status `ready` deltaP `-5.8014` edge `0.0036` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.7729` n `119` status `ready` deltaP `-9.448` edge `-0.0122` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.3934` n `140` status `ready` deltaP `-8.4582` edge `0.0068` maxDD `-12.5811`
- `market_context_high->commodity_24h` score `-2.793` n `119` status `ready` deltaP `0.5938` edge `-0.0809` maxDD `-15.1575`
- `market_context_high->equity_1h` score `-2.7939` n `140` status `ready` deltaP `-4.3884` edge `-0.0222` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8313` n `140` status `ready` deltaP `6.0845` edge `-0.0962` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2998` n `140` status `ready` deltaP `3.8197` edge `-0.0971` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.2979` n `119` status `ready` deltaP `-4.9837` edge `-0.0231` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7057` n `140` status `ready` deltaP `-6.1292` edge `-0.0845` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.3618` n `140` status `ready` deltaP `-4.9187` edge `-0.0991` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.0725` n `119` status `ready` deltaP `-9.8301` edge `-0.1833` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-33.3425` n `119` status `ready` deltaP `-23.8592` edge `-1.263` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
