# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T00:52:30.500196+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8940`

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

- `news_risk_high->unknown_4h` score `790.7852` n `39` status `ready` deltaP `4.1979` edge `65.878` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `306.001` n `39` status `ready` deltaP `-2.8312` edge `25.5287` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `238.0044` n `33` status `ready` deltaP `8.8599` edge `19.7809` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.3184` n `33` status `ready` deltaP `3.2617` edge `16.3573` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.2178` n `39` status `ready` deltaP `39.5967` edge `0.303` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9102` n `33` status `ready` deltaP `27.6674` edge `0.0811` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.8062` n `39` status `ready` deltaP `22.4047` edge `0.0353` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.313` n `33` status `ready` deltaP `17.7523` edge `0.0903` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1644` n `39` status `ready` deltaP `18.7735` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0729` n `33` status `ready` deltaP `18.6128` edge `0.0359` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8369` n `33` status `ready` deltaP `14.2462` edge `0.0417` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4425` n `39` status `ready` deltaP `10.5262` edge `0.0197` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3956` n `39` status `ready` deltaP `10.172` edge `0.0086` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1252` n `33` status `ready` deltaP `10.1488` edge `-0.0049` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0279` n `33` status `ready` deltaP `1.0661` edge `0.0343` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.36` n `33` status `ready` deltaP `-0.3176` edge `0.009` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5149` n `39` status `ready` deltaP `-7.0283` edge `0.0036` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.6008` n `33` status `ready` deltaP `-3.4976` edge `0.0017` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6218` n `39` status `ready` deltaP `-6.2798` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.8109` n `39` status `ready` deltaP `10.5535` edge `0.0028` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
