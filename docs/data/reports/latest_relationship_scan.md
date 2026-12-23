# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T00:52:43.351679+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8688`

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

- `market_context_high->fx_1h` score `-0.3961` n `115` status `ready` deltaP `1.9318` edge `-0.0023` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4893` n `109` status `ready` deltaP `5.4441` edge `0.0224` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5808` n `115` status `ready` deltaP `-2.6516` edge `-0.0065` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-0.9381` n `115` status `ready` deltaP `6.8266` edge `0.0036` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-0.9661` n `115` status `ready` deltaP `5.0769` edge `-0.0134` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2956` n `115` status `ready` deltaP `-3.1007` edge `-0.008` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.5249` n `115` status `ready` deltaP `-9.9076` edge `-0.0095` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.7783` n `115` status `ready` deltaP `-1.7616` edge `-0.0107` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2277` n `115` status `ready` deltaP `-10.6655` edge `-0.0108` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.508` n `115` status `ready` deltaP `-7.1205` edge `-0.1074` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.0753` n `109` status `ready` deltaP `-4.1571` edge `-0.1287` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4621` n `115` status `ready` deltaP `-15.1207` edge `-0.1462` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.7366` n `109` status `ready` deltaP `-0.1577` edge `-0.0078` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.1001` n `109` status `ready` deltaP `-18.414` edge `-0.0668` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-4.2321` n `115` status `ready` deltaP `-16.7079` edge `-0.0963` maxDD `-6.2655`
- `market_context_high->crypto_major_4h` score `-4.6466` n `115` status `ready` deltaP `0.5143` edge `-0.2573` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8111` n `115` status `ready` deltaP `-10.3567` edge `-0.1275` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.7201` n `115` status `ready` deltaP `-2.4788` edge `-0.2348` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.6005` n `109` status `ready` deltaP `-22.4309` edge `-0.7824` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.1449` n `109` status `ready` deltaP `-25.5511` edge `-1.5167` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
