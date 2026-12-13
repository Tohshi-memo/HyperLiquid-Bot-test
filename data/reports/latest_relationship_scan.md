# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T19:07:27.528358+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10486`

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

- `news_risk_high->unknown_4h` score `782.7461` n `31` status `ready` deltaP `-0.2016` edge `65.2374` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `477.1696` n `52` status `ready` deltaP `1.9097` edge `39.7514` maxDD `0.0`
- `market_context_high->unknown_4h` score `201.3272` n `57` status `ready` deltaP `4.4956` edge `16.7578` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `47.359` n `57` status `ready` deltaP `3.2462` edge `3.932` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.8196` n `52` status `ready` deltaP `32.4653` edge `1.1852` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9184` n `52` status `ready` deltaP `30.6624` edge `0.9815` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.7691` n `52` status `ready` deltaP `17.8552` edge `0.6917` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.2964` n `52` status `ready` deltaP `22.8633` edge `0.1693` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8789` n `57` status `ready` deltaP `12.6979` edge `0.2417` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.7309` n `52` status `ready` deltaP `24.7062` edge `0.1016` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.066` n `57` status `ready` deltaP `7.5124` edge `0.4803` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7452` n `57` status `ready` deltaP `16.6667` edge `0.0591` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6572` n `57` status `ready` deltaP `22.4647` edge `0.0195` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.5833` n `31` status `ready` deltaP `20.9677` edge `0.0263` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4364` n `57` status `ready` deltaP `12.3437` edge `0.08` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2602` n `52` status `ready` deltaP `26.242` edge `0.0238` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.033` n `31` status `ready` deltaP `15.0275` edge `0.0558` maxDD `-0.2174`
- `market_context_high->crypto_major_1h` score `0.6201` n `57` status `ready` deltaP `3.5955` edge `0.1234` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4968` n `57` status `ready` deltaP `14.823` edge `0.0023` maxDD `-1.4446`
- `news_risk_high->fx_4h` score `0.4393` n `31` status `ready` deltaP `13.2966` edge `0.0023` maxDD `-0.1029`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
