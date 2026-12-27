# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T15:37:50.296607+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12460`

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

- `news_risk_high->unknown_24h` score `917.6199` n `74` status `ready` deltaP `6.4236` edge `76.4255` maxDD `0.0`
- `market_context_high->unknown_4h` score `34.1244` n `131` status `ready` deltaP `4.7152` edge `2.8212` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `9.078` n `58` status `ready` deltaP `24.102` edge `0.8339` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `7.3319` n `58` status `ready` deltaP `15.9782` edge `0.664` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2701` n `58` status `ready` deltaP `33.2435` edge `0.626` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.1618` n `74` status `ready` deltaP `-3.8072` edge `0.3998` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.9842` n `58` status `ready` deltaP `36.2547` edge `0.0475` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8112` n `58` status `ready` deltaP `17.1695` edge `0.1305` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7294` n `131` status `ready` deltaP `18.2577` edge `0.1307` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.4833` n `74` status `ready` deltaP `27.4211` edge `-0.0181` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9512` n `74` status `ready` deltaP `18.6429` edge `-0.0018` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8536` n `74` status `ready` deltaP `18.6552` edge `0.0047` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6435` n `131` status `ready` deltaP `14.8983` edge `0.0168` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5353` n `131` status `ready` deltaP `11.5318` edge `0.0144` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5194` n `143` status `ready` deltaP `14.6414` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.172` n `143` status `ready` deltaP `12.5885` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0457` n `74` status `ready` deltaP `4.8228` edge `-0.0027` maxDD `-0.221`
- `market_context_high->fx_24h` score `-0.0302` n `58` status `ready` deltaP `8.7823` edge `0.009` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `-0.0845` n `131` status `ready` deltaP `6.4874` edge `0.0777` maxDD `-6.2396`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
