# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T12:37:24.854693+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9301`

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

- `news_risk_high->crypto_major_24h` score `92.2693` n `50` status `ready` deltaP `56.5833` edge `7.4705` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.2` n `50` status `ready` deltaP `48.0` edge `5.8923` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.7559` n `50` status `ready` deltaP `45.2153` edge `1.3621` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3463` n `50` status `ready` deltaP `32.7256` edge `1.1197` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.9468` n `50` status `ready` deltaP `32.7439` edge `0.8569` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3834` n `50` status `ready` deltaP `40.5764` edge `0.3937` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0598` n `50` status `ready` deltaP `51.375` edge `0.1767` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7731` n `50` status `ready` deltaP `51.125` edge `0.1445` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.4234` n `31` status `ready` deltaP `18.4083` edge `0.3579` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.309` n `50` status `ready` deltaP `45.8902` edge `0.0774` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9661` n `50` status `ready` deltaP `11.8922` edge `0.2963` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5081` n `50` status `ready` deltaP `31.561` edge `0.0169` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8647` n `50` status `ready` deltaP `7.8922` edge `0.1991` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.8343` n `50` status `ready` deltaP `7.8293` edge `0.1594` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.5259` n `50` status `ready` deltaP `22.189` edge `0.0142` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4447` n `31` status `ready` deltaP `-0.9465` edge `0.1638` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3295` n `50` status `ready` deltaP `17.7305` edge `0.0195` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.3903` n `31` status `ready` deltaP `12.6376` edge `0.0049` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2036` n `31` status `ready` deltaP `11.3434` edge `-0.0039` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.1686` n `50` status `ready` deltaP `5.3473` edge `0.0053` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
