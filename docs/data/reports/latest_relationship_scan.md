# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T20:37:29.824189+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9078`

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

- `market_context_high->equity_24h` score `2.8132` n `69` status `ready` deltaP `16.2893` edge `0.1455` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.0674` n `69` status `ready` deltaP `29.0987` edge `0.0276` maxDD `-5.4464`
- `market_context_high->fx_24h` score `0.6856` n `69` status `ready` deltaP `15.7307` edge `0.0117` maxDD `-0.6277`
- `market_context_high->index_24h` score `0.5776` n `69` status `ready` deltaP `13.6851` edge `0.0096` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3794` n `84` status `ready` deltaP `10.422` edge `0.0013` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0572` n `84` status `ready` deltaP `5.829` edge `0.0055` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3561` n `84` status `ready` deltaP `1.6325` edge `-0.0007` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.4224` n `84` status `ready` deltaP `-2.0887` edge `0.0067` maxDD `-0.4213`
- `market_context_high->index_1h` score `-0.6463` n `84` status `ready` deltaP `-3.878` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.7674` n `69` status `ready` deltaP `4.6875` edge `-0.0249` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9257` n `84` status `ready` deltaP `-0.3339` edge `-0.0013` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2446` n `84` status `ready` deltaP `-3.7496` edge `-0.0415` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.2884` n `84` status `ready` deltaP `-23.9039` edge `0.0098` maxDD `-1.8395`
- `market_context_high->index_4h` score `-2.3289` n `84` status `ready` deltaP `-16.6013` edge `-0.0131` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.5465` n `84` status `ready` deltaP `-9.2315` edge `-0.0661` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-4.3563` n `84` status `ready` deltaP `-11.0772` edge `-0.0855` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.5459` n `84` status `ready` deltaP `-4.7692` edge `-0.0739` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.9534` n `84` status `ready` deltaP `-13.6727` edge `-0.1486` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.4965` n `84` status `ready` deltaP `-24.0273` edge `-0.4152` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-18.6605` n `69` status `ready` deltaP `-26.1776` edge `-0.3632` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
