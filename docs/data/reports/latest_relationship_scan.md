# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T12:52:33.895560+00:00`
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

- `risk_on_high->unknown_24h` score `399.1246` n `54` status `ready` deltaP `0.8681` edge `33.2546` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `399.1246` n `54` status `ready` deltaP `0.8681` edge `33.2546` maxDD `0.0`
- `news_risk_high->unknown_24h` score `393.217` n `74` status `ready` deltaP `0.8681` edge `32.7623` maxDD `0.0`
- `market_context_high->unknown_24h` score `370.999` n `222` status `ready` deltaP `0.8681` edge `30.9108` maxDD `0.0`
- `risk_on_high->unknown_4h` score `95.142` n `54` status `ready` deltaP `7.4695` edge `7.8787` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.142` n `54` status `ready` deltaP `7.4695` edge `7.8787` maxDD `0.0`
- `market_context_high->unknown_4h` score `58.7767` n `254` status `ready` deltaP `3.1388` edge `4.8944` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.5071` n `83` status `ready` deltaP `-5.0555` edge `2.9369` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.2067` n `54` status `ready` deltaP `43.0555` edge `0.0768` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.2067` n `54` status `ready` deltaP `43.0555` edge `0.0768` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.7458` n `74` status `ready` deltaP `31.067` edge `0.0628` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7096` n `74` status `ready` deltaP `25.0891` edge `0.2802` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1524` n `54` status `ready` deltaP `18.3209` edge `0.01` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1524` n `54` status `ready` deltaP `18.3209` edge `0.01` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7096` n `83` status `ready` deltaP `14.3329` edge `0.0078` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5674` n `83` status `ready` deltaP `12.3656` edge `0.0139` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2252` n `83` status `ready` deltaP `8.4229` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1478` n `83` status `ready` deltaP `12.5422` edge `-0.0017` maxDD `-0.7036`
- `news_risk_high->equity_24h` score `-0.0124` n `74` status `ready` deltaP `7.5873` edge `0.1779` maxDD `-8.4057`
- `news_risk_high->crypto_major_1h` score `-0.0434` n `83` status `ready` deltaP `3.3331` edge `0.0692` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
