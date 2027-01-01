# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T03:07:34.083933+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11547`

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

- `risk_on_high->unknown_24h` score `462.6237` n `54` status `ready` deltaP `0.5208` edge `38.5485` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `462.6237` n `54` status `ready` deltaP `0.5208` edge `38.5485` maxDD `0.0`
- `news_risk_high->unknown_24h` score `457.4805` n `82` status `ready` deltaP `0.5208` edge `38.1199` maxDD `0.0`
- `market_context_high->unknown_24h` score `329.9745` n `235` status `ready` deltaP `0.5208` edge `27.4944` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.4688` n `54` status `ready` deltaP `5.6402` edge `14.3348` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.4688` n `54` status `ready` deltaP `5.6402` edge `14.3348` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.0868` n `235` status `ready` deltaP `1.3849` edge `8.5986` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `66.3859` n `82` status `ready` deltaP `-7.8356` edge `5.612` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.5358` n `54` status `ready` deltaP `-6.8419` edge `2.4506` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.5358` n `54` status `ready` deltaP `-6.8419` edge `2.4506` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.725` n `235` status `ready` deltaP `1.0383` edge `1.8305` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `7.9886` n `82` status `ready` deltaP `3.2012` edge `0.6608` maxDD `-0.6475`
- `risk_on_high->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3059` n `82` status `ready` deltaP `37.2883` edge `0.068` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.303` n `54` status `ready` deltaP `19.6928` edge `0.0134` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.303` n `54` status `ready` deltaP `19.6928` edge `0.0134` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8764` n `82` status `ready` deltaP `18.2926` edge `-0.0047` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.695` n `82` status `ready` deltaP `15.4046` edge `0.01` maxDD `-0.221`
- `news_risk_high->crypto_alt_4h` score `0.6852` n `82` status `ready` deltaP `14.939` edge `0.1953` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
