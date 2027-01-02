# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T23:37:53.513885+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11231`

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

- `risk_on_high->unknown_24h` score `816.1631` n `54` status `ready` deltaP `3.2986` edge `67.9916` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `816.1631` n `54` status `ready` deltaP `3.2986` edge `67.9916` maxDD `0.0`
- `market_context_high->unknown_24h` score `571.7219` n `217` status `ready` deltaP `3.2986` edge `47.6215` maxDD `0.0`
- `risk_on_high->unknown_4h` score `236.0519` n `54` status `ready` deltaP `2.7439` edge `19.6527` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `236.0519` n `54` status `ready` deltaP `2.7439` edge `19.6527` maxDD `0.0`
- `market_context_high->unknown_4h` score `186.312` n `217` status `ready` deltaP `0.9006` edge `15.5353` maxDD `-0.2242`
- `risk_on_high->unknown_1h` score `41.6285` n `54` status `ready` deltaP `-10.7341` edge `3.5676` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `41.6285` n `54` status `ready` deltaP `-10.7341` edge `3.5676` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `39.2833` n `217` status `ready` deltaP `-2.3538` edge `3.3163` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `18.1463` n `57` status `ready` deltaP `6.03` edge `1.4771` maxDD `-0.0755`
- `macro_risk_high->crypto_alt_4h` score `13.9546` n `31` status `ready` deltaP `42.7862` edge `0.8918` maxDD `-0.4661`
- `macro_risk_high->crypto_major_4h` score `13.2896` n `31` status `ready` deltaP `48.4756` edge `0.7843` maxDD `0.0`
- `macro_risk_high->equity_4h` score `11.2636` n `31` status `ready` deltaP `50.9146` edge `0.5992` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.6466` n `54` status `ready` deltaP `67.0138` edge `0.1204` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6466` n `54` status `ready` deltaP `67.0138` edge `0.1204` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `5.2821` n `57` status `ready` deltaP `17.6589` edge `0.4534` maxDD `-6.143`
- `macro_risk_high->index_4h` score `4.2107` n `31` status `ready` deltaP `47.3594` edge `0.0436` maxDD `-0.0082`
- `macro_risk_high->crypto_alt_1h` score `3.9451` n `40` status `ready` deltaP `18.0988` edge `0.2446` maxDD `-1.5868`
- `macro_risk_high->crypto_major_1h` score `3.3922` n `40` status `ready` deltaP `12.9491` edge `0.2344` maxDD `-1.7099`
- `macro_risk_high->metal_4h` score `2.9789` n `31` status `ready` deltaP `26.8096` edge `0.0825` maxDD `-0.0389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
