# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T03:22:31.248024+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `5.3664` n `57` status `ready` deltaP `0.2705` edge `0.473` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.7389` n `45` status `ready` deltaP `22.876` edge `0.2315` maxDD `-3.461`
- `news_risk_high->crypto_major_4h` score `1.6127` n `45` status `ready` deltaP `16.9952` edge `0.1514` maxDD `-6.7584`
- `news_risk_high->fx_1h` score `1.1625` n `57` status `ready` deltaP `18.014` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `1.072` n `45` status `ready` deltaP `17.9099` edge `0.0018` maxDD `-0.2161`
- `news_risk_high->crypto_alt_1h` score `0.8391` n `57` status `ready` deltaP `9.2` edge `0.059` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `0.8219` n `45` status `ready` deltaP `13.33` edge `0.0207` maxDD `-0.6195`
- `news_risk_high->fx_4h` score `0.724` n `45` status `ready` deltaP `22.1782` edge `0.0029` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3142` n `139` status `ready` deltaP `11.4111` edge `0.0579` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1487` n `57` status `ready` deltaP `6.8048` edge `-0.0027` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.3245` n `139` status `ready` deltaP `4.7097` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4306` n `139` status `ready` deltaP `10.2303` edge `0.0287` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4522` n `139` status `ready` deltaP `2.0355` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5023` n `139` status `ready` deltaP `1.707` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5733` n `139` status `ready` deltaP `8.8535` edge `-0.0016` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.797` n `57` status `ready` deltaP `0.6855` edge `-0.0203` maxDD `-4.2496`
- `market_context_high->index_4h` score `-0.922` n `139` status `ready` deltaP `-2.8657` edge `0.0086` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9734` n `139` status `ready` deltaP `0.0362` edge `0.0083` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0278` n `139` status `ready` deltaP `-2.3145` edge `-0.0098` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2262` n `57` status `ready` deltaP `-10.7627` edge `-0.0029` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
