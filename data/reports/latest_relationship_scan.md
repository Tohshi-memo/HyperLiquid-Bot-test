# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T03:37:29.933903+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10814`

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

- `market_context_high->metal_24h` score `-0.2131` n `136` status `ready` deltaP `6.9955` edge `0.0434` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2937` n `140` status `ready` deltaP `5.3465` edge `0.0054` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5106` n `140` status `ready` deltaP `1.1976` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5276` n `140` status `ready` deltaP `9.2509` edge `0.0016` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6257` n `140` status `ready` deltaP `0.1497` edge `-0.002` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8814` n `140` status `ready` deltaP `1.8946` edge `0.0077` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9262` n `140` status `ready` deltaP `-0.5561` edge `-0.0085` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2511` n `140` status `ready` deltaP `-7.9356` edge `0.0002` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.4286` n `136` status `ready` deltaP `-4.4322` edge `-0.0015` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.7241` n `140` status `ready` deltaP `-0.8667` edge `-0.0036` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.8363` n `140` status `ready` deltaP `-11.0497` edge `-0.0327` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9018` n `140` status `ready` deltaP `-4.8375` edge `-0.0282` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5592` n `140` status `ready` deltaP `3.0357` edge `-0.1692` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6543` n `140` status `ready` deltaP `1.5331` edge `-0.1273` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9727` n `136` status `ready` deltaP `-2.1037` edge `-0.0152` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-4.5061` n `136` status `ready` deltaP `-3.0024` edge `-0.028` maxDD `-23.0422`
- `market_context_high->commodity_24h` score `-4.6425` n `136` status `ready` deltaP `-3.9727` edge `-0.1016` maxDD `-24.3688`
- `market_context_high->crypto_alt_1h` score `-4.8136` n `140` status `ready` deltaP `-6.728` edge `-0.0895` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.6808` n `140` status `ready` deltaP `-6.4157` edge `-0.1157` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.913` n `136` status `ready` deltaP `-18.0556` edge `-1.0761` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
