# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T12:52:29.837868+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_1h` score `34.4799` n `37` status `ready` deltaP `-0.2063` edge `2.9023` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `6.0919` n `34` status `ready` deltaP `35.2761` edge `0.2785` maxDD `-0.1479`
- `news_risk_high->crypto_alt_4h` score `4.4496` n `34` status `ready` deltaP `25.2959` edge `0.2426` maxDD `-0.9018`
- `news_risk_high->metal_4h` score `1.5848` n `34` status `ready` deltaP `24.0764` edge `0.0012` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.4489` n `34` status `ready` deltaP `19.9964` edge `0.0237` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.869` n `37` status `ready` deltaP `14.1245` edge `-0.0004` maxDD `-0.0414`
- `news_risk_high->fx_4h` score `0.7861` n `34` status `ready` deltaP `21.198` edge `0.0034` maxDD `-0.1812`
- `news_risk_high->fx_1h` score `0.5884` n `37` status `ready` deltaP `10.3577` edge `0.0015` maxDD `-0.0549`
- `news_risk_high->crypto_alt_1h` score `0.581` n `37` status `ready` deltaP `10.6652` edge `0.0538` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4105` n `37` status `ready` deltaP `10.5236` edge `0.0453` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2987` n `140` status `ready` deltaP `11.8619` edge `0.0536` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3902` n `140` status `ready` deltaP `3.6998` edge `0.004` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4507` n `140` status `ready` deltaP `2.2455` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5544` n `140` status `ready` deltaP `8.946` edge `0.0002` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.561` n `140` status `ready` deltaP `0.8982` edge `-0.0016` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.9521` n `140` status `ready` deltaP `2.0772` edge `0.0162` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-1.0065` n `140` status `ready` deltaP `-1.7537` edge `-0.0108` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.051` n `140` status `ready` deltaP `-4.5819` edge `0.0035` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1099` n `140` status `ready` deltaP `-1.764` edge `0.0028` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6535` n `140` status `ready` deltaP `-0.1045` edge `-0.0028` maxDD `-1.0771`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
