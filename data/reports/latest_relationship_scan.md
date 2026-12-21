# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T07:22:28.240541+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9166`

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

- `market_context_high->commodity_4h` score `0.0235` n `103` status `ready` deltaP `12.1359` edge `0.022` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1985` n `103` status `ready` deltaP `1.9054` edge `0.0078` maxDD `-0.3427`
- `market_context_high->commodity_24h` score `-0.2525` n `90` status `ready` deltaP `12.4582` edge `-0.0348` maxDD `-1.45`
- `market_context_high->metal_1h` score `-0.6136` n `103` status `ready` deltaP `-0.1134` edge `-0.0026` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6631` n `103` status `ready` deltaP `-1.3066` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7794` n `103` status `ready` deltaP `4.329` edge `-0.0015` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.8467` n `90` status `ready` deltaP `1.5717` edge `0.0101` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3986` n `103` status `ready` deltaP `-5.9333` edge `-0.014` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4798` n `103` status `ready` deltaP `-11.6061` edge `-0.0086` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5737` n `103` status `ready` deltaP `-11.0197` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6194` n `103` status `ready` deltaP `-2.4999` edge `-0.0611` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7303` n `103` status `ready` deltaP `-4.1466` edge `-0.0693` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4592` n `103` status `ready` deltaP `-15.4337` edge `-0.0736` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.7113` n `103` status `ready` deltaP `-17.6237` edge `-0.1536` maxDD `-8.3768`
- `market_context_high->fx_24h` score `-3.7631` n `90` status `ready` deltaP `-7.0293` edge `-0.0395` maxDD `-3.8448`
- `market_context_high->crypto_alt_4h` score `-4.1126` n `103` status `ready` deltaP `-5.9496` edge `-0.1799` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1356` n `90` status `ready` deltaP `-19.7582` edge `-0.0608` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9956` n `103` status `ready` deltaP `-0.0118` edge `-0.1577` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-17.8318` n `90` status `ready` deltaP `-21.1744` edge `-1.1589` maxDD `-64.5523`
- `market_context_high->equity_24h` score `-21.6372` n `90` status `ready` deltaP `-31.8019` edge `-1.0343` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
