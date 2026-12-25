# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T18:07:30.616961+00:00`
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

- `news_risk_high->unknown_1h` score `25.554` n `39` status `ready` deltaP `-4.2146` edge `2.1852` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.8079` n `38` status `ready` deltaP `28.5703` edge `0.2575` maxDD `-2.4516`
- `news_risk_high->crypto_alt_4h` score `3.3838` n `38` status `ready` deltaP `20.138` edge `0.2129` maxDD `-2.8804`
- `news_risk_high->commodity_4h` score `1.9263` n `38` status `ready` deltaP `23.5639` edge `0.0397` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.8011` n `38` status `ready` deltaP `26.0911` edge `0.0058` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.8161` n `39` status `ready` deltaP `13.3733` edge `0.0002` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5992` n `39` status `ready` deltaP `11.2391` edge `0.0523` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4674` n `39` status `ready` deltaP `10.9589` edge `0.0497` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.4158` n `140` status `ready` deltaP `12.3818` edge `0.0599` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3859` n `38` status `ready` deltaP `16.2468` edge `-0.0009` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.3003` n `39` status `ready` deltaP `9.5732` edge `0.0005` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3778` n `140` status `ready` deltaP `3.8495` edge `0.0046` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.3868` n `140` status `ready` deltaP `3.2934` edge `0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5891` n `140` status `ready` deltaP `8.4887` edge `-0.0012` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5934` n `140` status `ready` deltaP `0.5988` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.6919` n `140` status `ready` deltaP `5.7167` edge `0.0253` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.8939` n `140` status `ready` deltaP `-2.2953` edge `0.0084` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.9971` n `140` status `ready` deltaP `-1.7537` edge `-0.0096` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0913` n `140` status `ready` deltaP `-1.9164` edge `0.0062` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4132` n `39` status `ready` deltaP `-8.7134` edge `-0.0055` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
