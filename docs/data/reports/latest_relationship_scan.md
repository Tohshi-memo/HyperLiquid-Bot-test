# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T15:07:29.997859+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12416`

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

- `news_risk_high->unknown_24h` score `925.1254` n `74` status `ready` deltaP `6.5972` edge `77.0498` maxDD `0.0`
- `market_context_high->unknown_4h` score `40.2999` n `129` status `ready` deltaP `4.9135` edge `3.3345` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `9.7649` n `56` status `ready` deltaP `25.3224` edge `0.883` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `8.01` n `56` status `ready` deltaP `17.0139` edge `0.7136` maxDD `-9.7624`
- `market_context_high->equity_24h` score `7.2669` n `56` status `ready` deltaP `32.8125` edge `0.6286` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.1726` n `74` status `ready` deltaP `-3.8072` edge `0.4007` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.9263` n `56` status `ready` deltaP `35.5158` edge `0.0476` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8374` n `56` status `ready` deltaP `16.7163` edge `0.1357` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7156` n `129` status `ready` deltaP `18.0552` edge `0.1309` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.5231` n `74` status `ready` deltaP `27.7684` edge `-0.0171` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9768` n `74` status `ready` deltaP `18.9477` edge `-0.0017` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.828` n `74` status `ready` deltaP `18.3503` edge `0.0046` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.712` n `74` status `ready` deltaP `12.4575` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6347` n `129` status `ready` deltaP `14.7889` edge `0.0168` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.5112` n `141` status `ready` deltaP `14.5242` edge `0.0078` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.493` n `129` status `ready` deltaP `10.9874` edge `0.0145` maxDD `-0.7333`
- `market_context_high->index_1h` score `0.1547` n `141` status `ready` deltaP `12.3721` edge `0.002` maxDD `-0.7271`
- `market_context_high->fx_24h` score `0.0966` n `56` status `ready` deltaP `10.9375` edge `0.0109` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.0628` n `74` status `ready` deltaP `5.1222` edge `-0.0025` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.0173` n `129` status `ready` deltaP `6.7286` edge `0.0817` maxDD `-6.2396`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
