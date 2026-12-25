# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T23:07:33.237712+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11847`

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

- `news_risk_high->unknown_1h` score `15.1398` n `40` status `ready` deltaP `-4.0868` edge `1.3165` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.5549` n `39` status `ready` deltaP `27.1733` edge `0.2564` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.0711` n `39` status `ready` deltaP `18.7735` edge `0.2032` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8923` n `39` status `ready` deltaP `27.0208` edge `0.0072` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.7348` n `39` status `ready` deltaP `21.7246` edge `0.036` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.6731` n `40` status `ready` deltaP `11.5569` edge `0.0004` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.6124` n `40` status `ready` deltaP `11.3473` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->crypto_major_1h` score `0.5345` n `40` status `ready` deltaP `9.506` edge `0.044` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.4885` n `39` status `ready` deltaP `18.0387` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.4537` n `40` status `ready` deltaP `9.1018` edge `0.0479` maxDD `-1.3663`
- `market_context_high->metal_24h` score `0.3828` n `139` status `ready` deltaP `12.1043` edge `0.059` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3595` n `139` status `ready` deltaP `4.1109` edge `0.0052` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4608` n `139` status `ready` deltaP `1.8858` edge `0.0007` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.5603` n `139` status `ready` deltaP `7.9773` edge `0.0271` maxDD `-1.5022`
- `market_context_high->commodity_4h` score `-0.5812` n `139` status `ready` deltaP `8.7011` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9568` n `139` status `ready` deltaP `-3.4754` edge `0.0082` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0629` n `139` status `ready` deltaP `-2.9133` edge `-0.0103` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0794` n `139` status `ready` deltaP `-1.7931` edge `0.0069` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.5683` n `40` status `ready` deltaP `-10.3593` edge `-0.0071` maxDD `-0.3625`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
