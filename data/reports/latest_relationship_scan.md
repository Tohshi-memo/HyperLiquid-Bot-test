# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T01:37:28.944970+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `343.1793` n `108` status `ready` deltaP `1.8066` edge `28.5929` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `10.3423` n `108` status `ready` deltaP `19.7338` edge `2.0368` maxDD `-52.0602`
- `market_context_high->equity_24h` score `9.0908` n `108` status `ready` deltaP `19.0972` edge `0.6499` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.7178` n `108` status `ready` deltaP `40.625` edge `0.298` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `4.3504` n `108` status `ready` deltaP `20.201` edge `0.8507` maxDD `-22.5442`
- `market_context_high->index_24h` score `2.5948` n `108` status `ready` deltaP `21.1227` edge `0.0929` maxDD `-0.0656`
- `market_context_high->fx_1h` score `0.4161` n `108` status `ready` deltaP `11.9539` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1858` n `108` status `ready` deltaP `16.7824` edge `0.044` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.2163` n `108` status `ready` deltaP `6.4137` edge `0.0005` maxDD `-1.3462`
- `market_context_high->crypto_major_1h` score `-0.2784` n `108` status `ready` deltaP `1.63` edge `0.1487` maxDD `-12.9543`
- `market_context_high->commodity_1h` score `-0.2938` n `108` status `ready` deltaP `2.5172` edge `0.0017` maxDD `-1.1581`
- `market_context_high->equity_4h` score `-0.607` n `108` status `ready` deltaP `-0.2484` edge `0.1243` maxDD `-6.7042`
- `market_context_high->index_1h` score `-0.659` n `108` status `ready` deltaP `-5.0233` edge `0.0002` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8397` n `108` status `ready` deltaP `-2.456` edge `0.0433` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9218` n `108` status `ready` deltaP `-2.9385` edge `-0.0058` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-1.0226` n `108` status `ready` deltaP `-8.1282` edge `-0.0142` maxDD `-1.0176`
- `market_context_high->crypto_alt_4h` score `-1.1215` n `108` status `ready` deltaP `8.5253` edge `0.492` maxDD `-44.0763`
- `market_context_high->crypto_alt_1h` score `-1.4049` n `108` status `ready` deltaP `-2.9996` edge `0.0863` maxDD `-16.0472`
- `market_context_high->index_4h` score `-1.714` n `108` status `ready` deltaP `-10.7272` edge `0.0177` maxDD `-0.9409`
- `market_context_high->metal_4h` score `-2.838` n `108` status `ready` deltaP `-15.8254` edge `-0.0378` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
