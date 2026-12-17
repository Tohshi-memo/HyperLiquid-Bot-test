# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T15:37:36.985921+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8856`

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

- `market_context_high->unknown_24h` score `961.845` n `33` status `ready` deltaP `3.4722` edge `80.1306` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.3742` n `39` status `ready` deltaP `4.6553` edge `72.8407` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3631` n `39` status `ready` deltaP `-4.2201` edge `54.9848` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.5934` n `33` status `ready` deltaP `9.3173` edge `26.7436` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.8234` n `38` status `ready` deltaP `4.8692` edge `15.472` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.4199` n `33` status `ready` deltaP `25.6787` edge `1.1798` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.8471` n `33` status `ready` deltaP `23.769` edge `0.9904` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.231` n `33` status `ready` deltaP `22.0013` edge `0.5411` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.8668` n `33` status `ready` deltaP `37.7999` edge `0.2788` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.8593` n `33` status `ready` deltaP `26.2626` edge `0.1883` maxDD `-1.6753`
- `market_context_high->index_24h` score `3.0476` n `33` status `ready` deltaP `30.2557` edge `0.0768` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.6397` n `39` status `ready` deltaP `29.8745` edge `0.1655` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5023` n `38` status `ready` deltaP `26.6782` edge `0.0537` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3218` n `38` status `ready` deltaP `15.8525` edge `0.0269` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.3166` n `33` status `ready` deltaP `17.2949` edge `0.0938` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2068` n `39` status `ready` deltaP `19.0784` edge `0.008` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.1318` n `39` status `ready` deltaP `17.679` edge `0.0106` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.446` n `39` status `ready` deltaP `10.0688` edge `0.0232` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.3985` n `33` status `ready` deltaP `9.5205` edge `0.017` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2834` n `39` status `ready` deltaP `8.8247` edge `0.0032` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
