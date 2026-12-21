# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T09:07:35.686864+00:00`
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

- `market_context_high->commodity_4h` score `0.1022` n `103` status `ready` deltaP `12.7457` edge `0.0245` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1977` n `103` status `ready` deltaP `1.9054` edge `0.0079` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6198` n `103` status `ready` deltaP `-0.1134` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->commodity_24h` score `-0.6691` n `97` status `ready` deltaP `7.8076` edge `-0.0536` maxDD `-1.7382`
- `market_context_high->fx_4h` score `-0.7256` n `103` status `ready` deltaP `5.2436` edge `-0.0007` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.1541` n `97` status `ready` deltaP `-0.8012` edge `0.0003` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.4135` n `103` status `ready` deltaP `-6.0857` edge `-0.0149` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5336` n `103` status `ready` deltaP `-12.5207` edge `-0.0094` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5617` n `103` status `ready` deltaP `-10.87` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6139` n `103` status `ready` deltaP `-2.4999` edge `-0.0604` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7075` n `103` status `ready` deltaP `-4.1466` edge `-0.0674` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4497` n `103` status `ready` deltaP `-15.284` edge `-0.0738` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.8354` n `103` status `ready` deltaP `-18.6908` edge `-0.1624` maxDD `-8.3768`
- `market_context_high->index_24h` score `-3.8907` n `97` status `ready` deltaP `-16.6373` edge `-0.0612` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.1251` n `103` status `ready` deltaP `-5.9496` edge `-0.1815` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.4352` n `97` status `ready` deltaP `-8.4664` edge `-0.044` maxDD `-4.8659`
- `market_context_high->crypto_major_4h` score `-6.1245` n `103` status `ready` deltaP `-0.4691` edge `-0.1654` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-20.2317` n `97` status `ready` deltaP `-23.0988` edge `-1.2847` maxDD `-75.7431`
- `market_context_high->equity_24h` score `-21.0619` n `97` status `ready` deltaP `-28.3603` edge `-1.0093` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
