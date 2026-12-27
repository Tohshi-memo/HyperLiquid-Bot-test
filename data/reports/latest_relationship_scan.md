# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T17:07:30.229222+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13065`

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

- `news_risk_high->unknown_24h` score `905.2878` n `74` status `ready` deltaP `5.9028` edge `75.4013` maxDD `0.0`
- `market_context_high->unknown_4h` score `27.3947` n `137` status `ready` deltaP `4.8636` edge `2.2594` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.1773` n `61` status `ready` deltaP `24.0779` edge `0.759` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.108` n `61` status `ready` deltaP `33.3163` edge `0.612` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.4635` n `61` status `ready` deltaP `16.2084` edge `0.5901` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0294` n `61` status `ready` deltaP `36.9251` edge `0.0468` maxDD `-1.2412`
- `news_risk_high->unknown_1h` score `1.7281` n `74` status `ready` deltaP `-3.3581` edge `0.194` maxDD `-1.2083`
- `market_context_high->equity_4h` score `1.7262` n `137` status `ready` deltaP `18.6833` edge `0.1276` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.7237` n `61` status `ready` deltaP `17.2302` edge `0.1228` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.364` n `74` status `ready` deltaP `26.3795` edge `-0.0211` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9488` n `74` status `ready` deltaP `18.6429` edge `-0.002` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.9292` n `74` status `ready` deltaP `19.5699` edge `0.0049` maxDD `-0.3012`
- `market_context_high->metal_4h` score `0.7407` n `137` status `ready` deltaP `16.0685` edge `0.0171` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6074` n `137` status `ready` deltaP `12.4922` edge `0.014` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5078` n `149` status `ready` deltaP `14.4818` edge `0.0078` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.1103` n `149` status `ready` deltaP `11.8173` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0449` n `74` status `ready` deltaP `4.8228` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.166` n `137` status `ready` deltaP `5.964` edge `0.0744` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.2087` n `61` status `ready` deltaP `5.8145` edge `0.0059` maxDD `-1.0474`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
