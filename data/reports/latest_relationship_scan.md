# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T00:07:36.967748+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9426`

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

- `news_risk_high->crypto_major_24h` score `82.5608` n `50` status `ready` deltaP `48.5972` edge `6.7147` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `70.5522` n `50` status `ready` deltaP `43.8333` edge `5.6161` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.7165` n `31` status `ready` deltaP `51.9817` edge `1.5465` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.1849` n `50` status `ready` deltaP `46.2569` edge `1.3909` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.138` n `50` status `ready` deltaP `29.9817` edge `1.0373` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.1935` n `50` status `ready` deltaP `30.1524` edge `0.8114` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.6164` n `31` status `ready` deltaP `30.7976` edge `0.7301` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.0975` n `50` status `ready` deltaP `39.8819` edge `0.3745` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2115` n `50` status `ready` deltaP `52.4167` edge `0.1824` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0423` n `50` status `ready` deltaP `51.8194` edge `0.1623` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0288` n `31` status `ready` deltaP `17.061` edge `0.334` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.132` n `50` status `ready` deltaP `44.5183` edge `0.0718` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5715` n `50` status `ready` deltaP `10.5449` edge `0.2724` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.1956` n `50` status `ready` deltaP `28.3598` edge `0.0122` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.6888` n `31` status `ready` deltaP `21.7792` edge `0.0267` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.5805` n `50` status `ready` deltaP `6.994` edge `0.1814` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5553` n `31` status `ready` deltaP `19.4187` edge `0.0184` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.3966` n `50` status `ready` deltaP `21.4268` edge `0.0085` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2636` n `50` status `ready` deltaP `17.1317` edge `0.018` maxDD `-0.1532`
- `market_context_high->equity_4h` score `1.1789` n `31` status `ready` deltaP `14.9734` edge `0.0508` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
