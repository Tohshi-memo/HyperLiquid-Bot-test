# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T23:37:26.196990+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12447`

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

- `news_risk_high->unknown_24h` score `415.1901` n `83` status `ready` deltaP `0.5208` edge `34.5957` maxDD `0.0`
- `risk_on_high->unknown_24h` score `414.0873` n `54` status `ready` deltaP `0.5208` edge `34.5038` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `414.0873` n `54` status `ready` deltaP `0.5208` edge `34.5038` maxDD `0.0`
- `market_context_high->unknown_24h` score `281.4381` n `235` status `ready` deltaP `0.5208` edge `23.4497` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.4086` n `54` status `ready` deltaP `6.4024` edge `14.3247` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.4086` n `54` status `ready` deltaP `6.4024` edge `14.3247` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.0266` n `235` status `ready` deltaP `2.1471` edge `8.5885` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.4786` n `83` status `ready` deltaP `-6.7022` edge `5.4455` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.7457` n `54` status `ready` deltaP `-5.9436` edge `2.4621` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.7457` n `54` status `ready` deltaP `-5.9436` edge `2.4621` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.9349` n `235` status `ready` deltaP `1.9366` edge `1.842` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9739` n `54` status `ready` deltaP `59.8958` edge `0.1118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9739` n `54` status `ready` deltaP `59.8958` edge `0.1118` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.6047` n `83` status `ready` deltaP `3.9928` edge `0.2902` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.5973` n `83` status `ready` deltaP `37.4205` edge `0.0914` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.4589` n `54` status `ready` deltaP `21.5221` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4589` n `54` status `ready` deltaP `21.5221` edge `0.0142` maxDD `-0.2218`
- `news_risk_high->crypto_alt_4h` score `0.8269` n `83` status `ready` deltaP `15.9748` edge `0.2002` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.8257` n `83` status `ready` deltaP `17.839` edge `-0.0059` maxDD `-0.5375`
- `news_risk_high->commodity_24h` score `0.7884` n `83` status `ready` deltaP `22.5088` edge `0.1793` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
