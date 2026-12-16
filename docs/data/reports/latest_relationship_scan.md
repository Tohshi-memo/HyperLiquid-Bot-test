# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T17:37:27.613053+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9159`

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

- `news_risk_high->unknown_4h` score `786.1491` n `39` status `ready` deltaP `3.7406` edge `65.4947` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `233.7595` n `33` status `ready` deltaP `8.4026` edge `19.4302` maxDD `-0.1676`
- `market_context_high->unknown_1h` score `196.8621` n `33` status `ready` deltaP `2.9623` edge `16.4046` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `95.6907` n `39` status `ready` deltaP `-2.8312` edge `8.0028` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.5914` n `39` status `ready` deltaP `40.812` edge `0.3428` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0697` n `33` status `ready` deltaP `28.1165` edge `0.0914` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0592` n `39` status `ready` deltaP `24.0815` edge `0.0452` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5717` n `33` status `ready` deltaP `21.1059` edge `0.1011` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.173` n `39` status `ready` deltaP `18.9259` edge `0.0062` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1453` n `33` status `ready` deltaP `19.6607` edge `0.0382` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0014` n `33` status `ready` deltaP `15.923` edge `0.0516` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.7011` n `39` status `ready` deltaP `13.8798` edge `0.0305` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4999` n `39` status `ready` deltaP `11.8187` edge `0.011` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2118` n `33` status `ready` deltaP `2.114` edge `0.0427` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.1308` n `33` status `ready` deltaP `10.3012` edge `-0.0052` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.2557` n `33` status `ready` deltaP `1.3291` edge `0.0114` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.2886` n `39` status `ready` deltaP `12.9925` edge `0.0535` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4424` n `39` status `ready` deltaP `-5.9804` edge `0.0059` maxDD `-0.1536`
- `market_context_high->equity_4h` score `-0.4969` n `33` status `ready` deltaP `-12.5508` edge `0.097` maxDD `-1.4961`
- `market_context_high->index_1h` score `-0.5377` n `33` status `ready` deltaP `-2.4497` edge `0.0028` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
