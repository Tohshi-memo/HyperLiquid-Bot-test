# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T14:37:38.975470+00:00`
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

- `news_risk_high->unknown_24h` score `925.2725` n `74` status `ready` deltaP `6.7708` edge `77.0609` maxDD `0.0`
- `market_context_high->unknown_4h` score `46.5107` n `127` status `ready` deltaP `4.8036` edge `3.8528` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `10.5491` n `54` status `ready` deltaP `26.6204` edge `0.9397` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `8.6549` n `54` status `ready` deltaP `16.4352` edge `0.7712` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2706` n `54` status `ready` deltaP `32.3495` edge `0.632` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.0622` n `74` status `ready` deltaP `-3.8072` edge `0.3915` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.8839` n `54` status `ready` deltaP `34.8959` edge `0.0482` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8672` n `54` status `ready` deltaP `16.2037` edge `0.1416` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7263` n `127` status `ready` deltaP `17.9939` edge `0.1322` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.5617` n `74` status `ready` deltaP `28.1156` edge `-0.0162` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0024` n `74` status `ready` deltaP `19.2526` edge `-0.0016` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8025` n `74` status `ready` deltaP `18.0455` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6868` n `74` status `ready` deltaP `12.1581` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6285` n `127` status `ready` deltaP `14.6665` edge `0.0171` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5257` n `127` status `ready` deltaP `11.3657` edge `0.0147` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5021` n `139` status `ready` deltaP `14.395` edge `0.0079` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.2326` n `54` status `ready` deltaP `13.2523` edge `0.0129` maxDD `-1.0474`
- `market_context_high->crypto_alt_4h` score `0.1419` n `127` status `ready` deltaP `7.6075` edge `0.0891` maxDD `-6.2396`
- `market_context_high->index_1h` score `0.135` n `139` status `ready` deltaP `12.1408` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0792` n `74` status `ready` deltaP `5.4216` edge `-0.0024` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
