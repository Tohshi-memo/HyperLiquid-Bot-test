# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T16:37:28.330595+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10422`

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

- `market_context_high->unknown_24h` score `548.6992` n `49` status `ready` deltaP `1.9097` edge `45.7122` maxDD `0.0`
- `market_context_high->unknown_4h` score `200.4596` n `57` status `ready` deltaP `4.4956` edge `16.6855` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `36.2831` n `57` status `ready` deltaP `3.0965` edge `3.01` maxDD `-0.231`
- `market_context_high->equity_24h` score `18.7873` n `49` status `ready` deltaP `34.2014` edge `1.3376` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.5033` n `49` status `ready` deltaP `36.3698` edge `1.0565` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `7.4823` n `49` status `ready` deltaP `19.3453` edge `0.7412` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.3928` n `49` status `ready` deltaP `22.5978` edge `0.1791` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.046` n `49` status `ready` deltaP `27.2499` edge `0.1109` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8521` n `57` status `ready` deltaP `12.393` edge `0.2415` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.085` n `57` status `ready` deltaP `7.8172` edge `0.4807` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7452` n `57` status `ready` deltaP `16.6667` edge `0.0591` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6462` n `57` status `ready` deltaP `22.3122` edge `0.0196` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5922` n `57` status `ready` deltaP `13.2419` edge `0.087` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.402` n `49` status `ready` deltaP `28.5501` edge `0.0266` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.7237` n `57` status `ready` deltaP `4.4937` edge `0.1307` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4836` n `57` status `ready` deltaP `14.6733` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.2857` n `33` status `ready` deltaP `8.474` edge `0.0057` maxDD `-0.0457`
- `news_risk_high->commodity_1h` score `0.1534` n `33` status `ready` deltaP `3.9874` edge `0.0148` maxDD `-0.0707`
- `market_context_high->fx_1h` score `0.0125` n `57` status `ready` deltaP `5.883` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.314` n `57` status `ready` deltaP `2.7038` edge `0.0118` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
