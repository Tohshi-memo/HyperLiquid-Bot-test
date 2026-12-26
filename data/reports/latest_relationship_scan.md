# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T14:07:33.025051+00:00`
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

- `news_risk_high->unknown_24h` score `1071.6763` n `31` status `ready` deltaP `9.8787` edge `89.2405` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8382` n `74` status `ready` deltaP `-3.8072` edge `1.7895` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.8174` n `31` status `ready` deltaP `44.0879` edge `0.1136` maxDD `-0.1522`
- `news_risk_high->metal_24h` score `3.3102` n `31` status `ready` deltaP `43.3276` edge `-0.013` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5459` n `31` status `ready` deltaP `32.2916` edge `0.0222` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7048` n `66` status `ready` deltaP `20.1265` edge `-0.0006` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5647` n `74` status `ready` deltaP `10.6611` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.2241` n `66` status `ready` deltaP `12.5785` edge `0.0028` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.1529` n `136` status `ready` deltaP `5.8276` edge `0.0562` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2469` n `74` status `ready` deltaP `-0.4572` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_24h` score `-0.2547` n `136` status `ready` deltaP `11.3888` edge `0.0298` maxDD `-1.4039`
- `market_context_high->metal_1h` score `-0.295` n `136` status `ready` deltaP `5.2307` edge `0.006` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.2998` n `74` status `ready` deltaP `4.6529` edge `0.0291` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.5186` n `136` status `ready` deltaP `0.7749` edge `0.0007` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5596` n `136` status `ready` deltaP `9.1463` edge `-0.0018` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6533` n `136` status `ready` deltaP `-0.1497` edge `-0.0023` maxDD `-0.4246`
- `news_risk_high->crypto_major_1h` score `-0.6816` n `74` status `ready` deltaP `1.6589` edge `-0.0034` maxDD `-5.2699`
- `news_risk_high->commodity_4h` score `-0.8898` n `66` status `ready` deltaP `-4.4901` edge `0.004` maxDD `-1.3843`
- `market_context_high->index_4h` score `-0.892` n `136` status `ready` deltaP `-2.3583` edge `0.009` maxDD `-0.9442`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
