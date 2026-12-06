# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T17:52:33.176238+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5811`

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

- `market_context_high->unknown_4h` score `734.5721` n `36` status `ready` deltaP `4.1159` edge `61.1869` maxDD `0.0`
- `market_context_high->unknown_1h` score `235.799` n `36` status `ready` deltaP `2.5282` edge `19.6417` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.0154` n `36` status `ready` deltaP `69.6181` edge `4.8705` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.7043` n `36` status `ready` deltaP `64.5833` edge `4.2948` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5612` n `36` status `ready` deltaP `41.3194` edge `2.2713` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.855` n `36` status `ready` deltaP `54.2344` edge `1.7981` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.502` n `36` status `ready` deltaP `49.6951` edge `1.3772` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.0747` n `53` status `ready` deltaP `34.3707` edge `1.0903` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2619` n `53` status `ready` deltaP `30.8272` edge `0.8126` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.358` n `36` status `ready` deltaP `28.4723` edge `0.7657` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.1861` n `36` status `ready` deltaP `38.8042` edge `0.4323` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8117` n `36` status `ready` deltaP `47.9167` edge `0.2482` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3572` n `36` status `ready` deltaP `19.1284` edge `0.4703` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.541` n `36` status `ready` deltaP `17.0326` edge `0.396` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1931` n `53` status `ready` deltaP `38.1069` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7906` n `53` status `ready` deltaP `11.8433` edge `0.282` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3873` n `36` status `ready` deltaP `19.8679` edge `0.1094` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.9103` n `36` status `ready` deltaP `19.3598` edge `0.0578` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5049` n `53` status `ready` deltaP `5.9739` edge `0.1819` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
