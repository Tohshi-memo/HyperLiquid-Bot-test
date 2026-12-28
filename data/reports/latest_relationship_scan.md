# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T00:37:28.329104+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12342`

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

- `news_risk_high->unknown_24h` score `803.3424` n `74` status `ready` deltaP `2.4306` edge `66.929` maxDD `0.0`
- `risk_on_high->unknown_4h` score `340.937` n `38` status `ready` deltaP `11.4329` edge `28.3352` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `340.937` n `38` status `ready` deltaP `11.4329` edge `28.3352` maxDD `0.0`
- `market_context_high->unknown_24h` score `222.9371` n `84` status `ready` deltaP `1.2401` edge `18.5742` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `128.5008` n `164` status `ready` deltaP `5.9451` edge `10.6777` maxDD `-0.3812`
- `market_context_high->equity_24h` score `5.4374` n `84` status `ready` deltaP `28.2738` edge `0.5064` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.3518` n `74` status `ready` deltaP `-3.8072` edge `0.3323` maxDD `-1.2083`
- `market_context_high->crypto_major_24h` score `2.7027` n `84` status `ready` deltaP `12.1528` edge `0.2334` maxDD `-4.4687`
- `market_context_high->index_24h` score `2.6907` n `84` status `ready` deltaP `33.6061` edge `0.0407` maxDD `-1.2412`
- `market_context_high->crypto_alt_24h` score `1.7007` n `84` status `ready` deltaP `10.5407` edge `0.3031` maxDD `-12.865`
- `market_context_high->metal_24h` score `1.3641` n `84` status `ready` deltaP `15.3274` edge `0.0855` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.0538` n `74` status `ready` deltaP `19.1002` edge `0.0037` maxDD `-0.4576`
- `risk_on_high->unknown_1h` score `0.9107` n `50` status `ready` deltaP `3.8144` edge `0.0733` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.9107` n `50` status `ready` deltaP `3.8144` edge `0.0733` maxDD `-1.1601`
- `news_risk_high->metal_24h` score `0.8423` n `74` status `ready` deltaP `22.2128` edge `-0.0368` maxDD `-0.2877`
- `market_context_high->equity_4h` score `0.8376` n `164` status `ready` deltaP `12.1952` edge `0.0968` maxDD `-5.9976`
- `news_risk_high->fx_4h` score `0.6735` n `74` status `ready` deltaP `16.6735` edge `0.0029` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6461` n `74` status `ready` deltaP `11.709` edge `0.0016` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.4475` n `164` status `ready` deltaP `10.8232` edge `0.0118` maxDD `-0.7333`
- `risk_on_high->fx_4h` score `0.1661` n `38` status `ready` deltaP `10.9836` edge `0.0015` maxDD `-0.2748`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
