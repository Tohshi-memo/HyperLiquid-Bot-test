# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T08:22:28.405941+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `774.5837` n `39` status `ready` deltaP `2.0638` edge `64.5421` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `646.2121` n `31` status `ready` deltaP `4.8611` edge `53.8186` maxDD `0.0`
- `market_context_high->unknown_4h` score `355.3517` n `31` status `ready` deltaP `9.7561` edge `29.5476` maxDD `0.0`
- `market_context_high->unknown_1h` score `232.1114` n `31` status `ready` deltaP `2.8154` edge `19.3309` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `62.1651` n `39` status `ready` deltaP `-2.8312` edge `5.209` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `10.2909` n `31` status `ready` deltaP `31.7316` edge `1.1738` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.7126` n `31` status `ready` deltaP `37.1696` edge `0.955` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.1822` n `31` status `ready` deltaP `25.1064` edge `0.9599` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9309` n `39` status `ready` deltaP `43.5898` edge `0.3678` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9109` n `31` status `ready` deltaP `40.7146` edge `0.1263` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.7934` n `31` status `ready` deltaP `34.4086` edge `0.2127` maxDD `-4.3835`
- `market_context_high->metal_24h` score `2.0404` n `31` status `ready` deltaP `17.8147` edge `0.1846` maxDD `-1.6753`
- `market_context_high->fx_4h` score `1.7119` n `31` status `ready` deltaP `22.974` edge `0.0108` maxDD `-0.0372`
- `news_risk_high->metal_4h` score `1.6763` n `39` status `ready` deltaP `21.1851` edge `0.0326` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2138` n `31` status `ready` deltaP `22.5323` edge `0.046` maxDD `-1.9143`
- `market_context_high->metal_4h` score `1.1826` n `31` status `ready` deltaP `17.1321` edge `0.059` maxDD `-0.0615`
- `news_risk_high->fx_4h` score `1.0807` n `39` status `ready` deltaP `18.0113` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8481` n `39` status `ready` deltaP `15.2518` edge `0.0402` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4353` n `39` status `ready` deltaP `11.0702` edge `0.0077` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.39` n `31` status `ready` deltaP `9.0782` edge `0.0048` maxDD `-0.2923`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
