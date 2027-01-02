# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T18:52:26.358267+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11511`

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

- `risk_on_high->unknown_24h` score `812.5799` n `54` status `ready` deltaP `3.2986` edge `67.693` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `812.5799` n `54` status `ready` deltaP `3.2986` edge `67.693` maxDD `0.0`
- `market_context_high->unknown_24h` score `627.9767` n `234` status `ready` deltaP `3.2986` edge `52.3094` maxDD `0.0`
- `risk_on_high->unknown_4h` score `234.7399` n `54` status `ready` deltaP `3.3537` edge `19.5393` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `234.7399` n `54` status `ready` deltaP `3.3537` edge `19.5393` maxDD `0.0`
- `market_context_high->unknown_4h` score `168.5727` n `234` status `ready` deltaP `-0.0651` edge `14.065` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `44.776` n `54` status `ready` deltaP `-10.4347` edge `3.8279` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `44.776` n `54` status `ready` deltaP `-10.4347` edge `3.8279` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `37.4444` n `234` status `ready` deltaP `-2.6` edge `3.1647` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `21.2938` n `57` status `ready` deltaP `6.3294` edge `1.7374` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6207` n `54` status `ready` deltaP `66.8402` edge `0.1194` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6207` n `54` status `ready` deltaP `66.8402` edge `0.1194` maxDD `-0.0622`
- `macro_risk_high->crypto_alt_1h` score `6.1324` n `30` status `ready` deltaP `30.0` edge `0.3392` maxDD `-1.5868`
- `macro_risk_high->crypto_major_1h` score `5.2984` n `30` status `ready` deltaP `24.3812` edge `0.3087` maxDD `-1.7099`
- `news_risk_high->crypto_alt_4h` score `2.4986` n `49` status `ready` deltaP `13.7226` edge `0.3598` maxDD `-6.143`
- `macro_risk_high->equity_1h` score `1.7207` n `30` status `ready` deltaP `13.5928` edge `0.074` maxDD `-0.6979`
- `risk_on_high->fx_4h` score `1.6404` n `54` status `ready` deltaP `23.6563` edge `0.0151` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6404` n `54` status `ready` deltaP `23.6563` edge `0.0151` maxDD `-0.2218`
- `macro_risk_high->metal_1h` score `1.6267` n `30` status `ready` deltaP `19.511` edge `0.0217` maxDD `-0.2975`
- `news_risk_high->crypto_alt_1h` score `0.9292` n `57` status `ready` deltaP `4.386` edge `0.1288` maxDD `-3.782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
