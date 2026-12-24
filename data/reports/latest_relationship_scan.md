# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T18:07:38.730935+00:00`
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

- `market_context_high->metal_24h` score `-0.0677` n `121` status `ready` deltaP `8.4969` edge `0.0455` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2181` n `140` status `ready` deltaP `6.5441` edge `0.0071` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4974` n `140` status `ready` deltaP `1.3473` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6406` n `140` status `ready` deltaP `7.5741` edge `-0.0017` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6652` n `140` status `ready` deltaP `4.9434` edge `0.0151` maxDD `-2.3332`
- `market_context_high->fx_1h` score `-0.7024` n `140` status `ready` deltaP `-0.7485` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0625` n `140` status `ready` deltaP `-2.9513` edge `-0.01` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1121` n `140` status `ready` deltaP `-5.8014` edge `0.0038` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.7194` n `121` status `ready` deltaP `-8.6146` edge `-0.0109` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9276` n `140` status `ready` deltaP `-3.3058` edge `-0.0043` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.3981` n `140` status `ready` deltaP `-8.4582` edge `0.0062` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.7543` n `140` status `ready` deltaP `-4.089` edge `-0.0209` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8533` n `140` status `ready` deltaP `5.932` edge `-0.098` maxDD `-17.9215`
- `market_context_high->commodity_24h` score `-3.0394` n `121` status `ready` deltaP `-0.066` edge `-0.0864` maxDD `-16.2263`
- `market_context_high->crypto_alt_4h` score `-3.3029` n `140` status `ready` deltaP `3.8197` edge `-0.0975` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.2198` n `121` status `ready` deltaP `-4.2614` edge `-0.0214` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6517` n `140` status `ready` deltaP `-5.8298` edge `-0.082` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.3102` n `140` status `ready` deltaP `-4.769` edge `-0.0958` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.868` n `121` status `ready` deltaP `-8.9273` edge `-0.1631` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-21.2619` n `121` status `ready` deltaP `-23.0257` edge `-1.2159` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
