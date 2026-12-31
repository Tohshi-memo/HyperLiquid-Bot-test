# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T09:37:29.797400+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `412.8262` n `83` status `ready` deltaP `0.8681` edge `34.3964` maxDD `0.0`
- `risk_on_high->unknown_24h` score `412.1026` n `54` status `ready` deltaP `0.8681` edge `34.3361` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `412.1026` n `54` status `ready` deltaP `0.8681` edge `34.3361` maxDD `0.0`
- `market_context_high->unknown_24h` score `335.071` n `225` status `ready` deltaP `0.8681` edge `27.9168` maxDD `0.0`
- `risk_on_high->unknown_4h` score `158.4418` n `54` status `ready` deltaP `6.4024` edge `13.1608` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `158.4418` n `54` status `ready` deltaP `6.4024` edge `13.1608` maxDD `0.0`
- `market_context_high->unknown_4h` score `88.5918` n `235` status `ready` deltaP `2.1471` edge `7.3856` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `46.8181` n `83` status `ready` deltaP `-6.1034` edge `3.9698` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `11.1572` n `54` status `ready` deltaP `-5.3448` edge `0.9924` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `11.1572` n `54` status `ready` deltaP `-5.3448` edge `0.9924` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.6727` n `54` status `ready` deltaP `57.4652` edge `0.1029` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.6727` n `54` status `ready` deltaP `57.4652` edge `0.1029` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.2187` n `83` status `ready` deltaP `40.1983` edge `0.208` maxDD `-0.2877`
- `market_context_high->unknown_1h` score `4.23` n `235` status `ready` deltaP `2.5354` edge `0.3626` maxDD `-1.1601`
- `news_risk_high->commodity_24h` score `1.7602` n `83` status `ready` deltaP `27.0227` edge `0.2738` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2922` n `54` status `ready` deltaP `19.6928` edge `0.0125` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2922` n `54` status `ready` deltaP `19.6928` edge `0.0125` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.0424` n `83` status `ready` deltaP `15.2861` edge `0.2618` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7603` n `83` status `ready` deltaP `16.4671` edge `-0.0022` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6444` n `83` status `ready` deltaP `14.3117` edge `0.0108` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
