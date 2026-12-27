# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T18:37:32.623567+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13002`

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

- `news_risk_high->unknown_24h` score `887.6245` n `74` status `ready` deltaP `4.8611` edge `73.9363` maxDD `0.0`
- `market_context_high->unknown_4h` score `59.5012` n `143` status `ready` deltaP `5.1392` edge `4.9331` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `7.4191` n `63` status `ready` deltaP `23.6607` edge `0.6986` maxDD `-16.0462`
- `market_context_high->equity_24h` score `6.9585` n `63` status `ready` deltaP `32.8125` edge `0.6029` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `5.8102` n `63` status `ready` deltaP `15.9474` edge `0.5374` maxDD `-9.7624`
- `market_context_high->index_24h` score `2.9979` n `63` status `ready` deltaP `36.6816` edge `0.0458` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.6811` n `143` status `ready` deltaP `18.539` edge `0.1248` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.6273` n `63` status `ready` deltaP `16.8651` edge `0.1172` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.2447` n `74` status `ready` deltaP `25.3378` edge `-0.0241` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9548` n `74` status `ready` deltaP `19.8747` edge `0.005` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9342` n `74` status `ready` deltaP `18.4904` edge `-0.0022` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8203` n `143` status `ready` deltaP `16.9879` edge `0.0176` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6764` n `143` status `ready` deltaP `13.3848` edge `0.0138` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5464` n `155` status `ready` deltaP `14.9797` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.055` n `155` status `ready` deltaP `11.1406` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0449` n `74` status `ready` deltaP `4.8228` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.0638` n `143` status `ready` deltaP `6.3119` edge `0.0806` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.3206` n `63` status `ready` deltaP `3.9931` edge `0.0037` maxDD `-1.0474`
- `news_risk_high->index_1h` score `-0.373` n `74` status `ready` deltaP `-2.8524` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
