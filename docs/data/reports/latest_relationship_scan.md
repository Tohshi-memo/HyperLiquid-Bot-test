# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T15:07:31.776988+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `896.3125` n `48` status `ready` deltaP `3.6458` edge `74.6684` maxDD `0.0`
- `news_risk_high->unknown_4h` score `747.3304` n `39` status `ready` deltaP `0.9967` edge `62.2781` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `525.2662` n `31` status `ready` deltaP `-6.0316` edge `43.8221` maxDD `-0.1095`
- `market_context_high->unknown_4h` score `382.7967` n `48` status `ready` deltaP `8.689` edge `31.8418` maxDD `0.0`
- `market_context_high->unknown_1h` score `159.6121` n `48` status `ready` deltaP `2.9192` edge `13.2886` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.873` n `48` status `ready` deltaP `30.9028` edge `1.0994` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.9246` n `48` status `ready` deltaP `27.4305` edge `1.0471` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `7.9057` n `31` status `ready` deltaP `46.9926` edge `0.3551` maxDD `-0.0993`
- `market_context_high->crypto_major_24h` score `6.8412` n `48` status `ready` deltaP `19.7916` edge `0.8234` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3976` n `48` status `ready` deltaP `29.3699` edge `0.0253` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1194` n `48` status `ready` deltaP `29.5139` edge `0.0995` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0695` n `48` status `ready` deltaP `23.2639` edge `0.1645` maxDD `-1.6753`
- `market_context_high->metal_4h` score `1.9299` n `48` status `ready` deltaP `17.6829` edge `0.0652` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5713` n `39` status `ready` deltaP `20.7278` edge `0.0269` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.235` n `48` status `ready` deltaP `13.261` edge `0.0571` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2297` n `48` status `ready` deltaP `17.7084` edge `0.0216` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9112` n `39` status `ready` deltaP `16.014` edge `0.0432` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.854` n `39` status `ready` deltaP `15.2674` edge `0.004` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.774` n `48` status `ready` deltaP `6.3516` edge `0.1086` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6532` n `48` status `ready` deltaP `15.1821` edge `0.0043` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
