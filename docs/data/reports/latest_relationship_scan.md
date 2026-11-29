# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T08:22:30.431579+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8582`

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

- `market_context_high->equity_24h` score `3.5684` n `42` status `ready` deltaP `13.9385` edge `0.2235` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.2177` n `42` status `ready` deltaP `27.4057` edge `0.011` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7827` n `73` status `ready` deltaP `12.864` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1607` n `72` status `ready` deltaP `6.792` edge `0.0077` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1275` n `73` status `ready` deltaP `6.0147` edge `0.0028` maxDD `-0.2485`
- `market_context_high->commodity_24h` score `-0.0337` n `42` status `ready` deltaP `26.7361` edge `-0.0269` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.1108` n `73` status `ready` deltaP `1.9051` edge `0.0077` maxDD `-0.4347`
- `market_context_high->fx_24h` score `-0.2424` n `42` status `ready` deltaP `4.3898` edge `-0.0091` maxDD `-0.8958`
- `market_context_high->index_24h` score `-0.2662` n `42` status `ready` deltaP `2.8522` edge `0.0115` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-0.4498` n `73` status `ready` deltaP `3.0432` edge `-0.0177` maxDD `-2.1532`
- `market_context_high->index_1h` score `-0.514` n `73` status `ready` deltaP `-1.8825` edge `-0.004` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.5482` n `72` status `ready` deltaP `2.7947` edge `0.0079` maxDD `-0.4441`
- `market_context_high->crypto_major_1h` score `-1.4226` n `73` status `ready` deltaP `-5.2436` edge `-0.0189` maxDD `-7.616`
- `market_context_high->commodity_4h` score `-2.179` n `72` status `ready` deltaP `-18.5637` edge `0.0022` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6827` n `72` status `ready` deltaP `-17.395` edge `-0.1525` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1782` n `72` status `ready` deltaP `-22.7981` edge `-0.0214` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.5486` n `73` status `ready` deltaP `-9.2712` edge `-0.1154` maxDD `-12.481`
- `market_context_high->crypto_major_4h` score `-8.8915` n `72` status `ready` deltaP `-8.7229` edge `-0.2323` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-18.4252` n `42` status `ready` deltaP `-34.5486` edge `-0.6552` maxDD `-40.3261`
- `market_context_high->crypto_alt_4h` score `-18.6931` n `72` status `ready` deltaP `-29.082` edge `-0.6044` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
