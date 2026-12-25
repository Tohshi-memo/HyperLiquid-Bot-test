# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T17:52:32.104097+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12706`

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

- `news_risk_high->unknown_1h` score `25.566` n `39` status `ready` deltaP `-4.2146` edge `2.1862` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.7753` n `38` status `ready` deltaP `28.4178` edge `0.2558` maxDD `-2.4516`
- `news_risk_high->crypto_alt_4h` score `3.3476` n `38` status `ready` deltaP `19.9855` edge `0.2109` maxDD `-2.8804`
- `news_risk_high->commodity_4h` score `1.9105` n `38` status `ready` deltaP `23.4115` edge `0.0394` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.8011` n `38` status `ready` deltaP `26.0911` edge `0.0058` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.8029` n `39` status `ready` deltaP `13.2236` edge `0.0001` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5844` n `39` status `ready` deltaP `11.0894` edge `0.0514` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4557` n `39` status `ready` deltaP `10.8092` edge `0.0492` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.4158` n `140` status `ready` deltaP `12.3818` edge `0.0599` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3939` n `38` status `ready` deltaP `16.3993` edge `-0.0009` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.3011` n `39` status `ready` deltaP `9.5732` edge `0.0006` maxDD `-0.0655`
- `market_context_high->index_1h` score `-0.3783` n `140` status `ready` deltaP `3.4431` edge `0.0009` maxDD `-0.7879`
- `market_context_high->metal_1h` score `-0.3863` n `140` status `ready` deltaP `3.6998` edge `0.0045` maxDD `-0.9622`
- `market_context_high->fx_1h` score `-0.5922` n `140` status `ready` deltaP `0.5988` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5994` n `140` status `ready` deltaP `8.3363` edge `-0.0015` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.7016` n `140` status `ready` deltaP `5.5434` edge `0.0252` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.8939` n `140` status `ready` deltaP `-2.2953` edge `0.0084` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0072` n `140` status `ready` deltaP `-1.9034` edge `-0.0099` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0913` n `140` status `ready` deltaP `-1.9164` edge `0.0062` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4287` n `39` status `ready` deltaP `-8.8631` edge `-0.0058` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
