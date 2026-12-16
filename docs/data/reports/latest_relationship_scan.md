# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T13:52:28.324196+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9077`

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

- `news_risk_high->unknown_4h` score `783.8525` n `39` status `ready` deltaP `2.9784` edge `65.3084` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `195.7103` n `33` status `ready` deltaP `1.615` edge `16.3176` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `78.3459` n `39` status `ready` deltaP `-2.8312` edge `6.5574` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.716` n `39` status `ready` deltaP `41.3328` edge `0.3553` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9366` n `33` status `ready` deltaP `27.8171` edge `0.0823` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0144` n `39` status `ready` deltaP `23.7766` edge `0.0435` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1974` n `39` status `ready` deltaP `19.2308` edge `0.0062` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1531` n `33` status `ready` deltaP `19.6607` edge `0.0392` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.849` n `39` status `ready` deltaP `15.4042` edge `0.0393` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5007` n `39` status `ready` deltaP `11.9684` edge `0.0101` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.1182` n `33` status `ready` deltaP `2.2637` edge `0.0339` maxDD `-0.798`
- `market_context_high->metal_1h` score `-0.2549` n `33` status `ready` deltaP `1.4788` edge `0.0105` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.4346` n `39` status `ready` deltaP `-5.9804` edge `0.0069` maxDD `-0.1536`
- `news_risk_high->crypto_major_4h` score `-0.4553` n `39` status `ready` deltaP `12.3828` edge `0.0362` maxDD `-10.1694`
- `market_context_high->index_1h` score `-0.5245` n `33` status `ready` deltaP `-2.1503` edge `0.0025` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.621` n `39` status `ready` deltaP `-6.2798` edge `0.0009` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.6986` n `39` status `ready` deltaP `-1.451` edge `-0.0006` maxDD `-0.1687`
- `market_context_high->crypto_major_1h` score `-0.9717` n `33` status `ready` deltaP `-1.3655` edge `-0.004` maxDD `-2.4297`
- `market_context_high->fx_1h` score `-1.0341` n `33` status `ready` deltaP `-4.8812` edge `-0.0076` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.6952` n `39` status `ready` deltaP `-5.6618` edge `-0.0313` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
