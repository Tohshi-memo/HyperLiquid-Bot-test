# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T03:52:50.518816+00:00`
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

- `market_context_high->metal_24h` score `-0.205` n `137` status `ready` deltaP `7.1117` edge `0.0433` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2937` n `140` status `ready` deltaP `5.3465` edge `0.0054` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5028` n `140` status `ready` deltaP `1.3473` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5276` n `140` status `ready` deltaP `9.2509` edge `0.0016` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6257` n `140` status `ready` deltaP `0.1497` edge `-0.002` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8822` n `140` status `ready` deltaP `1.8946` edge `0.0076` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9262` n `140` status `ready` deltaP `-0.5561` edge `-0.0085` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2511` n `140` status `ready` deltaP `-7.9356` edge `0.0002` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.4071` n `137` status `ready` deltaP `-4.078` edge `-0.0011` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.7119` n `140` status `ready` deltaP `-0.7143` edge `-0.0036` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.8363` n `140` status `ready` deltaP `-11.0497` edge `-0.0327` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8862` n `140` status `ready` deltaP `-4.6878` edge `-0.0279` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5538` n `140` status `ready` deltaP `3.0357` edge `-0.1685` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6432` n `140` status `ready` deltaP `1.6856` edge `-0.1269` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9349` n `137` status `ready` deltaP `-1.6905` edge `-0.0148` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-4.4209` n `137` status `ready` deltaP `-2.6536` edge `-0.0194` maxDD `-23.0422`
- `market_context_high->commodity_24h` score `-4.7508` n `137` status `ready` deltaP `-4.2947` edge `-0.1032` maxDD `-24.8459`
- `market_context_high->crypto_alt_1h` score `-4.81` n `140` status `ready` deltaP `-6.728` edge `-0.0892` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.6748` n `140` status `ready` deltaP `-6.4157` edge `-0.1152` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.6888` n `137` status `ready` deltaP `-17.5994` edge `-1.0504` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
