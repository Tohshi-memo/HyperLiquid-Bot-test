# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T13:37:25.247711+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8788`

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

- `news_risk_high->unknown_4h` score `782.7185` n `39` status `ready` deltaP `2.9784` edge `65.2139` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `207.1204` n `32` status `ready` deltaP `1.1415` edge `17.2716` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `77.6043` n `39` status `ready` deltaP `-2.8312` edge `6.4956` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7215` n `39` status `ready` deltaP `41.3328` edge `0.356` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8912` n `32` status `ready` deltaP `27.1145` edge `0.0832` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0278` n `39` status `ready` deltaP `23.929` edge `0.0436` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1974` n `39` status `ready` deltaP `19.2308` edge `0.0062` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0217` n `32` status `ready` deltaP `18.619` edge `0.0293` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.8632` n `39` status `ready` deltaP `15.5566` edge `0.0401` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4921` n `39` status `ready` deltaP `11.8187` edge `0.01` maxDD `-0.056`
- `market_context_high->equity_1h` score `-0.0462` n `32` status `ready` deltaP `0.7485` edge `0.0303` maxDD `-0.798`
- `market_context_high->metal_1h` score `-0.1675` n `32` status `ready` deltaP `2.8443` edge `0.0126` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.4346` n `39` status `ready` deltaP `-5.9804` edge `0.0069` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.4561` n `32` status `ready` deltaP `-0.8795` edge `0.0028` maxDD `-0.0993`
- `news_risk_high->crypto_major_4h` score `-0.4576` n `39` status `ready` deltaP `12.3828` edge `0.0359` maxDD `-10.1694`
- `news_risk_high->fx_1h` score `-0.6202` n `39` status `ready` deltaP `-6.2798` edge `0.001` maxDD `-0.0917`
- `market_context_high->crypto_major_1h` score `-0.6549` n `32` status `ready` deltaP `0.1497` edge `0.0123` maxDD `-2.4297`
- `news_risk_high->index_1h` score `-0.713` n `39` status `ready` deltaP `-1.6007` edge `-0.0008` maxDD `-0.1687`
- `market_context_high->fx_1h` score `-1.1948` n `32` status `ready` deltaP `-6.6804` edge `-0.009` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.7216` n `39` status `ready` deltaP `-5.6618` edge `-0.0335` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
