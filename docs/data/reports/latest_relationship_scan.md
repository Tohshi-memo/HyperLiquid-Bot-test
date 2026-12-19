# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T20:22:34.405213+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9237`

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

- `news_risk_high->unknown_4h` score `776.2826` n `46` status `ready` deltaP `8.5698` edge `64.6403` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `227.9915` n `39` status `ready` deltaP `-1.6159` edge `19.0198` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5402` n `46` status `ready` deltaP `8.9625` edge `4.0857` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `13.9166` n `47` status `ready` deltaP `9.24` edge `1.1173` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2771` n `46` status `ready` deltaP `20.4069` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0925` n `39` status `ready` deltaP `26.055` edge `-0.0074` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7316` n `46` status `ready` deltaP `12.5944` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.627` n `35` status `ready` deltaP `2.7613` edge `0.0578` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3723` n `46` status `ready` deltaP `9.0403` edge `0.0091` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `0.2944` n `47` status `ready` deltaP `6.6983` edge `0.0182` maxDD `-0.3427`
- `news_risk_high->commodity_4h` score `0.2648` n `46` status `ready` deltaP `11.5191` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->fx_4h` score `-0.046` n `35` status `ready` deltaP `6.4939` edge `-0.0023` maxDD `-0.4183`
- `market_context_high->equity_4h` score `-0.4305` n `35` status `ready` deltaP `-10.0784` edge `0.097` maxDD `-2.1334`
- `market_context_high->fx_1h` score `-0.4448` n `47` status `ready` deltaP `-0.6147` edge `-0.0065` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6164` n `46` status `ready` deltaP `-6.0726` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.9695` n `35` status `ready` deltaP `-10.9539` edge `0.0144` maxDD `-0.2533`
- `market_context_high->crypto_alt_1h` score `-1.1839` n `47` status `ready` deltaP `7.2971` edge `-0.0762` maxDD `-3.3549`
- `market_context_high->metal_1h` score `-1.2263` n `47` status `ready` deltaP `-7.8959` edge `-0.0089` maxDD `-0.5858`
- `news_risk_high->index_1h` score `-1.6297` n `46` status `ready` deltaP `-12.1388` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.7373` n `47` status `ready` deltaP `-13.0176` edge `-0.0082` maxDD `-0.3165`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
