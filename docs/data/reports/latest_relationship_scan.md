# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T08:37:26.349789+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8746`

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

- `market_context_high->unknown_4h` score `200.2272` n `116` status `ready` deltaP `0.7149` edge `16.6875` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8718` n `116` status `ready` deltaP `29.7594` edge `0.2166` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2977` n `116` status `ready` deltaP `9.7822` edge `0.0013` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1615` n `116` status `ready` deltaP `7.7691` edge `-0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3105` n `116` status `ready` deltaP `16.6188` edge `0.0291` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6478` n `116` status `ready` deltaP `-4.0419` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7315` n `116` status `ready` deltaP `-4.1916` edge `-0.0097` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9188` n `116` status `ready` deltaP `-5.9209` edge `-0.0156` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1932` n `116` status `ready` deltaP `-2.7059` edge `-0.0287` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.2501` n `116` status `ready` deltaP `7.6114` edge `0.2661` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3044` n `116` status `ready` deltaP `-3.1747` edge `-0.053` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6957` n `116` status `ready` deltaP `-5.095` edge `0.0154` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7375` n `116` status `ready` deltaP `-14.0507` edge `0.0055` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0979` n `116` status `ready` deltaP `-13.1045` edge `-0.0068` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.5171` n `116` status `ready` deltaP `-3.874` edge `-0.0932` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.6771` n `116` status `ready` deltaP `-12.5841` edge `-0.046` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7754` n `116` status `ready` deltaP `-8.4349` edge `-0.0441` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.2076` n `116` status `ready` deltaP `-3.2028` edge `-0.2294` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.2105` n `116` status `ready` deltaP `0.5927` edge `-0.4185` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8517` n `116` status `ready` deltaP `-5.2249` edge `-0.047` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
