# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T08:37:31.460306+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6630`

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

- `market_context_high->unknown_4h` score `609.1896` n `80` status `ready` deltaP `2.561` edge `50.7554` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `37.2212` n `80` status `ready` deltaP `39.8264` edge `3.1835` maxDD `-21.7793`
- `market_context_high->crypto_major_4h` score `16.3388` n `80` status `ready` deltaP `37.378` edge `1.2093` maxDD `-5.4205`
- `market_context_high->equity_24h` score `15.806` n `80` status `ready` deltaP `24.1667` edge `1.1757` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `13.484` n `80` status `ready` deltaP `34.1319` edge `2.2171` maxDD `-49.9412`
- `market_context_high->commodity_24h` score `7.1876` n `80` status `ready` deltaP `41.5972` edge `0.414` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `4.5292` n `80` status `ready` deltaP `20.0` edge `0.7931` maxDD `-19.661`
- `market_context_high->index_24h` score `4.153` n `80` status `ready` deltaP `28.9931` edge `0.1528` maxDD `0.0`
- `market_context_high->equity_4h` score `2.1821` n `80` status `ready` deltaP `12.0732` edge `0.2209` maxDD `-3.2301`
- `market_context_high->crypto_major_1h` score `0.9544` n `80` status `ready` deltaP `7.8892` edge `0.2047` maxDD `-8.1286`
- `market_context_high->fx_1h` score `0.5533` n `80` status `ready` deltaP `10.9431` edge `0.0015` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.3055` n `80` status `ready` deltaP `5.7012` edge `0.0637` maxDD `-1.0997`
- `market_context_high->index_4h` score `0.0492` n `80` status `ready` deltaP `2.2561` edge `0.0334` maxDD `-0.214`
- `market_context_high->commodity_1h` score `-0.0611` n `80` status `ready` deltaP `6.9461` edge `0.002` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.1155` n `80` status `ready` deltaP `-1.6617` edge `0.1448` maxDD `-8.5489`
- `market_context_high->fx_4h` score `-0.2579` n `80` status `ready` deltaP `7.8354` edge `-0.0032` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.2837` n `80` status `ready` deltaP `0.9581` edge `0.0023` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.5818` n `80` status `ready` deltaP `14.5833` edge `0.034` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7012` n `80` status `ready` deltaP `-0.988` edge `0.0006` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.6063` n `80` status `ready` deltaP `-8.1961` edge `-0.0167` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
