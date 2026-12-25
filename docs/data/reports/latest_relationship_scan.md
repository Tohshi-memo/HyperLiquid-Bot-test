# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T18:22:31.257070+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12692`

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

- `news_risk_high->unknown_1h` score `25.5756` n `39` status `ready` deltaP `-4.0649` edge `2.186` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.2541` n `39` status `ready` deltaP `26.5635` edge `0.2354` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `2.9219` n `39` status `ready` deltaP `18.4686` edge `0.1928` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8461` n `39` status `ready` deltaP `26.5635` edge `0.0064` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.753` n `39` status `ready` deltaP `21.877` edge `0.0365` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8292` n `39` status `ready` deltaP `13.523` edge `0.0003` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.6038` n `39` status `ready` deltaP `11.2391` edge `0.0529` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4706` n `39` status `ready` deltaP `10.9589` edge `0.0501` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.426` n `39` status `ready` deltaP `16.9716` edge `-0.0006` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.4158` n `140` status `ready` deltaP `12.3818` edge `0.0599` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.3003` n `39` status `ready` deltaP `9.5732` edge `0.0005` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3692` n `140` status `ready` deltaP `3.9992` edge `0.0047` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.3946` n `140` status `ready` deltaP `3.1437` edge `0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5883` n `140` status `ready` deltaP `8.4887` edge `-0.0011` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5934` n `140` status `ready` deltaP `0.5988` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.6821` n `140` status `ready` deltaP `5.89` edge `0.0254` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.8939` n `140` status `ready` deltaP `-2.2953` edge `0.0084` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.987` n `140` status `ready` deltaP `-1.604` edge `-0.0093` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0913` n `140` status `ready` deltaP `-1.9164` edge `0.0062` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.3976` n `39` status `ready` deltaP `-8.5637` edge `-0.0052` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
