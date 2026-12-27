# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T12:52:35.750379+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11597`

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

- `news_risk_high->unknown_24h` score `938.9542` n `74` status `ready` deltaP `6.5972` edge `78.2022` maxDD `0.0`
- `market_context_high->unknown_4h` score `66.0772` n `120` status `ready` deltaP `4.3902` edge `5.4861` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.4525` n `52` status `ready` deltaP `26.6025` edge `1.0151` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.5882` n `52` status `ready` deltaP `16.1325` edge `0.851` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2391` n `52` status `ready` deltaP `31.851` edge `0.6327` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2206` n `74` status `ready` deltaP `-4.1066` edge `0.4067` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.7968` n `52` status `ready` deltaP `33.8675` edge `0.0478` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.0572` n `120` status `ready` deltaP `20.6301` edge `0.1422` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.9719` n `52` status `ready` deltaP `16.4931` edge `0.1484` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.6769` n `74` status `ready` deltaP `29.3309` edge `-0.0147` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0402` n `74` status `ready` deltaP `19.7099` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6366` n `120` status `ready` deltaP `12.6321` edge `0.0155` maxDD `-0.7333`
- `market_context_high->crypto_alt_4h` score `0.617` n `120` status `ready` deltaP `10.0813` edge `0.1122` maxDD `-6.2396`
- `market_context_high->metal_4h` score `0.5497` n `120` status `ready` deltaP `13.5162` edge `0.0182` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.4987` n `132` status `ready` deltaP `14.3078` edge `0.0082` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.4014` n `52` status `ready` deltaP `16.0924` edge `0.0156` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3076` n `132` status `ready` deltaP `14.2533` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0776` n `74` status `ready` deltaP `5.4216` edge `-0.0026` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
