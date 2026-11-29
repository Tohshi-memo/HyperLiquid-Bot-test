# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T22:52:23.716979+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8714`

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

- `market_context_high->commodity_24h` score `2.6964` n `67` status `ready` deltaP `31.7371` edge `0.0517` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.8765` n `67` status `ready` deltaP `15.7702` edge `0.0709` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7131` n `67` status `ready` deltaP `15.9852` edge `0.0115` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4497` n `67` status `ready` deltaP `13.166` edge `0.0024` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3304` n `82` status `ready` deltaP `9.5845` edge `0.0006` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0239` n `82` status `ready` deltaP `5.4878` edge `0.005` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3535` n `82` status `ready` deltaP `1.3692` edge `0.0014` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3738` n `82` status `ready` deltaP `-1.1976` edge `0.0063` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6746` n `82` status `ready` deltaP `-4.407` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.822` n `67` status `ready` deltaP `4.7341` edge `-0.0322` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.967` n `82` status `ready` deltaP `-0.6098` edge `-0.0029` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2395` n `82` status `ready` deltaP `-4.1916` edge `-0.0379` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1901` n `82` status `ready` deltaP `-24.0854` edge `0.0143` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3446` n `82` status `ready` deltaP `-16.7682` edge `-0.014` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8633` n `82` status `ready` deltaP `-11.4329` edge `-0.0872` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.9224` n `82` status `ready` deltaP `-9.9058` edge `-0.062` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.5455` n `82` status `ready` deltaP `-5.9451` edge `-0.066` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.0007` n `82` status `ready` deltaP `-14.6999` edge `-0.1457` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.4032` n `82` status `ready` deltaP `-23.4756` edge `-0.4111` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3896` n `67` status `ready` deltaP `-28.1664` edge `-0.4107` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
