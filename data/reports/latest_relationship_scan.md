# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T00:52:26.494405+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `721.1734` n `39` status `ready` deltaP `-0.3752` edge `60.1075` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `546.8601` n `52` status `ready` deltaP `2.9514` edge `45.552` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.5329` n `57` status `ready` deltaP `5.5627` edge `18.1845` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `71.6217` n `57` status `ready` deltaP `4.1444` edge `5.9479` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.5176` n `52` status `ready` deltaP `28.8194` edge `1.101` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.3235` n `52` status `ready` deltaP `32.0513` edge `1.006` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.6975` n `52` status `ready` deltaP `14.2094` edge `0.6267` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.0465` n `57` status `ready` deltaP `13.3076` edge `0.2516` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.8381` n `52` status `ready` deltaP `19.5646` edge `0.1531` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.2506` n `52` status `ready` deltaP `20.7131` edge `0.0882` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0426` n `57` status `ready` deltaP `7.5124` edge `0.4773` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6832` n `57` status `ready` deltaP `16.0569` edge `0.058` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5935` n `39` status `ready` deltaP `21.1851` edge `0.0257` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4915` n `57` status `ready` deltaP `12.7928` edge `0.0816` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4125` n `57` status `ready` deltaP `19.7208` edge `0.0174` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1828` n `39` status `ready` deltaP `19.0627` edge `0.0577` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0617` n `52` status `ready` deltaP `22.7698` edge `0.0215` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8396` n `39` status `ready` deltaP `15.2674` edge `0.0028` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.624` n `57` status `ready` deltaP `3.7452` edge `0.1229` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.3949` n `57` status `ready` deltaP `13.7751` edge `0.0008` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
