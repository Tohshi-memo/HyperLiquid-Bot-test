# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T08:52:29.290825+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8920`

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

- `market_context_high->commodity_4h` score `0.0974` n `103` status `ready` deltaP `12.7457` edge `0.0241` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2078` n `103` status `ready` deltaP `1.7557` edge `0.0076` maxDD `-0.3427`
- `market_context_high->commodity_24h` score `-0.5871` n `96` status `ready` deltaP `8.4305` edge `-0.0504` maxDD `-1.4854`
- `market_context_high->metal_1h` score `-0.6182` n `103` status `ready` deltaP `-0.1134` edge `-0.0032` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7256` n `103` status `ready` deltaP `5.2436` edge `-0.0007` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.093` n `96` status `ready` deltaP `-0.2321` edge `0.0016` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.4159` n `103` status `ready` deltaP `-6.0857` edge `-0.0152` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5328` n `103` status `ready` deltaP `-12.5207` edge `-0.0093` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5486` n `103` status `ready` deltaP `-10.7203` edge `-0.0067` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6171` n `103` status `ready` deltaP `-2.4999` edge `-0.0608` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7135` n `103` status `ready` deltaP `-4.1466` edge `-0.0679` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4437` n `103` status `ready` deltaP `-15.284` edge `-0.0733` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.8189` n `103` status `ready` deltaP `-18.5383` edge `-0.1613` maxDD `-8.3768`
- `market_context_high->index_24h` score `-3.9233` n `96` status `ready` deltaP `-17.0445` edge `-0.0612` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.1267` n `103` status `ready` deltaP `-5.9496` edge `-0.1817` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.3455` n `96` status `ready` deltaP `-8.2848` edge `-0.0436` maxDD `-4.7299`
- `market_context_high->crypto_major_4h` score `-6.1209` n `103` status `ready` deltaP `-0.4691` edge `-0.1651` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-19.7842` n `96` status `ready` deltaP `-22.8411` edge `-1.2615` maxDD `-73.4796`
- `market_context_high->equity_24h` score `-21.1399` n `96` status `ready` deltaP `-28.8105` edge `-1.0128` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
