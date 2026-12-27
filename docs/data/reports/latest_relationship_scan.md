# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T11:37:42.647053+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11542`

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

- `news_risk_high->unknown_24h` score `961.8653` n `72` status `ready` deltaP `6.7708` edge `80.1103` maxDD `0.0`
- `market_context_high->unknown_4h` score `71.0971` n `115` status `ready` deltaP `4.0641` edge `5.9066` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `11.8531` n `52` status `ready` deltaP `27.4706` edge `1.0427` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `9.9577` n `52` status `ready` deltaP `17.0005` edge `0.876` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.1755` n `52` status `ready` deltaP `31.851` edge `0.6274` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2698` n `74` status `ready` deltaP `-3.9569` edge `0.4098` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.786` n `52` status `ready` deltaP `33.8675` edge `0.0469` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.1966` n `115` status `ready` deltaP `21.2036` edge `0.15` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0486` n `52` status `ready` deltaP `17.3611` edge `0.149` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.7193` n `72` status `ready` deltaP `29.8611` edge `-0.0147` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0779` n `74` status `ready` deltaP `20.1672` edge `-0.0014` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.6961` n `115` status `ready` deltaP `10.3499` edge `0.117` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5835` n `115` status `ready` deltaP `11.9088` edge `0.0159` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.4969` n `115` status `ready` deltaP `12.7054` edge `0.0192` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.483` n `127` status `ready` deltaP `14.0518` edge `0.0086` maxDD `-0.9622`
- `market_context_high->fx_24h` score `0.4347` n `52` status `ready` deltaP `16.6133` edge `0.0164` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.349` n `127` status `ready` deltaP `14.7555` edge `0.0023` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
