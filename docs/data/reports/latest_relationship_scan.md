# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T07:07:28.266695+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11677`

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

- `news_risk_high->unknown_24h` score `932.7869` n `54` status `ready` deltaP `6.7708` edge `77.6871` maxDD `0.0`
- `market_context_high->unknown_4h` score `18.3031` n `113` status `ready` deltaP `3.1931` edge `1.5129` maxDD `-0.3812`
- `market_context_high->equity_24h` score `8.4249` n `68` status `ready` deltaP `35.0184` edge `0.7104` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.463` n `74` status `ready` deltaP `-3.9569` edge `0.4259` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.344` n `68` status `ready` deltaP `39.2973` edge `0.0572` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.433` n `54` status `ready` deltaP `27.2569` edge `-0.0212` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0913` n `74` status `ready` deltaP `20.3197` edge `-0.0013` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.8103` n `68` status `ready` deltaP `14.5118` edge `0.1066` maxDD `-3.6233`
- `market_context_high->equity_4h` score `0.8007` n `113` status `ready` deltaP `14.2416` edge `0.124` maxDD `-7.8442`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.7406` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6018` n `74` status `ready` deltaP `11.1102` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->fx_24h` score `0.4008` n `54` status `ready` deltaP `12.2686` edge `0.0127` maxDD `-0.2206`
- `market_context_high->metal_4h` score `0.3856` n `113` status `ready` deltaP `11.4343` edge `0.0184` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.348` n `125` status `ready` deltaP `12.4096` edge `0.0083` maxDD `-0.9622`
- `news_risk_high->metal_1h` score `0.1095` n `74` status `ready` deltaP `6.0204` edge `-0.0025` maxDD `-0.221`
- `news_risk_high->commodity_24h` score `0.0254` n `54` status `ready` deltaP `11.1112` edge `0.0589` maxDD `-2.3773`
- `market_context_high->index_1h` score `-0.0027` n `125` status `ready` deltaP `10.4491` edge `0.0017` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2711` n `74` status `ready` deltaP `5.5511` edge `0.0268` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3411` n `74` status `ready` deltaP `-2.2536` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.3617` n `113` status `ready` deltaP `1.175` edge `0.0133` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
