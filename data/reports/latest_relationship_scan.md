# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T13:22:31.712875+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `11738`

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

- `news_risk_high->unknown_1h` score `34.2435` n `37` status `ready` deltaP `-0.356` edge `2.8836` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `5.4558` n `35` status `ready` deltaP `32.892` edge `0.2486` maxDD `-0.7253`
- `news_risk_high->crypto_alt_4h` score `3.9805` n `35` status `ready` deltaP `23.3319` edge `0.2166` maxDD `-0.9018`
- `news_risk_high->metal_4h` score `1.6244` n `35` status `ready` deltaP `24.5122` edge `0.0016` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.6059` n `35` status `ready` deltaP `21.0888` edge `0.0295` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8701` n `37` status `ready` deltaP `14.1245` edge `-0.0003` maxDD `-0.0414`
- `news_risk_high->fx_4h` score `0.6339` n `35` status `ready` deltaP `19.1812` edge `0.002` maxDD `-0.2222`
- `news_risk_high->crypto_alt_1h` score `0.6075` n `37` status `ready` deltaP `10.8149` edge `0.0562` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.5872` n `37` status `ready` deltaP `10.3577` edge `0.0014` maxDD `-0.0549`
- `news_risk_high->crypto_major_1h` score `0.4409` n `37` status `ready` deltaP `10.6733` edge `0.0482` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.3071` n `140` status `ready` deltaP `11.8619` edge `0.0543` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3894` n `140` status `ready` deltaP `3.6998` edge `0.0041` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4429` n `140` status `ready` deltaP `2.3952` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5528` n `140` status `ready` deltaP `8.946` edge `0.0004` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5622` n `140` status `ready` deltaP `0.8982` edge `-0.0017` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.9278` n `140` status `ready` deltaP `2.4238` edge `0.017` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-1.0244` n `140` status `ready` deltaP `-2.0531` edge `-0.0111` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0487` n `140` status `ready` deltaP `-4.5819` edge `0.0038` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1178` n `140` status `ready` deltaP `-1.9164` edge `0.0028` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6559` n `140` status `ready` deltaP `-0.1045` edge `-0.003` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
