# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T19:07:46.530167+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13002`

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

- `news_risk_high->unknown_24h` score `880.7051` n `74` status `ready` deltaP `4.5139` edge `73.362` maxDD `0.0`
- `market_context_high->unknown_4h` score `80.4505` n `145` status `ready` deltaP `5.226` edge `6.6783` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `7.0386` n `65` status `ready` deltaP `23.8996` edge `0.6653` maxDD `-16.0462`
- `market_context_high->equity_24h` score `6.9294` n `65` status `ready` deltaP `33.1544` edge `0.5982` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `5.5051` n `65` status `ready` deltaP `16.3328` edge `0.5094` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0111` n `65` status `ready` deltaP `36.9204` edge `0.0453` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6131` n `65` status `ready` deltaP `17.1528` edge `0.1141` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.5686` n `145` status `ready` deltaP `17.478` edge `0.1225` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.2037` n `74` status `ready` deltaP `24.9906` edge `-0.0252` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9292` n `74` status `ready` deltaP `19.5699` edge `0.0049` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9074` n `74` status `ready` deltaP `18.1855` edge `-0.0024` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8253` n `145` status `ready` deltaP `17.0206` edge `0.0178` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6007` n `145` status `ready` deltaP `12.4684` edge `0.0136` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5641` n `157` status `ready` deltaP `15.1999` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0717` n `157` status `ready` deltaP `11.3343` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0371` n `74` status `ready` deltaP `4.6731` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.0652` n `145` status `ready` deltaP `6.6243` edge `0.0784` maxDD `-6.2396`
- `news_risk_high->index_1h` score `-0.3886` n `74` status `ready` deltaP `-3.1518` edge `-0.0016` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.409` n `74` status `ready` deltaP `3.9044` edge `0.0201` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
