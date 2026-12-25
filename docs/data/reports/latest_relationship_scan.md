# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T16:37:58.812215+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12720`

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

- `news_risk_high->unknown_1h` score `25.6668` n `39` status `ready` deltaP `-4.2146` edge `2.1946` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `5.0606` n `37` status `ready` deltaP `29.9316` edge `0.2611` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.5903` n `37` status `ready` deltaP `21.1437` edge `0.2169` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.8863` n `37` status `ready` deltaP `22.9442` edge `0.0405` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7445` n `37` status `ready` deltaP `25.5933` edge `0.0044` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7849` n `39` status `ready` deltaP `13.0739` edge `-0.0004` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.529` n `39` status `ready` deltaP `10.79` edge `0.0463` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4129` n `39` status `ready` deltaP `10.6595` edge `0.0447` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.4062` n `140` status `ready` deltaP `12.3818` edge `0.0591` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3363` n `37` status `ready` deltaP `15.3222` edge `-0.0011` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.2925` n `39` status `ready` deltaP `9.4235` edge `0.0005` maxDD `-0.0655`
- `market_context_high->index_1h` score `-0.3822` n `140` status `ready` deltaP `3.4431` edge `0.0004` maxDD `-0.7879`
- `market_context_high->metal_1h` score `-0.398` n `140` status `ready` deltaP `3.5501` edge `0.004` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.5709` n `140` status `ready` deltaP `8.7936` edge `-0.0009` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6054` n `140` status `ready` deltaP `0.4491` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.76` n `140` status `ready` deltaP `4.6769` edge `0.0235` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.939` n `140` status `ready` deltaP `-3.0575` edge `0.0077` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.973` n `140` status `ready` deltaP `-1.3046` edge `-0.0095` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.096` n `140` status `ready` deltaP `-1.9164` edge `0.0056` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.376` n `39` status `ready` deltaP `-8.2643` edge `-0.0054` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
