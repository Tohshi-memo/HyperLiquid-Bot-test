# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T03:22:39.688806+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4285`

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

- `market_context_high->unknown_4h` score `968.1899` n `51` status `ready` deltaP `3.6585` edge `80.6581` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.6434` n `51` status `ready` deltaP `3.7131` edge `19.2875` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.3164` n `51` status `ready` deltaP `69.9653` edge `5.2266` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6251` n `51` status `ready` deltaP `65.1042` edge `4.4514` maxDD `0.0`
- `market_context_high->equity_24h` score `28.2736` n `51` status `ready` deltaP `38.1944` edge `2.1015` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.2717` n `51` status `ready` deltaP `49.7998` edge `1.7493` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.9294` n `51` status `ready` deltaP `43.9862` edge `1.342` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0999` n `51` status `ready` deltaP `36.2327` edge `0.4613` maxDD `-1.229`
- `market_context_high->index_24h` score `6.3237` n `51` status `ready` deltaP `41.6667` edge `0.2492` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0304` n `51` status `ready` deltaP `39.4914` edge `0.6022` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `4.3556` n `45` status `ready` deltaP `25.1626` edge `0.6257` maxDD `-14.8033`
- `news_risk_high->crypto_major_1h` score `2.9263` n `57` status `ready` deltaP `12.9845` edge `0.2857` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7403` n `45` status `ready` deltaP `33.1132` edge `0.0259` maxDD `-0.1304`
- `news_risk_high->crypto_major_4h` score `2.7294` n `45` status `ready` deltaP `15.1593` edge `0.5194` maxDD `-17.6435`
- `market_context_high->index_4h` score `2.1637` n `51` status `ready` deltaP `21.8974` edge `0.062` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8257` n `51` status `ready` deltaP `9.9918` edge `0.2878` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4013` n `51` status `ready` deltaP `6.9831` edge `0.2296` maxDD `-5.387`
- `news_risk_high->commodity_4h` score `0.6589` n `45` status `ready` deltaP `19.2344` edge `0.0148` maxDD `-0.6844`
- `news_risk_high->crypto_alt_1h` score `0.6319` n `57` status `ready` deltaP `1.4103` edge `0.1846` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.3239` n `57` status `ready` deltaP `7.0806` edge `0.0067` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
