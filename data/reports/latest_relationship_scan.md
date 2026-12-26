# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T13:51:22.148490+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12562`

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

- `news_risk_high->unknown_24h` score `1075.097` n `31` status `ready` deltaP `10.052` edge `89.5244` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.861` n `74` status `ready` deltaP `-3.8072` edge `1.7914` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7987` n `31` status `ready` deltaP `43.9146` edge `0.1132` maxDD `-0.1522`
- `news_risk_high->metal_24h` score `3.3253` n `31` status `ready` deltaP `43.5009` edge `-0.0129` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5471` n `31` status `ready` deltaP `32.2916` edge `0.0223` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.6905` n `65` status `ready` deltaP `19.8828` edge `-0.0008` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5647` n `74` status `ready` deltaP `10.6611` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.193` n `65` status `ready` deltaP `11.9958` edge `0.0027` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `7.3677` edge `-0.0021` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.1875` n `137` status `ready` deltaP `5.5447` edge `0.0552` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2547` n `74` status `ready` deltaP `-0.6069` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2905` n `74` status `ready` deltaP `4.8026` edge `0.0293` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3103` n `137` status `ready` deltaP `4.9511` edge `0.0059` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.3135` n `137` status `ready` deltaP `10.997` edge `0.0295` maxDD `-1.4404`
- `market_context_high->index_1h` score `-0.5068` n `137` status `ready` deltaP `1.0009` edge `0.0007` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5383` n `137` status `ready` deltaP `9.5113` edge `-0.0015` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6229` n `137` status `ready` deltaP `0.2153` edge `-0.0022` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.6816` n `74` status `ready` deltaP `1.6589` edge `-0.0034` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.9035` n `137` status `ready` deltaP `-2.5547` edge `0.0089` maxDD `-0.9491`
- `news_risk_high->commodity_4h` score `-0.9422` n `65` status `ready` deltaP `-5.4691` edge `0.0038` maxDD `-1.3843`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
