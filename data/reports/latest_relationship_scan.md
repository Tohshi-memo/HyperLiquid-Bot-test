# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T14:22:56.602601+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11234`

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

- `risk_on_high->unknown_24h` score `790.4351` n `54` status `ready` deltaP `3.2986` edge `65.8476` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `790.4351` n `54` status `ready` deltaP `3.2986` edge `65.8476` maxDD `0.0`
- `market_context_high->unknown_24h` score `606.4031` n `245` status `ready` deltaP `3.2986` edge `50.5116` maxDD `0.0`
- `risk_on_high->unknown_4h` score `236.8165` n `54` status `ready` deltaP `3.811` edge `19.7093` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `236.8165` n `54` status `ready` deltaP `3.811` edge `19.7093` maxDD `0.0`
- `market_context_high->unknown_4h` score `149.9956` n `245` status `ready` deltaP `-0.2706` edge `12.5187` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `68.9485` n `31` status `ready` deltaP `3.811` edge `5.7203` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.2007` n `54` status `ready` deltaP `-9.6862` edge `4.1083` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.2007` n `54` status `ready` deltaP `-9.6862` edge `4.1083` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.076` n `245` status `ready` deltaP `-1.7799` edge `3.0452` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `8.9108` n `43` status `ready` deltaP `6.5067` edge `0.7043` maxDD `-0.0755`
- `news_risk_high->crypto_alt_4h` score `8.8468` n `31` status `ready` deltaP `31.1025` edge `0.5623` maxDD `-1.26`
- `risk_on_high->fx_24h` score `6.6135` n `54` status `ready` deltaP `66.8402` edge `0.1188` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6135` n `54` status `ready` deltaP `66.8402` edge `0.1188` maxDD `-0.0622`
- `news_risk_high->crypto_major_4h` score `6.1139` n `31` status `ready` deltaP `21.1201` edge `0.3967` maxDD `-0.9077`
- `risk_on_high->fx_4h` score `1.5893` n `54` status `ready` deltaP `23.0465` edge `0.0149` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5893` n `54` status `ready` deltaP `23.0465` edge `0.0149` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.2906` n `31` status `ready` deltaP `4.2289` edge `0.2275` maxDD `-2.5514`
- `news_risk_high->metal_4h` score `1.2195` n `31` status `ready` deltaP `17.7419` edge `0.0109` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `1.1549` n `43` status `ready` deltaP `6.5625` edge `0.1626` maxDD `-1.9957`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
