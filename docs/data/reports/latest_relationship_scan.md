# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T13:07:28.676970+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12575`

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

- `news_risk_high->unknown_24h` score `1029.5002` n `30` status `ready` deltaP `10.5719` edge `85.7212` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.9162` n `74` status `ready` deltaP `-3.8072` edge `1.796` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `5.16` n `30` status `ready` deltaP `46.6205` edge `0.1192` maxDD `0.0`
- `news_risk_high->metal_24h` score `3.3765` n `30` status `ready` deltaP `44.0208` edge `-0.0121` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5046` n `30` status `ready` deltaP `31.8198` edge `0.0219` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.647` n `62` status `ready` deltaP `19.0745` edge `-0.001` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2068` n `74` status `ready` deltaP `7.8168` edge `-0.002` maxDD `-0.221`
- `news_risk_high->fx_4h` score `0.1698` n `62` status `ready` deltaP `11.5952` edge `0.0024` maxDD `-0.3012`
- `market_context_high->metal_24h` score `-0.2377` n `139` status `ready` deltaP `5.1719` edge `0.0535` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2547` n `74` status `ready` deltaP `-0.6069` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2726` n `74` status `ready` deltaP `4.9523` edge `0.0306` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3322` n `139` status `ready` deltaP `4.56` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.467` n `139` status `ready` deltaP `1.7361` edge `0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5059` n `139` status `ready` deltaP `10.073` edge `-0.0011` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5981` n `139` status `ready` deltaP `0.5094` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.6527` n `74` status `ready` deltaP `1.9583` edge `-0.0017` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.8641` n `139` status `ready` deltaP `-1.7986` edge `0.0089` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9884` n `139` status `ready` deltaP `-0.2687` edge `0.0084` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
