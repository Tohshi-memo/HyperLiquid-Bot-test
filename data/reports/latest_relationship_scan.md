# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T00:37:34.669485+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9352`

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

- `news_risk_high->crypto_major_24h` score `82.239` n `50` status `ready` deltaP `48.25` edge `6.6902` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `70.4129` n `50` status `ready` deltaP `43.4861` edge `5.6068` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.6817` n `31` status `ready` deltaP `51.9817` edge `1.5436` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.1861` n `50` status `ready` deltaP `46.2569` edge `1.391` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1032` n `50` status `ready` deltaP `29.9817` edge `1.0344` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.1659` n `50` status `ready` deltaP `30.1524` edge `0.8091` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.5888` n `31` status `ready` deltaP `30.7976` edge `0.7278` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.0891` n `50` status `ready` deltaP `39.8819` edge `0.3738` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2151` n `50` status `ready` deltaP `52.4167` edge `0.1827` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.0411` n `50` status `ready` deltaP `51.8194` edge `0.1622` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0744` n `31` status `ready` deltaP `17.3604` edge `0.3358` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1016` n `50` status `ready` deltaP `44.2134` edge `0.0713` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6171` n `50` status `ready` deltaP `10.8443` edge `0.2742` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.1786` n `50` status `ready` deltaP `28.2073` edge `0.0118` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.6718` n `31` status `ready` deltaP `21.6267` edge `0.0263` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.5984` n `50` status `ready` deltaP `7.1437` edge `0.1819` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5565` n `31` status `ready` deltaP `19.4187` edge `0.0185` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.3966` n `50` status `ready` deltaP `21.4268` edge `0.0085` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2779` n `50` status `ready` deltaP `17.2814` edge `0.0182` maxDD `-0.1532`
- `market_context_high->crypto_alt_1h` score `1.1785` n `31` status `ready` deltaP `-1.695` edge `0.1466` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
