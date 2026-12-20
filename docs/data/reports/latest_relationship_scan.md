# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T11:22:32.276500+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8410`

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

- `news_risk_high->unknown_4h` score `708.5199` n `31` status `ready` deltaP `11.8411` edge `58.9716` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `56.2498` n `31` status `ready` deltaP `2.2021` edge `4.6899` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `1.9325` n `31` status `ready` deltaP `21.1447` edge `0.0391` maxDD `-0.5216`
- `news_risk_high->commodity_4h` score `1.5425` n `31` status `ready` deltaP `25.4377` edge `-0.0079` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.9329` n `31` status `ready` deltaP `14.3664` edge `0.0035` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.6731` n `31` status `ready` deltaP `17.4616` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->crypto_major_1h` score `-0.1427` n `31` status `ready` deltaP `7.4657` edge `-0.0181` maxDD `-1.6642`
- `news_risk_high->fx_1h` score `-0.165` n `31` status `ready` deltaP `1.3135` edge `0.0004` maxDD `-0.0917`
- `market_context_high->commodity_1h` score `-0.1922` n `100` status `ready` deltaP `2.1018` edge `0.0073` maxDD `-0.3427`
- `news_risk_high->equity_1h` score `-0.1965` n `31` status `ready` deltaP `7.6975` edge `-0.0379` maxDD `-0.7554`
- `market_context_high->commodity_4h` score `-0.4104` n `90` status `ready` deltaP `4.685` edge `0.0171` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5818` n `100` status `ready` deltaP `-0.2994` edge `-0.0038` maxDD `-0.415`
- `news_risk_high->index_1h` score `-0.589` n `31` status `ready` deltaP `-6.6351` edge `-0.0049` maxDD `-0.11`
- `news_risk_high->metal_4h` score `-0.7854` n `31` status `ready` deltaP `-5.296` edge `0.0082` maxDD `-0.0677`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `news_risk_high->index_4h` score `-1.2436` n `31` status `ready` deltaP `-17.1076` edge `-0.0145` maxDD `-0.1374`
- `market_context_high->index_4h` score `-1.2484` n `90` status `ready` deltaP `-8.1471` edge `-0.0038` maxDD `-0.4881`
- `market_context_high->crypto_alt_1h` score `-1.3578` n `100` status `ready` deltaP `-2.1497` edge `-0.0574` maxDD `-4.8541`
- `news_risk_high->commodity_1h` score `-1.4285` n `31` status `ready` deltaP `-18.6401` edge `-0.0061` maxDD `-0.222`
- `market_context_high->fx_4h` score `-1.4931` n `90` status `ready` deltaP `0.9383` edge `-0.0034` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
