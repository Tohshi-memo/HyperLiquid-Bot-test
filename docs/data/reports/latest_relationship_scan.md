# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T10:07:33.627990+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6813`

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

- `market_context_high->unknown_4h` score `260.9955` n `116` status `ready` deltaP `1.0198` edge `21.7495` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1044` n `116` status `ready` deltaP `17.5108` edge `1.555` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5299` n `116` status `ready` deltaP `37.7455` edge `0.2182` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2495` n `116` status `ready` deltaP `10.8358` edge `0.2182` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `2.0449` n `116` status `ready` deltaP `17.3675` edge `0.6235` maxDD `-24.836`
- `market_context_high->index_24h` score `0.5051` n `116` status `ready` deltaP `8.5788` edge `0.0376` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4955` n `116` status `ready` deltaP `13.375` edge `0.0027` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1202` n `116` status `ready` deltaP `21.8272` edge `0.0496` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.044` n `116` status `ready` deltaP `10.9703` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2861` n `116` status `ready` deltaP `2.6946` edge `0.0015` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5849` n `116` status `ready` deltaP `2.39` edge `0.1079` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5948` n `116` status `ready` deltaP `-3.5928` edge `-0.0011` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7707` n `116` status `ready` deltaP `-4.5736` edge `-0.0056` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8784` n `116` status `ready` deltaP `-2.4653` edge `0.0384` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9705` n `116` status `ready` deltaP `-2.6894` edge `-0.0137` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0375` n `116` status `ready` deltaP `-1.2826` edge `0.0787` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8775` n `116` status `ready` deltaP `-11.5801` edge `0.0113` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1049` n `116` status `ready` deltaP `-4.8421` edge `0.0179` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.2177` n `116` status `ready` deltaP `-12.7366` edge `-0.0067` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1017` n `116` status `ready` deltaP `0.6166` edge `-0.1627` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
