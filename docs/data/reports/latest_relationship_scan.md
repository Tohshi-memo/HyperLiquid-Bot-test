# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T19:37:32.293475+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8690`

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

- `market_context_high->metal_24h` score `-0.4257` n `109` status `ready` deltaP `5.4441` edge `0.0277` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.426` n `115` status `ready` deltaP `1.6324` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6275` n `115` status `ready` deltaP `-3.4001` edge `-0.0075` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.9036` n `111` status `ready` deltaP `1.5312` edge `-0.0003` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9889` n `111` status `ready` deltaP `5.1363` edge `-0.0157` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1123` n `115` status `ready` deltaP `-1.1546` edge `-0.0057` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1628` n `111` status `ready` deltaP `4.4977` edge `0.0004` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3548` n `115` status `ready` deltaP `-8.1112` edge `-0.0073` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.4004` n `111` status `ready` deltaP `-10.2904` edge `-0.0072` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2632` n `115` status `ready` deltaP `-5.9229` edge `-0.084` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.1068` n `111` status `ready` deltaP `-14.0327` edge `-0.1079` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1533` n `109` status `ready` deltaP `-4.1571` edge `-0.1352` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.4018` n `109` status `ready` deltaP `3.4881` edge `-0.0042` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.7837` n `111` status `ready` deltaP `-1.9337` edge `-0.1645` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.9431` n `115` status `ready` deltaP `-15.0612` edge `-0.0832` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.2606` n `115` status `ready` deltaP `-8.71` edge `-0.0926` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.6041` n `109` status `ready` deltaP `-22.0598` edge `-0.0845` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.5944` n `111` status `ready` deltaP `2.3773` edge `-0.1402` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.0558` n `109` status `ready` deltaP `-26.0767` edge `-0.9627` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.1901` n `109` status `ready` deltaP `-21.9053` edge `-1.2904` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
