# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T14:22:37.239822+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8220`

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

- `market_context_high->unknown_4h` score `267.0012` n `116` status `ready` deltaP `0.7149` edge `22.252` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.573` n `116` status `ready` deltaP `29.7594` edge `0.1917` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2814` n `116` status `ready` deltaP `9.4828` edge `0.0012` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1518` n `116` status `ready` deltaP `8.074` edge `-0.0023` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2745` n `116` status `ready` deltaP `16.966` edge `0.0314` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6669` n `116` status `ready` deltaP `-3.4431` edge `-0.0064` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.735` n `116` status `ready` deltaP `-5.3892` edge `-0.0071` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8411` n `116` status `ready` deltaP `-0.449` edge `-0.0144` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.087` n `116` status `ready` deltaP `-8.1664` edge `-0.0222` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.1801` n `116` status `ready` deltaP `8.3736` edge `0.27` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.5117` n `116` status `ready` deltaP `-4.3723` edge `-0.0716` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.6378` n `116` status `ready` deltaP `-13.2885` edge `0.0132` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7393` n `116` status `ready` deltaP `-5.095` edge `0.0098` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.198` n `116` status `ready` deltaP `-14.324` edge `-0.0115` maxDD `-0.984`
- `market_context_high->equity_24h` score `-2.8679` n `116` status `ready` deltaP `3.3705` edge `-0.2418` maxDD `-0.2397`
- `market_context_high->equity_4h` score `-2.9112` n `116` status `ready` deltaP `-5.0935` edge `-0.1356` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9764` n `116` status `ready` deltaP `-10.0816` edge `-0.0589` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1466` n `116` status `ready` deltaP `-15.6329` edge `-0.0648` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5868` n `116` status `ready` deltaP `-0.0778` edge `-0.1985` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.1467` n `116` status `ready` deltaP `-7.3591` edge `-0.0706` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
