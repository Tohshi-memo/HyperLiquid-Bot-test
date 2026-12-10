# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T00:52:32.319404+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9347`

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

- `news_risk_high->crypto_major_24h` score `84.9838` n `49` status `ready` deltaP `49.954` edge `6.8606` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `72.427` n `49` status `ready` deltaP `45.3125` edge `5.7335` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.6805` n `31` status `ready` deltaP `51.9817` edge `1.5435` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.6087` n `49` status `ready` deltaP `46.1345` edge `1.3437` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5152` n `49` status `ready` deltaP `31.5735` edge `1.0526` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `11.1561` n `49` status `ready` deltaP `29.7442` edge `0.811` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.5888` n `31` status `ready` deltaP `30.7976` edge `0.7278` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.323` n `49` status `ready` deltaP `41.3513` edge `0.3835` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1505` n `49` status `ready` deltaP `52.2534` edge `0.1784` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9454` n `49` status `ready` deltaP `51.7786` edge `0.1545` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1128` n `31` status `ready` deltaP `17.5101` edge `0.338` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3276` n `49` status `ready` deltaP `45.9277` edge `0.0734` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.5617` n `49` status `ready` deltaP `10.1369` edge `0.2743` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3517` n `49` status `ready` deltaP `29.9216` edge `0.0146` maxDD `-0.1146`
- `market_context_high->fx_4h` score `1.6706` n `31` status `ready` deltaP `21.6267` edge `0.0262` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.5601` n `31` status `ready` deltaP `19.4187` edge `0.0188` maxDD `-0.1266`
- `news_risk_high->crypto_alt_1h` score `1.5209` n `49` status `ready` deltaP `6.3546` edge `0.1807` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3776` n `49` status `ready` deltaP `18.4651` edge `0.0185` maxDD `-0.1441`
- `news_risk_high->metal_4h` score `1.27` n `49` status `ready` deltaP `21.0895` edge `0.0002` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.2108` n `31` status `ready` deltaP `-1.5453` edge `0.1483` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
