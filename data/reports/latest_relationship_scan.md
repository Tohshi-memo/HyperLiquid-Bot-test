# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T06:37:27.318542+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6626`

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

- `market_context_high->unknown_4h` score `586.7045` n `88` status `ready` deltaP `2.5221` edge `48.8819` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `31.3917` n `88` status `ready` deltaP `32.7809` edge `2.8581` maxDD `-28.1862`
- `market_context_high->equity_24h` score `13.948` n `88` status `ready` deltaP `23.2323` edge `1.0271` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `8.891` n `88` status `ready` deltaP `31.6658` edge `1.113` maxDD `-9.7391`
- `market_context_high->crypto_alt_24h` score `7.901` n `88` status `ready` deltaP `27.541` edge `1.8169` maxDD `-69.0046`
- `market_context_high->commodity_24h` score `6.732` n `88` status `ready` deltaP `41.5719` edge `0.3762` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.8559` n `88` status `ready` deltaP `27.6042` edge `0.1373` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.2271` n `88` status `ready` deltaP `15.424` edge `0.7332` maxDD `-23.1169`
- `market_context_high->fx_1h` score `0.6327` n `88` status `ready` deltaP `11.9352` edge `0.0015` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.6128` n `88` status `ready` deltaP `5.8383` edge `0.1882` maxDD `-9.2181`
- `market_context_high->equity_4h` score `0.5192` n `88` status `ready` deltaP `6.9291` edge `0.1853` maxDD `-4.1942`
- `market_context_high->commodity_4h` score `-0.0403` n `88` status `ready` deltaP `2.5638` edge `0.0558` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.1542` n `88` status `ready` deltaP `8.9662` edge `-0.0021` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.2286` n `88` status `ready` deltaP `3.831` edge `0.0013` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.2456` n `88` status `ready` deltaP `-1.6671` edge `0.1372` maxDD `-8.9397`
- `market_context_high->index_1h` score `-0.3938` n `88` status `ready` deltaP `-1.0207` edge `0.0016` maxDD `-0.2889`
- `market_context_high->fx_24h` score `-0.4499` n `88` status `ready` deltaP `15.767` edge `0.0371` maxDD `-5.0429`
- `market_context_high->index_4h` score `-0.5052` n `88` status `ready` deltaP `-2.7023` edge `0.0284` maxDD `-0.3458`
- `market_context_high->equity_1h` score `-0.8464` n `88` status `ready` deltaP `-3.1165` edge `-0.0027` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.7235` n `88` status `ready` deltaP `-9.7509` edge `-0.0161` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
