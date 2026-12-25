# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T22:37:28.877310+00:00`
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

- `news_risk_high->unknown_1h` score `17.0401` n `39` status `ready` deltaP `-4.6637` edge `1.4787` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.4973` n `39` status `ready` deltaP `27.1733` edge `0.2516` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.0315` n `39` status `ready` deltaP `18.7735` edge `0.1999` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8911` n `39` status `ready` deltaP `27.0208` edge `0.0071` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.7616` n `39` status `ready` deltaP `22.0294` edge `0.0362` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8101` n `39` status `ready` deltaP `13.2236` edge `0.0007` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5571` n `39` status `ready` deltaP `10.4906` edge `0.0519` maxDD `-1.3663`
- `news_risk_high->fx_4h` score `0.4885` n `39` status `ready` deltaP `18.0387` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->crypto_major_1h` score `0.4768` n `39` status `ready` deltaP `11.1086` edge `0.0499` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.3864` n `139` status `ready` deltaP `12.1043` edge `0.0593` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.3408` n `39` status `ready` deltaP `10.3217` edge `0.0007` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3587` n `139` status `ready` deltaP `4.1109` edge `0.0053` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4694` n `139` status `ready` deltaP `1.7361` edge `0.0006` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5638` n `139` status `ready` deltaP `9.0059` edge `-0.0014` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.5798` n `139` status `ready` deltaP `7.6307` edge `0.0269` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9568` n `139` status `ready` deltaP `-3.4754` edge `0.0082` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0629` n `139` status `ready` deltaP `-2.9133` edge `-0.0103` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0802` n `139` status `ready` deltaP `-1.7931` edge `0.0068` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4767` n `39` status `ready` deltaP `-9.4619` edge `-0.0058` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
