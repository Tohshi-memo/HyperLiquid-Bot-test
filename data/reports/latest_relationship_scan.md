# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T00:37:30.718756+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `721.0808` n `39` status `ready` deltaP `-0.5277` edge `60.1008` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `545.7122` n `52` status `ready` deltaP `2.7778` edge `45.4575` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.4403` n `57` status `ready` deltaP `5.4102` edge `18.1778` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `71.6277` n `57` status `ready` deltaP `4.1444` edge `5.9484` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.5386` n `52` status `ready` deltaP `28.9931` edge `1.1016` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.2928` n `52` status `ready` deltaP `31.8777` edge `1.0046` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.7558` n `52` status `ready` deltaP `14.383` edge `0.6304` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.0247` n `57` status `ready` deltaP `13.1552` edge `0.2508` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.8652` n `52` status `ready` deltaP `19.7383` edge `0.1542` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.2729` n `52` status `ready` deltaP `20.8867` edge `0.0889` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0269` n `57` status `ready` deltaP `7.3599` edge `0.4763` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7026` n `57` status `ready` deltaP `16.2094` edge `0.0586` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6129` n `39` status `ready` deltaP `21.3376` edge `0.0263` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5107` n `57` status `ready` deltaP `12.9425` edge `0.0822` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4125` n `57` status `ready` deltaP `19.7208` edge `0.0174` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1805` n `39` status `ready` deltaP `19.0627` edge `0.0574` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0609` n `52` status `ready` deltaP `22.7698` edge `0.0214` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8396` n `39` status `ready` deltaP `15.2674` edge `0.0028` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6435` n `57` status `ready` deltaP `3.8949` edge `0.1244` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.3961` n `57` status `ready` deltaP `13.7751` edge `0.0009` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
