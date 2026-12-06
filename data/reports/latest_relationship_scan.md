# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T12:52:42.120675+00:00`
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

- `market_context_high->unknown_4h` score `779.0573` n `36` status `ready` deltaP `4.1159` edge `64.894` maxDD `0.0`
- `market_context_high->unknown_1h` score `269.2082` n `36` status `ready` deltaP `2.6779` edge `22.4248` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.0484` n `36` status `ready` deltaP `72.5694` edge `5.1869` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.2951` n `36` status `ready` deltaP `67.7083` edge `4.5732` maxDD `0.0`
- `market_context_high->equity_24h` score `30.7484` n `36` status `ready` deltaP `41.3194` edge `2.2869` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.4838` n `36` status `ready` deltaP `55.149` edge `1.8444` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.0358` n `36` status `ready` deltaP `50.4573` edge `1.4166` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7035` n `53` status `ready` deltaP `35.2853` edge `1.1366` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.7957` n `53` status `ready` deltaP `31.5894` edge `0.852` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4821` n `36` status `ready` deltaP `29.5139` edge `0.7691` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4209` n `36` status `ready` deltaP `39.4139` edge `0.4478` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7721` n `36` status `ready` deltaP `47.9167` edge `0.2449` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2913` n `36` status `ready` deltaP `18.6793` edge `0.4678` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4272` n `36` status `ready` deltaP `16.1344` edge `0.3925` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3347` n `53` status `ready` deltaP `40.3935` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1505` n `53` status `ready` deltaP `37.6496` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7247` n `53` status `ready` deltaP `11.3942` edge `0.2795` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3447` n `36` status `ready` deltaP `19.4106` edge `0.1089` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0195` n `36` status `ready` deltaP `20.2744` edge `0.0608` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3979` n `53` status `ready` deltaP `21.4134` edge `0.0087` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
