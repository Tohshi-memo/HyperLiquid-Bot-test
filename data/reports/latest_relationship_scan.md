# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T03:52:46.870131+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11058`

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

- `news_risk_high->unknown_24h` score `869.7793` n `32` status `ready` deltaP `3.6458` edge `72.4573` maxDD `0.0`
- `risk_on_high->unknown_24h` score `687.3997` n `54` status `ready` deltaP `3.6458` edge `57.259` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `687.3997` n `54` status `ready` deltaP `3.6458` edge `57.259` maxDD `0.0`
- `market_context_high->unknown_24h` score `554.7505` n `235` status `ready` deltaP `3.6458` edge `46.2049` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.419` n `54` status `ready` deltaP `5.4878` edge `19.165` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.419` n `54` status `ready` deltaP `5.4878` edge `19.165` maxDD `0.0`
- `news_risk_high->unknown_4h` score `170.9362` n `39` status `ready` deltaP `5.4878` edge `14.2081` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.5981` n `245` status `ready` deltaP `1.4062` edge `11.9744` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `83.5832` n `39` status `ready` deltaP `-7.4697` edge `7.0366` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.182` n `54` status `ready` deltaP `-8.0395` edge `3.9291` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.182` n `54` status `ready` deltaP `-8.0395` edge `3.9291` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.0573` n `245` status `ready` deltaP `-0.1332` edge `2.866` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.1474` n `32` status `ready` deltaP `53.9931` edge `1.819` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.0202` n `32` status `ready` deltaP `21.7014` edge `1.2481` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.1082` n `32` status `ready` deltaP `48.7847` edge `0.527` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8951` n `39` status `ready` deltaP `32.3288` edge `0.4684` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.725` n `32` status `ready` deltaP `53.9931` edge `0.2838` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6478` n `39` status `ready` deltaP `17.124` edge `0.416` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
