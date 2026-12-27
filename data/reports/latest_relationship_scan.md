# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T00:37:31.892562+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11920`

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

- `news_risk_high->unknown_24h` score `976.6645` n `43` status `ready` deltaP `6.5858` edge `81.3448` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6417` n `74` status `ready` deltaP `-3.3581` edge `1.6868` maxDD `-1.2083`
- `market_context_high->equity_24h` score `5.7631` n `94` status `ready` deltaP `26.2104` edge `0.5723` maxDD `-17.009`
- `market_context_high->index_24h` score `2.3734` n `94` status `ready` deltaP `31.6844` edge `0.0479` maxDD `-1.2412`
- `news_risk_high->fx_24h` score `2.2271` n `43` status `ready` deltaP `28.4632` edge `0.0213` maxDD `-0.0373`
- `market_context_high->metal_24h` score `1.8998` n `94` status `ready` deltaP `22.5709` edge `0.1073` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `1.2765` n `74` status `ready` deltaP `22.4538` edge `-0.0001` maxDD `-0.4576`
- `news_risk_high->commodity_24h` score `1.2083` n `43` status `ready` deltaP `22.627` edge `0.0758` maxDD `-1.406`
- `news_risk_high->metal_24h` score `1.0018` n `43` status `ready` deltaP `22.9173` edge `-0.0282` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6269` n `74` status `ready` deltaP `11.4096` edge `0.002` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2294` n `74` status `ready` deltaP `8.2659` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2086` n `125` status `ready` deltaP `6.5473` edge `0.0012` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2173` n `74` status `ready` deltaP `5.8505` edge `0.0317` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2936` n `74` status `ready` deltaP `-1.3554` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.3866` n `113` status `ready` deltaP `3.3725` edge `0.0128` maxDD `-0.7333`
- `market_context_high->metal_1h` score `-0.4235` n `125` status `ready` deltaP `2.6551` edge `0.0067` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.6169` n `74` status `ready` deltaP `2.7068` edge `-0.0021` maxDD `-5.2699`
- `market_context_high->equity_4h` score `-0.6971` n `113` status `ready` deltaP `2.5213` edge `0.0963` maxDD `-9.8656`
- `market_context_high->commodity_4h` score `-0.7058` n `113` status `ready` deltaP `4.0039` edge `-0.0071` maxDD `-2.8067`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
