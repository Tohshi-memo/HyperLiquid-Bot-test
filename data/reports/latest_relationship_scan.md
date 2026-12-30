# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T22:07:34.850414+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12967`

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

- `risk_on_high->unknown_24h` score `417.5542` n `54` status `ready` deltaP `0.8681` edge `34.7904` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `417.5542` n `54` status `ready` deltaP `0.8681` edge `34.7904` maxDD `0.0`
- `news_risk_high->unknown_24h` score `411.6466` n `74` status `ready` deltaP `0.8681` edge `34.2981` maxDD `0.0`
- `market_context_high->unknown_24h` score `299.3386` n `233` status `ready` deltaP `0.8681` edge `24.9391` maxDD `0.0`
- `risk_on_high->unknown_4h` score `104.605` n `54` status `ready` deltaP `7.3171` edge `8.6683` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `104.605` n `54` status `ready` deltaP `7.3171` edge `8.6683` maxDD `0.0`
- `market_context_high->unknown_4h` score `69.1962` n `241` status `ready` deltaP `3.1677` edge `5.7625` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `33.258` n `83` status `ready` deltaP `-5.6543` edge `2.8368` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.8526` n `54` status `ready` deltaP `49.4791` edge `0.0878` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.8526` n `54` status `ready` deltaP `49.4791` edge `0.0878` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9305` n `74` status `ready` deltaP `37.4906` edge `0.1187` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8554` n `74` status `ready` deltaP `25.0891` edge `0.2989` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7592` n `74` status `ready` deltaP `14.0109` edge `0.3622` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0` n `83` status `ready` deltaP `16.1622` edge `0.0198` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9965` n `54` status `ready` deltaP `16.4916` edge `0.0092` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9965` n `54` status `ready` deltaP `16.4916` edge `0.0092` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2166` n `83` status `ready` deltaP `8.2732` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->crypto_alt_4h` score `0.1688` n `83` status `ready` deltaP `12.7736` edge `0.1667` maxDD `-13.0232`
- `news_risk_high->crypto_alt_1h` score `0.1549` n `83` status `ready` deltaP `3.3259` edge `0.0893` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
