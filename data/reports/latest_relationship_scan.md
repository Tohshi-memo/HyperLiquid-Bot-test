# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T01:37:33.919627+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9295`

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

- `news_risk_high->crypto_major_24h` score `84.5557` n `49` status `ready` deltaP `49.4332` edge `6.8284` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `72.2113` n `49` status `ready` deltaP `44.7917` edge `5.719` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.6721` n `31` status `ready` deltaP `51.9817` edge `1.5428` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.6879` n `49` status `ready` deltaP `46.1345` edge `1.3503` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5068` n `49` status `ready` deltaP `31.5735` edge `1.0519` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `11.1647` n `49` status `ready` deltaP `29.8967` edge `0.8107` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.5974` n `31` status `ready` deltaP `30.9501` edge `0.7275` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3206` n `49` status `ready` deltaP `41.3513` edge `0.3833` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1637` n `49` status `ready` deltaP `52.2534` edge `0.1795` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9646` n `49` status `ready` deltaP `51.7786` edge `0.1561` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2099` n `31` status `ready` deltaP `17.9592` edge `0.3431` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3336` n `49` status `ready` deltaP `45.9277` edge `0.0739` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6588` n `49` status `ready` deltaP `10.586` edge `0.2794` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3481` n `49` status `ready` deltaP `29.9216` edge `0.0143` maxDD `-0.1146`
- `market_context_high->fx_4h` score `1.667` n `31` status `ready` deltaP `21.6267` edge `0.0259` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.6132` n `49` status `ready` deltaP `6.8037` edge `0.1854` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6123` n `31` status `ready` deltaP `19.876` edge `0.0201` maxDD `-0.1266`
- `news_risk_high->commodity_1h` score `1.3848` n `49` status `ready` deltaP `18.4651` edge `0.0191` maxDD `-0.1441`
- `news_risk_high->metal_4h` score `1.3534` n `49` status `ready` deltaP `21.5468` edge `0.0041` maxDD `-0.1305`
- `market_context_high->equity_4h` score `1.3199` n `31` status `ready` deltaP `15.4307` edge `0.0595` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
