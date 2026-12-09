# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T12:07:33.280104+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.7291` n `50` status `ready` deltaP `56.9306` edge `7.5065` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `74.3728` n `50` status `ready` deltaP `48.0` edge `5.9067` maxDD `-1.9841`
- `news_risk_high->equity_24h` score `19.6406` n `50` status `ready` deltaP `44.8681` edge `1.3548` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4319` n `50` status `ready` deltaP `33.0305` edge `1.1248` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.9516` n `50` status `ready` deltaP `32.7439` edge `0.8573` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4014` n `50` status `ready` deltaP `40.5764` edge `0.3952` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0411` n `50` status `ready` deltaP `51.2014` edge `0.1763` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7383` n `50` status `ready` deltaP `51.125` edge `0.1416` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.4798` n `31` status `ready` deltaP `18.7077` edge `0.3606` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3114` n `50` status `ready` deltaP `45.8902` edge `0.0776` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `3.0225` n `50` status `ready` deltaP `12.1916` edge `0.299` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.5385` n `50` status `ready` deltaP `31.8659` edge `0.0174` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.8791` n `50` status `ready` deltaP `8.0419` edge `0.1993` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.8017` n `50` status `ready` deltaP `7.6768` edge `0.1577` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.5018` n `50` status `ready` deltaP `22.0366` edge `0.0132` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4591` n `31` status `ready` deltaP `-0.7968` edge `0.164` maxDD `-1.6343`
- `news_risk_high->commodity_1h` score `1.3618` n `50` status `ready` deltaP `18.0299` edge `0.0202` maxDD `-0.1532`
- `market_context_high->fx_1h` score `0.4074` n `31` status `ready` deltaP `12.937` edge `0.0051` maxDD `-0.1294`
- `market_context_high->commodity_1h` score `0.2246` n `31` status `ready` deltaP `11.6428` edge `-0.0032` maxDD `-0.9831`
- `news_risk_high->fx_1h` score `0.195` n `50` status `ready` deltaP `5.6467` edge `0.0055` maxDD `-0.1517`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
