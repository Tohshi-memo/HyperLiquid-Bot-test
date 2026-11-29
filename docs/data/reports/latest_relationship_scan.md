# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T11:07:26.295496+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9023`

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

- `market_context_high->equity_24h` score `1.15` n `53` status `ready` deltaP `11.0391` edge `0.0419` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.3037` n `53` status `ready` deltaP `11.8351` edge `0.0004` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2693` n `84` status `ready` deltaP `8.3333` edge `0.0011` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.2637` n `53` status `ready` deltaP `28.2856` edge `0.0009` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.0973` n `72` status `ready` deltaP `6.0298` edge `0.0075` maxDD `-0.1673`
- `market_context_high->index_24h` score `0.0258` n `53` status `ready` deltaP `8.7821` edge `-0.0037` maxDD `-0.2158`
- `market_context_high->metal_24h` score `-0.0967` n `53` status `ready` deltaP `10.0432` edge `-0.0195` maxDD `-0.7879`
- `market_context_high->commodity_1h` score `-0.4195` n `84` status `ready` deltaP `-1.9319` edge `0.0062` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.4219` n `72` status `ready` deltaP `4.0143` edge `0.0103` maxDD `-0.4441`
- `market_context_high->metal_1h` score `-0.4407` n `84` status `ready` deltaP `0.1568` edge `-0.0017` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.7164` n `84` status `ready` deltaP `-5.211` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.1317` n `84` status `ready` deltaP `-1.9532` edge `-0.039` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1331` n `72` status `ready` deltaP `-17.8015` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.4749` n `84` status `ready` deltaP `-7.7345` edge `-0.0669` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-3.4871` n `72` status `ready` deltaP `-15.7182` edge `-0.1386` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0249` n `72` status `ready` deltaP `-21.1212` edge `-0.0198` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.6693` n `84` status `ready` deltaP `-11.5769` edge `-0.1389` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.4835` n `72` status `ready` deltaP `-7.8083` edge `-0.2044` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.2619` n `72` status `ready` deltaP `-27.8624` edge `-0.5766` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-22.9924` n `53` status `ready` deltaP `-36.0981` edge `-0.7683` maxDD `-57.2332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
