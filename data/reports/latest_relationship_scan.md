# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T22:37:25.267743+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10621`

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

- `news_risk_high->unknown_4h` score `708.0107` n `39` status `ready` deltaP `-1.2899` edge `59.0167` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `525.966` n `52` status `ready` deltaP `2.4306` edge `43.8143` maxDD `0.0`
- `market_context_high->unknown_4h` score `205.3701` n `57` status `ready` deltaP `4.648` edge `17.0937` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `59.1825` n `57` status `ready` deltaP `3.845` edge `4.9133` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.7024` n `52` status `ready` deltaP `30.0347` edge `1.1083` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.124` n `52` status `ready` deltaP `31.3568` edge `0.994` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.0539` n `52` status `ready` deltaP `15.4246` edge `0.6483` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.032` n `52` status `ready` deltaP `20.9535` edge `0.16` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7495` n `57` status `ready` deltaP `11.9357` edge `0.236` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.438` n `52` status `ready` deltaP `22.2756` edge `0.0934` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.8589` n `57` status `ready` deltaP `6.1404` edge `0.4629` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7754` n `57` status `ready` deltaP `16.8191` edge `0.0606` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6856` n `39` status `ready` deltaP `21.9473` edge `0.0283` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4795` n `57` status `ready` deltaP `12.6431` edge `0.0816` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4771` n `57` status `ready` deltaP `20.483` edge `0.0177` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1325` n `39` status `ready` deltaP `18.6054` edge `0.0543` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.1182` n `52` status `ready` deltaP `23.8115` edge `0.0218` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.9041` n `39` status `ready` deltaP `16.0296` edge `0.0031` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6201` n `57` status `ready` deltaP `3.5955` edge `0.1234` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4428` n `57` status `ready` deltaP `14.2242` edge `0.0018` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
