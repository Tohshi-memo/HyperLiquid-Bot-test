# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T19:07:30.980849+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `412.0594` n `54` status `ready` deltaP `0.8681` edge `34.3325` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `412.0594` n `54` status `ready` deltaP `0.8681` edge `34.3325` maxDD `0.0`
- `news_risk_high->unknown_24h` score `406.1518` n `74` status `ready` deltaP `0.8681` edge `33.8402` maxDD `0.0`
- `market_context_high->unknown_24h` score `280.2118` n `238` status `ready` deltaP `0.8681` edge `23.3452` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.82` n `54` status `ready` deltaP `7.4695` edge `8.1852` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.82` n `54` status `ready` deltaP `7.4695` edge `8.1852` maxDD `0.0`
- `market_context_high->unknown_4h` score `78.8196` n `245` status `ready` deltaP `2.9797` edge `6.5657` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3868` n `83` status `ready` deltaP `-5.6543` edge `3.0142` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.6499` n `54` status `ready` deltaP `47.3958` edge `0.0848` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.6499` n `54` status `ready` deltaP `47.3958` edge `0.0848` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6162` n `74` status `ready` deltaP `35.4072` edge `0.1064` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8398` n `74` status `ready` deltaP `25.0891` edge `0.2969` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.3615` n `74` status `ready` deltaP `11.9275` edge `0.3251` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9831` n `54` status `ready` deltaP `16.3392` edge `0.0091` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9831` n `54` status `ready` deltaP `16.3392` edge `0.0091` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9298` n `83` status `ready` deltaP `15.7049` edge `0.017` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5728` n `83` status `ready` deltaP `12.3656` edge `0.0146` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.1825` n `83` status `ready` deltaP `3.4756` edge `0.0906` maxDD `-3.8849`
- `news_risk_high->fx_1h` score `0.1769` n `83` status `ready` deltaP `7.5247` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.1699` n `83` status `ready` deltaP `4.6804` edge `0.078` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
