# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T16:22:30.318262+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10398`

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

- `market_context_high->unknown_24h` score `587.9128` n `48` status `ready` deltaP `1.9097` edge `48.98` maxDD `0.0`
- `market_context_high->unknown_4h` score `199.4564` n `57` status `ready` deltaP `4.4956` edge `16.6019` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `35.3015` n `57` status `ready` deltaP `2.9468` edge `2.9292` maxDD `-0.231`
- `market_context_high->equity_24h` score `19.2536` n `48` status `ready` deltaP `34.375` edge `1.3753` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.9253` n `48` status `ready` deltaP `38.1945` edge `1.0795` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `7.7543` n `48` status `ready` deltaP `20.6598` edge `0.7551` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.3633` n `48` status `ready` deltaP `22.0486` edge `0.1803` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0435` n `48` status `ready` deltaP `27.0833` edge `0.1118` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8545` n `57` status `ready` deltaP `12.393` edge `0.2417` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0708` n `57` status `ready` deltaP `7.6648` edge `0.4799` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7318` n `57` status `ready` deltaP `16.5143` edge `0.059` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6328` n `57` status `ready` deltaP `22.1598` edge `0.0195` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5874` n `57` status `ready` deltaP `13.2419` edge `0.0866` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4953` n `48` status `ready` deltaP `30.2083` edge `0.0275` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.7074` n `57` status `ready` deltaP `4.344` edge `0.1296` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4836` n `57` status `ready` deltaP `14.6733` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.3745` n `32` status `ready` deltaP `10.1235` edge `0.0061` maxDD `-0.0457`
- `news_risk_high->commodity_1h` score `0.2351` n `32` status `ready` deltaP `5.4079` edge `0.0158` maxDD `-0.0707`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3148` n `57` status `ready` deltaP `2.7038` edge `0.0117` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
