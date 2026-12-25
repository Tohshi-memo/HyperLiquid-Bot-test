# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T12:07:26.559378+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_1h` score `34.505` n `37` status `ready` deltaP `-0.0566` edge `2.9034` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `5.8316` n `31` status `ready` deltaP `34.7069` edge `0.2606` maxDD `-0.1479`
- `news_risk_high->crypto_alt_4h` score `4.4282` n `31` status `ready` deltaP `23.3035` edge `0.2541` maxDD `-0.9018`
- `news_risk_high->fx_4h` score `1.9657` n `31` status `ready` deltaP `28.0292` edge `0.0071` maxDD `-0.079`
- `news_risk_high->metal_4h` score `1.41` n `31` status `ready` deltaP `22.2365` edge `-0.0011` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.0233` n `31` status `ready` deltaP `16.2962` edge `0.0129` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8678` n `37` status `ready` deltaP `14.1245` edge `-0.0005` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5779` n `37` status `ready` deltaP `10.6652` edge `0.0534` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.5632` n `37` status `ready` deltaP `10.0583` edge `0.0014` maxDD `-0.0549`
- `news_risk_high->crypto_major_1h` score `0.412` n `37` status `ready` deltaP `10.5236` edge `0.0455` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2879` n `140` status `ready` deltaP `11.8619` edge `0.0527` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.391` n `140` status `ready` deltaP `3.6998` edge `0.0039` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4678` n `140` status `ready` deltaP `1.9461` edge `-0.0006` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5622` n `140` status `ready` deltaP `8.946` edge `-0.0008` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5862` n `140` status `ready` deltaP `0.5988` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.9885` n `140` status `ready` deltaP `1.5573` edge `0.015` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-0.9932` n `140` status `ready` deltaP `-1.604` edge `-0.0101` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0526` n `140` status `ready` deltaP `-4.5819` edge `0.0033` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1004` n `140` status `ready` deltaP `-1.6115` edge `0.003` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6499` n `140` status `ready` deltaP `-0.1045` edge `-0.0025` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
