# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T08:37:35.702752+00:00`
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

- `news_risk_high->unknown_24h` score `399.0886` n `83` status `ready` deltaP `0.8681` edge `33.2516` maxDD `0.0`
- `risk_on_high->unknown_24h` score `398.365` n `54` status `ready` deltaP `0.8681` edge `33.1913` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `398.365` n `54` status `ready` deltaP `0.8681` edge `33.1913` maxDD `0.0`
- `market_context_high->unknown_24h` score `321.3334` n `225` status `ready` deltaP `0.8681` edge `26.772` maxDD `0.0`
- `risk_on_high->unknown_4h` score `139.4674` n `54` status `ready` deltaP `6.4024` edge `11.5796` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.4674` n `54` status `ready` deltaP `6.4024` edge `11.5796` maxDD `0.0`
- `market_context_high->unknown_4h` score `69.6174` n `235` status `ready` deltaP `2.1471` edge `5.8044` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `37.5817` n `83` status `ready` deltaP `-6.1034` edge `3.2001` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.6111` n `54` status `ready` deltaP `56.7708` edge `0.1024` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.6111` n `54` status `ready` deltaP `56.7708` edge `0.1024` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.3595` n `83` status `ready` deltaP `40.8927` edge `0.2151` maxDD `-0.2877`
- `risk_on_high->unknown_1h` score `1.9208` n `54` status `ready` deltaP `-5.3448` edge `0.2227` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `1.9208` n `54` status `ready` deltaP `-5.3448` edge `0.2227` maxDD `-1.1601`
- `news_risk_high->commodity_24h` score `1.8494` n `83` status `ready` deltaP `27.7172` edge `0.2806` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `0.9368` n `83` status `ready` deltaP `14.5917` edge `0.2529` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7567` n `83` status `ready` deltaP `16.4671` edge `-0.0025` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6452` n `83` status `ready` deltaP `14.3117` edge `0.0109` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3334` n `83` status `ready` deltaP `10.369` edge `0.0012` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
