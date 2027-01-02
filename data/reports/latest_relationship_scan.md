# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T20:07:28.348799+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11479`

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

- `risk_on_high->unknown_24h` score `813.1679` n `54` status `ready` deltaP `3.2986` edge `67.742` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `813.1679` n `54` status `ready` deltaP `3.2986` edge `67.742` maxDD `0.0`
- `market_context_high->unknown_24h` score `619.0463` n `231` status `ready` deltaP `3.2986` edge `51.5652` maxDD `0.0`
- `risk_on_high->unknown_4h` score `234.6523` n `54` status `ready` deltaP `3.3537` edge `19.532` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `234.6523` n `54` status `ready` deltaP `3.3537` edge `19.532` maxDD `0.0`
- `market_context_high->unknown_4h` score `172.0935` n `231` status `ready` deltaP `-0.1095` edge `14.3587` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `44.1328` n `54` status `ready` deltaP `-10.4347` edge `3.7743` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `44.1328` n `54` status `ready` deltaP `-10.4347` edge `3.7743` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.9133` n `231` status `ready` deltaP `-2.7387` edge `3.2047` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `20.6506` n `57` status `ready` deltaP `6.3294` edge `1.6838` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6231` n `54` status `ready` deltaP `66.8402` edge `0.1196` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6231` n `54` status `ready` deltaP `66.8402` edge `0.1196` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `5.7831` n `31` status `ready` deltaP `27.7188` edge `0.3253` maxDD `-1.5868`
- `macro_risk_high->crypto_major_1h` score `4.892` n `31` status `ready` deltaP `22.0156` edge `0.2906` maxDD `-1.7099`
- `news_risk_high->crypto_alt_4h` score `4.8149` n `54` status `ready` deltaP `16.5143` edge `0.4221` maxDD `-6.143`
- `macro_risk_high->equity_1h` score `1.5898` n `31` status `ready` deltaP `12.2561` edge `0.072` maxDD `-0.6979`
- `risk_on_high->fx_4h` score `1.5783` n `54` status `ready` deltaP `22.8941` edge `0.015` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5783` n `54` status `ready` deltaP `22.8941` edge `0.015` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.4282` n `31` status `ready` deltaP `17.2107` edge `0.0205` maxDD `-0.2975`
- `news_risk_high->crypto_alt_1h` score `0.9819` n `57` status `ready` deltaP `4.6854` edge `0.1312` maxDD `-3.782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
