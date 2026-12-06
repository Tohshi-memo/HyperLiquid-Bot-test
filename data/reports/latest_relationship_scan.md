# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T11:22:31.229191+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5727`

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

- `market_context_high->unknown_4h` score `791.9273` n `36` status `ready` deltaP `4.1159` edge `65.9665` maxDD `0.0`
- `market_context_high->unknown_1h` score `266.3894` n `36` status `ready` deltaP `2.6779` edge `22.1899` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.5644` n `36` status `ready` deltaP `72.5694` edge `5.2299` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.7799` n `36` status `ready` deltaP `67.7083` edge `4.6136` maxDD `0.0`
- `market_context_high->equity_24h` score `30.638` n `36` status `ready` deltaP `41.3194` edge `2.2777` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.5114` n `36` status `ready` deltaP `55.149` edge `1.8467` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.1054` n `36` status `ready` deltaP `50.4573` edge `1.4224` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7311` n `53` status `ready` deltaP `35.2853` edge `1.1389` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8653` n `53` status `ready` deltaP `31.5894` edge `0.8578` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.5008` n `36` status `ready` deltaP `29.6875` edge `0.7695` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3669` n `36` status `ready` deltaP `39.4139` edge `0.4433` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6806` n `36` status `ready` deltaP `47.2222` edge `0.2419` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3165` n `36` status `ready` deltaP `18.6793` edge `0.4699` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4368` n `36` status `ready` deltaP `16.1344` edge `0.3933` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2568` n `53` status `ready` deltaP `39.4789` edge `0.0265` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1809` n `53` status `ready` deltaP `37.9545` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7499` n `53` status `ready` deltaP `11.3942` edge `0.2816` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3751` n `36` status `ready` deltaP `19.7155` edge `0.1094` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0135` n `36` status `ready` deltaP `20.2744` edge `0.0603` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4006` n `53` status `ready` deltaP `5.0757` edge `0.1792` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
