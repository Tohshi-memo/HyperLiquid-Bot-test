# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T10:37:53.592736+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10850`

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

- `news_risk_high->unknown_24h` score `585.9384` n `54` status `ready` deltaP `1.2153` edge `48.8201` maxDD `0.0`
- `risk_on_high->unknown_24h` score `525.0312` n `54` status `ready` deltaP `1.2153` edge `43.7445` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `525.0312` n `54` status `ready` deltaP `1.2153` edge `43.7445` maxDD `0.0`
- `market_context_high->unknown_24h` score `392.382` n `235` status `ready` deltaP `1.2153` edge `32.6904` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.9492` n `54` status `ready` deltaP `5.6402` edge `14.0415` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.9492` n `54` status `ready` deltaP `5.6402` edge `14.0415` maxDD `0.0`
- `news_risk_high->unknown_4h` score `131.2332` n `54` status `ready` deltaP `5.6402` edge `10.8985` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.5672` n `235` status `ready` deltaP `1.3849` edge `8.3053` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `61.9387` n `54` status `ready` deltaP `-7.1413` edge `5.2307` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0347` n `54` status `ready` deltaP `-7.1413` edge `3.0775` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0347` n `54` status `ready` deltaP `-7.1413` edge `3.0775` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `28.6719` n `236` status `ready` deltaP `0.784` edge `2.4111` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `7.9736` n `54` status `ready` deltaP `44.1551` edge `0.3809` maxDD `-0.1977`
- `risk_on_high->fx_24h` score `6.1857` n `54` status `ready` deltaP `62.1527` edge `0.1144` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1857` n `54` status `ready` deltaP `62.1527` edge `0.1144` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.721` n `54` status `ready` deltaP `33.5069` edge `0.1278` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.2397` n `54` status `ready` deltaP `16.3774` edge `0.6406` maxDD `-29.6783`
- `risk_on_high->fx_4h` score `1.3359` n `54` status `ready` deltaP `20.1502` edge `0.0131` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3359` n `54` status `ready` deltaP `20.1502` edge `0.0131` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.802` n `54` status `ready` deltaP `16.6667` edge `0.0153` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
