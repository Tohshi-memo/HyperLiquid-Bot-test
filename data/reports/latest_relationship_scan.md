# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T23:07:34.988916+00:00`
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

- `risk_on_high->unknown_24h` score `815.6663` n `54` status `ready` deltaP `3.2986` edge `67.9502` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `815.6663` n `54` status `ready` deltaP `3.2986` edge `67.9502` maxDD `0.0`
- `market_context_high->unknown_24h` score `579.3035` n `219` status `ready` deltaP `3.2986` edge `48.2533` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.8997` n `54` status `ready` deltaP `2.8963` edge `19.889` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.8997` n `54` status `ready` deltaP `2.8963` edge `19.889` maxDD `0.0`
- `market_context_high->unknown_4h` score `184.7494` n `219` status `ready` deltaP `0.6132` edge `15.407` maxDD `-0.2242`
- `risk_on_high->unknown_1h` score `41.6836` n `54` status `ready` deltaP `-10.5844` edge `3.5712` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `41.6836` n `54` status `ready` deltaP `-10.5844` edge `3.5712` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `38.0325` n `219` status `ready` deltaP `-2.5682` edge `3.2135` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `18.2015` n `57` status `ready` deltaP `6.1797` edge `1.4807` maxDD `-0.0755`
- `macro_risk_high->crypto_alt_4h` score `13.9558` n `31` status `ready` deltaP `42.7862` edge `0.8919` maxDD `-0.4661`
- `macro_risk_high->crypto_major_4h` score `13.332` n `31` status `ready` deltaP `48.7805` edge `0.7858` maxDD `0.0`
- `macro_risk_high->equity_4h` score `11.2502` n `31` status `ready` deltaP `50.7622` edge `0.5991` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.6454` n `54` status `ready` deltaP `67.0138` edge `0.1203` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6454` n `54` status `ready` deltaP `67.0138` edge `0.1203` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `5.2833` n `57` status `ready` deltaP `17.6589` edge `0.4535` maxDD `-6.143`
- `macro_risk_high->crypto_alt_1h` score `4.4129` n `38` status `ready` deltaP `21.352` edge `0.2619` maxDD `-1.5868`
- `macro_risk_high->index_4h` score `4.1985` n `31` status `ready` deltaP `47.2069` edge `0.0436` maxDD `-0.0082`
- `macro_risk_high->crypto_major_1h` score `3.9107` n `38` status `ready` deltaP `15.9392` edge `0.2535` maxDD `-1.7099`
- `macro_risk_high->metal_4h` score `2.9789` n `31` status `ready` deltaP `26.8096` edge `0.0825` maxDD `-0.0389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
