# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T06:52:29.146800+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11034`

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

- `news_risk_high->unknown_24h` score `898.7478` n `32` status `ready` deltaP `3.4722` edge `74.8725` maxDD `0.0`
- `risk_on_high->unknown_24h` score `716.3682` n `54` status `ready` deltaP `3.4722` edge `59.6742` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `716.3682` n `54` status `ready` deltaP `3.4722` edge `59.6742` maxDD `0.0`
- `market_context_high->unknown_24h` score `583.719` n `235` status `ready` deltaP `3.4722` edge `48.6201` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.4939` n `54` status `ready` deltaP `4.2683` edge `19.0127` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.4939` n `54` status `ready` deltaP `4.2683` edge `19.0127` maxDD `0.0`
- `news_risk_high->unknown_4h` score `169.0111` n `39` status `ready` deltaP `4.2683` edge `14.0558` maxDD `0.0`
- `market_context_high->unknown_4h` score `141.673` n `245` status `ready` deltaP `0.1867` edge `11.8221` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `78.4369` n `41` status `ready` deltaP `-7.0433` edge `6.6049` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.9917` n `54` status `ready` deltaP `-8.4886` edge `4.0829` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.9917` n `54` status `ready` deltaP `-8.4886` edge `4.0829` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.867` n `245` status `ready` deltaP `-0.5823` edge `3.0198` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `27.119` n `32` status `ready` deltaP `55.3819` edge `1.8907` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.7402` n `32` status `ready` deltaP `21.7014` edge `1.3081` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.8257` n `32` status `ready` deltaP `50.8681` edge `0.5729` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `8.0339` n `39` status `ready` deltaP `32.9386` edge `0.4759` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.9505` n `32` status `ready` deltaP `56.0764` edge `0.2887` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5332` n `54` status `ready` deltaP `65.9722` edge `0.1179` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.7189` n `39` status `ready` deltaP `17.2765` edge `0.4241` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
