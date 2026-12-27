# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T14:22:28.092754+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12334`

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

- `news_risk_high->unknown_24h` score `926.3441` n `74` status `ready` deltaP `6.7708` edge `77.1502` maxDD `0.0`
- `market_context_high->unknown_4h` score `49.5386` n `126` status `ready` deltaP `4.7473` edge `4.1055` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `10.8362` n `53` status `ready` deltaP `26.4446` edge `0.9648` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `8.9656` n `53` status `ready` deltaP `16.1196` edge `0.7992` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2715` n `53` status `ready` deltaP `32.105` edge `0.6337` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.0958` n `74` status `ready` deltaP `-3.8072` edge `0.3943` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.8527` n `53` status `ready` deltaP `34.4766` edge `0.0484` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8783` n `53` status `ready` deltaP `15.9231` edge `0.1444` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7916` n `126` status `ready` deltaP `18.6` edge `0.1336` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.578` n `74` status `ready` deltaP `28.2892` edge `-0.016` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0158` n `74` status `ready` deltaP `19.405` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7903` n `74` status `ready` deltaP `17.893` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6868` n `74` status `ready` deltaP `12.1581` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6268` n `126` status `ready` deltaP `14.6002` edge `0.0174` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5557` n `126` status `ready` deltaP `11.7257` edge `0.0148` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.4857` n `138` status `ready` deltaP `14.176` edge `0.008` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.3048` n `53` status `ready` deltaP `14.4752` edge `0.014` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `0.2055` n `126` status `ready` deltaP `8.0575` edge `0.0914` maxDD `-6.2396`
- `market_context_high->index_1h` score `0.1253` n `138` status `ready` deltaP `12.0194` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0792` n `74` status `ready` deltaP `5.4216` edge `-0.0024` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
