# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T06:37:31.192252+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11412`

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

- `news_risk_high->unknown_24h` score `518.3733` n `68` status `ready` deltaP `0.5208` edge `43.1943` maxDD `0.0`
- `risk_on_high->unknown_24h` score `493.3857` n `54` status `ready` deltaP `0.5208` edge `41.112` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `493.3857` n `54` status `ready` deltaP `0.5208` edge `41.112` maxDD `0.0`
- `market_context_high->unknown_24h` score `360.7365` n `235` status `ready` deltaP `0.5208` edge `30.0579` maxDD `0.0`
- `risk_on_high->unknown_4h` score `173.0268` n `54` status `ready` deltaP `5.6402` edge `14.3813` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `173.0268` n `54` status `ready` deltaP `5.6402` edge `14.3813` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.6448` n `235` status `ready` deltaP `1.3849` edge `8.6451` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `99.6281` n `68` status `ready` deltaP `-8.6122` edge `8.3823` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `52.826` n `68` status `ready` deltaP `2.699` edge `4.4006` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.6498` n `54` status `ready` deltaP `-6.5425` edge `2.4581` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6498` n `54` status `ready` deltaP `-6.5425` edge `2.4581` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.839` n `235` status `ready` deltaP `1.3377` edge `1.838` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `3.7128` n `68` status `ready` deltaP `25.0919` edge `0.2487` maxDD `-3.5265`
- `news_risk_high->metal_24h` score `3.5381` n `68` status `ready` deltaP `36.5911` edge `0.092` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3261` n `54` status `ready` deltaP `19.9977` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3261` n `54` status `ready` deltaP `19.9977` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7984` n `68` status `ready` deltaP `17.0483` edge `0.0123` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.5279` n `68` status `ready` deltaP `14.0871` edge `-0.0057` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
