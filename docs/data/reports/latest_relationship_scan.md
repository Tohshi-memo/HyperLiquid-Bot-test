# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T01:37:31.909973+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->unknown_4h` score `10.1203` n `109` status `ready` deltaP `1.5188` edge `0.8399` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.5863` n `91` status `ready` deltaP `12.5076` edge `0.1518` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.8997` n `91` status `ready` deltaP `21.0718` edge `0.0176` maxDD `-2.9817`
- `market_context_high->index_24h` score `0.6111` n `91` status `ready` deltaP `9.9035` edge `0.0376` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3262` n `114` status `ready` deltaP `10.4186` edge `0.0007` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.4041` n `109` status `ready` deltaP `3.6572` edge `-0.0052` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5517` n `114` status `ready` deltaP `-2.6736` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7271` n `114` status `ready` deltaP `-4.0656` edge `-0.0034` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8475` n `114` status `ready` deltaP `-1.6467` edge `-0.0035` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.895` n `109` status `ready` deltaP `9.6107` edge `0.2983` maxDD `-24.836`
- `market_context_high->equity_1h` score `-0.9087` n `114` status `ready` deltaP `-1.4313` edge `-0.0139` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.0412` n `109` status `ready` deltaP `0.1622` edge `0.0691` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-1.0651` n `91` status `ready` deltaP `6.2232` edge `-0.0057` maxDD `-4.7876`
- `market_context_high->crypto_major_1h` score `-1.6048` n `114` status `ready` deltaP `-5.5836` edge `0.0303` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6238` n `109` status `ready` deltaP `-14.2202` edge `0.0212` maxDD `-1.0997`
- `market_context_high->metal_4h` score `-1.686` n `109` status `ready` deltaP `-6.5815` edge `-0.0097` maxDD `-1.6203`
- `market_context_high->index_4h` score `-1.7545` n `109` status `ready` deltaP `-8.5548` edge `0.0069` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.7142` n `114` status `ready` deltaP `-7.9814` edge `-0.0384` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.0736` n `91` status `ready` deltaP `-6.3415` edge `-0.1792` maxDD `-6.8056`
- `market_context_high->crypto_alt_4h` score `-6.8962` n `109` status `ready` deltaP `-4.1397` edge `-0.0572` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
