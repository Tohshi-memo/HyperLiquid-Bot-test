# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T23:22:31.877653+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12309`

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

- `news_risk_high->unknown_24h` score `821.1528` n `74` status `ready` deltaP `2.4306` edge `68.4132` maxDD `0.0`
- `risk_on_high->unknown_4h` score `436.8458` n `33` status `ready` deltaP `11.4329` edge `36.3276` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `436.8458` n `33` status `ready` deltaP `11.4329` edge `36.3276` maxDD `0.0`
- `market_context_high->unknown_24h` score `162.9947` n `79` status `ready` deltaP `1.1648` edge `13.5795` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `140.0574` n `159` status `ready` deltaP `5.7725` edge `11.6419` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `16.8521` n `45` status `ready` deltaP `4.3314` edge `1.3983` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `16.8521` n `45` status `ready` deltaP `4.3314` edge `1.3983` maxDD `-1.1601`
- `market_context_high->equity_24h` score `6.2315` n `79` status `ready` deltaP `32.7553` edge `0.5427` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `4.9775` n `79` status `ready` deltaP `16.8996` edge `0.3531` maxDD `-2.0777`
- `market_context_high->crypto_alt_24h` score `4.8218` n `79` status `ready` deltaP `14.9108` edge `0.4459` maxDD `-7.479`
- `news_risk_high->unknown_1h` score `3.3854` n `74` status `ready` deltaP `-3.9569` edge `0.3361` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.0551` n `79` status `ready` deltaP `37.711` edge `0.0437` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.9972` n `79` status `ready` deltaP `20.4509` edge `0.1041` maxDD `-2.587`
- `market_context_high->equity_4h` score `1.0394` n `159` status `ready` deltaP `13.638` edge `0.104` maxDD `-5.9976`
- `news_risk_high->metal_4h` score `1.0248` n `74` status `ready` deltaP `18.9477` edge `0.0023` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8639` n `74` status `ready` deltaP `22.2128` edge `-0.035` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7161` n `74` status `ready` deltaP `17.1308` edge `0.0034` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6485` n `74` status `ready` deltaP `11.709` edge `0.0018` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6418` n `159` status `ready` deltaP `14.8767` edge `0.0168` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5643` n `159` status `ready` deltaP `12.0743` edge `0.0132` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
