# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T12:37:28.600072+00:00`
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

- `market_context_high->unknown_4h` score `779.1893` n `36` status `ready` deltaP `4.1159` edge `64.905` maxDD `0.0`
- `market_context_high->unknown_1h` score `269.489` n `36` status `ready` deltaP `2.6779` edge `22.4482` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.2104` n `36` status `ready` deltaP `72.5694` edge `5.2004` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.4391` n `36` status `ready` deltaP `67.7083` edge `4.5852` maxDD `0.0`
- `market_context_high->equity_24h` score `30.7436` n `36` status `ready` deltaP `41.3194` edge `2.2865` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.5186` n `36` status `ready` deltaP `55.149` edge `1.8473` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.067` n `36` status `ready` deltaP `50.4573` edge `1.4192` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7383` n `53` status `ready` deltaP `35.2853` edge `1.1395` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8269` n `53` status `ready` deltaP `31.5894` edge `0.8546` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4845` n `36` status `ready` deltaP `29.5139` edge `0.7693` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4161` n `36` status `ready` deltaP `39.4139` edge `0.4474` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7673` n `36` status `ready` deltaP `47.9167` edge `0.2445` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3165` n `36` status `ready` deltaP `18.6793` edge `0.4699` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4404` n `36` status `ready` deltaP `16.1344` edge `0.3936` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3225` n `53` status `ready` deltaP `40.2411` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1639` n `53` status `ready` deltaP `37.802` edge `0.0359` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7499` n `53` status `ready` deltaP `11.3942` edge `0.2816` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3581` n `36` status `ready` deltaP `19.563` edge `0.109` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0195` n `36` status `ready` deltaP `20.2744` edge `0.0608` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4042` n `53` status `ready` deltaP `5.0757` edge `0.1795` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
