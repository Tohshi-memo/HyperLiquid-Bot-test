# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T22:37:53.358962+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11367`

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

- `risk_on_high->unknown_24h` score `815.2511` n `54` status `ready` deltaP `3.2986` edge `67.9156` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `815.2511` n `54` status `ready` deltaP `3.2986` edge `67.9156` maxDD `0.0`
- `market_context_high->unknown_24h` score `586.5203` n `221` status `ready` deltaP `3.2986` edge `48.8547` maxDD `0.0`
- `risk_on_high->unknown_4h` score `234.7623` n `54` status `ready` deltaP `3.0488` edge `19.5432` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `234.7623` n `54` status `ready` deltaP `3.0488` edge `19.5432` maxDD `0.0`
- `market_context_high->unknown_4h` score `188.929` n `221` status `ready` deltaP `0.3339` edge `15.7587` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `41.7124` n `54` status `ready` deltaP `-10.4347` edge `3.5726` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `41.7124` n `54` status `ready` deltaP `-10.4347` edge `3.5726` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.7367` n `221` status `ready` deltaP `-2.7759` edge `3.1069` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `18.2302` n `57` status `ready` deltaP `6.3294` edge `1.4821` maxDD `-0.0755`
- `macro_risk_high->crypto_alt_4h` score `13.9546` n `31` status `ready` deltaP `42.7862` edge `0.8918` maxDD `-0.4661`
- `macro_risk_high->crypto_major_4h` score `13.355` n `31` status `ready` deltaP `48.9329` edge `0.7867` maxDD `0.0`
- `macro_risk_high->equity_4h` score `11.2478` n `31` status `ready` deltaP `50.7622` edge `0.5989` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.6442` n `54` status `ready` deltaP `67.0138` edge `0.1202` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6442` n `54` status `ready` deltaP `67.0138` edge `0.1202` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `5.2821` n `57` status `ready` deltaP `17.6589` edge `0.4534` maxDD `-6.143`
- `macro_risk_high->crypto_alt_1h` score `4.6697` n `36` status `ready` deltaP `22.5216` edge `0.2755` maxDD `-1.5868`
- `macro_risk_high->crypto_major_1h` score `4.3591` n `36` status `ready` deltaP `19.4444` edge `0.2675` maxDD `-1.7099`
- `macro_risk_high->index_4h` score `4.1997` n `31` status `ready` deltaP `47.2069` edge `0.0437` maxDD `-0.0082`
- `macro_risk_high->metal_4h` score `2.9789` n `31` status `ready` deltaP `26.8096` edge `0.0825` maxDD `-0.0389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
