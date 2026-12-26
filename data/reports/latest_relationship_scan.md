# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T00:22:29.153114+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11604`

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

- `news_risk_high->unknown_1h` score `33.5919` n `45` status `ready` deltaP `-1.8862` edge `2.8395` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.6737` n `39` status `ready` deltaP `27.1733` edge `0.2663` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1371` n `39` status `ready` deltaP `18.7735` edge `0.2087` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.9203` n `39` status `ready` deltaP `27.3257` edge `0.0075` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.7348` n `39` status `ready` deltaP `21.7246` edge `0.036` maxDD `-0.2346`
- `news_risk_high->crypto_alt_1h` score `1.0654` n `45` status `ready` deltaP `11.324` edge `0.0637` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.7878` n `45` status `ready` deltaP `13.4198` edge `0.002` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4877` n `39` status `ready` deltaP `18.0387` edge `0.0002` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3792` n `139` status `ready` deltaP `12.1043` edge `0.0587` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.2801` n `45` status `ready` deltaP `8.9288` edge `-0.0016` maxDD `-0.095`
- `news_risk_high->crypto_major_1h` score `-0.1397` n `45` status `ready` deltaP `5.0832` edge `0.0173` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3509` n `139` status `ready` deltaP `4.2606` edge `0.0053` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.453` n `139` status `ready` deltaP `2.0355` edge `0.0007` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.5105` n `139` status `ready` deltaP `8.8438` edge `0.0277` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5131` n `139` status `ready` deltaP `1.5573` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5812` n `139` status `ready` deltaP `8.7011` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.956` n `139` status `ready` deltaP `-3.4754` edge `0.0083` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0535` n `139` status `ready` deltaP `-2.7636` edge `-0.0101` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0612` n `139` status `ready` deltaP `-1.4882` edge `0.0072` maxDD `-2.3332`
- `market_context_high->equity_24h` score `-1.5045` n `139` status `ready` deltaP `5.0572` edge `0.3031` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
