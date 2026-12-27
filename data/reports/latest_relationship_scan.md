# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T23:52:32.545327+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12339`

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

- `news_risk_high->unknown_24h` score `813.978` n `74` status `ready` deltaP `2.4306` edge `67.8153` maxDD `0.0`
- `risk_on_high->unknown_4h` score `398.315` n `35` status `ready` deltaP `11.4329` edge `33.1167` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `398.315` n `35` status `ready` deltaP `11.4329` edge `33.1167` maxDD `0.0`
- `market_context_high->unknown_24h` score `188.2212` n `81` status `ready` deltaP `1.196` edge `15.6815` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `137.1026` n `161` status `ready` deltaP `5.8428` edge `11.3952` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `11.0451` n `47` status `ready` deltaP `4.8987` edge `0.9106` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `11.0451` n `47` status `ready` deltaP `4.8987` edge `0.9106` maxDD `-1.1601`
- `market_context_high->equity_24h` score `5.9209` n `81` status `ready` deltaP `30.8835` edge `0.5293` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `4.1938` n `81` status `ready` deltaP `14.9306` edge `0.3048` maxDD `-2.3884`
- `market_context_high->crypto_alt_24h` score `3.642` n `81` status `ready` deltaP `13.098` edge `0.3853` maxDD `-8.8628`
- `news_risk_high->unknown_1h` score `3.299` n `74` status `ready` deltaP `-3.9569` edge `0.3289` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.9059` n `81` status `ready` deltaP `35.9954` edge `0.0427` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.742` n `81` status `ready` deltaP `18.3256` edge `0.097` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.0454` n `74` status `ready` deltaP `19.1002` edge `0.003` maxDD `-0.4576`
- `market_context_high->equity_4h` score `0.9571` n `161` status `ready` deltaP `13.0445` edge `0.1011` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.8567` n `74` status `ready` deltaP `22.2128` edge `-0.0356` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7149` n `74` status `ready` deltaP `17.1308` edge `0.0033` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5171` n `161` status `ready` deltaP `11.5589` edge `0.0127` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.4467` n `161` status `ready` deltaP `14.1229` edge `0.0139` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
