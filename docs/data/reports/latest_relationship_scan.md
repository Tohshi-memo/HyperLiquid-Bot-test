# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T05:37:31.350797+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11064`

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

- `news_risk_high->unknown_24h` score `882.4146` n `32` status `ready` deltaP `3.4722` edge `73.5114` maxDD `0.0`
- `risk_on_high->unknown_24h` score `700.035` n `54` status `ready` deltaP `3.4722` edge `58.3131` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `700.035` n `54` status `ready` deltaP `3.4722` edge `58.3131` maxDD `0.0`
- `market_context_high->unknown_24h` score `567.3858` n `235` status `ready` deltaP `3.4722` edge `47.259` maxDD `0.0`
- `risk_on_high->unknown_4h` score `227.5356` n `54` status `ready` deltaP `4.7256` edge `18.9298` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `227.5356` n `54` status `ready` deltaP `4.7256` edge `18.9298` maxDD `0.0`
- `news_risk_high->unknown_4h` score `168.0528` n `39` status `ready` deltaP `4.7256` edge `13.9729` maxDD `0.0`
- `market_context_high->unknown_4h` score `140.7147` n `245` status `ready` deltaP `0.644` edge `11.7392` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `84.6236` n `39` status `ready` deltaP `-7.4697` edge `7.1233` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.2224` n `54` status `ready` deltaP `-8.0395` edge `4.0158` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.2224` n `54` status `ready` deltaP `-8.0395` edge `4.0158` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.0977` n `245` status `ready` deltaP `-0.1332` edge `2.9527` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.6487` n `32` status `ready` deltaP `54.5139` edge `1.8573` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.415` n `32` status `ready` deltaP `21.7014` edge `1.281` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.5078` n `32` status `ready` deltaP `50.0` edge `0.5522` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8987` n `39` status `ready` deltaP `32.3288` edge `0.4687` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.8559` n `32` status `ready` deltaP `55.2083` edge `0.2866` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6901` n `39` status `ready` deltaP `17.2765` edge `0.4204` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
