# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T04:07:23.576921+00:00`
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

- `risk_on_high->unknown_24h` score `475.9917` n `54` status `ready` deltaP `0.5208` edge `39.6625` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `475.9917` n `54` status `ready` deltaP `0.5208` edge `39.6625` maxDD `0.0`
- `news_risk_high->unknown_24h` score `444.4725` n `78` status `ready` deltaP `0.5208` edge `37.0359` maxDD `0.0`
- `market_context_high->unknown_24h` score `343.3425` n `235` status `ready` deltaP `0.5208` edge `28.6084` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5324` n `54` status `ready` deltaP `5.6402` edge `14.3401` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5324` n `54` status `ready` deltaP `5.6402` edge `14.3401` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.1504` n `235` status `ready` deltaP `1.3849` edge `8.6039` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `73.8934` n `78` status `ready` deltaP `-8.6865` edge `6.2433` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.5874` n `54` status `ready` deltaP `-6.6922` edge `2.4539` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.5874` n `54` status `ready` deltaP `-6.6922` edge `2.4539` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `26.4982` n `78` status `ready` deltaP `3.0761` edge `2.2041` maxDD `-0.6475`
- `market_context_high->unknown_1h` score `21.7766` n `235` status `ready` deltaP `1.188` edge `1.8338` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.059` n `54` status `ready` deltaP `60.7638` edge `0.1131` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3511` n `78` status `ready` deltaP `37.0726` edge `0.0732` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.855` n `78` status `ready` deltaP `18.3326` edge `0.011` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.8237` n `78` status `ready` deltaP `17.5891` edge `-0.0044` maxDD `-0.5375`
- `news_risk_high->crypto_major_1h` score `0.744` n `78` status `ready` deltaP `8.2259` edge `0.1022` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
