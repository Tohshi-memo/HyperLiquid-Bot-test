# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T04:37:27.298141+00:00`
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

- `risk_on_high->unknown_24h` score `479.4813` n `54` status `ready` deltaP `0.5208` edge `39.9533` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `479.4813` n `54` status `ready` deltaP `0.5208` edge `39.9533` maxDD `0.0`
- `news_risk_high->unknown_24h` score `457.9893` n `76` status `ready` deltaP `0.5208` edge `38.1623` maxDD `0.0`
- `market_context_high->unknown_24h` score `346.8321` n `235` status `ready` deltaP `0.5208` edge `28.8992` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.53` n `54` status `ready` deltaP `5.6402` edge `14.3399` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.53` n `54` status `ready` deltaP `5.6402` edge `14.3399` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.148` n `235` status `ready` deltaP `1.3849` edge `8.6037` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `79.2131` n `76` status `ready` deltaP `-6.8942` edge `6.6696` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `36.502` n `76` status `ready` deltaP `3.0086` edge `3.0382` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.4555` n `54` status `ready` deltaP `-6.9916` edge `2.4449` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.4555` n `54` status `ready` deltaP `-6.9916` edge `2.4449` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.6447` n `235` status `ready` deltaP `0.8886` edge `1.8248` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.0741` n `54` status `ready` deltaP `60.9375` edge `0.1132` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.0741` n `54` status `ready` deltaP `60.9375` edge `0.1132` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3965` n `76` status `ready` deltaP `37.1162` edge `0.0767` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `0.9561` n `76` status `ready` deltaP `17.352` edge `0.1794` maxDD `-6.134`
- `news_risk_high->metal_1h` score `0.8145` n `76` status `ready` deltaP `17.5229` edge `0.0112` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.7914` n `76` status `ready` deltaP `17.1855` edge `-0.0044` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
