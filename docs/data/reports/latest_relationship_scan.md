# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T23:22:29.027258+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9296`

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

- `news_risk_high->crypto_major_24h` score `83.0681` n `50` status `ready` deltaP `49.1181` edge `6.7535` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `70.7775` n `50` status `ready` deltaP `44.3542` edge `5.6314` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.7681` n `31` status `ready` deltaP `51.9817` edge `1.5508` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.2029` n `50` status `ready` deltaP `46.2569` edge `1.3924` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1896` n `50` status `ready` deltaP `29.9817` edge `1.0416` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.2307` n `50` status `ready` deltaP `30.1524` edge `0.8145` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.6536` n `31` status `ready` deltaP `30.7976` edge `0.7332` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1143` n `50` status `ready` deltaP `39.8819` edge `0.3759` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2067` n `50` status `ready` deltaP `52.4167` edge `0.182` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0603` n `50` status `ready` deltaP `51.8194` edge `0.1638` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0073` n `31` status `ready` deltaP `16.9113` edge `0.3332` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1636` n `50` status `ready` deltaP `44.8232` edge `0.0724` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.55` n `50` status `ready` deltaP `10.3952` edge `0.2716` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.2418` n `50` status `ready` deltaP `28.8171` edge `0.013` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.7349` n `31` status `ready` deltaP `22.2365` edge `0.0275` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.5817` n `50` status `ready` deltaP `6.994` edge `0.1815` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5505` n `31` status `ready` deltaP `19.4187` edge `0.018` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.399` n `50` status `ready` deltaP `21.4268` edge `0.0087` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2887` n `50` status `ready` deltaP `17.4311` edge `0.0181` maxDD `-0.1532`
- `market_context_high->equity_4h` score `1.1825` n `31` status `ready` deltaP `14.9734` edge `0.0511` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
