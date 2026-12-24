# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T15:37:53.503307+00:00`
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

- `market_context_high->metal_1h` score `-0.2945` n `140` status `ready` deltaP `5.3465` edge `0.0053` maxDD `-0.9622`
- `market_context_high->metal_24h` score `-0.3724` n `113` status `ready` deltaP `7.0735` edge `0.0296` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.5433` n `140` status `ready` deltaP `0.5988` edge `-0.0013` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.7115` n `140` status `ready` deltaP `6.6594` edge `-0.0047` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.7311` n `140` status `ready` deltaP `-1.0479` edge `-0.0028` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7313` n `140` status `ready` deltaP `4.1812` edge `0.0117` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0827` n `140` status `ready` deltaP `-3.2507` edge `-0.0106` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1214` n `140` status `ready` deltaP `-5.8014` edge `0.0026` maxDD `-0.9491`
- `market_context_high->fx_4h` score `-1.9154` n `140` status `ready` deltaP `-3.1533` edge `-0.0043` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.9691` n `113` status `ready` deltaP `-12.1251` edge `-0.0195` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.1722` n `113` status `ready` deltaP `2.0556` edge `-0.0684` maxDD `-12.2365`
- `market_context_high->equity_4h` score `-2.4114` n `140` status `ready` deltaP `-8.4582` edge `0.0045` maxDD `-12.5811`
- `market_context_high->crypto_major_4h` score `-2.7923` n `140` status `ready` deltaP `6.0845` edge `-0.0912` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.879` n `140` status `ready` deltaP `-4.8375` edge `-0.0263` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.338` n `140` status `ready` deltaP `3.8197` edge `-0.102` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.5887` n `113` status `ready` deltaP `-7.8985` edge `-0.0279` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8148` n `140` status `ready` deltaP `-6.4286` edge `-0.0916` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.4614` n `140` status `ready` deltaP `-5.2181` edge `-0.1054` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.9433` n `113` status `ready` deltaP `-12.7304` edge `-0.2756` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.7495` n `113` status `ready` deltaP `-26.4365` edge `-1.4464` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
