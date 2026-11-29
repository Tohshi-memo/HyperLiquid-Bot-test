# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T03:52:25.854542+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8236`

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
- `market_context_high->fx_4h` score `0.3008` n `72` status `ready` deltaP `8.4688` edge `0.0082` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1707` n `72` status `ready` deltaP `6.4953` edge `0.0032` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.0809` n `72` status `ready` deltaP `2.4784` edge `0.0077` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.3482` n `72` status `ready` deltaP `4.2914` edge `-0.013` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.4909` n `72` status `ready` deltaP `-1.497` edge `-0.0036` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6416` n `72` status `ready` deltaP `2.0326` edge `0.0052` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.3179` n `72` status `ready` deltaP `-5.2146` edge `-0.0067` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.3245` n `72` status `ready` deltaP `-21.0027` edge `-0.0002` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7738` n `72` status `ready` deltaP `-17.2426` edge `-0.1652` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1792` n `72` status `ready` deltaP `-22.6456` edge `-0.0225` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4797` n `72` status `ready` deltaP `-9.8054` edge `-0.1126` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.4402` n `72` status `ready` deltaP `-9.0278` edge `-0.276` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-19.4424` n `72` status `ready` deltaP `-31.3685` edge `-0.6516` maxDD `-49.4247`
- `market_context_high->unknown_4h` score `-582.1336` n `72` status `ready` deltaP `3.3198` edge `-48.5266` maxDD `-0.2001`
- `market_context_high->unknown_1h` score `-1111.9747` n `72` status `ready` deltaP `1.4388` edge `-92.6625` maxDD `-0.2652`
- `news_risk_high->unknown_4h` score `328.558` n `20` status `thin_sample` deltaP `6.0976` edge `41.0291` maxDD `0.0`
- `risk_on_high->unknown_4h` score `27.997` n `2` status `thin_sample` deltaP `6.0976` edge `34.9556` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `27.997` n `2` status `thin_sample` deltaP `6.0976` edge `34.9556` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `24.0424` n `20` status `thin_sample` deltaP `45.6597` edge `2.7009` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
