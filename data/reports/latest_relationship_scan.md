# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T16:52:33.516003+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12710`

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

- `news_risk_high->unknown_1h` score `25.6116` n `39` status `ready` deltaP `-4.2146` edge `2.19` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `5.1316` n `37` status `ready` deltaP `30.0841` edge `0.266` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.6565` n `37` status `ready` deltaP `21.2962` edge `0.2214` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.8705` n `37` status `ready` deltaP `22.7917` edge `0.0402` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7469` n `37` status `ready` deltaP `25.5933` edge `0.0046` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7861` n `39` status `ready` deltaP `13.0739` edge `-0.0003` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5384` n `39` status `ready` deltaP `10.79` edge `0.0475` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4246` n `39` status `ready` deltaP `10.6595` edge `0.0462` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.4098` n `140` status `ready` deltaP `12.3818` edge `0.0594` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3442` n `37` status `ready` deltaP `15.4747` edge `-0.0011` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.2848` n `39` status `ready` deltaP `9.2738` edge `0.0005` maxDD `-0.0655`
- `market_context_high->index_1h` score `-0.3806` n `140` status `ready` deltaP `3.4431` edge `0.0006` maxDD `-0.7879`
- `market_context_high->metal_1h` score `-0.3972` n `140` status `ready` deltaP `3.5501` edge `0.0041` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.5812` n `140` status `ready` deltaP `8.6411` edge `-0.0012` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6173` n `140` status `ready` deltaP `0.2994` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.7471` n `140` status `ready` deltaP `4.8502` edge `0.024` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9295` n `140` status `ready` deltaP `-2.9051` edge `0.0079` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.9831` n `140` status `ready` deltaP `-1.4543` edge `-0.0098` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0944` n `140` status `ready` deltaP `-1.9164` edge `0.0058` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.3916` n `39` status `ready` deltaP `-8.414` edge `-0.0057` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
