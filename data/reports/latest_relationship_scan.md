# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T07:26:06.111509+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7332`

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

- `market_context_high->unknown_4h` score `215.4557` n `116` status `ready` deltaP `0.2576` edge `17.9596` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1567` n `116` status `ready` deltaP `17.5108` edge `1.5617` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5623` n `116` status `ready` deltaP `37.7455` edge `0.2209` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.8581` n `116` status `ready` deltaP `10.4885` edge `0.1879` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.8528` n `116` status `ready` deltaP `17.0626` edge `0.6009` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5041` n `116` status `ready` deltaP `13.5247` edge `0.0028` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.3232` n `116` status `ready` deltaP `7.1899` edge `0.0317` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1484` n `116` status `ready` deltaP `22.1744` edge `0.0509` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0835` n `116` status `ready` deltaP `11.5801` edge `0.0045` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3001` n `116` status `ready` deltaP `2.5449` edge `0.0007` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5956` n `116` status `ready` deltaP `-3.5928` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7003` n `116` status `ready` deltaP `1.6415` edge `0.0981` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.759` n `116` status `ready` deltaP `-4.4239` edge `-0.0051` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8651` n `116` status `ready` deltaP `-2.4653` edge `0.0401` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9892` n `116` status `ready` deltaP `-2.6894` edge `-0.0161` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0693` n `116` status `ready` deltaP `-1.1301` edge `0.0736` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8781` n `116` status `ready` deltaP `-11.4277` edge `0.0102` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1657` n `116` status `ready` deltaP `-5.2912` edge `0.0131` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.2043` n `116` status `ready` deltaP `-12.5841` edge `-0.0066` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1881` n `116` status `ready` deltaP `0.6166` edge `-0.1699` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
