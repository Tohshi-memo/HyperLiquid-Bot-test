# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T00:07:35.996832+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10463`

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

- `market_context_high->metal_24h` score `0.0743` n `136` status `ready` deltaP `9.2524` edge `0.0523` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3108` n `140` status `ready` deltaP `4.8974` edge `0.0062` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5254` n `140` status `ready` deltaP `0.8982` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5522` n `140` status `ready` deltaP `8.7936` edge `0.0015` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6772` n `140` status `ready` deltaP `-0.4491` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7884` n `140` status `ready` deltaP `3.1141` edge `0.0115` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0018` n `140` status `ready` deltaP `-1.9034` edge `-0.0092` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1902` n `140` status `ready` deltaP `-6.8685` edge `0.0009` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5017` n `136` status `ready` deltaP `-4.953` edge `-0.0074` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8265` n `140` status `ready` deltaP `-2.0863` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.6799` n `140` status `ready` deltaP `-9.6777` edge `-0.0218` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9162` n `140` status `ready` deltaP `-4.9872` edge `-0.0284` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.2093` n `140` status `ready` deltaP `4.5601` edge `-0.1345` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.4467` n `140` status `ready` deltaP `2.6002` edge `-0.1078` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.9052` n `136` status `ready` deltaP `-1.4093` edge `-0.0142` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.742` n `136` status `ready` deltaP `-4.1463` edge `-0.1132` maxDD `-24.3688`
- `market_context_high->crypto_alt_1h` score `-4.8387` n `140` status `ready` deltaP `-7.0274` edge `-0.0896` maxDD `-14.6755`
- `market_context_high->equity_24h` score `-4.9375` n `136` status `ready` deltaP `-3.0024` edge `-0.0833` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.5872` n `140` status `ready` deltaP `-6.1163` edge `-0.1099` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0971` n `136` status `ready` deltaP `-18.0556` edge `-1.0997` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
