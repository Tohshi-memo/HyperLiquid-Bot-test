# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T14:07:39.701122+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9314`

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

- `news_risk_high->crypto_major_24h` score `90.6584` n `50` status `ready` deltaP `55.5417` edge `7.3432` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.5808` n `50` status `ready` deltaP `48.0` edge `5.8407` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.5517` n `31` status `ready` deltaP `53.811` edge `1.6039` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.943` n `50` status `ready` deltaP `46.0833` edge `1.3719` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.9731` n `50` status `ready` deltaP `31.811` edge `1.0947` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.7673` n `50` status `ready` deltaP `32.1341` edge `0.846` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.1901` n `31` status `ready` deltaP `32.7793` edge `0.7647` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3522` n `50` status `ready` deltaP `40.5764` edge `0.3911` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0912` n `50` status `ready` deltaP `51.7222` edge `0.177` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8607` n `50` status `ready` deltaP `51.125` edge `0.1518` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2171` n `31` status `ready` deltaP `17.6598` edge `0.3457` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2436` n `50` status `ready` deltaP `45.4329` edge `0.075` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7599` n `50` status `ready` deltaP `11.1437` edge `0.2841` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4181` n `50` status `ready` deltaP `30.6463` edge `0.0155` maxDD `-0.1304`
- `market_context_high->equity_4h` score `2.0087` n `31` status `ready` deltaP `16.3454` edge `0.1108` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.9113` n `31` status `ready` deltaP `24.0657` edge `0.03` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.8235` n `50` status `ready` deltaP `7.8293` edge `0.1585` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.77` n `50` status `ready` deltaP `7.5928` edge `0.1932` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6901` n `31` status `ready` deltaP `20.6382` edge `0.0215` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5282` n `50` status `ready` deltaP `22.0366` edge `0.0154` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
