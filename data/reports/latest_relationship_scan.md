# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T04:22:25.581526+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8559`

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

- `market_context_high->unknown_24h` score `771.4729` n `47` status `ready` deltaP `4.8611` edge `64.257` maxDD `0.0`
- `news_risk_high->unknown_4h` score `748.2785` n `39` status `ready` deltaP `2.0638` edge `62.35` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `402.9137` n `47` status `ready` deltaP `9.7561` edge `33.5111` maxDD `0.0`
- `market_context_high->unknown_1h` score `181.5447` n `47` status `ready` deltaP `3.1023` edge `15.1151` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.786` n `47` status `ready` deltaP `41.615` edge `1.6874` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.8437` n `47` status `ready` deltaP `37.186` edge `1.7334` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.1446` n `47` status `ready` deltaP `42.6603` edge `1.6148` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `4.9683` n `39` status `ready` deltaP `43.5898` edge `0.3726` maxDD `-0.4321`
- `news_risk_high->unknown_24h` score `3.8511` n `39` status `ready` deltaP `-2.8312` edge `0.3495` maxDD `-0.1095`
- `market_context_high->index_24h` score `3.3877` n `47` status `ready` deltaP `44.8729` edge `0.1597` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4301` n `47` status `ready` deltaP `21.9489` edge `0.2195` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.354` n `47` status `ready` deltaP `29.3202` edge `0.022` maxDD `-0.0372`
- `market_context_high->metal_4h` score `1.9213` n `47` status `ready` deltaP `17.1705` edge `0.0679` maxDD `-0.1143`
- `market_context_high->fx_24h` score `1.7691` n `47` status `ready` deltaP `23.5963` edge `0.0273` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.6363` n `39` status `ready` deltaP `20.8803` edge `0.0313` maxDD `-0.0649`
- `market_context_high->crypto_alt_4h` score `1.539` n `47` status `ready` deltaP `7.6187` edge `0.1639` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `0.9047` n `39` status `ready` deltaP `15.7091` edge `0.0444` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `0.9` n `47` status `ready` deltaP `13.7661` edge `0.0662` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.8519` n `39` status `ready` deltaP `15.5723` edge `0.0018` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.6962` n `47` status `ready` deltaP `0.9244` edge `0.3486` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
