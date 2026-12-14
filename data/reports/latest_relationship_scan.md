# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T07:07:34.923109+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10709`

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

- `market_context_high->unknown_24h` score `973.5736` n `48` status `ready` deltaP `3.125` edge `81.1103` maxDD `0.0`
- `news_risk_high->unknown_4h` score `737.8698` n `39` status `ready` deltaP `0.2345` edge `61.4948` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `373.3361` n `48` status `ready` deltaP `7.9268` edge `31.0585` maxDD `0.0`
- `market_context_high->unknown_1h` score `99.1406` n `48` status `ready` deltaP `2.3204` edge `8.2533` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.2789` n `48` status `ready` deltaP `25.3472` edge `1.0036` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.1007` n `48` status `ready` deltaP `19.0972` edge `0.8613` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.9132` n `48` status `ready` deltaP `22.3958` edge `0.8228` maxDD `-5.197`
- `market_context_high->fx_4h` score `2.3428` n `48` status `ready` deltaP `28.7601` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1542` n `48` status `ready` deltaP `19.5122` edge `0.0717` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9138` n `48` status `ready` deltaP `23.0902` edge `0.1457` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.8442` n `48` status `ready` deltaP `25.0` edge `0.0943` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7956` n `39` status `ready` deltaP `22.5571` edge `0.0334` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2625` n `48` status `ready` deltaP `13.4107` edge `0.0584` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0218` n `39` status `ready` deltaP `16.7762` edge `0.0523` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.9168` n `48` status `ready` deltaP `6.3516` edge `0.1205` maxDD `-3.5821`
- `market_context_high->fx_24h` score `0.8588` n `48` status `ready` deltaP `14.0625` edge `0.015` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `0.8441` n `48` status `ready` deltaP `1.8801` edge `0.3612` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.7992` n `39` status `ready` deltaP `14.6576` edge `0.0035` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6439` n `48` status `ready` deltaP `15.0324` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.49` n `48` status `ready` deltaP `4.6033` edge `0.1` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
