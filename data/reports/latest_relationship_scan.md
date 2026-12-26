# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T12:22:32.937465+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12588`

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

- `news_risk_high->unknown_24h` score `918.6759` n `33` status `ready` deltaP `4.8579` edge `76.5411` maxDD `-0.7064`
- `news_risk_high->unknown_1h` score `19.7112` n `74` status `ready` deltaP `-5.0089` edge `1.7036` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.0668` n `33` status `ready` deltaP `46.1005` edge `0.1149` maxDD `0.0`
- `news_risk_high->metal_24h` score `2.4139` n `33` status `ready` deltaP `35.1032` edge `-0.0189` maxDD `-0.117`
- `news_risk_high->fx_24h` score `1.9536` n `33` status `ready` deltaP `25.067` edge `0.021` maxDD `-0.0254`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4144` n `62` status `ready` deltaP `14.6931` edge `-0.0016` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.4023` n `62` status `ready` deltaP `15.9766` edge `0.003` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.2701` n `74` status `ready` deltaP `9.0185` edge `-0.0019` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.2215` n `139` status `ready` deltaP `5.3452` edge `0.0537` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.34` n `139` status `ready` deltaP `4.4103` edge `0.0057` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.3507` n `74` status `ready` deltaP `3.7506` edge `0.0286` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3809` n `74` status `ready` deltaP `-3.0102` edge `-0.0015` maxDD `-0.1808`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4515` n `139` status `ready` deltaP `2.0355` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5146` n `139` status `ready` deltaP `9.9206` edge `-0.0012` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5981` n `139` status `ready` deltaP `0.5094` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.8065` n `74` status `ready` deltaP `0.7566` edge `-0.0134` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8562` n `139` status `ready` deltaP `-1.6462` edge `0.0089` maxDD `-0.9491`
- `news_risk_high->commodity_4h` score `-0.9482` n `62` status `ready` deltaP `-5.6746` edge `0.0043` maxDD `-1.3756`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
