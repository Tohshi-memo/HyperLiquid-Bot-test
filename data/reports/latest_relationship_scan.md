# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T04:52:29.194831+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8306`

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

- `market_context_high->fx_1h` score `0.7775` n `72` status `ready` deltaP `12.7994` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.263` n `72` status `ready` deltaP `8.0115` edge `0.0081` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1456` n `72` status `ready` deltaP `6.1959` edge `0.0031` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0887` n `72` status `ready` deltaP `2.3287` edge `0.0077` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.3793` n `72` status `ready` deltaP `3.8423` edge `-0.014` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.5072` n `72` status `ready` deltaP `-1.7964` edge `-0.0037` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6404` n `72` status `ready` deltaP `2.0326` edge `0.0053` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.3234` n `72` status `ready` deltaP `-5.0649` edge `-0.0084` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2842` n `72` status `ready` deltaP `-20.3929` edge `0.0009` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8006` n `72` status `ready` deltaP `-17.5474` edge `-0.1666` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1926` n `72` status `ready` deltaP `-22.7981` edge `-0.0226` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4869` n `72` status `ready` deltaP `-9.8054` edge `-0.1132` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.3861` n `72` status `ready` deltaP `-8.8754` edge `-0.2725` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.3434` n `72` status `ready` deltaP `-30.9112` edge `-0.6464` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-579.2092` n `72` status `ready` deltaP `3.3198` edge `-48.2829` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1095.4099` n `72` status `ready` deltaP `1.4388` edge `-91.2821` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `330.5076` n `20` status `thin_sample` deltaP `6.0976` edge `41.2728` maxDD `0.0`
- `risk_on_high->unknown_4h` score `28.192` n `2` status `thin_sample` deltaP `6.0976` edge `35.1993` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `28.192` n `2` status `thin_sample` deltaP `6.0976` edge `35.1993` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `24.3042` n `20` status `thin_sample` deltaP `46.3542` edge `2.729` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
