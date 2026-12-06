# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T17:22:27.968550+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5798`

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

- `market_context_high->unknown_4h` score `748.0337` n `36` status `ready` deltaP `4.1159` edge `62.3087` maxDD `0.0`
- `market_context_high->unknown_1h` score `232.8495` n `36` status `ready` deltaP `2.3785` edge `19.3969` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.3072` n `36` status `ready` deltaP `69.9653` edge `4.8925` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.9432` n `36` status `ready` deltaP `64.9306` edge `4.3124` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5444` n `36` status `ready` deltaP `41.3194` edge `2.2699` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.9706` n `36` status `ready` deltaP `54.5393` edge `1.8057` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.5876` n `36` status `ready` deltaP `50.0` edge `1.3823` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.1903` n `53` status `ready` deltaP `34.6756` edge `1.0979` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3475` n `53` status `ready` deltaP `31.1321` edge `0.8177` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.3954` n `36` status `ready` deltaP `28.8195` edge `0.7665` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.2633` n `36` status `ready` deltaP `39.109` edge `0.4367` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8057` n `36` status `ready` deltaP `47.9167` edge `0.2477` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2865` n `36` status `ready` deltaP `18.829` edge `0.4664` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4679` n `36` status `ready` deltaP `16.7332` edge `0.3919` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2847` n `53` status `ready` deltaP `39.7837` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1797` n `53` status `ready` deltaP `37.9545` edge `0.0362` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7199` n `53` status `ready` deltaP `11.5439` edge `0.2781` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3739` n `36` status `ready` deltaP `19.7155` edge `0.1093` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.9407` n `36` status `ready` deltaP `19.6646` edge `0.0583` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4317` n `53` status `ready` deltaP `5.6745` edge `0.1778` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
