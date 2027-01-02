# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T04:22:25.552544+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11058`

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

- `news_risk_high->unknown_24h` score `873.9325` n `32` status `ready` deltaP `3.6458` edge `72.8034` maxDD `0.0`
- `risk_on_high->unknown_24h` score `691.5529` n `54` status `ready` deltaP `3.6458` edge `57.6051` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `691.5529` n `54` status `ready` deltaP `3.6458` edge `57.6051` maxDD `0.0`
- `market_context_high->unknown_24h` score `558.9037` n `235` status `ready` deltaP `3.6458` edge `46.551` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.9414` n `54` status `ready` deltaP `5.1829` edge `19.0439` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.9414` n `54` status `ready` deltaP `5.1829` edge `19.0439` maxDD `0.0`
- `news_risk_high->unknown_4h` score `169.4586` n `39` status `ready` deltaP `5.1829` edge `14.087` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.1205` n `245` status `ready` deltaP `1.1013` edge `11.8533` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `83.684` n `39` status `ready` deltaP `-7.32` edge `7.044` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.2828` n `54` status `ready` deltaP `-7.8898` edge `3.9365` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.2828` n `54` status `ready` deltaP `-7.8898` edge `3.9365` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.1581` n `245` status `ready` deltaP `0.0165` edge `2.8734` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.2482` n `32` status `ready` deltaP `53.9931` edge `1.8274` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.1186` n `32` status `ready` deltaP `21.7014` edge `1.2563` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.2056` n `32` status `ready` deltaP `49.1319` edge `0.5328` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8649` n `39` status `ready` deltaP `32.1764` edge `0.4669` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.7612` n `32` status `ready` deltaP `54.3403` edge `0.2845` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6627` n `39` status `ready` deltaP `17.124` edge `0.4179` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
