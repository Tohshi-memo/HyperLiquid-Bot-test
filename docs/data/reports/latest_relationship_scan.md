# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T00:52:31.506723+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10427`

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

- `market_context_high->metal_24h` score `0.0038` n `136` status `ready` deltaP `8.7316` edge `0.0499` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3108` n `140` status `ready` deltaP `4.8974` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5098` n `140` status `ready` deltaP `1.1976` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5348` n `140` status `ready` deltaP `9.0984` edge `0.0017` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6904` n `140` status `ready` deltaP `-0.5988` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.8184` n `140` status `ready` deltaP `2.6568` edge `0.0107` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9924` n `140` status `ready` deltaP `-1.7537` edge `-0.009` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2163` n `140` status `ready` deltaP `-7.3258` edge `0.0006` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.4743` n `136` status `ready` deltaP `-4.6058` edge `-0.0062` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8143` n `140` status `ready` deltaP `-1.9338` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.7201` n `140` status `ready` deltaP `-10.135` edge `-0.0239` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8874` n `140` status `ready` deltaP `-4.8375` edge `-0.027` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.3001` n `140` status `ready` deltaP `4.2552` edge `-0.1441` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.4936` n `140` status `ready` deltaP `2.4478` edge `-0.1128` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9541` n `136` status `ready` deltaP `-1.9301` edge `-0.0148` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.7127` n `136` status `ready` deltaP `-3.9727` edge `-0.1106` maxDD `-24.3688`
- `market_context_high->crypto_alt_1h` score `-4.7728` n `140` status `ready` deltaP `-6.728` edge `-0.0861` maxDD `-14.6755`
- `market_context_high->equity_24h` score `-4.8462` n `136` status `ready` deltaP `-3.0024` edge `-0.0716` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.5525` n `140` status `ready` deltaP `-5.9666` edge `-0.108` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0932` n `136` status `ready` deltaP `-18.0556` edge `-1.0992` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
