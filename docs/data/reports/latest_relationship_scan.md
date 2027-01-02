# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T22:07:30.196888+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11399`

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

- `risk_on_high->unknown_24h` score `814.8047` n `54` status `ready` deltaP `3.2986` edge `67.8784` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `814.8047` n `54` status `ready` deltaP `3.2986` edge `67.8784` maxDD `0.0`
- `market_context_high->unknown_24h` score `593.3387` n `223` status `ready` deltaP `3.2986` edge `49.4229` maxDD `0.0`
- `risk_on_high->unknown_4h` score `234.8357` n `54` status `ready` deltaP `3.2012` edge `19.5483` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `234.8357` n `54` status `ready` deltaP `3.2012` edge `19.5483` maxDD `0.0`
- `market_context_high->unknown_4h` score `184.5068` n `223` status `ready` deltaP `0.0622` edge `15.392` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `41.7568` n `54` status `ready` deltaP `-10.4347` edge `3.5763` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `41.7568` n `54` status `ready` deltaP `-10.4347` edge `3.5763` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5469` n `223` status `ready` deltaP `-2.6785` edge `3.0071` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `18.2746` n `57` status `ready` deltaP `6.3294` edge `1.4858` maxDD `-0.0755`
- `macro_risk_high->crypto_alt_4h` score `13.9098` n `31` status `ready` deltaP `42.4813` edge `0.8901` maxDD `-0.4661`
- `macro_risk_high->crypto_major_4h` score `13.3392` n `31` status `ready` deltaP `48.7805` edge `0.7864` maxDD `0.0`
- `macro_risk_high->equity_4h` score `11.2466` n `31` status `ready` deltaP `50.7622` edge `0.5988` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.6291` n `54` status `ready` deltaP `66.8402` edge `0.1201` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6291` n `54` status `ready` deltaP `66.8402` edge `0.1201` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `5.2373` n `57` status `ready` deltaP `17.354` edge `0.4517` maxDD `-6.143`
- `macro_risk_high->crypto_alt_1h` score `4.5978` n `34` status `ready` deltaP `20.8876` edge `0.2804` maxDD `-1.5868`
- `macro_risk_high->index_4h` score `4.1997` n `31` status `ready` deltaP `47.2069` edge `0.0437` maxDD `-0.0082`
- `macro_risk_high->crypto_major_1h` score `4.184` n `34` status `ready` deltaP `17.9465` edge `0.2629` maxDD `-1.7099`
- `macro_risk_high->metal_4h` score `2.9789` n `31` status `ready` deltaP `26.8096` edge `0.0825` maxDD `-0.0389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
