# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T04:22:26.878116+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8266`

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

- `market_context_high->fx_1h` score `0.7643` n `72` status `ready` deltaP `12.6497` edge `0.0015` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.2764` n `72` status `ready` deltaP `8.1639` edge `0.0082` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1707` n `72` status `ready` deltaP `6.4953` edge `0.0032` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0809` n `72` status `ready` deltaP `2.4784` edge `0.0077` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.3669` n `72` status `ready` deltaP `3.992` edge `-0.0134` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4994` n `72` status `ready` deltaP `-1.6467` edge `-0.0037` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6416` n `72` status `ready` deltaP `2.0326` edge `0.0052` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.3101` n `72` status `ready` deltaP `-5.0649` edge `-0.0067` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.3048` n `72` status `ready` deltaP `-20.6978` edge `0.0003` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8006` n `72` status `ready` deltaP `-17.5474` edge `-0.1666` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1938` n `72` status `ready` deltaP `-22.7981` edge `-0.0227` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4594` n `72` status `ready` deltaP `-9.6557` edge `-0.1119` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.4366` n `72` status `ready` deltaP `-9.0278` edge `-0.2757` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.3964` n `72` status `ready` deltaP `-31.0637` edge `-0.6498` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-582.9496` n `72` status `ready` deltaP `3.3198` edge `-48.5946` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1104.1039` n `72` status `ready` deltaP `1.4388` edge `-92.0066` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `328.014` n `20` status `thin_sample` deltaP `6.0976` edge `40.9611` maxDD `0.0`
- `risk_on_high->unknown_4h` score `27.9426` n `2` status `thin_sample` deltaP `6.0976` edge `34.8876` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `27.9426` n `2` status `thin_sample` deltaP `6.0976` edge `34.8876` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `24.1729` n `20` status `thin_sample` deltaP `46.0069` edge `2.7149` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
