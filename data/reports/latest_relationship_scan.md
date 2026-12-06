# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T17:07:27.749921+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5782`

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

- `market_context_high->unknown_4h` score `755.4605` n `36` status `ready` deltaP `4.1159` edge `62.9276` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.7647` n `36` status `ready` deltaP `2.3785` edge `19.3065` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.4615` n `36` status `ready` deltaP `70.1389` edge `4.9042` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.0639` n `36` status `ready` deltaP `65.1042` edge `4.3213` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5372` n `36` status `ready` deltaP `41.3194` edge `2.2693` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.996` n `36` status `ready` deltaP `54.6917` edge `1.8068` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.6106` n `36` status `ready` deltaP `50.1524` edge `1.3832` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.2157` n `53` status `ready` deltaP `34.828` edge `1.099` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3705` n `53` status `ready` deltaP `31.2845` edge `0.8186` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4129` n `36` status `ready` deltaP `28.9931` edge `0.7668` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.2935` n `36` status `ready` deltaP `39.2615` edge `0.4382` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8033` n `36` status `ready` deltaP `47.9167` edge `0.2475` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2445` n `36` status `ready` deltaP `18.6793` edge `0.4639` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4283` n `36` status `ready` deltaP `16.5835` edge `0.3896` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2847` n `53` status `ready` deltaP `39.7837` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1663` n `53` status `ready` deltaP `37.802` edge `0.0361` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6779` n `53` status `ready` deltaP `11.3942` edge `0.2756` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3605` n `36` status `ready` deltaP `19.563` edge `0.1092` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.9565` n `36` status `ready` deltaP `19.8171` edge `0.0586` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3967` n `53` status `ready` deltaP `21.4134` edge `0.0086` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
