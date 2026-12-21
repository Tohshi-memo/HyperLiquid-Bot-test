# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T12:37:32.574333+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8938`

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

- `market_context_high->commodity_4h` score `-0.0591` n `103` status `ready` deltaP `11.3737` edge `0.0202` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.218` n `103` status `ready` deltaP `1.7557` edge `0.0063` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6167` n `103` status `ready` deltaP `-0.1134` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6763` n `103` status `ready` deltaP `-1.4563` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8094` n `103` status `ready` deltaP `3.8717` edge `-0.0023` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-1.0758` n `100` status `ready` deltaP `5.1503` edge `-0.0724` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.0965` n `100` status `ready` deltaP `0.114` edge `-0.001` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.2976` n `103` status `ready` deltaP `-4.5613` edge `-0.0102` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.582` n `103` status `ready` deltaP `-2.2005` edge `-0.0583` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5946` n `103` status `ready` deltaP `-13.7402` edge `-0.0091` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6132` n `103` status `ready` deltaP `-11.4688` edge `-0.0071` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6632` n `103` status `ready` deltaP `-3.6975` edge `-0.0667` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2206` n `103` status `ready` deltaP `-13.1199` edge `-0.0704` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.7003` n `103` status `ready` deltaP `-18.8432` edge `-0.1514` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.9138` n `103` status `ready` deltaP `-5.0349` edge `-0.1605` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.0153` n `100` status `ready` deltaP `-17.3851` edge `-0.0666` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.5085` n `100` status `ready` deltaP `-7.0691` edge `-0.0421` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6884` n `103` status `ready` deltaP `0.9028` edge `-0.1382` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.6829` n `100` status `ready` deltaP `-28.9845` edge `-0.994` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.6393` n `100` status `ready` deltaP `-23.8411` edge `-1.3664` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
