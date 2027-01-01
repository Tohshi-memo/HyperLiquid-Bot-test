# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T04:52:27.764404+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11517`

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

- `risk_on_high->unknown_24h` score `482.8413` n `54` status `ready` deltaP `0.5208` edge `40.2333` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `482.8413` n `54` status `ready` deltaP `0.5208` edge `40.2333` maxDD `0.0`
- `news_risk_high->unknown_24h` score `454.2117` n `75` status `ready` deltaP `0.5208` edge `37.8475` maxDD `0.0`
- `market_context_high->unknown_24h` score `350.1921` n `235` status `ready` deltaP `0.5208` edge `29.1792` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.3184` n `54` status `ready` deltaP `5.6402` edge `14.1556` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.3184` n `54` status `ready` deltaP `5.6402` edge `14.1556` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.9364` n `235` status `ready` deltaP `1.3849` edge `8.4194` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `81.6775` n `75` status `ready` deltaP `-7.1398` edge `6.8766` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `36.9432` n `75` status `ready` deltaP `2.9735` edge `3.0752` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.4159` n `54` status `ready` deltaP `-6.9916` edge `2.4416` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.4159` n `54` status `ready` deltaP `-6.9916` edge `2.4416` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.6051` n `235` status `ready` deltaP `0.8886` edge `1.8215` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.0892` n `54` status `ready` deltaP `61.1111` edge `0.1133` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.0892` n `54` status `ready` deltaP `61.1111` edge `0.1133` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.4194` n `75` status `ready` deltaP `37.1319` edge `0.0785` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.1128` n `75` status `ready` deltaP `18.2292` edge `0.1865` maxDD `-5.8953`
- `news_risk_high->metal_1h` score `0.7934` n `75` status `ready` deltaP `17.1018` edge `0.0113` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.7717` n `75` status `ready` deltaP `16.9695` edge `-0.0046` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
